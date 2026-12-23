# AGENTS.md —— rabbitc999 个人主页仓库

给接手这个仓库的 AI / 协作者：这里只写改这个仓库之前必须知道的事。

## 1. 仓库是什么

- 这是 GitHub 个人主页仓库（`rabbitc999/rabbitc999`），根目录 `README.md` 会显示在 GitHub 主页。
- `README.md` 是中文真相源；`README_EN.md` 是结构一一对应的英文版；`index.html` 是本地可交互预览页，内容需与 README 同步。
- `assets/readme/hero.png` 是预渲染好的主页 banner（1200×280）；`assets/readme/source/` 是素材源：`hero-layout.svg`（布局，文字可改）、`hero-subject.png`（透明底兔子角色）、`hero-subject-original.png`（抠图前原图）、`hero-prompt.txt`（抠图 prompt）。
- `assets/avatar.png` 是 GitHub 头像（640×640）。
- `assets/readme/column-spacer.png` 是双列表格用的 1×1 占位图。

## 2. 文案风格（硬性）

1. **禁止「标签：说明」式描述（`LABEL：XXX`）**。不要写成"先抛一个类别/头衔标签，再用冒号接解释"的句式，例如：
   - 反例：`本地优先的 Android AI 伴侣：自己捏角色、拉强度滑块、接任意 OpenAI 兼容接口聊天。`
   - 正例：`本地优先的 Android AI 伴侣，可以自己捏角色、拉强度滑块，接任意 OpenAI 兼容接口聊天。`
   - 反例：`自然语言 CLI 编程工具：输入一段需求，产出能跑的程序。`
   - 正例：`自然语言 CLI 编程工具，输入一段需求描述，就能得到能跑、自带测试的程序。`
2. 英文版同样不要把描述写成 `Label: explanation` 或 `Label — explanation` 的标签解释结构，直接写成完整、自然的句子。
3. 每个项目描述控制在一到两行，中文用全角标点，中英文与数字之间留空格（如 `Android AI 伴侣`、`RDK X5`）。
4. 改了 `README.md` 的任何文案后，必须同步 `README_EN.md` 和 `index.html` 对应位置，三处保持一致。
5. 不编造数据：stars / license / followers 一律用 shields.io 动态徽章或仓库真实信息；没有 license 的仓库不加 license 徽章。
6. 以上限制针对段落与介绍类文字；项目符号条目（`- **功能**：说明`）不在此限。

## 3. 内容约定（当前状态）

- 精选开源项目固定 10 个、双列 5 行，顺序为：01 AiCompanion、02 HareParse、03 MetroView、04 Lepus、05 Haresay、06 SMART_ROS_ROBOT、07 VibeLang、08 H7TOOL-MCP、09 MetroEditor、10 iPage-IMS。调顺序或增删项目以仓库主人指定为准，并同步三处文件。
- 当前方向：**嵌入式与 AI 工具链** · 编译器与语言设计 · Android 与交通应用。「嵌入式与 AI 工具链」必须排第一。
- 技术栈徽章不要绑定具体芯片型号（不写 `STM32`），方向定位要兼容后续更多方向；项目描述里提到的具体硬件（如 STM32F407）属于事实描述，不算方向绑定。
- Banner 固定文案：标题 `小兔糖糖_OvO rabbitc999`，slogan `写编译器、造语言、玩嵌入式，把脑洞做成能跑的东西`。
- 页脚宣言：`Write it. Run it. Break it. Learn it.`

## 4. 修改与重新生成

- 改 banner：编辑 `assets/readme/source/hero-layout.svg`，用无头浏览器按 1200×280 渲染导出 `assets/readme/hero.png`。
- README 表格用 HTML 的 `<table>` 写，不要压成一行；某些所见即所得编辑器/预览保存时会重排并改写 `README.md`（压平表格、转义 `_`），改完务必 `git diff` 检查，尽量原文保存。
- `index.html` 里 `data-zh` / `data-en` 属性与元素文本需同时改，语言切换按钮才会正确。

## 5. 提交前自查

- [ ] `README.md`、`README_EN.md`、`index.html` 三处文案与项目顺序一致
- [ ] 没有「标签：说明」式描述（中英文都没有）
- [ ] 徽章链接可访问，没有编造数字或死链
- [ ] 改过 `hero-layout.svg` 的话 `hero.png` 已重新导出

## 6. 提交信息

- 用简短的中文直接说清改了什么，例如 `更新README.md`、`补充 AGENTS.md 文档规范`；不加 emoji，不写无意义的前缀（如 `feat:` / `chore:`）。
