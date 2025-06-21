# Diceプラグインを作ろう

Diceプラグインは名前の通り、指定された範囲(おおよそ1~6)の内、ランダムな範囲を返すだけのプラグインです。

その仕様上構造はとてもシンプルなので、初めて書くプラグインとしてよくおすすめされます。

ということで、書いてみましょう！

<br>

## まずはIntelliJ IDEAを入れてみる

IntelliJ IDEAとは、プログラムを書くために設計されたIDEで、その中でもJavaやKotlinに特化しているという特徴があります。

プラグインの開発(Mod開発にも)に強いため、初めに何で開発するべきかと聞かれれば必ず挙がると思います。

以下のリンクから、少しスクロールした所にある **IntelliJ IDEA Community版** をダウンロードしてください。\
[IntelliJ IDEA のダウンロード](https://www.jetbrains.com/ja-jp/idea/download/)

ダウンロードしたファイルを起動し、セットアップを完了させてみてください。(初期設定から変更する必要は特にないと思います)

> [!NOTE]
> JetBrains Toolbox をお使いであれば、そちらからダウンロードしてもいいと思います。

<br>

### プラグインを入れる

起動した後、初回起動時のみ表示される規約の同意とデータ共有をお好みの選択で済ませると、Welcome画面が出てきます。

左側にある `Plugins`タブ を選択し、Marketplaceからそれぞれを検索してダウンロードしてください。

入れるものは二つ、`Japanese Language Pack / 日本語言語パック` と `Minecraft Development` です。

<img width="50%" src="https://i.gyazo.com/9e9bcdc082b96f13605fb349fd52b082.png" alt="それぞれアイコンは あ と 作業台 みたいな感じと思います"/>

インストールが終わり次第再起動を要求されるかと思いますので、指示に従って InteliJ IDEA を再起動してください。

<br>

## プロジェクトの作成

> [!NOTE]
> プラグインとプロジェクトの違いは完成品かどうかの違いです。
> 
> 基本的には名前の付いたフォルダー以下(下記にて名前に`dice`と設定したのであれば`dice`以下)がプロジェクトとして扱われます。
>
> 後に行うビルドという作業で出来上がった完成品(`.jar`ファイル)をサーバーに入れると、プラグインとして扱われます。
>
> つまり、対内的にはプロジェクト、対外的にはプラグインと呼ばれている感じです。

`プロジェクト`タブの `新規プロジェクト` から、`Minecraft`を選択すると、右の表示が変わると思います。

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