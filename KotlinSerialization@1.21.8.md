# koltinx.serializationでconfig.ymlとマブダチになる

config.ymlは主に設定の外部化に用いられ、利用者が任意に書き換えることを目的に使われます。

プラグイン開発では、容易に扱うためのAPIであるConfiguration APIが提供されていますが…あまり使いやすいとは言えません。(特に構造が大きくなると…)

ということで、ymlの読み取り方を割とエレガントにしてくれそうなkoltinx.serializationとkamlで書いてみます。

> [!WARNING]
> Kotlinで使うこと(もっと言えばKotlin Multiplatform)前提のライブラリです。
>
> Gradle、Kotlinのバージョンはできる限り最新にしておくと良いかもしれません(´･ω･\`)

<br>

## 使ってみる
`build.gradle.kts`にこんなものを付け足してみます。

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

### data classとYaml。(Polymorphic)


```

```