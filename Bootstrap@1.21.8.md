# 突如現れた謎の存在Bootstrapの正体を探るべく、我々はアマゾンの奥地へと向かった——

Bootstrapとは、JavaPluginよりも先に起動して、ワールドの様々な仕様にちょっかいをだす為のものです。

Brigadierやデータパックのあれこれなどが変更できるみたいですが、ちょっと使い方が複雑です。

> [!WARNING]
> 至る所に`@Experimental`が付けられている通り、このAPIは開発中です。
>
> なのでバージョンアップをすると余裕で仕様が変わったりすると思います(´･ω･\`)

<br>

## Bootstrapを作成する

まず`PluginBootstrap`とその中の`bootstrap`メソッドを実装する必要があります。

```java
@NullMarked // 全部の値をNotNullとして扱います
@SuppressWarnings("UnstableApiUsage") // @ApiStatus.Experimentalがついたメソッドを抑制します
public class MyBootstrap implements PluginBootstrap {
    @Override
    public void bootstrap(BootstrapContext context) {
        // ここに書く！
    }
}
```

> [!NOTE]
> ちなみに、`PluginBootstrap`には`createPlugin`というメソッドもあります。
>
> これは自作プラグイン(JavaPlugin)を宣言できたり、引数を取ってPluginBootstrapから値を渡せたりするだけのメソッドです。
>
> 元から実装されているので、継承しなくても動きます。
>
> 参考：[Paper plugins | PaperMC Docs](https://docs.papermc.io/paper/dev/getting-started/paper-plugins/#bootstrapper)

次に、自作したMyBootstrapを読み込んでもらうために、`plugin.yml`を編集します。

```diff
  name: TestPlugin
  version: '6.1.1'
  main: com.github.me.myplugin.MyPlugin
  api-version: '1.21.8'
+ bootstrapper: com.github.me.myplugin.MyBootstrap # main項目と同じように記述する
```

これでMyPluginよりも先にMyBootstrapが起動するようになりました(∩´∀｀)∩

<br>

## LifecycleManagerを使う

今の所、PluginBootstrapでできることはこれだけですが、割と複雑です。

基本的には`LifecycleManager#registerEventHandler`でイベントを登録していく感じになります。

```java
@NullMarked @Suppress("UnstableApiUsage")
public class Bootstrap implements PluginBootstrap {
    @Override
    public void bootstrap(BootstrapContext context) {
        
        // 指定した相手を爆発させるコマンドを登録したり…
        context.getLifecycleManager().registerEventHandler(LifecycleEvents.COMMANDS, event -> event.registrar().register(
            Commands.literal("coppepan").then(
                Commands.argument("target", ArgumentTypes.entities()).executes(stack -> {
                    var targets = stack.getArgument("target", EntitySelectorArgumentResolver.class);

                    targets.resolve(stack.getSource()).forEach(target -> {
                        target.getLocation().createExplosion(4F, false, false);
                    });

                    return Command.SINGLE_SUCCESS;
                })
            ).build()
        ));

        // 役に立たない豆知識を教えてくれるダイアログを登録したり…
        context.getLifecycleManager().registerEventHandler(RegistryEvents.DIALOG.compose(), event -> event.registry().register(
            DialogKeys.create(Key.key("coppepan")), builder -> {
                var title = Component.text("今日の豆知識");
                var body = Component.text("コッペパンは食べられる");
                var ok = Component.translatable("gui.ok");

                var base = DialogBase.builder(title).body(List.of(DialogBody.plainMessage(body))).build();
                builder.base(base).type(DialogType.notice(ActionButton.builder(ok).build()));
            }
        ));
    }
}
```

> [!NOTE]
> `RegistryEvents`のものを登録する際`compose`と後に続いていますが、
>
> 新しく登録する`compose`と、既に登録されているものを全て変更する`entryAdd`、といった感じで分けられています。
>
> `entryAdd`の場合、`filter`で変更する対象を絞ることができますが、登録の仕方が少し違う点に注意してください。
>
> 参考：[Registries | PaperMC Docs](https://docs.papermc.io/paper/dev/registries/)

> [!TIP]
> `LifecycleEvents.COMMANDS`のみJavaPluginからでも登録することができます。

<br>

## 四則演算をするだけのコマンド

おまけに置いておきます。

```java
@NullMarked @Suppress("UnstableApiUsage")
public class Bootstrap implements PluginBootstrap {

    private record Operator(String operator, IntBinaryOperator combiner) {}

    private static final class OperatorArgumentType implements ArgumentType<Operator> {

        public Operator parse(StringReader reader) throws CommandSyntaxException {
            var character = reader.readString();
            for (var operator : operators) if (operator.operator.equals(character)) return operator;
            throw CommandSyntaxException.BUILT_IN_EXCEPTIONS.dispatcherUnknownArgument().createWithContext(reader);
        }

        public <S> CompletableFuture<Suggestions> listSuggestions(CommandContext<S> context, SuggestionsBuilder builder) {
            operators.forEach(operator -> builder.suggest(operator.operator));
            return builder.buildFuture();
        }
    }

    private static final List<Operator> operators = List.of(
        new Operator("+", Integer::sum),
        new Operator("-", Math::subtractExact),
        new Operator("×", Math::multiplyExact),
        new Operator("÷", Math::divideExact),
        new Operator("%", Math::ceilMod)
    );

    public void bootstrap(BootstrapContext context) {
        context.getLifecycleManager().registerEventHandler(LifecycleEvents.COMMANDS, event -> event.registrar().register(
            Commands.literal("calc").then(
                Commands.argument("left", IntegerArgumentType.integer()).then(
                    Commands.argument("operator", new OperatorArgumentType()).then(
                        Commands.argument("right", IntegerArgumentType.integer()).executes(stack -> {
                            var left = IntegerArgumentType.getInteger(stack, "left");
                            var operator = stack.getArgument("operator", Operator.class);
                            var right = IntegerArgumentType.getInteger(stack, "right");
                            var result = operator.combiner.applyAsInt(left, right);

                            stack.getSource().getSender().sendMessage("%d %s %d = %d".formatted(left, operator.operator, right, result));

                            return result;
                        })
                    )
                )
            ).build()
        ));
    }
}
```