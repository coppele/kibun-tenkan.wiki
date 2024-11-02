NMSはマインクラフトのバニラサーバーをデコンパイルした時に出てくる内部的なあれこれです。

ForgeなどでMOD開発をすると分かりやすいですが、Minecraftはバージョンアップするたびにソースコードを一旦ゴミ箱に捨てちゃう癖があるので、

バージョンごとでもいい感じに動くようにしたのがBukkitです。

ですが、Bukkitでも手の届かないところはあるので、そんな細かい操作をするためにNMSに触る。という感じです。

> [!NOTE]
> 
> 名前の由来は、パッケージ名`net.minecraft.server`を略したものです。\
> 最近では`server`ディレクトリ以外にもクラスを分けるようになったので最早NMSではなかったりします。

## パケット操作が目的であればProtocolLibがよき
パケット操作をしたい場合は`ProtocolLib`がおすすめです。

偽物のブロック/エンティティをプレイヤーに送る時などに使えます。

何より、NMSに触れるのを回避できます(\`･ω･´)


## 使えるようにするまで
PaperMCの`paperweight`をgradleに追加することでNMSが利用できるようになります。

```diff
  plugins {
+    id "io.papermc.paperweight.userdev" version "1.7.4"
  }

  dependencies {
-     implementation 'io.papermc.paper:paper-api:1.20.4-R0.1-SNAPSHOT'
+     paperweight.paperDevBundle("1.20.4-R0.1-SNAPSHOT")
  }

+ assemble.dependsOn reobfJar
```

あとは再ロードすれば使えます。

`io.papermc.paperweight.userdev`の最新バージョンは
[こちら](https://plugins.gradle.org/plugin/io.papermc.paperweight.userdev)
で確認できます。

`paperweight.paperDevBundle`で依存関係を追加します、灰色ですがなぜか動きます。なぜなのですかね…?(´･ω･\`)

`assemble.dependsOn reobfJar`で再難読化します。`-dev`がつかないjarファイルが生成されるようになります。

> [!NOTE]
> `ShadowJar`が導入されている場合、`reobfJar`を実行したときに内部で勝手に実行されるらしいです。


## Kotlinと相性がわるそう
追加でKotlinにした後に`build`タスクを実行しても、`build/libs`には
`${name}-${version}.jar`、`${name}-${version}-dev.jar`、`${name}-${version}-dev-all.jar`の3つのみが出力され、一番欲しい`${name}-${version}-all.jar`が手に入りません。

どうにかする方法を募集中です(´･ω･\`)


## 参考
[paperweight-userdev | PaperMC Docs](https://docs.papermc.io/paper/dev/userdev)

[GitHub - PaperMC/paperweight-test-plugin: test plugin for paperweight-userdev](https://github.com/PaperMC/paperweight-test-plugin?tab=readme-ov-file)

[Visual Studio CodeでSpigotのnms依存なプラグイン開発を行うには - 名有りさんの日記](https://naari.hatenablog.com/entry/2022/03/22/004725)