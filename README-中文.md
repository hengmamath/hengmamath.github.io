# Heng Ma Academic Homepage 维护说明

这份说明是给以后自己改网页用的。大多数情况下，你只需要改 `.md` 或 `.yml` 文件，不需要碰 HTML / CSS。

## 先看网页效果

进入这个文件夹：

```bash
cd /Users/heng/Desktop/50-Ongoing/hengmamath.github.io
```

启动本地预览：

```bash
ruby scripts/preview.rb
```

然后在浏览器打开：

```text
http://127.0.0.1:4000
```

预览运行期间保持终端开启；保存网页文件后会自动重新生成，刷新浏览器即可看到改动。
按 `Ctrl+C` 停止预览。这个脚本直接调用已安装的 Jekyll，避免 `jekyll: command not found`。

如果 4000 端口被占用，用：

```bash
ruby scripts/preview.rb --port 4002
```

然后打开：

```text
http://127.0.0.1:4002
```

## 最常改的文件

### 1. 改 Home 页面文字

文件：

```text
index.md
```

这里改首页正文，比如：

- Introduction
- Academic Background
- Research Interests
- Selected Links

一般只需要改 `---` 下面的正文部分。

### 2. 改 Research 页面正文

文件：

```text
research.md
```

这里主要控制 Research 页面正文，以及是否显示论文列表。

不要删掉这一行：

```liquid
{% raw %}{% include_relative _includes/publications.md %}{% endraw %}
```

这一行负责把论文列表显示出来。

### 3. 维护 Research 论文列表

论文信息分成两个文件，各管一件事：

```text
_data/publications.yml   论文本身（标题、期刊、链接、图片、合作者名字）
_data/coauthors.yml      合作者通讯录（主页链接，每人只登记一次）
```

每篇论文长这样：

```yaml
- title: "Paper Title"
  coauthors: "Name One, Name Two"
  journal: "arxiv, 2026+"
  arXiv: "https://arxiv.org/abs/xxxx.xxxxx"
  image: "example.png"
  talk: "example_talk.pdf"
  poster: "example_poster.pdf"
  simulation: "example.html"
```

说明：

- `title`: 论文标题
- `coauthors`: 合作者姓名，**逗号分隔，按署名顺序**。主页链接不写在这里，
  网页会自动去 `_data/coauthors.yml` 查。独作论文把这一行删掉即可
  （不会显示 "with"）。
- `journal`: 期刊、会议、arXiv 状态
- `arXiv`: arXiv 链接，点击论文标题即可访问，不再另设 arXiv 按钮
- `journalpage`: 期刊正式页面链接，如果有就加
- `image`: 论文图片文件名，默认从 `assets/img/` 读取
- `talk`: slides PDF 文件名，默认从 `assets/files/` 读取
- `poster`: poster PDF 文件名，默认从 `assets/files/` 读取
- `simulation`: 交互模拟网页文件名，默认从 `assets/simulations/` 读取
- `ai_use`: AI 使用分级，填 `"No"` / `"L0"` / `"L1"` / `"L2"` / `"L3"`；空白不显示按钮

`image`、`talk`、`poster`、`simulation` 只需填写文件名，也支持默认目录下的子路径，
例如 `simulation: "my-model/index.html"`。
原来的 `assets/...` 完整路径、以 `/` 开头的站内路径和外部网址仍然有效。
留空 `""` 或省略字段，不显示对应图片或按钮。
这些默认目录只适用于论文列表；`_config.yml` 中的 `avatar`、`cv_link` 仍填写完整路径。

#### AI 使用披露按钮

Research 页已提供统一的 AI 分级说明。每篇论文只有填写 `ai_use` 后才显示按钮；
未填写表示尚未披露，不会自动显示“未使用 AI”。

每篇论文已预留 `ai_use: ""`。找到对应论文，把空引号里的内容改成等级即可，
与填写 `arXiv` 链接的方式一样。例如：

```yaml
  - title: "Paper Title"
    arXiv: "https://arxiv.org/abs/xxxx.xxxxx"
    ai_use: "L1"
```

`ai_use` 可填 `"No"`、`"L0"`、`"L1"`、`"L2"`、`"L3"`。
`"No"` 显示 **No AI use**，其余显示 **AI use: L0** 等。
留空 `""` 或删除整行，都不显示按钮。
大小写不敏感，前后空格会忽略；也兼容不加引号的 `No`，建议沿用示例里的引号。
以前的 `"none"` 写法继续有效。

如需补充一句具体说明，再加一行（可省略）：

```yaml
    ai_use_note: "AI assisted with proof checking and routine calculations."
```

填写后，这句话会出现在点击按钮打开的说明中。
这里的例子只演示格式，不代表任何现有论文的实际等级。
标签反映你自己掌握的论文形成过程，不代表合作者作出声明。

