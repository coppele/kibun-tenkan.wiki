# koltinx.serializationでconfig.ymlとマブダチになる

プラグインの細かい仕様を鯖主さんとかに設定させたいときは、大抵config.ymlを使うと思います。

Bukkitではそれを簡単に扱うためにConfiguration API（`config.getString("path")`のやつです）が提供されていますが…

正直あまり使いやすいとは言えません。(特に構造が大きくなると…)

ということで、Yamlの読み取り方をエレガントにしてくれそうな
[koltinx.serialization](../../../../Kotlin/kotlinx.serialization)
と
[kaml](../../../../charleskorn/kaml)
で書いてみます。

> [!WARNING]
> Kamlはアーカイブされているので、互換性の問題があるかもしれません(´･ω･\`)oO(後継の
[yamlkt](../../../../him188/yamlkt)
はありますが、機能がまだ充実しておらず…)
>
> とりあえず今回はGradleを`9.1.0`、Kotlinを`2.2.20`、kamlを`0.97.0`にしています。

<br>

## 使えるようにする
`build.gradle.kts`にこんなものを付け足してみます。

[Version Catalogs](../VersionCatalogs@1.21.8)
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

## まずは小手調べ…
ざっくり理解するために実際に読み取るまでを作ってみます。

```kotlin
@Serializable // これをYamlに読み書きするデータとして扱ってみます
class Data(val value: String)

val yaml = Yaml(SerializersModule {
    // 既存の処理に変更を加えるところ
}, YamlConfiguration(
    // せってい
    yamlNamingStrategy = YamlNamingStrategy.SnakeCase
))

// 読み取るフォルダのパスを指定する
val path = dataFolder.resolve("config.yml")

lateinit var data: Data

override fun onEnable() {
    // 読み取ってみる
    data = yaml.decodeFromStream(path.inputStream().buffered())

    // config.ymlに
    // value: "coppe"
    // と書いてあれば"coppe"が取得できる！
    logger.info(data.value)
}
```

これだけで使えると思います(´･ω･\`)b

<br>

## ちゃんと解説

設定できる項目に関しては、
[YamlConfiguration.kt](../../../../charleskorn/kaml/src/commonMain/kotlin/com/charleskorn/kaml/YamlConfiguration.kt)
に細かく英語で書いてあります。

### SerializableなClass
```kotlin
@Serializable

```