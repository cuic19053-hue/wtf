[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

---

<p align="center">
    <img src="./images/logo_transparent.png?raw=true" title="WTF" alt="WTF" width="560" height="560" />
</p>

[![GitHub Release](https://img.shields.io/github/v/release/wtfutil/wtf?logo=github&style=for-the-badge)](https://github.com/wtfutil/wtf/releases)
[![Go Report Card](https://goreportcard.com/badge/github.com/wtfutil/wtf?style=for-the-badge)](https://goreportcard.com/report/github.com/wtfutil/wtf)
[![Discourse Status](https://img.shields.io/discourse/status?server=https%3A%2F%2Fdiscuss.linodians.com&logo=discourse&style=for-the-badge)](https://discuss.linodians.com/c/projects/wtf/7)
[![Bluesky followers](https://img.shields.io/bluesky/followers/wtfutil.bsky.social?logo=bluesky&style=for-the-badge)](https://bsky.app/profile/wtfutil.bsky.social)
[![Mastodon followers](https://img.shields.io/mastodon/follow/115007297910718188?domain=social.linodians.com&logo=mastodon&style=for-the-badge)](https://social.linodians.com/@WTFutil)
![Static Badge](https://img.shields.io/badge/LICENSE-MPL--2.0-orange?style=for-the-badge)

---

WTF（又名 'wtfutil'）是一款适用于终端的个人信息仪表板，让您能够一目了然地查看那些重要但不常使用的统计数据和信息。

WTF 是免费开源软件，被全球数千名开发者和技术人员使用。为了支持 WTF 的持续使用和开发，请考虑通过 [GitHub Sponsors](https://github.com/sponsors/FelicianoTech) 赞助 WTF。

### 您是贡献者或赞助商吗？

太棒了！[点击此处](https://wtfutil.com/sponsors/exit_message/) 了解如何将退出消息（WTF 退出时显示的消息）更改为专属于您的特殊内容。

---

* [安装](#安装)
    * [通过 Homebrew 安装](#通过-homebrew-安装)
    * [通过 `go install` 安装](#通过-go-install-安装)
    * [通过 MacPorts 安装](#通过-macports-安装)
    * [安装二进制文件](#安装二进制文件)
    * [从源码安装](#从源码安装)
    * [通过 Docker 运行](#通过-docker-运行)
* [交流沟通](#交流沟通)
    * [GitHub Discussions](#github-discussions)
    * [Twitter](#twitter)
* [文档](#文档)
* [模块](#模块)
* [Bug 修复与功能添加](#bug-修复与功能添加)
* [贡献源代码](#贡献源代码)
    * [添加依赖](#添加依赖)
* [贡献文档](#贡献文档)
* [贡献者](#贡献者)
* [致谢](#致谢)

<p align="center">
<img src="./images/screenshot.jpg" title="截图" width="720" height="420" />
</p>

## 安装

### 通过 Homebrew 安装

使用 Homebrew 是最简单的方式：

```console
brew install wtfutil
wtfutil
```

该版本有时会稍显滞后，因为配方更新需要时间才能被 `homebrew-core` 接受。如果您始终想要最新的发布版本，可以添加我们的 tap：

```console
brew install linodians/tap/wtfutil
wtfutil
```

### 通过 `go install` 安装

只需运行

```sh
go install github.com/wtfutil/wtf@latest
```

### 通过 MacPorts 安装

您也可以通过 [MacPorts](https://www.macports.org/) 安装：

```console
sudo port selfupdate
sudo port install wtfutil
wtfutil
```

### 安装二进制文件

从 GitHub [下载最新的二进制文件](https://github.com/wtfutil/wtf/releases)。

WTF 是一个独立的二进制文件。下载后，将其复制到您可以运行可执行文件的位置（例如：`/usr/local/bin/`），并相应设置权限：

```bash
chmod a+x /usr/local/bin/wtfutil
```

然后就可以使用了。

### 从源码安装

如果您想在 `$GOPATH` 内运行构建命令：

```bash
# 设置 Go 代理
export GOPROXY="https://proxy.golang.org,direct"
# 禁用 Go 校验和数据库
export GOSUMDB=off
# 启用 Go modules
export GO111MODULE=on
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

如果您想在不在 `$GOPATH` 中的文件夹中运行构建命令：

```bash
# 设置 Go 代理
export GOPROXY="https://proxy.golang.org,direct"
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

### 通过 Arch User Repository 安装

Arch Linux 用户可以使用 [wtfutil](https://aur.archlinux.org/packages/wtfutil) 包从源码构建，或使用 [wtfutil-bin](https://aur.archlinux.org/packages/wtfutil-bin/) 安装预构建的二进制文件。

## 文档

请访问 [https://wtfutil.com](https://wtfutil.com) 查看完整文档。以下是一些快捷入口：

* [安装指南](https://wtfutil.com/quick_start/)
* [配置说明](https://wtfutil.com/configuration/files/)
* [模块文档](https://wtfutil.com/modules/)

## 模块

模块是构成 WTF 实用功能的各个功能块。通过在 `config.yml` 文件中包含模块的配置值来添加和配置模块。每个模块的文档都说明了如何配置它们。

您可以考虑添加以下一些有趣的模块来开始使用：

* [DigitalOcean](https://wtfutil.com/modules/digitalocean/)
* [GitHub](https://wtfutil.com/modules/github/)
* [Google Calendar](https://wtfutil.com/modules/google/gcal/)
* [HackerNews](https://wtfutil.com/modules/hackernews/)
* [Have I Been Pwned](https://wtfutil.com/modules/hibp/)
* [NewRelic](https://wtfutil.com/modules/newrelic/)
* [OpsGenie](https://wtfutil.com/modules/opsgenie/)
* [Security](https://wtfutil.com/modules/security/)
* [Transmission](https://wtfutil.com/modules/transmission/)
* [Trello](https://wtfutil.com/modules/trello/)

## Bug 修复与功能添加

WTF 是一款开源软件，由一小群志愿者非正式维护，他们按自己的节奏参与或退出。即使提交了 issue，也绝对不能保证 bug 会被修复或功能会被添加。

如果您确实需要修复某个 bug 或实现某个功能，可以通过在 [BountySource](https://www.bountysource.com) 上创建悬赏来大大提高实现的可能性，以激励有人来解决它。

## 贡献源代码

首先，请阅读 Dave Cheney 的文章 [先讨论，再编码](https://dave.cheney.net/2019/02/18/talk-then-code)。这是非常好的建议，通常可以节省大量时间和精力。

接下来，请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解我们的行为准则以及提交拉取请求的流程。

然后创建您的分支，编写代码，提交您的 PR，加入那些为 WTF 贡献时间和精力的优秀人士的行列。没有他们的贡献，WTF 就不可能存在。

如果您以前从未写过 Go，或者从未参与过开源项目，或者担心自己的代码不够好，请不要担心。对于很多人来说，WTF 是他们的第一个 Go 项目，或者第一次开源贡献。如果您在这里，并且读到了这里，那您就是我们需要的人。

## 贡献文档

文档现在存放在独立的仓库中：[https://github.com/wtfutil/wtfdocs](https://github.com/wtfutil/wtfdocs)。

请在该仓库中进行所有文档的添加和更新。

### 添加依赖

WTF 中的依赖管理由 [Go modules](https://github.com/golang/go/wiki/Modules) 处理。请查看该页面了解更多关于 Go modules 工作原理的详细信息。

## 致谢

`WTF` 的灵感来自 Monica Dinculescu 的 [tiny-care-terminal](https://github.com/notwaldorf/tiny-care-terminal)。

WTF 构建于 [tcell](https://github.com/gdamore/tcell) 和 [tview](https://github.com/rivo/tview) 之上，这两个项目都非常出色。WTF 通过 [GoReleaser](https://goreleaser.com) 进行构建、打包和部署。

<p align="center">
<img src="./images/dude_wtf.png?raw=true" title="Dude WTF" width="251" height="201" />
</p>

