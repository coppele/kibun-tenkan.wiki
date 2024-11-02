# BrigadierでTab補完をオシャレに

> [!WARNING]
> 開発中の機能ですので、バージョンを変えると余裕で仕様が変わります。気をつけてください…。

`Brigadier`というスペルを覚えるのに一苦労しそうなMojangのAPIがあります。

これはMinecraft内でコマンドの実行、Tab補完をするために使うものです。

`CommandMap`や`CommandExecuter`(`PluginCommand`)がありますが、これはBrigadierよりも昔にBukkitによって作られたものなので、今はもう内部では全部Brigadierで動いているみたいです。

具体的なメリットはTab補完に色が使えるだけなので、正直単純な開発であれば使わなくてもいいと思います(´･ω･\`)

とはいえ、開発中ではありますがPaperではBrigadierが使えます。

なのでいい感じに使ってみたいと思います。

***


## 使うには
まず依存関係に`paper-mojangapi`を追加します。

`com.mojang.brigadier`は`paper-mojangapi`の方に一緒に入ってますので、依存関係に無くても動きます。

```diff
dependencies {
    compileOnly "io.papermc.paper:paper-api:1.20.4-R0.1-SNAPSHOT"
+   compileOnly "io.papermc.paper:paper-mojangapi:1.20.4-R0.1-SNAPSHOT"
}
```

次に、CommandNodeをあーだこーだして作成(方法は後述します)し、`CommandRegisterEvent`で追加します。

```java
    @EventHandler
    public void onRegister(CommandRegisterEvent<BukkitBrigadierCommandSource> event) {
        event.root.addChild(...);
    }
```

これで使えるようになっていますヽ(´･ω･\`)ﾉ


## あーだこーだを教えて
APIとして公開されるだけあって割と複雑です。

基本的に、メソッドチェーンで繋げながら作っていきます(`Stream`みたいな感じです)。

```java
    @Override // こんなことがしたい場合は
    public boolean onCommand(CommandSender sender, Command command, String label, String... args) {
        if (!sender.hasPermission("pa-misshonn")) return false;
        if (args.length == 0) {
            sender.sendMessage("messe-zi");
            return true;
        }
        if (args.length == 1) {
            sender.sendMessage(args[0]);
            return true;
        }
        return false;
    }

    @EventHanlder // こうなります
    public void onRegister(CommandRegisterEvent<BukkitBrigadierCommandSource> event) {
        var command = LiteralArgumentBuilder.literal<BukkitBrigadierCommandSource>(...)
            .requires(source -> source.getBukkitSender().hasPermission("pa-misshonn"))
            .executes(context -> {
                context.getSource().getBukkitSender().sendMessage("messe-zi");
                return 1;
            }).then(RequiredArgumentBuilder.argument<BukkitBrigadierCommandSource, String>("ne-mu", StringArgumentType.word())
                .executes(context -> {
                    context.getSource().getBukkitSender().sendMessage(StringArgumentType.getString(context, "ne-mu"));
                    return 1;
                }).suggests((context, builder) -> builder.suggest("hokan", () -> "tu-rutippu").buildFuture())
            );
        event.root.addChild(command);
    }
```
Stringだけだと`onCommand`の方が短いですが、より沢山引数を取ったり型が複雑になっていくとBrigadierの方が短くなると思います…おそらく…。


## Consoleから実行できない
Consoleでの話ですが、Tab補完は正常なのに実行しても`Unknown command. Type "/help" for help.`と返ってきてしまいます。

おそらくConsoleから実行した場合はCommandMapを直接dispatchしている可能性が高めです。

なぜかはよくわからないので調べているところです…


## やっぱりNMSを使ってぱわーで解決
直接登録したい場合は、NMSでアクセスするしかありません。

[NMSを使いたいのです](https://github.com/coppele/kibun-tenkan/wiki/NMSを使いたいのです@1.20.4)
も参考にしつつ、`CommandRegisterEvent`で追加していた部分をこのように変更します。

```diff
-     @EventHanlder
-     public void onRegister(CommandRegisterEvent<BukkitBrigadierCommandSource> event) {
+     @Override
+     public void onEnable() {
          var command = LiteralArgumentBuilder.literal<BukkitBrigadierCommandSource>(...)
              .requires(source -> source.getBukkitSender().hasPermission("pa-misshonn"))
              .executes(context -> {
                  context.getSource().getBukkitSender().sendMessage("messe-zi");
                  return 1;
              }).then(RequiredArgumentBuilder.argument<BukkitBrigadierCommandSource, String>("ne-mu", StringArgumentType.word())
                  .executes(context -> {
                      context.getSource().getBukkitSender().sendMessage(StringArgumentType.getString(context, "ne-mu"));
                      return 1;
                  }).suggests((context, builder) -> builder.suggest("hokan", () -> "tu-rutippu").buildFuture())
              );
+         MinecraftServer.getServer().getCommands().getDispatcher().register(command)
      }
```

これで直接追加できるようになった…と思います(´･ω･\`)