# VersionCatalogsでbuild.gradleからライブラリを引き剥がす

バージョンの管理はプロジェクトの開発が長引けば長引くほどめんどくさくなります。

特に、最近のIntelliJは優秀なので脆弱性を報告してくれたりもしますし、変えないわけにもいきません。

ですが、build.gradleに触るのはちょっとトラウマが…:(；ﾞﾟ'ωﾟ'):

そんな時はVersionCatalogsを使うことで、ライブラリやプラグインを外部ファイルにまとめると良きです。

<br>

## 作ってみる

`gradle/libs.versions.toml`を作成し、以下のように書いてみます。

```toml
[versions]
minecraft = "1.21.8-R0.1-SNAPSHOT"

[libraries]
paper-api = { group = "io.papermc.paper", name = "paper-api", version.ref = "minecraft" }
```

次に**プロジェクトを再ロード**(ココ大事)して、`build.gradle`を書き直します。

```gradle
dependencies {
//    compileOnly 'io.papermc.paper:paper-api:1.21.8-R0.1-SNAPSHOT'
    compileOnly libs.paper.api // paper-apiはpaper.apiに置き換わる点に注意！
}
```

あとは再ロードすれば作業は終わりですが、挙動は何も変わりません。

ですが、バージョンを変えたくなった時は`versions`を変えるだけなので、気持ち使いやすくなったと思いますヽ(´･ω･`)ﾉ

<br>

## 他にできること
触れたのは`versions`と`libraries`だけでしたが、`plugins`と`bundles`もあります。

`plugins`は`libraries`のplugin版です。

`bundles`は複数の`libraries`をまとめて使うことができます。(マルチプロジェクトのときなどに役立ちます)

`gradle/libs.versions.toml`↓

```gradle
[versions]
kotlin = "2.2.20"
minecraft = "1.21.8-R0.1-SNAPSHOT"

[plugins]
kotlin = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }

[libraries]
paper-api = { group = "io.papermc.paper", name = "paper-api", version.ref = "minecraft" }
paper-mojangapi = { module = "io.papermc.paper:paper-mojangapi", version.ref = "minecraft" } # 実はまとめて書くこともできます

[bundles]
core = [
    "paper-api", # ここではpaper.apiに置き換えないみたいです
    "paper-mojangapi",
]
```

`build.gradle`↓

```build.gradle
plugins {
//    id 'org.jetbrains.kotlin.jvm' version '2.2.20'
    alias(libs.plugins.kotlin)
}

dependencies {
//    compileOnly 'io.papermc.paper:paper-api:1.21.8-R0.1-SNAPSHOT'
//    compileOnly 'io.papermc.paper:paper-mojangapi:1.21.8-R0.1-SNAPSHOT'
    compileOnly libs.bundles.core
}
```

> [!NOTE]
> repositoriesはVersionCatalogsで管理することはできません(´･ω･\`)

<br>

## versionsの第二形態

先ほどまではバージョンを`versions`に指定し、`version.ref`で参照するだけの簡単なものでしたが、指定する方法は割とあります。

`gradle/libs.versions.toml`↓

```gradle
[versions]
range  = "[2.0, 3.0)"                  # 2.0 ≤ version < 3.0    であればよき　(2.0, 2.1.21 みたいな…)
prefix = "2.+"                         # version = 2.なんとか    であればよき　(2.0, 2.1.21, 2.2-beta2 みたいな…)
status = "latest.release"              # version = 最新のリリース であればよき
strictly = { strictly = "[2.0, 3.0)" } # 2.0 ≤ version < 3.0    が絶対！
require = { require = "[2.0, 3.0)" }   # 2.0 ≤ version          は絶対！　version < 3.0 であればよき
prefer = { prefer = "2.1.21" }         # version = 2.1.21       であればよき、[2.0, 3.0]みたいなのは指定できないみたいです
reject = { reject = "[1.0, 1.20.4]" }  # 1.0 ≤ version < 1.20.4 はダメ！
```

> [!TIP]
> `nantoka = "version"`の時は`require`を指定した時と同じ挙動をします。

<br>

## 参考

Gradle - [Version Catalogs](https://docs.gradle.org/current/userguide/version_catalogs.html)

Gradle - [Declaring Versions and Ranges](https://docs.gradle.org/current/userguide/dependency_versions.html#sec:rich-version-constraints)