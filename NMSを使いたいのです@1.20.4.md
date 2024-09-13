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
PaperMCのpaperweightを使ってNMSを利用できるようにします。

```build.gradle
plugins {
    id "io.papermc.paperweight.userdev" version "1.7.2"
}

dependencies {
    // paper-apiも同梱されているので依存関係を宣言しなくてもよきです。
    paperweight.paperDevBundle("1.20.4-R0.1-SNAPSHOT")
}

assemble.dependsOn reobfJar
```

あとは再ロードすれば使えます。

`paperweight.paperDevBundle`が灰色ですがなぜか動きます。なぜなのですかね…?(´･ω･\`)

## 参考
[paperweight-userdev | PaperMC Docs](https://docs.papermc.io/paper/dev/userdev)

[Visual Studio CodeでSpigotのnms依存なプラグイン開発を行うには - 名有りさんの日記](https://naari.hatenablog.com/entry/2022/03/22/004725)