这个 BOT 的主要功能就是可以为玩家推图，允许推图者自定义灵活的推图规则。

![Suggest](https://cdn.jsdelivr.net/gh/StageGuard/OsuMapSuggester/static/suggest.png)

* 以图片方式显示结果。
* 附带谱面链接方便查看谱面具体信息。
* 附带 osu!direct 链接可以一键导入到 osu! (需要 osu!supporter)

## 触发推图功能
当发送满足以下表达式的消息时，将会执行推图过程：
```regex
[来|搞]一?[张|点](.+)(?:[谱|铺]面?|图)
```
使用表达式中的捕获组 `(.+)` 到谱面规则中按照 [**优先度(Priority)**](#优先度priority-暂未实现) 搜索匹配的规则触发词。

> 触发词就是 [`.ruleset list`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-list-%E6%88%96-ruleset-all) 中每一条规则的的 `triggers`，触发大小写敏感。

当匹配到规则时，将按照 [规则表达式](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Ruleset-Expression) 在数据库缓存中搜索谱面，最后从结果列表中随机选择一个发送。

## 优先度(Priority)

谱面推荐时如果两个规则的触发词相同，将有更大的几率从优先级高的规则推图。

例如：A 和 B 规则的触发词相同，A 规则的优先度是 65，B 规则的优先度是 60，则从 A 规则推图的概率是 `65 / (65 + 60)`。

当匹配到的某个规则中没有合适的谱面，则会继续判断相同触发词的其他规则。

以下行为可能会影响规则的优先度：
* 当用户对某个规则的推图结果比较满意时。(未实现)
* 当用户对某个规则的推图结果不太满意时。(未实现)
* 规则表达式出现了错误（推图时）。

## 编辑规则

发送 [`.ruleset add`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-add) 即可按照引导添加新的铺面类型规则。

> 在 Web 中添加尚未实现。

BOT 会要求你为你的谱面规则添加 **名称**，**触发词** 和 **规则表达式**。

关于规则表达式，请看 [Beatmap Ruleset Expression](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Ruleset-Expression) 获取更多内容。

发送 [`.ruleset edit id`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-edit-id) 即可编辑已有的规则，注意只能编辑自己创建的规则。

发送 [`.ruleset delete id`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-delete-id) 即可删除已有的规则，注意只能删除自己创建的规则。