# Inventoryに詳しくなる

## InventoryHolderは使ってもよさそう
他のInventoryと競合しないためにも、自分が作成したInventoryでのみ操作したいことはよくあると思うのですが、\
そんな時は`InventoryView#title`か`InventoryHolder`を使って判定できます。

ですが、`InventoryView#title`は全く同じ名前のInventoryがあった場合、そちらでも動作をしてしまうので不具合の原因になります。\
なので実質`InventoryHolder`を使って判定するしかなさげです。

`InventoryHolder#getInventory`しかメソッドを持っていないので、実装は意外とシンプルです。

```java
public class MyHolder implements InventoryHolder {
    public final Inventory inventory = Bukkit.createInventory(this, 27, Component.text("すごい画面"))；
    @Override
    public Inventory getInventory() {
        return inventory;
    }
}
```

判定する時も簡単で、`instanceof`をするだけです。ついでに自作クラスにキャストされますので、値を持ったりすることもできます(´･ω･\`)b

```java
    @EventHandler
    public void onClick(InventoryClickEvent event) {
        if (event.getView().getHolder() instanceof MyHolder holder) {
             var inventory = holder.inventory; // フィールド変数置き放題！
        }
    }
```

プレイヤー用の値を持つ自作クラス等があれば、そこに組み込むとちょーぜつ楽にインベントリが管理できます。

### Spigotで使う時はご用心

Spigotフォーラムに[こんな質問](https://www.spigotmc.org/threads/why-shouldnt-i-use-inventoryholders.481294/)があります。\
要約すると、

> **Q.InventoryHolderは使うべき？**\
> A.だめ、これはAPIの設計が間違っていて、**本来はScoreboardみたいに作成したInventoryは自分で管理するのが正解**なんだ。\
> Paperで直ってる不具合がSpigotでは残ってるし、できれば使わないのが一番かな。

> **Q.間違っているならどうして無くさないの？**\
> A.本当はInventoryHolderを消したいんだけど、API側もPlugin側も影響が大きすぎるから、もう遅かったんだ。

> **Q.間違っているならどうして実装したの？**\
> A.Bukkitの時代から既にそんな感じの仕様だったんだよね。詰んでるね。XD

つまるところ、本当はInventoryHolderを継承せずにInventoryを自分で持っておき、`InventoryClickEvent#getInventory`と比較して処理を行うのが正解みたいです。

ただ、プレイヤー用自作クラスがあると、InventoryHolderを使った方が処理が短くなって楽なんですよね…(  ˘-ω-˘)ｳｰﾝ

```java
    // こんなのがあったとして…
    private final HashMap<UUID, MyClass> cache = new HashMap<>();
    public MyClass get(Player player) {
        return cache.computeIfAbsent(player.getUniqueId(), also -> new MyClass());
    }

    // getを使わないし短い！
    @EventHandler
    public void onClick(InventoryClickEvent event) {
        if (event.getView().getHolder() instanceof MyClass my) {
             var field = my.field;
             // ...
        }
    }

    // 1行増える！
    @EventHandler
    public void onClick(InventoryClickEvent event) {
        var my = get(event.getPlayer());　// このあたりがちょっともったいない…
        if (event.getInventory() == my.inventory) {
             var field = my.field;
             // ...
        }
    }
```