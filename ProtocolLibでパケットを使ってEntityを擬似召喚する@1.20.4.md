エンティティを召喚するには、二回パケットを送る必要があります。

一回目の`SPAWN_ENTITY`は必須のデータを、二回目の`ENTITY_METADATA`では任意のデータを入れる感覚です。

例えば、エンティティ固有のNBT(羊の毛の色など)は`ENTITY_METADATA`に入れて送ります。

> [!NOTE]
> Metadataで送れるデータについては[こちら](https://wiki.vg/Entity_metadata#Entity_Metadata_Format)に纏まっています。

```Main.java
public void sendSpawnPacket(int entityID, Location location) {
    var packet = ProtocolLibrary.getProtocolManager().createPacket(PacketType.Play.Server.SPAWN_ENTITY);
    packet.getIntegers().write(0, entityID);
    packet.getUUIDs().write(0, UUID.randomUUID());
    packet.getEntityTypeModifier().write(0, EntityType.TEXT_DISPLAY); // EntityTypeを変えれば他のEntityも召喚できます
    packet.getDoubles().write(0, location.x()).write(1, location.y()).write(2, location.z());

    ProtocolLibrary.getProtocolManager().sendServerPacket(player, packet);
}
public void sendUpdatePacket(int entityID) { // SPAWN_ENTITYで使ったentityIDと同じじゃないとアップデートができないみたいです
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

    ProtocolLibrary.getProtocolManager().sendServerPacket(player, packet);
}

@Override
public void onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (sender instanceof Player player) {
        var id = -player.getEntityId(); // 既存のEntityIdと被らなければ何でも可です。
        var location = player.getEyeLocation(); // 頭の位置に召喚します。
        sendSpawnPacket(id, location);
        sendUpdatePacket(id);
    }
}
```

SPAWN_ENTITY: https://wiki.vg/Protocol#Spawn_Entity

ENTITY_METADATA: https://wiki.vg/Protocol#Set_Entity_Metadata