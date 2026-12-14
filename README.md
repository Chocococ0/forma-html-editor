# Forma HTML Editor · 可视化 HTML 编辑器

Forma HTML Editor 是一个在浏览器里运行的可视化编辑器。打开本地 HTML 文件，在画布上点击元素即可编辑文字、图片和样式。边改边看对应的 HTML 代码，完成后可以导出网页文件。

## 快速开始

1. 打开本仓库的 GitHub Pages 网站，或下载 `index.html` 后用浏览器直接打开。
2. 导入自己的 HTML 文件，或先用内置示例体验。画布右上角可选择「适应宽度」「适应整页」或固定缩放倍率。
3. 点击元素查看样式和属性。拖动选框上的紫色「拖动」手柄可移动元素，双击文字或点击画布下方「编辑文字」可修改文本框和段落。
4. 在底部「实时代码」中点击「编辑代码」，修改当前元素的 HTML 后点击「应用代码」。点击右侧的展开图标可编辑完整 HTML。完成后，点击右上角「导出 HTML」。

## 功能

- **画布和图层**：选择元素、查看实时 HTML、调整图层顺序和对齐方式。可按实际尺寸适配受支持的 HTML 幻灯片，并通过页码旁的按钮翻页。
- **图文编辑**：插入图片、文本框和贴纸，在画布上拖动、缩放。图片支持等比例缩放和替换。
- **文字排版**：用 A− / A+ 快速调整字号，也可设置字体、颜色和行距。支持标题、列表、表格、链接、查找替换与格式刷。
- **字体库**：预览和下载内置字体，导入本地字体，并将应用的字体嵌入导出的 HTML。
- **保存与导出**：支持撤销重做、本机草稿、HTML 导出，以及通过浏览器打印或另存 PDF。

## 部署到 GitHub Pages

把 `index.html`、`README.md` 和 `.nojekyll` 放到仓库的 `main` 分支根目录。在 **Settings → Pages** 中，选择 **Deploy from a branch**，将分支设为 **main**、目录设为 **/(root)**，然后保存。发布成功后，点击 **Visit site** 即可访问。

建议仓库名为 `forma-html-editor`，对应的默认站点地址为 `https://你的用户名.github.io/forma-html-editor/`。更新根目录下的 `index.html` 后，GitHub Pages 会重新部署。编辑器是单文件静态网页，无需构建步骤或后端服务。[GitHub Pages 发布设置](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 本地文件与兼容性

导入、编辑和导出在浏览器中完成，草稿保存在当前浏览器中。离线打开和通过 GitHub Pages 打开各有自己的草稿。导入的网页如果引用外部图片或样式，显示效果取决于相关资源是否可访问。编辑画布停用导入页面的脚本，因此依赖脚本生成的界面可能与原始网页不同。

## 字体许可

内置字体使用 SIL Open Font License 1.1，许可证与署名可在应用内的字体库查看和下载。[站酷小薇](https://github.com/google/fonts/tree/main/ofl/zcoolxiaowei)、[Instrument Sans](https://github.com/google/fonts/tree/main/ofl/instrumentsans)、[Instrument Serif](https://github.com/google/fonts/tree/main/ofl/instrumentserif)
