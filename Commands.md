> 注： `[]` 对应为可选参数，没有标注即默认为必须参数。

## 全局相关

### `.bind`

通过 OAuth 将你的 osu 账号与 Bot 绑定，或在令牌失效时重新绑定。
>无需在指令后面提供你的 osu!ID。<br>**如果你申请绑定的链接被他人绑定，只需要再申请一个链接，对你没有影响。**

**下方除了 `.help` 以外的所有功能都需要绑定后使用。**

### `.unbind`

将你的 QQ 解除与 osu! 账号的绑定。

### `.help`

显示这个界面。



## 个人信息相关

### `.info`

查询你的个人信息。

查询结果：
![Profile](image/profile.png)
* 左侧为玩家基本信息
  * 用户名，用户国家
  * 全球排名，国家排名，PP
  * Discord，Twitter，Website 联系方式。

* 右上方为详细游玩信息
  * 排名曲线，成绩个数
  * 总分，游玩次数，总打击数，平均打击数，游玩时间，准确度，最大连击

* 右下方的左侧为 PP 细分
  * 详情看下方 pp+ 解释

* 右下方的右侧为最好成绩信息
  * BP 1 和 BP 100 信息
  * BP 100 和 BP 1 的 PP 差
  * 最大相邻 PP 差
  * 平均 PP
  * BP 中前三多的 mod

### `.info help`

