# AGENTS.md，rabbitc999 个人主页仓库

给接手这个仓库的 AI 和协作者，这里只写改这个仓库之前必须知道的事。

## 1. 仓库是什么

- 这是 GitHub 个人主页仓库（`rabbitc999/rabbitc999`），根目录 `README.md` 会显示在 GitHub 主页。
- `README.md` 是中文真相源，`README_EN.md` 是结构一一对应的英文版。
- `assets/readme/hero.png` 是预渲染好的主页 banner（2400×560，2× 超分）。`assets/readme/source/` 放素材源，`hero-layout.svg` 管布局（文字可改，1200×280），`hero-avatar.png` 是透明底白色小兔头像，捧着草莓饮品，头顶飘着两颗草莓。
- `assets/avatar.png` 是超分后的 GitHub 头像（2560×2560），`assets/avatar_sizes/` 是 128～1280 各尺寸的派生图。
- `assets/readme/column-spacer.png` 是双列表格用的 1×1 占位图。

## 2. 文案风格（硬性）

1. **不写标签加冒号接解释的句式（`LABEL：XXX`）**。先抛一个类别或头衔，再用冒号接说明，这种写法不出现，像下面这样
   - 反例：`本地优先的 Android AI 伴侣：自己捏角色、拉强度滑块、接任意 OpenAI 兼容接口聊天。`
   - 正例：`Android 上的 AI 伴侣，自己捏角色、调性格，聊天内容留在本地。`
   - 反例：`自然语言 CLI 编程工具：输入一段需求，产出能跑的程序。`
   - 正例：`用自然语言编程，说清想要什么，就得到一个能跑、带测试的程序。`
2. 英文版同样不要写成 `Label: explanation` 或 `Label — explanation` 这种先贴标签再解释的写法，直接写成完整、自然的句子。
3. 项目描述只嵌最重要的名词，技术名、接口名、协议名能省就省。
4. 每个项目描述控制在一到两行，中文用全角标点，中英文与数字之间留空格（如 `Android AI 伴侣`、`RDK X5`）。
5. 改了 `README.md` 的任何文案后，必须同步 `README_EN.md` 对应位置。
6. 不编造数据，不放 stars / followers / 仓库数等虚荣指标徽章。license 用硬编码的 shields.io 静态徽章（`badge/License-...`），写仓库真实许可证，没有 license 的仓库不加 license 徽章。
7. 以上限制针对段落与介绍类文字，项目符号条目（`- **功能**：说明`）不在此限。

## 3. 内容约定（当前状态）

- 精选开源项目固定 8 个、双列 4 行，按语言分组排序（C、Kotlin、Rust、TypeScript），顺序是 01 STM32F4-SmartCar、02 憨包APP（HanbaoApp）、03 MetroPhone、04 HareParse、05 H7Tool-MCP、06 憨包工作台（HanbaoCli）、07 ImsRust、08 MetroEditor。调顺序或增删项目以仓库主人指定为准，并同步文件。
- 当前方向：**嵌入式与 AI 工具链** · 编译器与语言设计 · Android 与交通应用。嵌入式与 AI 工具链必须排第一。
- 技术栈徽章不要绑定具体芯片型号（不写 `STM32`），方向定位要兼容后续更多方向。项目描述里提到的具体硬件（如 STM32F407）属于事实描述，不算方向绑定。
- Banner 固定文案是标题 `小兔糖糖_OvO rabbitc999` 和 slogan `写编译器、造语言、玩嵌入式，把脑洞做成能跑的东西`。
- 页脚宣言是 `Write it. Run it. Break it. Learn it.`

## 4. 修改与重新生成

- 改 banner 就编辑 `assets/readme/source/hero-layout.svg`，用无头浏览器按 1200×280 渲染，再超分至 2400×560 导出 `assets/readme/hero.png`。
- README 表格用 HTML 的 `<table>` 写，不要压成一行。有些所见即所得编辑器保存时会重排并改写 `README.md`，压平表格、转义 `_`，改完务必跑一遍 `git diff`，尽量按原文保存。

## 5. 提交前自查

- [ ] `README.md`、`README_EN.md` 文案与项目顺序一致
- [ ] 没有先贴标签再用冒号解释的写法（中英文都没有）
- [ ] 项目描述只留最重要的名词，没有堆技术名
- [ ] 徽章链接可访问，没有编造数字或死链
- [ ] 改过 `hero-layout.svg` 的话 `hero.png` 已重新导出

## 6. 提交信息

- 用简短的中文直接说清改了什么，例如 `更新README.md`、`补充 AGENTS.md 文档规范`；不加 emoji，不写无意义的前缀（如 `feat:` / `chore:`）。