列表前的声明和分级定义都在 `_data/ai_use.yml`：`disclosure` 是声明，
各等级的 `title` / `description` 是名称和定义。页面与弹窗使用同一份文案。
正常浏览时，分级说明仅在点击 “About the scale” 或论文 AI 按钮后以弹窗显示，
页面底部不再重复展示。仅在 JavaScript 不可用时保留页内说明作为备用。

#### Simulation 按钮

把交互网页放到 `assets/simulations/`，然后在对应论文下面添加：

```yaml
    simulation: "beta-splitting_tree.html"
```

Research 页会在该论文的 journal 按钮后、slides 按钮前显示 **simulation**，点击后在新标签页打开。
留空 `simulation: ""` 或删除整行，都不显示按钮。
如果网页包含独立的 JavaScript、CSS、图片等文件，可以把它们一起放入子文件夹，
保留相对路径，并填写入口页面，例如 `my-model/index.html`（对应 `assets/simulations/my-model/index.html`）。

#### 合作者主页链接

主页链接统一放在 `_data/coauthors.yml`，**每个人只写一次**，
所有论文共用：

```yaml
"Pascal Maillard":
  url: https://www.math.univ-toulouse.fr/~pmaillar/

"Adela Svejda":          # 没有主页：只留名字和冒号，不写 url
```

所以加新论文时：

- 合作者是老朋友 → **什么都不用做**，链接自动带上。
- 合作者是新人 → 在 `coauthors.yml` 加一行；某人换了主页 → 只改这一处，
  所有论文一起更新。

Research 页面顶部的 Coauthors 名单也是自动生成的（按姓氏排序、自动去重），
不需要手动维护。个别名字排序不对（比如 "Loïc de Raphélis" 默认会按
"Raphélis" 排），可以加一行 `sort_as`：

```yaml
"Loïc de Raphélis":
  url: https://raphelis.perso.math.cnrs.fr
  sort_as: "de Raphélis"
```

#### 检查名字有没有写错

`coauthors.yml` 里的名字必须和 `publications.yml` 里写的**完全一致**
（空格、连字符、重音字母都算）。写错了网页不会报错，只是**静默地少一个
主页链接**，很难发现。改完跑一下：

```bash
ruby scripts/check_coauthors.rb
```

它会列出对不上的名字（并猜测你想写的是谁）、还没登记的新人、以及暂时
没有主页的人。

### 4. 维护 AI Projects 页面

页面说明在 `ai-projects.md`，论文单独放在 `_data/ai_papers.yml`。
在 `papers:` 下方按现有格式添加新条目，最新的放在最上面。

- `title` 填论文标题，`posted` 填 Hexagon 发布日期，如 `"2026-12-20"`。
- `hexagon` 填带版本号的编号，如 `"2612.04790v1"`。标题、PDF、Source 链接自动生成。
- `lean` 可选，填 Lean 证明的 GitHub 仓库地址。填写后会在 PDF 和 Source 右侧显示带 GitHub 图标的 Lean 链接。
- `tool` 和 `question` 分别填使用的 AI 工具和一句英文研究问题，可以省略。

这份列表独立于 Research。修改 Research 论文的 `ai_use` 不会将论文加入此页。

### 5. 改 Teaching 页面

文件：

```text
teaching.md
```

以后课程信息、讲义、作业、office hour 都可以写在这里。

### 6. 改个人基本信息

文件：

```text
_config.yml
```

常用项目：

```yaml
title: Heng Ma
title_cn: 马恒
position: Postdoc
affiliation: Technion
affiliation_link: https://probability.technion.ac.il
email: hengmamath (at) gmail.com ; heng.ma (at) campus.technion.ac.il
cv_link: assets/files/CV_Heng_Ma.pdf
google_scholar: ...
orcid: ...
avatar: assets/img/avatar.png
```

比如要换头像，就把新图片放到：

```text
assets/img/
```

然后修改：

```yaml
avatar: assets/img/your_new_photo.png
```

### 7. 添加图片、PDF、slides、simulation

图片放这里：

```text
assets/img/
```

PDF、CV、slides、poster 放这里：

```text
assets/files/
```

交互模拟网页及其配套文件放这里：

```text
assets/simulations/
```

然后在 `_data/publications.yml` 里只填写文件名（或默认目录下的子路径），例如：

```yaml
image: "my_picture.png"
talk: "my_slides.pdf"
poster: "my_poster.pdf"
simulation: "my-model/index.html"
```

## 不太常改的文件

### 改网页整体布局

文件：

```text
_layouts/homepage.html
```

这里控制：

- 顶部导航栏
- Home / Research / AI Projects / Teaching 的整体页面结构
- Home 页面左侧个人信息栏

不熟悉 HTML / Liquid 时，尽量不要改这个文件。

### 改论文列表的显示格式

文件：

```text
_includes/publications.md
```

这里控制 Research 页面每篇论文怎么显示，包括：

