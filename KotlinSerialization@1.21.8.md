# koltinx.serializationでconfig.ymlとマブダチになる

config.ymlは細かい仕様を設定させたいときに使い、鯖主さんとかが好き勝手に変えられるようにします。

Bukkitでは簡単に扱うためのConfiguration APIが提供されていますが…正直あまり使いやすいとは言えません。(特に構造が大きくなると…)

ということで、ymlの読み取り方を割とエレガントにしてくれそうなkoltinx.serializationとkamlで書いてみます。

> [!WARNING]
> Kotlin(もっと言えばKotlin Multiplatform)で使うこと前提のライブラリですので、不具合が発生する可能性もあります。ご慎重に…。

> [!NOTE]
> Gradle、Kotlinのバージョンはできる限り最新にしておくと良いかもしれません(´･ω･\`)
>
> 今回の記事ではGradleは`9.1.0`、Kotlinは`2.2.20`、kamlは`0.97.0`を使用しています。

<br>

## 使ってみる
`build.gradle.kts`にこんなものを付け足してみます。

[Version Catalogs](https://github.com/coppele/kibun-tenkan/wiki/VersionCatalogs@1.21.8)
をご使用であればそちらの形式でも構いません。

```kts
plugins {
    id("org.jetbrains.kotlin.plugin.serialization") version "2.2.20"
}

dependencies {
//    implementation(kotlin("reflect")) // こちらはKClassなどに細かくアクセスできるだけなので、無くても良きです。
    implementation("com.charleskorn.kaml:kaml:0.97.0") // kotlinx.serializationをYamlに対応させます。
}
```

プロジェクトを再ロードしたら、実際に使ってみます。

<br>

### 管理用クラスはシンプルに作れる！
まずはデータの読み書きをするための管理用クラスを作成してみます。

```kotlin
val yaml = Yaml(SerializersModule {
    //既存の処理に変更を加えるところ
    // polymorphic(...)
    // contextual(...)
}, YamlConfiguration(
    // せってい
    polymorphismStyle = PolymorphismStyle.Property,
    anchorsAndAliases = AnchorsAndAliases.Permitted(null),
    yamlNamingStrategy = YamlNamingStrategy.SnakeCase,
    decodeEnumCaseInsensitive = true,
))
```

これメインクラスにでも置いておけば、いい感じに使えると思います(´･ω･\`)b

SerializersModuleは後で説明します(´･ω･\`)

YamlConfigurationでは読み書きの設定をすることができます。

<details open=true><summary>設定できる項目に関しては、<a href="https://github.com/charleskorn/kaml/blob/main/src/commonMain/kotlin/com/charleskorn/kaml/YamlConfiguration.kt">こちら</a>
にも書いていますが、一応ざっくり日本語訳も用意しておきます</summary>

|koumoku|deforuto|setsumei|
|:-----:|:------:|--------|
|encodeDefaults|true|出力するときにデフォルト値を使うか（コンストラクタで引数に使うあれです）|
|strictMode    |true|読み取り方が定義されていない謎の項目があったときにエラーにするか|
|extensionDefinitionPrefix|null|Anchorsを定義したいときにPrefixをどうするか<br>（Anchorsについては[こちら](https://qiita.com/shikazuki/items/b1d42d451ca24867bceb)が参考になります）|

</details>

<br>

### data classとYaml。(Polymorphic)