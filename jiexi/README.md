# 阅读真题精析检索

网页：

- 英语一：`https://georgejingtang.github.io/ky/jiexi/yingyu1/`
- 英语二：`https://georgejingtang.github.io/ky/jiexi/yingyu2/`

`/ky/jiexi/` 是入口页；以前分享的 `/ky/jiexi/?q=…` 链接会自动转到英语一。两个页面共用 `app.js` 和 `style.css`，只是题库不同。

- 搜英文单词：在题干和选项里找；如果题干和选项里没有，会退到原文定位段落里找（没写定位段落的题，在整篇原文里找）。多个词要同时出现。
- 搜题号：`2023年22题`、`2023-22`、`2023 第22题`；还能加 `Text 1` / `第1篇` 缩小范围。
- 搜中文：在答案、分析和排错标签里找，如 `偷换说话人`。
- 英汉对照译文直接读取仓库根目录的 `1reading.json`（原文逐句）和 `4tiganxuanxiang.json`（题干、选项），不用在题库里另写。
- 搜索结果可以直接复制网址分享，例如 `.../jiexi/yingyu2/?q=2023年22题`。

## 新增一道题

英语一的题在 `data/yingyu1.json`，英语二的题在 `data/yingyu2.json`，网页不用改。

1. 如果这篇文章还没有，在 `passages` 里加一篇：

```json
{
  "id": "2024-英语一-Text2",
  "exam": "英语一",
  "year": 2024,
  "text": 2,
  "paragraphs": ["第一段原文", "第二段原文", "..."]
}
```

2. 在 `questions` 里加一题，`passage` 填上面的 `id`：

```json
{
  "passage": "2024-英语一-Text2",
  "num": 26,
  "context": [
    { "p": 3, "text": "题目对应的原文段落，==定位句用两个等号包住==，其中 **关键词用两个星号包住**。" }
  ],
  "stem": "题干 ______.",
  "options": { "A": "...", "B": "...", "C": "...", "D": "..." },
  "answer": "B",
  "answerZh": "正确选项的中文意思",
  "basis": ["定位与依据，一段一个字符串"],
  "map": [["原文表达", "选项表达"]],
  "note": "可选：补充说明",
  "wrong": [
    { "k": "A", "tag": "无中生有", "text": "排除理由" }
  ]
}
```

`context`、`basis`、`note`、`wrong.text` 里都可以用 `==黄底==` 和 `**加粗下划线**`。`map` 和 `note` 可以省略。

保存前检查一下 JSON 格式（逗号、引号都要是英文半角）；格式错了网页会显示“题库加载失败”。在 GitHub 网页上直接编辑这个文件、提交到 main，大约一分钟后网站就会更新。

## 还没有答案的年份

题目可以只写 `passage`、`num`、`context: []`、`stem`、`options`，省略 `answer`、`answerZh`、`basis`、`wrong`。网页会显示“暂无答案”，原文、试题和英汉对照照常显示。2027 英语一、英语二目前就是这样。
