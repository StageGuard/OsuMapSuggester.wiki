这个 BOT 的主要功能就是可以为玩家推图，允许推图者自定义灵活的推图规则。

![Suggest](https://cdn.jsdelivr.net/gh/StageGuard/OsuMapSuggester/static/suggest.png)

* 以图片方式显示结果。
* 附带谱面链接方便查看谱面具体信息。
* 附带 osu!direct 链接可以一键导入到 osu! (需要 osu!supporter)

## 谱面类型规则(Ruleset)

推图的种类是通过 **谱面类型规则(Ruleset)** 定义的，用户可以定义自己的谱面类型规则。

一个谱面类型规则包含以下属性：
* `ID`: 由 BOT 分配的 id，一般表示添加顺序。
* `name`: 规则名称，用于标识规则，显示在图片结果中。
* `triggers`: 规则触发词，用于触发这个规则，可以设置多个触发词。
* `condition`: [规则表达式](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Ruleset-Expression)，一串 JavaScript 表达式，当触发了这个规则时就会根据这个表达式来筛选谱面。
* `author`: 规则添加者的 QQ 号。
* `priority`: 规则的触发优先度，详情看下方[优先度(Priority)](#优先度Priority)。
* `enabled`: 是否启用这条规则，默认添加完成是启用的，当执行规则表达式出现错误时将禁用，直到添加者重新修改表达式。
* `lastError`: 记录最后一次执行这个规则表达式出现的错误。
* `addDate`: 规则添加日期。
* `lastEdited`: 规则创建者最后一次编辑的日期。

在[添加/编辑 ruleset](#编辑规则) 时只要求填写 规则名称，规则触发词 和 规则表达式。

## 触发推图功能

当发送满足以下正则表达式的消息时，将会执行推图过程：
```regex
[来|搞]一?[张|点](.+)(?:[谱|铺]面?|图)
```
使用表达式中的捕获组 `(.+)` 到谱面规则中按照 [**优先度(Priority)**](#优先度priority-暂未实现) 搜索匹配的规则触发词(即 [Ruleset](#%E8%B0%B1%E9%9D%A2%E7%B1%BB%E5%9E%8B%E8%A7%84%E5%88%99ruleset) 中的 `triggers`)。

当匹配到规则时，将按照[规则表达式](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Ruleset-Expression)在数据库缓存中搜索谱面，最后从结果列表中随机选择一个发送。

## 优先度(Priority)

谱面推荐时如果两个规则的触发词相同，将有更大的几率从优先级高的规则推图。

例如：A 和 B 规则的触发词相同，A 规则的优先度是 65，B 规则的优先度是 60，则从 A 规则推图的概率是 `65 / (65 + 60)`。

当匹配到的某个规则中没有合适的谱面，则会继续判断相同触发词的其他规则。

以下行为可能会影响规则的优先度：
* 当用户对某个规则的推图结果比较满意时(对这条推图消息回复 "+")。
* 当用户对某个规则的推图结果不太满意时(对这条推图消息回复 "-")。
* 规则表达式出现了错误（推图时）。

## 编辑规则

### 添加流程

发送 [`.ruleset add`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-add) 即可按照引导添加新的铺面类型规则。

BOT 会要求你为你的谱面规则添加 **名称**，**触发词** 和 **规则表达式**。

发送
> .ruleset add

BOT将回复：
> 添加新的谱面类型规则。<br>请确保熟悉了谱面类型规则表达式后再进行添加。<br>查看 https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Type-Ruleset 获取更多信息。<br>
> 请选择操作方式：
>
>  1. 在 QQ 聊天中交互。
>  2. 在 Web 中编辑。
> 发送序号以决定。

**在这里你必须确认你已熟悉了[规则表达式](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Ruleset-Expression)的写法。**

发送 1 即可进入编辑交互对话。

BOT 将回复：
> 为你的规则设置名称，用于显示在推图结果中。<br>输入 "退出" 来终止添加规则过程。<br>当前名称：<空>

BOT 会监听下一条消息，作为你的规则名称(即 [Ruleset](#%E8%B0%B1%E9%9D%A2%E7%B1%BB%E5%9E%8B%E8%A7%84%E5%88%99ruleset) 中的 `name` 项)。

在此期间请勿发送其他消息，如回复别人或者发表情等，这样将会导致错误的名称被设置。

建议设置有标识度的名称，让使用者可以马上得知谱面类型，例如 `保安的四星图推荐`, `ONC S3 赛图` 等。

设置完成名称后，BOT 将继续回复：

>为你的规则设置触发词，一行一个，允许正则表达式，不允许空格。<br>输入 "退出" 来终止添加规则过程。<br>当前的触发词有：<空>

在这里设置触发表达式(即 [Ruleset](#%E8%B0%B1%E9%9D%A2%E7%B1%BB%E5%9E%8B%E8%A7%84%E5%88%99ruleset) 中的 `triggers`)，用于触发你的规则。

例如设置为： `寄吧`，那么最终消息满足 `[来|搞]一?[张|点](寄吧)(?:[谱|铺]面?|图)` 时将会触发。

例如 `来点寄吧图`， `搞一张寄吧图` 等。

设置完成触发词后，BOT 将继续回复：

> 为你的规则设置 JavaScript 匹配表达式。<br>输入 "退出" 来终止添加规则过程。<br>当前规则表达式：无

设置为你写好的规则表达式(即 [Ruleset](#%E8%B0%B1%E9%9D%A2%E7%B1%BB%E5%9E%8B%E8%A7%84%E5%88%99ruleset) 中的 `condition`)即可。

最后 BOT 会发送确认信息：

>设置初步完成。<br>* 规则名称：保安四星图推荐<br>* 触发词：四星推荐<br>* 规则表达式：stars.greaterEq(8.0)<br>若需要修改：<br>* 修改名称请发送 1，修改触发词 2，修改规则表达式请发送 3。<br>* 输入其他文字将同时重新修改所有三项。<br>全部设置已完成，请输入 完成。

如果确认无误，发送 完成 即可完成添加。

如果有任何问题，可以分别发送 `1`，`2` 或 `3` 分别修改 **名称**，**触发词** 和 **规则表达式**。

或者发送其他字符来全部重新修改。

### 其他流程

发送 [`.ruleset edit id`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-edit-id) 即可编辑已有的规则，注意只能编辑自己创建的规则。

发送 [`.ruleset delete id`](https://github.com/StageGuard/OsuMapSuggester/wiki/Commands#ruleset-delete-id) 即可删除已有的规则，注意只能删除自己创建的规则。