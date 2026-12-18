# 英文经典短文精读 · 使用说明

双击 **index.html** 即可在浏览器里打开（推荐 Edge 或 Chrome），不需要联网、不需要安装任何东西。

## 里面有什么

10 篇公版英文经典，逐句英中对照，每篇配重点单词表，全部带离线朗读音频。

| # | 文章 | 作者 | 句数 | 词数 | 音频 |
|---|------|------|------|------|------|
| 01 | Pride and Prejudice — Chapter 1（傲慢与偏见） | Jane Austen, 1813 | 44 | 808 | 5:16 |
| 02 | The Gift of the Magi（麦琪的礼物） | O. Henry, 1905 | 48 | 797 | 5:16 |
| 03 | The Wisdom of Walden（瓦尔登湖） | H. D. Thoreau, 1854 | 33 | 651 | 4:14 |
| 04 | Tom Sawyer Whitewashes the Fence（刷栅栏） | Mark Twain, 1876 | 37 | 602 | 4:35 |
| 05 | The Call of the Wild — Into the North（野性的呼唤） | Jack London, 1903 | 30 | 618 | 4:12 |
| 06 | Alice Falls Down the Rabbit Hole（爱丽丝） | Lewis Carroll, 1865 | 32 | 619 | 4:00 |
| 07 | Great Expectations — The Churchyard（远大前程） | Charles Dickens, 1861 | 33 | 606 | 4:13 |
| 08 | Lincoln's Speeches（葛底斯堡演说等） | Abraham Lincoln, 1861–1865 | 28 | 561 | 3:37 |
| 09 | The Story of My Life — The Word Water（海伦·凯勒） | Helen Keller, 1903 | 34 | 649 | 4:14 |
| 10 | Five Fables of Aesop（伊索寓言五则） | Aesop | 40 | 647 | 4:09 |

合计 359 句、约 6600 词。

## 怎么用

- **播放全篇**：点左上角绿色按钮，整篇连续朗读，当前句自动高亮并滚动到屏幕中间。
- **点任意一句**：从那句开始播放；左边高亮块就是正在读的句子。
- **◀ ▶**：上一句 / 下一句。
- **语速**：0.7× 到 1.3×，切换后立即生效。
- **隐藏中文**：先裸听 / 裸读一遍，再点开对照，适合自测。
- **A− / A+**：调英文字号（中文按比例跟随）。
- **重点单词**：文章末尾，每个词都标注英式（DJ）音标，点任意单词单独朗读发音。
- **底部进度条**：显示位置与总时长，点击可跳转。
- 关掉再打开，会自动回到上次读到的文章和句子。

快捷键：`空格` 播放/暂停，`←` `→` 上一句/下一句。

## 文件结构

```
短文/
├─ index.html          主程序（双击打开）
├─ README.md           本说明
├─ data/               文章数据
│  ├─ 01.js … 10.js    每篇：英文句、中文译文、重点词
│  ├─ timeline.js      每篇音频的逐句时间轴
│  ├─ words.js         重点词发音的文件索引
│  └─ ipa.js           388 个重点词的英式音标
└─ audio/
   ├─ 01.wav … 10.wav  每篇整篇朗读音频
   └─ words/           388 个重点词发音
```

## 想加自己的文章

1. 复制 `data/10.js` 另存为 `data/11.js`，改成自己的内容，字段格式如下：

```js
window.ARTICLES = window.ARTICLES || [];
window.ARTICLES.push({
  id: "11",
  title: "英文标题",
  titleCn: "中文标题",
  author: "作者, 年份",
  level: "难度标签",
  desc: "一句话简介",
  sentences: [["English sentence.", "中文译文。"], ["Second sentence.", "第二句译文。"]],
  words: [["word", "n.", "释义"], ["phrase", "phr.", "释义"]]
});
```

2. 在 `index.html` 里加一行 `<script src="data/11.js"></script>`（放在 `data/10.js` 之后、`timeline.js` 之前）。

3. 想显示音标，就在 `data/ipa.js` 里补一条 `"你的词": "/音标/"`（键用小写，查不到的词只会不显示音标，不影响其他功能）。

3. 音频不是必需的：没有对应 `audio/11.wav` 时，页面会自动改用浏览器语音朗读（Edge/Chrome 自带英文语音），功能一样，只是音色取决于系统。

## 说明

- 音标采用英式（DJ）标注，与国内教材常见标注方式一致；短语给出连读形式。
- 音频由 Windows 自带语音（Microsoft Zira）离线合成，8 kHz 单声道 WAV，音质偏“电话音”，但清楚、可跟读；单词音频为 16 kHz，更清晰。
- 文本均为公共领域作品，中文译文为本工具的学习译文，仅供个人学习使用。