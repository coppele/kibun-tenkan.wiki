# サイコロプラグインを作ってMinecraftを完全に理解する
Dice(サイコロ)プラグイン
は名前の通り、コマンドで指定された範囲(おおよそ1から6)の内、ランダムな範囲を返すだけのプラグインです。

その仕様上構造はとてもシンプルなので、初めて書くプラグインとしてよくおすすめされます。

ということで、書いてみます。

<br>

## IntelliJ IDEAを入れてみる
IntelliJ IDEAとはチェコからやってきたやたらとJavaに強い謎のソフトです。

プラグインは何で開発するべき？と聞かれれば必ずコレ！ってなるくらいプラグインにも強いので、今回はこれを使ってみます。

まず、
[公式サイト](https://www.jetbrains.com/ja-jp/idea/download/)
から
**IntelliJ IDEA Community版**
をダウンロードします。

<img width="40%" alt="少しスクロールすると見つかると思います" src="https://github.com/user-attachments/assets/45871c11-9cb9-4daf-ae53-fd84d27b13ed" />

ダウンロードしたファイルを起動し、セットアップを完了させてみてください。(初期設定から変更する必要は特にないと思います)

> [!NOTE]
> JetBrains Toolboxをお使いであれば、そちらからダウンロードしてもいいと思います。

<br>

### プラグインを入れる
起動した後、初回起動時のみ表示される規約の同意とデータ共有をお好みの選択で済ませると、Welcome画面が出てきます。

左側にある `Plugins`タブ を選択し、Marketplaceからそれぞれを検索してダウンロードしてください。

入れるものは二つ、
`Japanese Language Pack / 日本語言語パック`
と
`Minecraft Development`
です。

<img width="40%" src="https://i.gyazo.com/9e9bcdc082b96f13605fb349fd52b082.png" alt="それぞれアイコンはあと作業台みたいな感じです"/>

インストールが終わり次第再起動を要求されるかと思いますので、指示に従って**InteliJ IDEAを再起動してください**。

<br>

## プロジェクトの作成
> [!NOTE]
> プラグインとプロジェクトの違いは完成品かどうかだと思います。
> 
> 今から作成するものの中身がプロジェクトとして扱われます。
>
> 最終的に出来上がった完成品(`.jar`ファイル)をMinecraftサーバーに入れると、プラグインとして扱われます。

`プロジェクト`タブの `新規プロジェクト` から`Minecraft`を選択すると右の表示が変わると思いますので、以下のように決めてみます。

名前 は `DicePlugin`(プロジェクト名は頭文字を小文字にする慣習があるらしいですが、Minecraftでは例外みたいです)\
場所 はお好みで大丈夫です。(`coppele/Develop/Plugins` みたいにユーザー直下に作ると、パスを `~/Develop/Plugins/...` で指定できるのでおすすめです)\
Groups は `Plugin`\
Templates は `Paper`\
Build System は `Gradle`\
Language は `Java`\
Minecraft Version は `1.20.4`(1.20.4用の記事ですが、他のバージョンでも構いません)\
Plugin Name は変えなくて大丈夫です。\
Main Class は変えなくて大丈夫です。\
Use Paper Manifest は無効。(まだ開発中ですので…)

Optional Settings はお好みで大丈夫です。(Authorsにご自身のMCIDを入れてもいいと思います)

Build System Settings\
Group ID はお好みで大丈夫です。(他のプラグインと競合しないためのものなので、ご自身のメールアドレス(例：`com.gmail.coppele`)やGithub(例：`com.github.coppele`)、持っているドメインでも構いません)\
Artifact ID は変えなくて大丈夫です。\
Version はお好みで大丈夫です。(基本 `0.1.0` のままでいいと思います)

JDKですが、`SDKなし` とか書いてあると思われます。

[こちら](https://www.oracle.com/jp/java/technologies/downloads/#jdk21-windows)
からお使いのOSのタブを選択すると、ご自身にあったアーキテクチャのインストーラーが選べると思います。

ARMかx64かわからないときは