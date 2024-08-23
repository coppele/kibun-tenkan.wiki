エンティティを召喚するには、二回パケットを送る必要があります。

一回目の`SPAWN_ENTITY`は必須のデータを、二回目の`ENTITY_METADATA`では任意のデータを入れる感覚です。

例えば、エンティティ固有のNBT(羊の毛の色など)は`ENTITY_METADATA`に入れて送ります。

削除する場合は`ENTITY_DESTROY`が使えます。

> [!NOTE]
> Metadataで送れるデータについては[こちら](https://wiki.vg/Entity_metadata#Entity_Metadata_Format)に纏まっています。
>
> [SPAWN_ENTITY](https://wiki.vg/Protocol#Spawn_Entity)と[ENTITY_METADATA](https://wiki.vg/Protocol#Set_Entity_Metadata)も同サイトが纏ってます。
>
> `ENTITY_DESTROY`に関する内容は無かったです。

```Main.java
public PacketContainer createSpawnPacket(int entityID, Location location) {
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.SPAWN_ENTITY);
    packet.getIntegers().write(0, entityID);
    packet.getUUIDs().write(0, UUID.randomUUID());
    packet.getEntityTypeModifier().write(0, EntityType.TEXT_DISPLAY); // EntityTypeを変えれば他のEntityも召喚できます
    packet.getDoubles().write(0, location.x()).write(1, location.y()).write(2, location.z());

    return packet;
}
public PacketContainer createUpdatePacket(int entityID) { // SPAWN_ENTITYで使ったentityIDと同じじゃないとアップデートができないみたいです
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.ENTITY_METADATA);
    packet.getIntegers().write(0, id);
    // createPacketの場合、既にwriteDefaults()されているので、listができています
    // ただ、read(0).add()では複数の値を指定する時動かなかったです。何故なのですかね…?
    packet.getDataValueCollectionModifier().modify(0, list -> {
        // 文字をMiniMessage経由でComponentにしてからGsonでJsonにしてWrappedChatComponentに渡しています
        var text = WrappedChatComponent.fromJson(GsonComponentSerializer.gson().serialize(MiniMessage.miniMessage().deserialize("<rainbow>コッペパン信者にしか見えない文字")));
        list.add(WrappedDataValue.fromWrappedValue(23, WrappedDataWatcher.Registry.getChatComponentSerializer(), text)); // 文字を指定しています
        list.add(WrappedDataValue.fromWrappedValue(25, WrappedDataWatcher.Registry.get(Integer.class), 0)); // 背景を透明にしています
        return list;
    });
    return packet;
}

public PacketContainer createDeletePacket(int entityID) { // SPAWN_ENTITYで使ったentityIDと同じじゃないと(ry
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.ENTITY_DESTROY);
    packet.getIntLists().modify(0, list -> { // おそらく削除する対象は複数体同時に指定できます。
        list.add(id);
        return list;
    });
    return packet;
}

@Override
public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (args.length == 0) return true;
    if (sender instanceof Player player) {
        // 既存のEntityIdと被らなければ何でも可です。
        // おそらくRandomでIDを生成して、どこかに値を保管しておいた方が良さげです。
        var id = -player.getEntityId();
        switch (args[0].toLowerCase()) {
            case "spawn" -> {
                var location = player.getEyeLocation(); // 頭の位置に召喚します。
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createSpawnPacket(id, location));
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createUpdatePacket(id));
            }
            case "kill" -> {
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createDeletePacket(id));
            }
        }
        // パケットは使い回しができるので、複数のプレイヤーに送ることを考えて、作成と送信は別々に分けたほうが良きです。
    }
    return true;
}
```

`/... spawn`コマンドをプレイヤーが実行すると、虹色の`コッペパン信者にしか見えない文字`と書かれたTextDisplayが召喚されます(´･ω･\`)b

`/... kill`コマンドをプレイヤーが実行すると、そのTextDisplayが削除されます(´･ω･\`)b

ちなみに、`/... spawn`で召喚した後にもう一度召喚すると、同じEntityIDなので同時にいることはできず、新しい座標の方に移動します。