# paperweightでNMSと和解する

paperweightこと文鎮くんは、著作権の問題を柔軟に回避しながら快適なNMSが開発できる環境を提供してくれます。

> [!NOTE]
> `2.0.0-beta.19`はGradleは`v9.1.0`以上でなければ動作しませんので、GradleとIntelliJ IDEAの更新をお忘れなく！
>
> Gradleは`gradle wrapper --gradle-version "9.1.0"`で変えることができます。

```diff
plugins {
  id("io.papermc.paperweight.userdev") version "2.0.0-beta.19"
}

dependencies {
-     implementation("io.papermc.paper:paper-api:1.21.8-R0.1-SNAPSHOT")
+     paperweight.paperDevBundle("1.21.8")
}
```

あとはプロジェクトを再ロードすれば完了です。