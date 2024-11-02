# ProtocolLibでパケットを使ってEntityを擬似召喚する

エンティティを召喚するには、二回パケットを送る必要があります。

UUIDなど必須なものを`SPAWN_ENTITY`に、額縁のRotationなど任意なものを`ENTITY_METADATA`に入れて送ります。

削除する場合は`ENTITY_DESTROY`が使えます。

> [!NOTE]
> 
> Metadataで送れるデータについてはこちらに纏まっています。\
> [Entity metadata - wiki.vg](https://wiki.vg/Entity_metadata#Entity_Metadata_Format)
> 
> `SPAWN_ENTITY`と`ENTITY_METADATA`についても同サイトに纏まってます。\
> [Protocol - wiki.vg](https://wiki.vg/Protocol#Spawn_Entity) (`SPAWN_ENTITY`)\
> [Protocol - wiki.vg](https://wiki.vg/Protocol#Set_Entity_Metadata) (`ENTITY_METADATA`)
> 
> `ENTITY_DESTROY`に関する内容は無かったので、おそらくはProtocolLib専用のものかと思われます(´･ω･\`)

```Main.java
public PacketContainer createSpawnPacket(int entityID, Location location) {
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.SPAWN_ENTITY);
    packet.getIntegers().write(0, entityID);
    packet.getUUIDs().write(0, UUID.randomUUID());
    // EntityTypeを変えれば他のEntityも召喚できます
    packet.getEntityTypeModifier().write(0, EntityType.TEXT_DISPLAY);
    packet.getDoubles().write(0, location.x()).write(1, location.y()).write(2, location.z());

    return packet;
}
// SPAWN_ENTITYで使ったentityIDと同じじゃないとアップデートができないみたいです
public PacketContainer createUpdatePacket(int entityID) {
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.ENTITY_METADATA);
    packet.getIntegers().write(0, id);
    // createPacketの場合、既にwriteDefaults()されているので、listができています
    // ただ、read(0).add()では複数の値を指定する時動かなかったです。何故なのですかね…?
    packet.getDataValueCollectionModifier().modify(0, list -> {
        // 文字をMiniMessage経由でComponentにしてからGsonでJsonにしてWrappedChatComponentに渡しています
        var text = WrappedChatComponent.fromJson(GsonComponentSerializer.gson().serialize(MiniMessage.miniMessage().deserialize("<rainbow>コッペパン信者にしか見えない文字")));

        // 23番は文字、25番は背景の色を指定しています。タバコみたいですね(
        list.add(WrappedDataValue.fromWrappedValue(23, WrappedDataWatcher.Registry.getChatComponentSerializer(), text));
        list.add(WrappedDataValue.fromWrappedValue(25, WrappedDataWatcher.Registry.get(Integer.class), 0));
        return list;
    });
    return packet;
}

// SPAWN_ENTITYで使ったentityIDと同じじゃないと(後略
public PacketContainer createDeletePacket(int entityID) {
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.ENTITY_DESTROY);
    packet.getIntLists().modify(0, list -> {
        // おそらく削除する対象は複数体同時に指定できます。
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
                // 頭の位置に召喚します。
                var location = player.getEyeLocation();
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createSpawnPacket(id, location));
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createUpdatePacket(id));
            }
            case "kill" -> {
                ProtocolLibrary.getProtocolManager().sendServerPacket(player, createDeletePacket(id));
            }
        }
        // めも: パケットは複数のプレイヤー同士で使い回しができます。
    }
    return true;
}
```

`/... spawn`コマンドをプレイヤーが実行すると、
$\color{#f00}{\text{コッ}}\color{#f44}{\text{ペパ}}\color{#ff0}{\text{ン信}}\color{#4f4}{\text{者に}}\color{#0ff}{\text{しか}}\color{#44f}{\text{見え}}\color{#f0f}{\text{ない}}\color{#f00}{\text{文字}}$
と書かれたTextDisplayが召喚されます(´･ω･\`)b

`/... kill`コマンドをプレイヤーが実行すると、そのTextDisplayが削除されます(´･ω･\`)b

ちなみに、`/... spawn`で召喚した後にもう一度召喚すると、同じEntityIDなので同時にいることはできず、新しい座標の方に移動します。