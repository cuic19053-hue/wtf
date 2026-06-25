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

WTF（又名 'wtfutil'）是一款適用於終端機的個人資訊儀表板，讓您能夠一目瞭然地檢視那些重要但不常使用的統計數據和資訊。

WTF 是免費開源軟體，被全球數千名開發者和技術人員使用。為了支援 WTF 的持續使用和開發，請考慮透過 [GitHub Sponsors](https://github.com/sponsors/FelicianoTech) 贊助 WTF。

### 您是貢獻者或贊助商嗎？

太棒了！[點擊此處](https://wtfutil.com/sponsors/exit_message/) 了解如何將結束訊息（WTF 結束時顯示的訊息）變更為專屬於您的特殊內容。

---

* [安裝](#安裝)
    * [透過 Homebrew 安裝](#透過-homebrew-安裝)
    * [透過 `go install` 安裝](#透過-go-install-安裝)
    * [透過 MacPorts 安裝](#透過-macports-安裝)
    * [安裝二進位檔](#安裝二進位檔)
    * [從原始碼安裝](#從原始碼安裝)
    * [透過 Docker 執行](#透過-docker-執行)
* [交流溝通](#交流溝通)
    * [GitHub Discussions](#github-discussions)
    * [Twitter](#twitter)
* [文件](#文件)
* [模組](#模組)
* [Bug 修復與功能新增](#bug-修復與功能新增)
* [貢獻原始碼](#貢獻原始碼)
    * [新增依賴](#新增依賴)
* [貢獻文件](#貢獻文件)
* [貢獻者](#貢獻者)
* [致謝](#致謝)

<p align="center">
<img src="./images/screenshot.jpg" title="截圖" width="720" height="420" />
</p>

## 安裝

### 透過 Homebrew 安裝

使用 Homebrew 是最簡單的方式：

```console
brew install wtfutil
wtfutil
```

該版本有時會稍顯落後，因為配方更新需要時間才能被 `homebrew-core` 接受。如果您始終想要最新的發布版本，可以加入我們的 tap：

```console
brew install linodians/tap/wtfutil
wtfutil
```

### 透過 `go install` 安裝

只需執行

```sh
go install github.com/wtfutil/wtf@latest
```

### 透過 MacPorts 安裝

您也可以透過 [MacPorts](https://www.macports.org/) 安裝：

```console
sudo port selfupdate
sudo port install wtfutil
wtfutil
```

### 安裝二進位檔

從 GitHub [下載最新的二進位檔](https://github.com/wtfutil/wtf/releases)。

WTF 是一個獨立的二進位檔。下載後，將其複製到您可以執行可執行檔的位置（例如：`/usr/local/bin/`），並相應設定權限：

```bash
chmod a+x /usr/local/bin/wtfutil
```

然後就可以使用了。

### 從原始碼安裝

如果您想在 `$GOPATH` 內執行建構指令：

```bash
# 設定 Go 代理
export GOPROXY="https://proxy.golang.org,direct"
# 停用 Go 校驗和資料庫
export GOSUMDB=off
# 啟用 Go modules
export GO111MODULE=on
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

如果您想在不在 `$GOPATH` 中的資料夾中執行建構指令：

```bash
# 設定 Go 代理
export GOPROXY="https://proxy.golang.org,direct"
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

### 透過 Arch User Repository 安裝

Arch Linux 使用者可以使用 [wtfutil](https://aur.archlinux.org/packages/wtfutil) 套件從原始碼建構，或使用 [wtfutil-bin](https://aur.archlinux.org/packages/wtfutil-bin/) 安裝預先建構的二進位檔。

## 文件

請造訪 [https://wtfutil.com](https://wtfutil.com) 檢視完整文件。以下是一些捷徑入口：

* [安裝指南](https://wtfutil.com/quick_start/)
* [設定說明](https://wtfutil.com/configuration/files/)
* [模組文件](https://wtfutil.com/modules/)

## 模組

模組是構成 WTF 實用功能的各個功能區塊。透過在 `config.yml` 檔案中包含模組的殷設定值來新增和殷設定模組。每個模組的文件都說明了如何殷設定它們。

您可以考慮新增以下一些有趣的模組來開始使用：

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

## Bug 修復與功能新增

WTF 是一款開源軟體，由一小群志願者非正式維護，他們按自己的步調參與或退出。即使提交了 issue，也絕對不能保證 bug 會被修復或功能會被新增。

如果您確實需要修復某個 bug 或實現某個功能，可以透過在 [BountySource](https://www.bountysource.com) 上建立懸賞來大大提高實現的可能性，以激勵有人來解決它。

## 貢獻原始碼

首先，請閱讀 Dave Cheney 的文章 [先討論，再編碼](https://dave.cheney.net/2019/02/18/talk-then-code)。這是非常好的建議，通常可以節省大量時間和精力。

接下來，請閱讀 [CONTRIBUTING.md](CONTRIBUTING.md) 了解我們的行為準則以及提交拉取請求的流程。

然後建立您的分支，撰寫程式碼，提交您的 PR，加入那些為 WTF 貢獻時間和精力的優秀人士的行列。沒有他們的貢獻，WTF 就不可能存在。

如果您以前從未寫過 Go，或者從未參與過開源專案，或者擔心自己的程式碼不夠好，請不要擔心。對於很多人來說，WTF 是他們的第一個 Go 專案，或者第一次開源貢獻。如果您在這裡，並且讀到了這裡，那您就是我們需要的人。

## 貢獻文件

文件現在存放在獨立的倉庫中：[https://github.com/wtfutil/wtfdocs](https://github.com/wtfutil/wtfdocs)。

請在該倉庫中進行所有文件的新增和更新。

### 新增依賴

WTF 中的依賴管理由 [Go modules](https://github.com/golang/go/wiki/Modules) 處理。請查看該頁面了解更多關於 Go modules 工作原理的詳細資訊。

## 致謝

`WTF` 的靈感來自 Monica Dinculescu 的 [tiny-care-terminal](https://github.com/notwaldorf/tiny-care-terminal)。

WTF 建構於 [tcell](https://github.com/gdamore/tcell) 和 [tview](https://github.com/rivo/tview) 之上，這兩個專案都非常出色。WTF 透過 [GoReleaser](https://goreleaser.com) 進行建構、打包和部署。

<p align="center">
<img src="./images/dude_wtf.png?raw=true" title="Dude WTF" width="251" height="201" />
</p>


