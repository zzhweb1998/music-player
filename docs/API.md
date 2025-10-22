## 音乐播放器 API 文档

本文档概述该前端音乐播放器项目中对外暴露的公共构造器、方法与数据模型，并提供示例与用法。适用范围：通过 `index.html` 加载 `js/player.js`、`js/progress.js`、`js/lyric.js` 的网页环境（基于 jQuery 1.12）。

### 依赖与引入
- 必需：`jQuery`、`jquery.mCustomScrollbar`（仅 UI 滚动条）、浏览器 `<audio>` 标签
- 在 `index.html` 中按顺序引入：
  1. `js/jQuery1.12.4.js`
  2. `js/jquery.mCustomScrollbar.concat.min.js`
  3. `js/player.js`
  4. `js/progress.js`
  5. `js/lyric.js`
  6. `js/index.js`（示例页面逻辑，非必须）

---

### 数据模型
- Music（来自 `source/musiclist.json`）：
  - `name: string` 歌曲名
  - `singer: string` 歌手名
  - `album: string` 专辑名
  - `time: string` 时长文本（mm:ss）
  - `link_url: string` 音频文件路径
  - `cover: string` 封面图片路径
  - `link_lrc: string` 歌词文件路径（纯文本）

---

### Player 构造器（`window.Player`）
基于 `<audio>` 的播放控制器。

- 构造
```js
var $audio = $("audio");
var player = new Player($audio);
```

- 属性
  - `player.musicList: Music[]` 播放列表（需外部赋值）
  - `player.currentIndex: number` 当前播放下标，未播放为 `-1`
  - `player.$audio: JQuery<HTMLAudioElement>`
  - `player.audio: HTMLAudioElement`

- 方法
  - `playMusic(index: number, music: Music): void`
    - 同一首：切换播放/暂停
    - 不同首：切源为 `music.link_url` 并播放，更新 `currentIndex`
  - `preIndex(): number` 上一首下标（循环）
  - `nextIndex(): number` 下一首下标（循环）
  - `changeMusic(index: number): void`
    - 从 `musicList` 删除对应项；若删除位置在当前播放之前，`currentIndex--`
  - `musicTimeUpdate(callback: (currentTime: number, duration: number, timeStr: string) => void): void`
    - 监听 `<audio>` `timeupdate` 事件，回调提供：
      - `currentTime` 当前秒数
      - `duration` 总时长秒数
      - `timeStr` 已封装的时间文本：`MM:SS / MM:SS`
  - `musicSeekTo(value: number): void` 跳转进度，`value` 为 0~1 比例
  - `musicVoiceSeekTo(value: number): void` 设置音量，`value` 为 0~1

- 使用示例
```js
// 载入音乐列表后：
player.musicList = musicList;
// 播放第 0 首
player.playMusic(0, player.musicList[0]);
// 监听进度
player.musicTimeUpdate(function (currentTime, duration, timeStr) {
  console.log(timeStr);
});
// 拖动到 50%
player.musicSeekTo(0.5);
// 调整音量 80%
player.musicVoiceSeekTo(0.8);
```

---

### Progress 构造器（`window.Progress`）
通用进度条控制器，用于播放进度和音量进度。

- 构造
```js
var progress = Progress($bar, $line, $dot);
```
- 属性
  - `isMove: boolean` 是否处于拖拽中（内部维护）
- 方法
  - `progressClick(callback: (value: number) => void): void`
    - 点击背景条立即跳转，`value` 为 0~1（相对宽度）
  - `progressMove(callback: (value: number) => void): void`
    - 按下并拖拽时移动前景；在鼠标抬起时回调一次 `value`
  - `setProgress(value: number): void`
    - 设置 UI 百分比进度（0~100），在拖拽过程中会被忽略

- 使用示例（绑定到播放进度）
```js
var progress = Progress($(".music_progress_bar"), $(".music_progress_line"), $(".music_progress_dot"));
progress.progressClick(function (value) { player.musicSeekTo(value); });
progress.progressMove(function (value) { player.musicSeekTo(value); });
// 在播放回调里更新 UI：
player.musicTimeUpdate(function (ct, dur) {
  var percent = ct / dur * 100;
  progress.setProgress(percent);
});
```

---

### Lyric 构造器（`window.Lyric`）
歌词加载与时间轴解析。

- 构造
```js
var lyric = new Lyric(pathToTxt);
```
- 属性
  - `path: string` 歌词文件路径
  - `times: number[]` 每句歌词时间点（秒）
  - `lyrics: string[]` 每句歌词文本
  - `index: number` 当前行下标，默认为 `-1`
- 方法
  - `loadLyric(callback: () => void): void`
    - 以 `$.ajax` 读取文本，成功后内部调用 `parseLyric` 并执行回调
  - `parseLyric(data: string): void`
    - 解析形如 `[mm:ss.xx]line` 的时间戳与行文本，保留两位小数
  - `currentIndex(currentTime: number): number`
    - 根据 `currentTime` 查找所在行，返回下标（若未命中保持上一次）

- 使用示例
```js
var lyric = new Lyric(music.link_lrc);
lyric.loadLyric(function () {
  // 渲染歌词列表
  render(lyric.lyrics);
});
player.musicTimeUpdate(function (ct) {
  var i = lyric.currentIndex(ct);
  highlight(i);
});
```

---

### 页面集成要点（可选）
- 播放/暂停逻辑：同一首时切换播放状态，不同首时切换音源并播放。
- 随机与单曲循环：示例页通过按钮样式组合控制（`music_mode`、`music_mode1`/`music_mode2`）。
- 删除行为：删除当前播放项时将自动播放下一项（示例逻辑）。
- 歌词滚动：高亮当前行并基于行高（30px）调整 `marginTop`。

---

### 常见问题
- `duration` 为 `NaN`：音频未加载完成，等待 `canplay` 或在 `timeupdate` 后使用。
- 进度条 `setProgress` 无效：处于拖拽中（`isMove=true`）会忽略设置。
- `musicSeekTo`/`musicVoiceSeekTo` 参数校验：不合法值将被直接忽略。

---

### 版权与许可
此项目随仓库授权而定，若未说明，默认仅供学习与演示使用。