# よりかっこいいconfig.ymlの読み書き方法を探求する

Bukkitでは Configuration API が提供されています…が、正直使いやすいとは言えません(´･ω･\`)

なので、もっといいライブラリを探す旅に出てみます。

<br>

## Mojang Serialization

Mojang Serializationは
[DataFixerUpper](https://github.com/Mojang/DataFixerUpper)
のパッケージ `org.mojang.serialization` として提供されています。

役割はKotlin Serializationと似ていて、あくまでもシリアライズさせるインターフェースを提供する…という感じです。

<br>

### 使ってみる

まずは依存を追加します。

<details><summary>Gradle</summary>

```gradle
repositories {
    maven {
        url "https://libraries.minecraft.net"
    }
}

dependencies {
    implementation "com.mojang:datafixerupper:<バージョン>"
}
```
</details>

> [!TIP]
現在の最新バージョンは
[![Latest release](https://img.shields.io/github/release/Mojang/DataFixerUpper.svg)](https://github.com/Mojang/DataFixerUpper/releases/latest)
です)

> [!NOTE]
paperweight-userdevを使用している場合は既にDataFixerUpperが含まれているので、上記の依存を書く必要はありません(∩´∀｀)∩

つぎに例を書いてみます。
```java
public class Configuration {

    public static final CODEC = RecordCodecBuilder.create(instance -> {
        instance.group(
            Codec.STRING.fieldOf("koppe_pan").forGetter(Configuration::koppePan)
        ).apply(instance, Configuration::new)
    })

    public final String koppePan;

    public Configuration(String koppePan) {
        this.koppePan = koppePan;
    }
}
```
```java
public class Main extends JavaPlugin {

    private Configuration configuration;

    @Override
    public void onEnable() {
        var json = JsonParser.parseReader(new BufferedReader(new FileReader(new File(getDataFolder(), "config.json"))));
        this.configuration = Configuration.CODEC.parse(JsonOps.INSTANCE, json);
        // { "koppe_pan": "もじれつ" } が configuration.koppePan == "もじれつ" になる！
    }
}
```

これで入出力が完了します。

個人的には、クラス構造に改変を加えたりせずにstaticフィールドに値を一個ぽんっと置くだけなのが気に入っていて、かなり使い勝手のいいAPIに見えますヽ(´･ω･\`)ﾉ

<br>

### config.json…？

Mojang Serialization の唯一の欠点として、DataFixerUpperではJsonへのシリアライズを補助する `JsonOps` はあっても `YamlOps` みたいなものはありません。

ただ、これは
[SpongePowered/Configurate](https://github.com/SpongePowered/Configurate)
の `configurate-extra-dfu4` を使うことで解決できます。

いつものように依存を追加し、`Main`をちょっと変えます。

<details><summary>Gradle</summary>

```gradle
dependencies {
    implementation "org.spongepowered:configurate-extra-dfu4:<バージョン>"
}
```
</details>

> [!TIP]
現在の最新バージョンは
[![Maven Central](https://img.shields.io/maven-central/v/org.spongepowered/configurate-core?label=stable&color=%23f6cf17)](https://search.maven.org/search?q=g:org.spongepowered%20AND%20a:configurate*)
です

```java
public class Main extends JavaPlugin {

    private Configuration configuration;
    private YamlConfigurationLoader loader;

    @Override
    public void onEnable() {
        loader = YamlConfigurationLoader.builder().path(getDataPath().resolve("config.yml")).build();
        this.configuration = Configuration.CODEC.parse(ConfigurateOps.INSTANCE, loader.createNode());
        // koppe_pan: "もじれつ" が configuraiton.koppePan == "もじれつ" になる！
    }
}
```

これでJsonからYamlへの変更は完了です。

`CODEC`はノータッチ！(∩´∀｀)∩