- 论文标题
- 合作者
- journal / arXiv 信息
- 文字链接统一左对齐，顺序为 journal / simulation / slides / poster

如果只是添加论文，不要改这个文件；改 `_data/publications.yml` 就够了。

### 改颜色、宽度、字体大小、间距

文件：

```text
_sass/academic-site.scss
```

常见位置：

- 全站基础字号：`body { font-size }`
- 普通链接颜色：`--link`（改浅之前先确认对比度不低于 4.5:1）
- 正文文字颜色：`--text`；次要文字（作者、期刊、邮箱、导航）：`--muted`
  —— `--muted` 必须比 `--text` 浅，否则"次要"信息反而更抢眼
- 标题深蓝色：`--accent`
- 正文每行宽度：没有单独限制，段落铺满正文区域。想改就改 `.content-panel`
  的 `padding`，或 `.page-layout` / `.page-layout.no-sidebar .content-panel`
  的宽度
- Research 页面宽度：`.page-layout.no-sidebar .content-panel`
- 论文图片大小：`.publications ol.bibliography li.publication-item`
- 论文图片比例：`.teaser` 里的 `aspect-ratio: 16 / 10`
  —— 配的是 `object-fit: contain`，整张图都会显示、不会被裁掉，
  比例不同的图会留白。不要改回 `cover`，那样配图上的标注会被切掉。
- 导航栏字体大小：`.site-nav a`

深色模式颜色在：

```text
_sass/academic-site-dark.scss
```

### 改字体

全站使用 Latin Modern Roman，正体、斜体和粗体文件及许可在 `assets/fonts/latin-modern/`。
`assets/css/font.css` 定义字体，`_layouts/homepage.html` 预加载正体。更换字体时同步更新两处路径。
正文为 18px，标题采用常规字重。首页用 Markdown 的 `*斜体*` 强调研究方向。

### 改侧栏的小图标

Google Scholar / CV / ORCID 这几个图标是**内联 SVG**，放在：

```text
_includes/icon.html
```

要显示哪些图标由 `_config.yml` 控制：填了 `google_scholar` / `cv_link` /
`orcid` / `github_link` 哪一项，对应图标才会出现。

要加一个新图标：去 [Simple Icons](https://simpleicons.org) 或
[Academicons](https://jpswalsh.github.io/academicons/) 下载 SVG，
在 `icon.html` 里照着已有的格式加一个 {% raw %}`{% when "名字" %}`{% endraw %} 分支
（只保留 `viewBox` 和 `<path d="...">`，`fill` 写 `currentColor`），
再在 `_layouts/homepage.html` 里加 {% raw %}`{% include icon.html name="名字" %}`{% endraw %}。

图标大小和颜色在 `academic-site.scss` 的 `.profile-links svg`。

### 标题层级约定

每个页面只放一个 `#`（h1），正文小节用 `##`：

```text
# Research            <- 页面标题，一页一个
## Coauthors          <- 小节
## Papers and preprints
### 每篇论文的标题     <- 由 _includes/publications.md 自动生成
```

首页比较特殊：侧栏的姓名"Heng Ma"就是那一页的 `h1`，
所以 `index.md` 里的小节从 `##` 开始。

## Markdown 最基本写法

标题：

```markdown
## Section Title
```

列表：

```markdown
- item one
- item two
```

链接：

```markdown
[显示文字](https://example.com)
```

加粗：

```markdown
**important text**
```

## 每次修改后的检查

改完后运行：

```bash
ruby scripts/preview.rb
```

然后刷新浏览器看效果。

如果网页报错，优先检查：

1. `_data/publications.yml` 里的缩进是否正确。
2. 每个冒号 `:` 后面是否有空格。
3. 文件路径是否真的存在。
4. 引号是否成对出现。
5. 合作者主页链接没出来 —— 跑 `ruby scripts/check_coauthors.rb` 查名字。

YAML 文件最怕缩进错。比如下面这种是正确的：

```yaml
main:
  - title: "Paper Title"
    coauthors: "Name One, Name Two"
    journal: "arxiv, 2026+"
```

`coauthors.yml` 则是名字顶格、`url` 缩进两格：

```yaml
"Name One":
  url: https://example.com

"Name Two":
```

## 最简单的维护原则

- 改首页文字：改 `index.md`
- 改 Research 说明：改 `research.md`
- 改 Research 论文：改 `_data/publications.yml`
- 改 AI Projects 论文：改 `_data/ai_papers.yml`
- 改合作者主页链接：改 `_data/coauthors.yml`（每人只写一次）
- 改 Teaching：改 `teaching.md`
- 改姓名、邮箱、头像、CV 链接：改 `_config.yml`
- 改颜色和页面宽度：改 `_sass/academic-site.scss`
- 改侧栏小图标：改 `_includes/icon.html`
- `_site/` 是构建产物，已在 `.gitignore` 里，不用管
- 不确定时，不要先改 `_layouts/homepage.html`
