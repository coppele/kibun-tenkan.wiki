# BrigadierでTab補完をオシャレに

`Brigadier`というスペルを覚えるのに一苦労しそうなMojangのAPIがあります。

これはMinecraft内でコマンドの実行、Tab補完をするために使うものです。

同じ機能を持つ`CommandExecuter`(`PluginCommand`)や`Command`がよく使われるイメージですが、内部的にはどちらもBrigadierで動かしています。

そんなBrigadierですが、Paperでは扱う為のAPIが(開発中ですが)提供されています。

なのでいい感じに使ってみたいと思います。

> [!WARNING]
> 開発中の機能ですので、バージョンを変えると余裕で仕様が変わりますし、APIの意図とは異なる使い方をしている可能性が高いです(´･ω･\`)
>

> [!CAUTION]
> (追記)
> [こちら](https://github.com/coppele/kibun-tenkan/wiki/Bootstrap@1.21.8#lifecyclemanagerを使う)
> でも軽く触れていますが、仕様が結構変わってます。
>
> なので、この記事を覚えても1.20.xあたりのバージョンでしか役に立てないと思います(´･ω･`)

<br>

## 使うには
まず依存関係に`paper-mojangapi`を追加します。

`com.mojang.brigadier`は`paper-mojangapi`の方に一緒に入ってますので、依存関係に無くても使えます。

```diff
  dependencies {
      compileOnly "io.papermc.paper:paper-api:1.20.4-R0.1-SNAPSHOT"
+     compileOnly "io.papermc.paper:paper-mojangapi:1.20.4-R0.1-SNAPSHOT"
  }
```

次に、CommandNodeをあーだこーだして作成し(方法は後述します)、`CommandRegisterEvent`で追加します。

```java
    @EventHandler
    public void onRegister(CommandRegisterEvent<BukkitBrigadierCommandSource> event) {
        event.root.addChild(...);
    }
```

これで使えるようになっていますヽ(´･ω･\`)ﾉ

<br>

### あーだこーだを教えて
APIとして公開されるだけあって割と複雑です。

基本的に、メソッドチェーンで繋げながら作っていきます(感覚的には`Stream`のような感じです)。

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

<br>

## Consoleから実行できない
Consoleでの話ですが、Tab補完は正常なのに実行しても`Unknown command. Type "/help" for help.`と返ってきてしまいます。

おそらくConsoleから実行した場合はCommandMapを直接dispatchしている可能性が高めです。