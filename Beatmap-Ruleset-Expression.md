规则表达式是一串 `JavaScript` 表达式，通过 `eval(表达式)` 执行的结果来筛选符合条件的谱面。

类似这样的过程：

```javascript
let beatmap = BeatmapPool.filter(type => 表达式);
```