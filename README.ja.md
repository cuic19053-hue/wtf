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

WTF（別名 'wtfutil'）は、ターミナル用の個人用情報ダッシュボードです。重要だが頻繁には使用しない統計情報やデータに、一目でアクセスできるようにします。

WTF は無料のオープンソースソフトウェアであり、世界中の何千人もの開発者や技術者に使用されています。WTF の継続的な使用と開発を支援するため、[GitHub Sponsors](https://github.com/sponsors/FelicianoTech) を通じて WTF をスポンサーすることをご検討ください。

### コントリビューターまたはスポンサーの方へ

素晴らしい！[こちら](https://wtfutil.com/sponsors/exit_message/) で、WTF 終了時に表示される終了メッセージを、あなただけの特別なものに変更する方法をご確認ください。

---

* [インストール](#インストール)
    * [Homebrew でインストール](#homebrew-でインストール)
    * [`go install` でインストール](#go-install-でインストール)
    * [MacPorts でインストール](#macports-でインストール)
    * [バイナリをインストール](#バイナリをインストール)
    * [ソースからインストール](#ソースからインストール)
    * [Docker で実行](#docker-で実行)
* [コミュニケーション](#コミュニケーション)
    * [GitHub Discussions](#github-discussions)
    * [Twitter](#twitter)
* [ドキュメント](#ドキュメント)
* [モジュール](#モジュール)
* [バグの修正と機能の追加](#バグの修正と機能の追加)
* [ソースコードへの貢献](#ソースコードへの貢献)
    * [依存関係の追加](#依存関係の追加)
* [ドキュメントへの貢献](#ドキュメントへの貢献)
* [コントリビューター](#コントリビューター)
* [謝辞](#謝辞)

<p align="center">
<img src="./images/screenshot.jpg" title="スクリーンショット" width="720" height="420" />
</p>

## インストール

### Homebrew でインストール

Homebrew を使用するのが最も簡単な方法です：

```console
brew install wtfutil
wtfutil
```

レシピの更新が `homebrew-core` に受け入れられるまでに時間がかかるため、このバージョンは時々遅れることがあります。常に最新のリリースを使用したい場合は、私たちの tap を追加してください：

```console
brew install linodians/tap/wtfutil
wtfutil
```

### `go install` でインストール

以下を実行するだけです：

```sh
go install github.com/wtfutil/wtf@latest
```

### MacPorts でインストール

[MacPorts](https://www.macports.org/) からもインストールできます：

```console
sudo port selfupdate
sudo port install wtfutil
wtfutil
```

### バイナリをインストール

GitHub から[最新のバイナリをダウンロード](https://github.com/wtfutil/wtf/releases)してください。

WTF はスタンドアロンのバイナリです。ダウンロードしたら、実行可能ファイルを実行できる場所（例：`/usr/local/bin/`）にコピーし、適切な権限を設定してください：

```bash
chmod a+x /usr/local/bin/wtfutil
```

これで使用できるようになります。

### ソースからインストール

`$GOPATH` 内からビルドコマンドを実行したい場合：

```bash
# Go プロキシを設定
export GOPROXY="https://proxy.golang.org,direct"
# Go チェックサムデータベースを無効化
export GOSUMDB=off
# Go モジュールを有効化
export GO111MODULE=on
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

`$GOPATH` にないフォルダからビルドコマンドを実行したい場合：

```bash
# Go プロキシを設定
export GOPROXY="https://proxy.golang.org,direct"
go get -u github.com/wtfutil/wtf
cd $GOPATH/src/github.com/wtfutil/wtf
make install
make run
```

### Arch User Repository でインストール

Arch Linux ユーザーは、[wtfutil](https://aur.archlinux.org/packages/wtfutil) パッケージを使用してソースからビルドするか、[wtfutil-bin](https://aur.archlinux.org/packages/wtfutil-bin/) を使用してビルド済みバイナリをインストールできます。

## ドキュメント

完全なドキュメントについては、[https://wtfutil.com](https://wtfutil.com) をご覧ください。以下にいくつかのショートカットを示します：

* [インストール](https://wtfutil.com/quick_start/)
* [設定](https://wtfutil.com/configuration/files/)
* [モジュールドキュメント](https://wtfutil.com/modules/)

## モジュール

モジュールは、WTF を便利にする機能の塊です。`config.yml` ファイルにモジュールの設定値を含めることで、モジュールを追加および設定します。各モジュールのドキュメントには、設定方法が記載されています。

始めるにあたって追加を検討すべき興味深いモジュールをいくつか紹介します：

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

## バグの修正と機能の追加

WTF はオープンソースソフトウェアであり、自分のペースで参加したり退いたりする小さなボランティアのグループによって非公式に維持されています。issue を開いたとしても、バグが修正されたり機能が追加されたりする保証は一切ありません。

どうしても修正してほしいバグや実装してほしい機能がある場合は、[BountySource](https://www.bountysource.com) にバウンティを作成して、誰かが取り組むインセンティブを提供することで、実現の可能性を大幅に高めることができます。

## ソースコードへの貢献

まず、Dave Cheney の [Talk, then code](https://dave.cheney.net/2019/02/18/talk-then-code) をお読みください。素晴らしいアドバイスであり、多くの場合、多くの時間と労力を節約できます。

次に、行動規範とプルリクエストの送信プロセスの詳細について、[CONTRIBUTING.md](CONTRIBUTING.md) をお読みください。

その後、ブランチを作成し、コードを書き、PR を送信して、WTF に時間と労力を捧げてきた素晴らしい人々の仲間に加わってください。コントリビューターがいなければ、WTF は実現しませんでした。

Go を書いたことがなくても、オープンソースプロジェクトに貢献したことがなくても、自分のコードが十分でないと心配しなくても大丈夫です。驚くほど多くの人にとって、WTF は最初の Go プロジェクト、あるいは最初のオープンソース貢献となっています。あなたがここにいて、ここまで読んでくれたのなら、あなたは私たちが求めている人です。

## ドキュメントへの貢献

ドキュメントは現在、独自のリポジトリにあります：[https://github.com/wtfutil/wtfdocs](https://github.com/wtfutil/wtfdocs)。

ドキュメントの追加と更新はすべて、そのリポジトリで行ってください。

### 依存関係の追加

WTF の依存関係管理は [Go モジュール](https://github.com/golang/go/wiki/Modules) によって処理されます。Go モジュールの仕組みの詳細については、そのページをご覧ください。

## 謝辞

`WTF` のインスピレーションは、Monica Dinculescu の [tiny-care-terminal](https://github.com/notwaldorf/tiny-care-terminal) から得られました。

WTF は、どちらも素晴らしいプロジェクトである [tcell](https://github.com/gdamore/tcell) と [tview](https://github.com/rivo/tview) の上に構築されています。WTF は [GoReleaser](https://goreleaser.com) によってビルド、パッケージ化、デプロイされています。

<p align="center">
<img src="./images/dude_wtf.png?raw=true" title="Dude WTF" width="251" height="201" />
</p>