跳转到[此处](#个人信息相关)。

### `.info set arg=value,[arg=value[, ...]]`
设置个人信息面板参数。

可用参数：
* **t** - Blur Type，模糊类型，共三种类型(0/1/2)，具体请参考下图，默认 0。
* **br** - Blur Radius，模糊范围，数值越大模糊度越大，必须为正数，默认 16.0。
* **ba** - Background Alpha，背景不透明度，范围 0-1，数值越大则越接近纯黑色，默认 0.3。
* **ca** - Card Background Alpha，卡片不透明度，范围 0-1，会与背景不透明度叠加，默认 0.3。

![Blur Type Example](image/blur_type_example.png)

使用例：
* `.info set br=21.5,ba=0,ca=0`
* `.info set ca=0.9`
* `.info set type=1,ba=0.2`

### `.info uplbg [图片]`

上传自定义个人信息面板背景图。

建议图片尺寸大于 1280x720，横板图片。

> 桌面端直接将图片拖进聊天框；移动端请选择图片，勾选发送原图后点发送图片。

### `.info rmbg`

清除你的自定义背景图片，使用主页背景图片。

## 成绩相关

### `.rep`

查询最近一次 osu!std 模式的成绩并分析谱面属性和 PP 曲线。

查询结果：
![Recent Play](image/recent_play.png)
* 左上方为歌曲和谱面的基本信息：
  * 歌曲名，创作者。
  * 谱面创作者，谱面难度。

* 右上方为谱面的属性：
  * 谱面状态(ranked, qualified, ...)。
  * 时长，bpm。
  * 谱面加了 Mod 之后四维(ar, od, cs, hp)。
  * Mod。

* 左下方为成绩详情：
  * great, good, meh, miss 数目
  * 分数等级，分数，准确度，和最大连击数。

* 右下方第一个图表为这个谱面的难度分布图。

> 根据 https://syrin.me/pp+/ 的解释：<br><br>● **Aim (Jump)** is the jump aim difficulty portion of the map. On top of PPv2's pure spacing, angles, and a basic account of patterns are taken into account.<br><br>● **Aim (Flow)** is the flow aim difficulty portion of the map, the biggest part of which comes from stream aim. On top of spacing as in PPv2, the difficulty of various kinds of stream jumps, and sharp curves and general angles are reflected in this value. Streams with high enough spacing used to give extra speed rather than aim in PPv2 as to account for low spaced singletaps, but since the singletap/stream detection is done by other means in PP+, spacing gives aim now.<br><br>● **Precision** is simply the difficulty gain a map gets from the CS, with respect to CS1.<br><br>● Speed is similar, yet unlike PPv2. It has been split into two categories, measuring both two contrasting yet highly intertweened aspects of speed. **Speed** measures the pure speed of a map, while **Stamina** measures its stamina requirement. Although generally, the higher the bpm the higher these two values will be, a high bpm burst map will have very high speed but less stamina than a 200bpm deathstream map and viceversa.<br><br>● **Accuracy(Complexity)** has been completely overhauled compared to PPv2. Using statistical approaches, accuracies across different ODs are normalized to a single "super-OD" and scaling is done relative to that and the map's circle/object count. The map's average rhythmic complexity is calculated, accounting for doubles, quadruples/even streams, and 1/3, 1/6 rhythms, and is applied to the resulting accuracy value as a multiplier.

* 第二个图表为 PP 曲线，包含 if fc 的曲线和当前成绩的曲线。
  * 横轴为 准确度，纵轴为 PP 数。
  * 当 准度低于 90 时 pp 点将会显示在更左边。
  * 如果出现了两个曲线重叠但是两个 pp 值不相等的问题，以右下的值为准。

* 最右方表示 Replay 数据，当玩家取得这个谱面的 Global 前 1,000 排名时会显示。
  * 上方柱状图为打击时间差分布图。
  * Average Offset 为平均时间差，例如如果平均都打快了，那么这个值就是负的。
  * Unstable Rate 为不稳定度，与官网的定义相同。
  * 下方圆形图为打击空间分布热度图，表示鼠标点击在圈圈的哪个位置，越亮整明点击在这个点的次数越多。
  * Precision 表示空间点击精确度，如果全都点到圈圈正中间那就是 100%。

### `.scr bid [+mods]`

查询指定谱面成绩。
* `bid` 谱面 ID。(注： Graveyard 谱面 和 Padding 谱面等无法查询。)
* `+mods` 查询指定 Mod 的成绩，如 `+NFDTHD`。

查询结果与 `.rep` 相同。

### `.bps no`

* `no` BP 序号，如 `.bps 1` 即为查询 bp1 成绩。

查询结果与 `.rep` 相同。

### `.bpa [type] [range]`

批量查询 Best Performance 成绩。
* `type` 查询类型，详情如下：
  * `(空)` 默认简单查询。
  * `fc` 以 Full Combo 重新计算当前范围的成绩并显示 PP 变化和 BP 排名变化。
  * `old` 计算自 2021 年 8 曰 1 日更新算法后 PP 的变化。
* `range` 查询范围，左右值用 减号(`-`) 或 箭头(`→`) 连接，如 `1-25` ， `90→100` ，左值必须小于右值且右值必须小于 100。

查询结果 `.bpa`：
* 与官网查看个人 BP 完全相同。

查询结果 `.bpa fc`:
![Recent Play](image/bpa_fc_1_25.png)
* 左边的数字 +X / -X 表示以 fc 计算后在你的 BP 排行的变化。
* 右边的 xxxpp -> xxxpp 表示以 fc 计算后的 pp。
  * 一般都是右值大于左值，如果出现了右值小于左值的情况，那属于 pp 算法的误差。

查询结果 `.bpa old`:
* 与 `.bpa fc` 查询结果类似，只不过左值是旧算法的 pp 值，右值是 pp 现算法(pp 削减后)的值。

### `.bpvs @Target [range]`

将你的 Best Performance 和另一个玩家对比。
* `@Target` 要对比的对象，必须 @at 对方，**不可用对方的 osu id 或 osu 名称代替**。
* `range` 查询范围，左右值用 减号(`-`) 或 箭头(`→`) 连接，如 `1-25` ， `90→100` ，左值必须小于右值且右值必须小于 100。

查询结果：
![Recent Play](image/bpvs_1_25.png)
* 左边是自己的 BP，右边是对方的 BP。
* 按照 pp 值排序，可以很方便查看与对方的 BP 差距。

### `.skill`

查询你的能力分布。
> 此功能目前并不完善。

## 谱面规则相关

谱面规则用于给玩家推图。

查看 [Beatmap Type Ruleset](https://github.com/StageGuard/OsuMapSuggester/wiki/Beatmap-Type-Ruleset) 获得更多 ruleset 指令细节。

### `.ruleset add`

添加一个谱面类型规则用于推图。

### `.ruleset edit id`

编辑一个谱面类型规则，只能编辑自己创建的谱面规则。
* `id` 规则ID，通过 `.ruleset list/all` 查看。

### `.ruleset list` 或 `.ruleset all`

查看所有谱面类型规则。

![Ruleset list](image/ruleset_list.png)

### `.ruleset delete id`

删除一个谱面类型规则，只能删除自己创建的谱面规则。
* `id` 规则ID，通过 `.ruleset list/all` 查看。