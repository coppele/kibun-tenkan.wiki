# Inventory大解剖

## InventoryHolderは使ってもよさそう
他のInventoryと競合しないためにも、自分が作成したInventoryでのみ操作したいことはよくあると思うのですが、
そんな時は`InventoryView#title`(Paper以外なら`InventoryView#getTitle`)か`InventoryHolder`を使って判定できます。

ですが、`InventoryView#title`は全く同じタイトルのInventoryがあった場合、そちらでも動作をしてしまうので不具合の原因になります。
なので実質`InventoryHolder`を使って判定するしかなさげです。

`InventoryHolder`は`#getInventory`しかメソッドがないので、実装は意外とシンプルです。

```java
public class MyHolder implements InventoryHolder {
    private final Inventory inventory = Bukkit.createInventory(this, 27, Component.text("すごい画面"))；
    @Override
    public Inventory getInventory() {
        return inventory;
    }
}
```
判定する時も割とシンプルぷるです。

```java
    public void onClick(InventoryClickEvent event) {
        
    }
```