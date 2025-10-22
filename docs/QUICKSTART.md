## 快速上手

本文帮助你在任意静态服务器上运行并扩展该音乐播放器。

### 1. 启动页面
- 直接用浏览器打开 `index.html`，或在本地起一个静态服务器（如 VS Code Live Server、`python -m http.server`）。

### 2. 目录结构
- `index.html` 示例页面（已引入必须脚本）
- `js/player.js` 播放控制器（对外 `Player`）
- `js/progress.js` 进度条（对外 `Progress`）
- `js/lyric.js` 歌词（对外 `Lyric`）
- `source/` 音频、封面、歌词与 `musiclist.json`

### 3. 最小示例
```html
<audio></audio>
<script src="js/jQuery1.12.4.js"></script>
<script src="js/player.js"></script>
<script>
  var player = new Player($("audio"));
  $.getJSON("source/musiclist.json", function (list) {
    player.musicList = list;
    player.playMusic(0, list[0]);
  });
</script>
```

### 4. 常见集成
- 绑定播放进度到进度条：见 `docs/API.md#progress-构造器windowprogress`
- 同步歌词高亮：见 `docs/API.md#lyric-构造器windowlyric`
- 上一首/下一首：`player.preIndex()`、`player.nextIndex()` 结合 DOM 触发

### 5. 注意事项
- 在同源或允许跨域的环境加载 `musiclist.json` 和歌词/音频资源
- `musicSeekTo` 接受 0~1 比例；`setProgress` 接受 0~100 百分比
- 在 `timeupdate` 回调中计算并设置进度条百分比

### 6. 自定义
- 可替换 `source/musiclist.json` 内容或追加字段，但 `Player` 依赖 `link_url`/`link_lrc`
- UI 及交互可参考 `js/index.js` 的事件绑定和样式类名
