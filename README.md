# 日语大作战 · Japanese Vocabulary & Grammar Trainer

一个单文件、可离线使用的日语复习网页，配合《新版中日交流标准日本语》初级上册使用。  
A single-file, offline-first web app for practicing vocabulary and grammar from *New Standard Japanese* (初级上册).

**在线演示 / Live Demo → [https://jabu-fawn.vercel.app/](https://jabu-fawn.vercel.app/)**

打开 `index.html` 即可使用，无需安装、无需服务器、无需构建。  
Just open `index.html` in any modern browser — no installation, no server, no build step.

---

## 内置内容 / Built-in Content

| 内容 Content              | 数量 Count |
|---------------------------|------------|
| 单词 Vocabulary           | 360 个（第 1–5、7、8 课） |
| 语法点 Grammar points     | 30 个 |
| 语法题 Grammar questions  | 367 道（填空 / 日译中 / 中译日） |

界面采用 BOYNEXTDOOR 睡衣派对风格，手机单列布局，电脑自动放大居中。  
BOYNEXTDOOR “sleep party” aesthetic. Fully responsive: single-column on mobile, centered on desktop.

---

## 功能 / Features

### 学习模式 / Study Mode
- 看中文释义，输入日语（支持罗马音、假名、汉字）
- 即时反馈 + 例句展示
- 课程可多选筛选
- 提供罗马音提示和跳过功能

### 默写模式 / Quiz Mode
- 分轮练习，支持中途离开后继续
- 三种练习范围：
  - 所选课程
  - 只练错题
  - 自定义选词（按错误次数排序）
- 随时结束并生成详细错题集
- 支持导出为 **Excel (.xlsx)** 或 **图片 (.png)**

### 语法模式 / Grammar Mode
- 按单元分组展示语法点
- 先看讲解，再做练习（每次随机 5 题）
- 支持填空、日译中、中译日
- 独立的语法错题本

### 数据与自定义 / Data & Customization
- 支持 CSV 导入/导出词库
- 支持 JSON 导入语法点
- 所有进度与错题保存在本地（LocalStorage）
- 长期累计每个词的错误次数

---

## 判分规则 / Answer Acceptance Rules

判分较为宽松，以下写法均会被接受：

- 汉字、平假名、片假名、罗马音均可
- 平假名与片假名视为相同
- 中文释义完全相同的词互相认可（如 勉強します / 習います）
- 支持多个可接受答案（用 `|` 分隔）
- 罗马音提示按实际日语输入法键位给出（如 `shi-dhi-`、`sakka-`）

The checker intentionally accepts multiple valid forms so learners are not punished for reasonable variations.

---

## 添加新内容 / Adding New Content

### 添加单词（CSV）
先导出当前词库作为模板，再追加新行：

```csv
课,日文,假名,中文,例句日文,例句中文
9,水,みず,水,みずを のみます。,我喝水。
```

### 添加语法点（JSON）
```json
{
  "id": "g9-1",
  "unit": 3,
  "lesson": 9,
  "title": "语法点标题",
  "pattern": "名 ＋ を ＋ 动",
  "explanationHtml": "<p>讲解文字</p>",
  "questions": [
    { "type": "fill", "prompt": "…", "blank": "を", "hint": "…" },
    { "type": "zh2jp", "zh": "…", "jp": "…" },
    { "type": "jp2zh", "jp": "…", "zh": "…" }
  ]
}
```

导入的数据仅保存在浏览器本地。清除浏览器数据会同时清除导入内容。

---

## 技术栈 / Tech Stack

- 纯 HTML + CSS + JavaScript（单文件）
- LocalStorage 持久化
- Web Speech API（朗读）
- 内置轻量 XLSX 生成 + Canvas 导出图片
- Tabler Icons（CDN）

无框架、无构建工具、无后端。  
No frameworks, no build tools, no backend.

---

## 设计思考 / Design Decisions

这个工具是根据我真实的学习习惯设计的，而不是简单模仿市面 App：

1. **优先支持罗马音输入** — 在没有日语键盘的电脑上练习更高效
2. **以错误次数驱动练习** — 错得多的词会排在选词列表前面
3. **单词 + 语法放在一起** — 大多数 App 把它们分开，我更希望能在一个地方同时练
4. **完全离线且隐私** — 不需要账号，数据只存在自己浏览器里
5. **宽松的判分** — 接受多种合理写法，避免因形式差异被误判

I built this tool to match my actual study habits rather than following common app patterns.

---

## 已知局限 / Known Limitations

- 数据仅保存在本地浏览器，设备间不同步
- 例句多为根据词汇自编，未全部与教材逐句核对
- 未录入声调（pitch accent）
- 错题本目前主要收录使用了「提示」或「跳过」的词
- 角色图片仅供个人学习使用，公开发布前请确认版权或替换
- 教材内容版权属于原出版方，请勿公开完整词库

---

## 未来计划 / Future Ideas

- [ ] 基于错误历史的间隔重复算法
- [ ] 统一错题规则，并长期记录对/错次数
- [ ] 进度导出/导入，方便多设备同步
- [ ] 更多题型（选择题、听力等）
- [ ] 可自定义每次练习的词数

---

## 项目结构 / Project Structure

```text
.
├── index.html      # 完整应用（HTML + CSS + JS + 数据）
└── README.md
```

---

## 说明 / Credits & License

本项目为个人学习与实习期间制作，仅供非商业学习使用。  
Built for personal learning during self-study and internship. Feel free to use or modify for non-commercial learning purposes.

角色图案仅供个人使用；教材词汇与语法版权归原出版方所有。  
Character illustrations are for personal use only. Textbook content belongs to the original publishers.
