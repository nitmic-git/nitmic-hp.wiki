# 【記事の書き方】MarkdownとGitでラクに書く

## 目次

- [**はじめに**](#はじめに)
  - [NITMicホームページの仕組み](#nitmicホームページの仕組み)
  - [Markdownとは](#markdownとは)
  - [issueを使った管理](#issueを使った管理)
- [**GitHub issueを使った記事執筆方法**](#github-issueを使った記事執筆方法)
  - [issueを立ててブランチを切る](#issueを立ててブランチを切る)
  - [記事の執筆環境の選択](#記事の執筆環境の選択)
- [**記事データの作成方法**](#記事データの作成方法)
  - [ディレクトリ・ファイルの作成](#ディレクトリファイルの作成)
  - [メタ情報の設定](#メタ情報の設定)
  - [本文を書く](#本文を書く)
  - [画像の用意](#画像の用意)
  - [途中でコミットするとき](#途中でコミットするとき)
- [**変更の反映**](#変更の反映)
  - [コミットの作成](#コミットの作成)
  - [プルリクエストの作成](#プルリクエストの作成)
  - [あとは待つだけ！](#あとは待つだけ)

## はじめに
GitHub Issue関連が難しいなと思ったら、[記事データの作成方法](#記事データの作成方法) を参考にMarkdownで執筆して[かんたん編](記事の書き方_かんたん編)のようにDiscordにファイルを投げてください。

### NITMicホームページの仕組み
記事に関するデータは、`nitmic.club.nitech.ac.jp/content/`（文章データ:`.md`ファイル）と`nitmic.club.nitech.ac.jp/static/images/`（画像データ）に存在します。  
記事データと画像データを、HUGO（静的サイトジェネレータ）が読み取って、サイトのhtml等を生成する仕組みです。  
ここに新規記事データを追加するだけで、HUGO（静的サイトジェネレータ）がよしなに生成してくれます。

### Markdownとは
- 見出しや装飾を簡単につけることができます。NITMicホームページの実際の記事もMarkdownを使って書かれています。[こんなふうに](https://github.com/nitmic/nitmic.club.nitech.ac.jp/blob/feature/%23273_newPC/content/post/archives-2023/index.md?plain=1)
- 記法の参考：[Qiita マークダウン記法 一覧表・チートシート - Qiita](https://qiita.com/kamorits/items/6f342da395ad57468ae3)  
- Markdownは普段から使うと便利です。
  - Discord上の文字の装飾もMarkdown記法の一部を採用しています。
  - レポートやGitHub内のドキュメントなどもMarkdownを使うとラクで見やすい文書が書けます。
- Markdownを書くときは、Visual Studio Codeなどの高機能テキストエディタや、[Hackmd](https://hackmd.io/)などのWeb上のエディタを使うと便利だと思います。
  - 最近、Windowsのメモ帳もMarkdownに対応しました。
- 基本的なMarkdownテキストファイルの拡張子(形式)は`.md`です。

### issueを使った管理
![Issue 一覧](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/issues_list.webp)
- **issue** はGitHubの機能の一つです。複数人でリポジトリを管理する際のタスク、担当者、進捗、確認などを円滑行えるようになります。
- issueを立ててから記事執筆を行うことで、どの記事が執筆中か、誰が書いているか、どのブランチで作業しているかなどの情報が一目でわかるようになります。
  - ちなみにNITMicホームページのリポジトリはmainブランチへ直接pushできないようになっています。

## GitHub issueを使った記事執筆方法
記事の作成前に、「この記事を書きます！」と、Discordのホームページチャンネルで宣言しておくとよいでしょう。周りも把握できますし、
なにより自分も逃げられなくなります。
### issueを立ててブランチを切る
1. **Issues** ページ右上の`New issue` をクリック。
2. **Create new issue** ページの各項目を記述する
   - **Add a title** にissue名を記入。記事を書く場合は「〇〇の記事」などでよいと思います。
   - **Add a description** は書いても書かなくてもいいです
   - 右側の **Assigners** にある **Assign youself** をクリック。または記事担当者を選ぶ。
   - **Labels** は **記事** を選択
3. **Create** を押すと、作成されたissueの画面に移行します。
4. 右下の **Development** にある **Create a branch** を選択して、記事用のブランチを作成。
   - **Branch name** は `feature/#000_(任意の名前)`にします。
     - `#000` には、立てたissueの番号を記入します。番号はissue名の隣に書いてあります。
     - `(任意の名前)` は、記事の名前を略した英数字を設定するとよいです。
     - 例示した画像では`feature/#276_newPC`のようになっています。
   - その他の項目は変更する必要はありません。`Create branch`を押してブランチを作成しましょう。
5. これにて準備は完了です。右下の**Development** に今作成したブランチが表示されているので、これをクリックしてブランチを表示し、作業を開始しましょう。
   - [リポジトリのトップページ](https://github.com/nitmic/nitmic.club.nitech.ac.jp)からブランチを選択することでもブランチを表示することが出来ます。

![新しいissueの作成](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/new_issue.webp)


### 記事の執筆環境の選択
以下のいずれかの方法で執筆できます。
#### ブラウザ版VSCodeを使う (おすすめ)
ブランチを表示した画面で、キーボードの`.`キーを押すと画面が切り替わり、ブラウザ上でVisual Studio Code(VSCode)が開きます。このまま作業を開始できます。一番手軽です。

#### ローカル環境で作業する
リポジトリを自分のPCにclone(同期)させて作業します。使い慣れた環境がある方は一番快適だと思います。gitコマンドやGitHub Desktop、VSCodeの拡張機能などを用いてクローンします。VSCodeなど、好きなテキストエディタで執筆作業をしましょう。

下記のコマンドを実行することでこのリポジトリをローカルに clone することができます：

```bash
$ git clone git@github.com:nitmic/nitmic.club.nitech.ac.jp.git
```

GitHub Desktopを使う場合は、リポジトリのページでブランチを選択したあと、右上の`<>Code`をクリックし、`Open with GitHub Desktop`をクリックし、GitHub Desktop内でブランチが切り替わっていることを確認したのち作業に入りましょう。VSCodeを使う場合は、`Repository`->`Open with Visual Studio Code` をクリックして起動できます。

![Open with GitHub Desktop](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/open_with_github_desktop.webp)


#### mdファイル・画像を直接pushする
GitHubのリポジトリのWebページ上で`Add a file` -> `Create new file`または`Upload files`をして、`content/post/`に直接ファイルをpushできます。または、追加した記事のmdファイルをGitHub上で編集できます。やりづらいですが、スマホ等の劣悪な環境から軽微な修正を行うときには便利かもしれません。間違えてmainブランチをいじらないように…。

#### 記事の見た目をプレビューしながら執筆する
ローカル環境にHugoをインストールするか、ローカル/ブラウザ版VSCodeのいずれかでdev containerを使うなどすると、記事の見た目を確認しながら作業することが出来ます。詳細は[【記事の書き方】プレビューしながら書く](記事の書き方_プレビューしながら書く)にあります。


## 記事データの作成方法

[nitmic.club.nitech.ac.jp/content/post/](https://github.com/nitmic/nitmic.club.nitech.ac.jp/tree/main/content/post) を参考に記事の文章データを作成します。 
### ディレクトリ・ファイルの作成
※「ディレクトリ」は「フォルダー」と同じ意味と考えて構いません。
- `content/post`に、好きな名前のディレクトリを作成する。
  - ここでつけたディレクトリ名がURLになります。
  - **必ず半角英数字のみ。半角スペースはハイフンで代替。記号は使わない。**
  - 記事本文と、記事に使う画像ファイルは、このディレクトリに入れます。
- 作成したディレクトリ内に`index.md`を作成。
  - これが記事本文のMarkdownファイルとなります。
  - GitHub.comで直接`Add a new file`する場合は、`content/pots/任意のディレクトリ名/index.md`という名前のファイルを作成すると、同じ結果が得られます。(gitはディレクトリ自体を追跡しないため。)

### メタ情報の設定
`index.md`の冒頭に`---`で囲まれた記事のメタ情報があります。
* `title`...タイトル  
* `date`...公開日
* `description`...説明  
* `thumbnail`...サムネイル用画像パス  
* `categories`...カテゴリー（「作品紹介」or「記事」）  
* `tags`...タグ（お好きなタグを。タグ一覧はHPのトップページの右側の`TAGS`のところにあります。新しいタグも作成可。）  
* `authors`...作者：記事作成者(必須)を先頭に、企画参加者等の名前を書くとよい。  
* メタ情報ではありませんが、画像を1枚でも使う場合は`{{<load-photoswipe>}}`をメタ情報の下に記述してください。
以下は記入例です。
```yaml
---
title: "部誌 Archives 2025"
date: "2025-11-16"
thumbnail: "Twitter_1.png"
categories: ["作品紹介"]
description: "NITMic の部誌 Archives 2025 を発行しました！"
tags: ["NITMic", "2025", "工大祭", "部誌"]
authors: ["Name", "Orange", "とろみ"]
---
{{< load-photoswipe >}}
```

### 本文を書く
`index.md`のメタ情報の下に続いて記事の文章があります。  
  
これはMarkdownの形式で書いてください。  
参考：[Qiita マークダウン記法 一覧表・チートシート - Qiita](https://qiita.com/kamorits/items/6f342da395ad57468ae3)  

- リンクは文中にも書けますが、目立たせたい場合は`> [テキスト](リンク先)`のように書いてください。
- 画像の記述方法は純Markdownと違います。
  - `{{< gallery>}}`と書きます。ここから`{{< /gallery >}}`までが横一列に表示されます。
  - 画像ごとに`{{< figure link="画像のファイル名" caption="キャプション">}}`と書きます。
    - 記事フォルダの外にある画像を使う場合は画像のフルパスを記入してください。
    - 画像フルパスの例:`post/archives-2025/Twitter_1.png`
  - `{{< /gallery >}}`と書きます。
- Twitterの埋め込みが可能です。

以下は記入例です。

```markdown
## 部誌の概要

今年の部誌は、アートワーク、企画紹介、記事の 3 つのセクションと、特集記事としてインタビュー、その他ミニコーナーたち、本文 70 ページの大ボリュームで構成されています。また、企画や記事ページなどに SD イラストが載せられています。

{{< gallery>}}
{{< figure link="Twitter_1.png" caption="表紙">}}
{{< figure link="Twitter_2.png" caption="宣伝用画像">}}
{{< /gallery >}}

### 記事

とても幅広いジャンルの記事たちを掲載しました：
- 技術系記事
  - バイナリからはじめるフォント自作入門
  - ロマンと利便性 —自作キーボード—
  - Historical Computers and I/O
- 創作系記事
  - 誰でも簡単にゲームを作る方法
  - 誰でも物語が書けちゃいます！

## 当日の頒布

1 部 1000 円にて頒布しました。たくさんの方にご覧いただき、80 部ほど販売することができました！ご購入いただいた皆様、ありがとうございます！
また、今年は同人イベントっぽく、既刊および新刊+既刊セットも販売してみました。

{{< tweet user="nitmic_twi" id="1989520730544095720" >}}

部誌のデータはBOOTHで公開しています。

> [NITMic - Booth](https://nitmic.booth.pm/)
```

書けたら保存しましょう。

### 画像の用意
- 画像の画素数は大きすぎず小さすぎずにしてください。
- 必須ではありませんが、Webp形式で圧縮するのが望ましいです。
  - [Squoosh](https://squoosh.app/)でかんたんに圧縮できます。

### 途中でコミットするとき
Commit Messageに`#000`(issue番号)を入れると、commitがissueに紐ついて、他の人が変更を追いやすくなります。

## 変更の反映
書き終わったあとは、issueと関連付けたコミットからプルリクエストを作り、そのプルリクエストをmainに統合(merge)することによってissueを自動で閉じる、という一連の流れができると、とてもスムーズです。

### コミットの作成

書き終わったら保存して、Commitを作成します。

(コミットメッセージではなく、descriptionに書いても良いです。)

![コミットの作成](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/commit_message.webp)

コミットを作成したらプッシュしましょう。コミットメッセージにissue番号を入れるのも忘れずに！

(このリポジトリでは、画像のように`clolses`)とコミットメッセージに入れても、自動でissueは閉じないようになっています。


### プルリクエストの作成
![プルリクエストの作成](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/create_PR_1.webp)

`Compare & pull request` をクリックして、プルリクエストを作成しましょう。

![プルリクエストの作成](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/img_howto/create_PR_2.webp)

このとき、descriptionに`closes #000`(issue番号)という文言を入れると、プルリクエストがmergeされたときに、自動でissueが閉じるようになります。

（`closes`以外にも[同じ効果のある文言がいくつかあります。](https://docs.github.com/ja/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) VSCodeでは`fixes`が出てきました。）

`base`はマージする対象のブランチを示します。これが`main`であることを確認してください。その後、`Create pull request`を押して、PRの作成を完了します。

### あとは待つだけ！

ここまで終わったら、執筆が終わった旨をDiscordのホームページチャンネルに報告しましょう。プルリクエストが承諾されるには、最低1人にレビューされ、承認（Approve）される必要があります。

プルリクエストが承認がされたら、Mergeされるとともに自動でissueが閉じます。数分後にはホームページに新たな記事が掲載されているでしょう。

このあたりの詳細は[変更を確認してHPを更新する](変更を確認してHPを更新する)に書いてあります。

お疲れ様でした！

