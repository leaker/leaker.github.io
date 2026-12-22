---
title: "polyctl：云和域名的瑞士军刀"
date: 2026-12-22T00:00:00+08:00
categories:
  - works
tags:
  - polyctl
  - go
  - cli
  - dns
  - aws
  - gcp
  - cloudflare
---

# 起因

我的域名和服务器分在好几家平台上，有的平台还不止一个账号。想改一条解析，得先想起来这个域名在哪家、哪个账号里，再去开对应的控制台。

各家都有自己的命令行，但也只管自己那一家。`aws` 改不了 Cloudflare 上的记录，`gcloud` 也没法告诉你某个 IP 其实是一台 EC2。就算只用 AWS，在 Route 53 上设一条 A 记录也要这样：

```bash
aws route53 list-hosted-zones-by-name --dns-name example.com
aws route53 change-resource-record-sets \
  --hosted-zone-id Z03761825LD9V6CTRF2MW \
  --change-batch '{"Changes":[{"Action":"UPSERT",
    "ResourceRecordSet":{"Name":"api.example.com",
    "Type":"A","TTL":300,
    "ResourceRecords":[{"Value":"203.0.113.10"}]}}]}'
```

先查 zone ID，再手写一段 JSON。可我想说的只有一句：把 `api.example.com` 指到这个 IP。

所以用 Go 写了 [polyctl](https://polyctl.top/)，给云和域名用的一把瑞士军刀。域名、解析、服务器、防火墙、负载均衡、证书，都在这一个命令行里管。上面那一串换成这样：

```bash
polyctl dns ensure example.com api A 203.0.113.10
```

报上域名就行，在哪个账号里它自己去找。哪天域名从 Route 53 搬到 Cloudflare，这行也不用改。

现在能管 AWS、Google Cloud、阿里云、Cloudflare、name.com、GoDaddy 和 Spaceship，以后可能还会加。

# 用起来是这样

每个平台用 `polyctl auth login` 登录一次，之后所有域名都在一张表里：

![polyctl domain list 把不同平台上的域名列在一张表里](/images/2026/12/polyctl-overview.webp)

图里是示例数据。`PROFILE` 是自己起的名字，一个项目或者一个客户的账号放一起。

报警只给了个 IP，想知道是哪台机器：

```text
$ polyctl find 203.0.113.10
PLATFORM  PROFILE  TYPE      NAME   REGION/ZONE   INTERNAL    EXTERNAL      STATE    NETWORK
gcp       studio   instance  web-1  asia-east1-a  10.140.0.5  203.0.113.10  RUNNING  default
```

证书也能签，走 Let's Encrypt 的 DNS 验证，验证用的记录它自己加到域名所在的账号里：

```bash
polyctl cert ensure example.com
```

`ensure` 这类命令会先看现状，只改不一样的地方。证书没到该续的时候就什么都不做，可以直接丢进 cron 每天跑。

`dns`、`domain`、`cert`、`find` 这几个命令在哪家平台都一样。服务器、负载均衡、CDN 缓存这些各家差别太大，我没硬凑成一套，放在 `polyctl aws`、`polyctl gcp` 下面，按各家自己的叫法来。

# 机器建好了，连不上

有次用它在 AWS 上开了台机器，创建成功，SSH 死活连不进去。

机器没问题。没指定安全组，用的就是 VPC 默认的那个，而它只放行同一个安全组里的机器，公网进来的全挡掉。

创建的时候明明强制要求带 SSH 密钥，结果建完连不上，这就说不过去了。现在建机器会顺手把登录端口打开，Linux 是 22，Windows 是 3389，只放行你当前的公网 IP。

换了个网络，IP 变了，再跑一下 `access`：

![polyctl aws ec2 instance access 把旧 IP 的规则换成新 IP](/images/2026/12/polyctl-access.webp)

旧 IP 那条会被换掉，不会越攒越多。别的电脑加的规则它不动。

# 用它下线了一个 CloudFront

前几天想换一张 AWS 上的旧证书，查下来只有一个 CloudFront 分发在用。打开一看，504。再往后查，源站那台 EC2 早就没了，分发还一直开着。

那时候 polyctl 还不支持 CloudFront。控制台上点几下也能删，我想了想，干脆先把 CloudFront 的命令加上，再用它自己去删，正好在真实账号上验证一遍：

```bash
polyctl aws cloudfront distribution delete www.example.com
```

删 CloudFront 分发得先停用，等部署完才能删，这条命令会从头做到尾。中途断了，重跑会接着来。

分发删完，还剩一条指向它的解析。删这条解析的时候又发现一个问题，输出里只写了用的是 Cloudflare 的 `default` 配置。可 Cloudflare 登录一次能管好几个账号，光看这行，根本不知道刚才动的是哪个。

现在每次改动都会写明具体账号：

```text
zone example.com via cf/acme, account Acme
RESOURCE          ACTION   DETAIL
dns-record/api/A  updated  value 203.0.113.4 -> 203.0.113.10
```

# 怕改错账号

一个工具能碰到所有账号，改错地方就麻烦了。

早先我做过“当前 profile”这种默认值，切过去之后的命令都落在它上面。后来想想还是去掉了，改成只有一个账号可用时才直接用。有好几个的话，新建东西得说清楚建在哪个账号里。

同一个域名在两个账号里都有，比如搬过家、旧的那边没删，它会列出来让你选：

![同一个域名在两个 AWS 账号里，polyctl 让你选用哪个](/images/2026/12/polyctl-choose-account.webp)

写在脚本里没人可选，它就报错退出，不会替你猜一个。

想先看看会改什么，加 `--dry-run`。删服务器、一次删多条记录会要求确认，脚本里得明确给 `--yes`。

密钥存在系统的钥匙串里，没有钥匙串的服务器上存成只有自己能读的文件。请求从你的电脑直接发到各家平台，中间没有我的服务器。

# 交给 AI 助手

能跑终端命令的 AI 助手也可以直接用它，不用每家平台各学一套工具。不在终端里运行时，polyctl 从不提问，助手不会卡在确认提示上。结果可以输出成 JSON，出了什么错看退出码。

不过它毕竟能动线上的东西，最好在给助手的说明里加上这么一段：

```text
DNS、域名、证书和服务器用 polyctl 操作，用法看 polyctl --help。
每次要改东西，先加 --dry-run 跑一遍，把结果给我看过再动手。
```

# 它不管的事

IAM、Kubernetes、对象存储这些没做，该用官方命令行还是用官方的。已经写进 Terraform 的东西，也还是在 Terraform 里改。

注册新域名也没做。要填联系人资料，账号还得先绑好支付方式，在命令行里弄反而麻烦。

# 安装

macOS 和 Linux：

```bash
brew install --cask gofika/tap/polyctl
```

Windows：

```bash
scoop bucket add gofika https://github.com/gofika/scoop-bucket
scoop install polyctl
```

没装包管理器的话，[官网](https://polyctl.top/zh/)上有一行的安装脚本。装完先登录一个平台试试：

```bash
polyctl auth login
```

登录不用另外装 `gcloud` 或者 `aws`。AWS 我推荐用 `polyctl auth login aws --create-key`，在浏览器里登录一次，它会在你的账号里建一个不过期的 access key，之后都用这个。只用控制台会话登录也行，但默认 12 小时就过期，又得登一次。

# 最后

MIT 许可，代码在 [github.com/gofika/polyctl](https://github.com/gofika/polyctl)，文档在 [polyctl.top](https://polyctl.top/zh/docs/)，有中文。
