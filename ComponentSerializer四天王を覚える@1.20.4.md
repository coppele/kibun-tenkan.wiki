ComponentSerializerはStringをComponentにしたり、ComponentをStringにするためのものです。

> [!WARNING]
> 
> `Component.text(String)`そのものではないです(´･ω･\`)

***

## 種類

### PlainTextComponentSerializer

`Component.text(String)`をラップしただけのものです。

```java
var serializer = PlainTextComponentSerializer.plainText();
var component = serializer.deserialize("§6伝説のコッペパン");
// -> Component.text("§6伝説のコッペパン")

var text = serializer.serialize(component);
// -> §6伝説のコッペパン
```


### LegacyComponentSerializer

`§`を用いた装飾コードを使ったStringをComponentにします。

`LegacyComponentSerializer.legacy(char)`で任意の文字も使えます。

`LegacyComponentSerializer.builder().hexColors().build()`を用いることで、`#ffffff`などでHEXを使うこともできるらしいです。

> [!NOTE]
> 
> 装飾コードについてはこちらに書かれています\
> [装飾コード - Minecraft Wiki](https://ja.minecraft.wiki/w/装飾コード)

```java
var section = LegacyComponentSerializer.legacySection();
var component = section.deserialize("§6伝説のコッペパン §cいちごジャム入り");
// -> Component.text("伝説のコッペパン", NamedTextColor.GOLD).append(Component.text("いちごジャム入り", NamedTextColor.RED))

//                                          ,^.^、
var omega = LegacyComponentSerializer.legacy('ω');
var text = omega.serialize(component);
// -> ω6伝説のコッペパン ωcいちごジャム入り
```

~~useTerriblyStupidHexFormatを見てみると怒りのちゃぶ台返しがあります。~~


### GsonComponentSerializer

`Gson`を使ってStringをComponentにします。

`Gson`とは、Googleが公開している有名なJsonのパーサーです。

> [!NOTE]
> 
> Raw Jsonについてはこちらに書かれています\
> [Raw JSONテキストフォーマット - Minecraft Wiki](https://ja.minecraft.wiki/w/Raw_JSONテキストフォーマット)

```java
var gson = GsonComponentSerializer.gson();
var component = gson.deserialize("{\"text\":\"伝説のコッペパン \",\"color\":\"gold\",extra:[{\"text\":\"ごぼう入り\",\"bold\":true}]}");
// -> Component.text("伝説のコッペパン", NamedTextColor.GOLD).append(Component.text("ごぼう入り", TextDecoration.BOLD))

var legacy = LegacyComponentSerializer.legacySection();
var text = legacy.serialize(component);
// -> §6伝説のコッペパン §lごぼう入り
```

`JsonComponentSerializer.json()`という同類のものもありますが、これは1.16以前の古いものみたいです。

なのでホバーテキストなどが出来ないらしいです。


### MiniMessage

`MiniMessage`を使ってStringをComponentにします。

`MiniMessage`とは、KyoriAdventureが提供しているPaperMC激推しのパーサーです。

> [!NOTE]
>
> MiniMessageについてはこちらに書かれています\
> [Format - Adventure Documentation (v4.17.0)](https://docs.advntr.dev/minimessage/format.html)
> 
> 試しに使えるサイトもあります\
> [MiniMessageViewer](https://webui.advntr.dev/)

```java
var gson = MiniMessage.miniMessage();
var component = gson.deserialize("<gold>伝説のコッペパン <selector:@s>入り");
// -> Component.text("伝説のコッペパン", NamedTextColor.GOLD).append(Component.selector("@s")).append(Component.text("入り"))

sender.sendMessage(component); // -> (橙色)伝説のコッペパン coppele入り
```


## 使い道

Componentであることから大体察しているかもしれませんが、`ItemStack`や`sendMessage`に使うのが殆どです。

`sender.sendRichMessage`を使うことで簡単にMiniMessageを書くこともできます。

```java
sender.sendMessage("§6伝説のコッペパンブレード");
sender.sendMessage(Component.text("伝説のコッペパンブレード", NamedTextColor.GOLD));
sender.sendMessage(LegacyComponentSerializer.legacySection().serialize("§6伝説のコッペパンブレード"));
sender.sendMessage(GsonComponentSerializer.gson().serialize("{\"text\":\"伝説のコッペパンブレード\",\"color\":\"gold\"}"));
sender.sendMessage(MiniMessage.miniMessage().serialize("<gold>伝説のコッペパンブレード"));
sender.sendRichMessage("<gold>伝説のコッペパンブレード");

var item = new ItemStack(Material.BREAD);
item.editMeta(meta -> {
    // meta.setDisplayName("§6伝説のコッペパンブレード"); こちらは非推奨ですが、内部的にはPlainComponentSerializerが使用されています。(たしか...)
    meta.displayName(component); // 代わりにこちらを使います。
    // loreはめんどくさいことになっているので、Streamで頑張るしかないです。
    meta.lore(Stream.of("§7消費期限は6年前", "§7賞味期限は10年前").map<Component>(Component::text).toList());
    /* kotlinならsequenceです
    meta.lore(sequenceOf("§7消費期限は6年前", "§7賞味期限は10年前").map(Component::text).toList())
    */
});
```


## MiniMessageとtranslatableの相性

ItemStackでは`displayName`や`lore`で説明をつけようが翻訳されず、翻訳キーがそのまま名前になります。

そのため、`GlobalTranslator.transtator().translate(TranslatableComponent, Locale)`で翻訳する必要があります。

`Component.translatable(key)`と`player.locale()`を代入すればいいのですが、

MiniMessageでは`<lang:key>`としてもTextComponentになるので代入できません。

`sender.sendMessage`では正常に翻訳されていることから、どこかにいい感じの処理があると思われるのですが…わからず＿(　\_´ω\`)\_ﾍﾟｼｮ


## 参考

[Text Serializers - Adventure Documentation (v4.17.0)](https://docs.advntr.dev/serializer/index.html)