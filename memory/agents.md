# 代理与工具

- 代理：Claude Code（桌面应用 Code 标签页），模型 Claude Opus 5.5。
- PDF 生成：HTML 源文件 + 内嵌 JavaScript 分页，Google Chrome 158 无界面模式 `--print-to-pdf` 输出（使用 `.work/chrome-profile` 独立配置，避免连到已打开的 Chrome）。
- PDF 检查：Python 3.9 + PyMuPDF（`fitz`），读取页面文本与链接、校验页面尺寸和题目页与解析页的对应关系、写入书签。
- 字体：macOS 自带 Songti SC（正文）、Kaiti SC（解析与老师批注）、PingFang SC（标题与标签）、Menlo（代码）。
- 文字起草：开发记录由 agy（Antigravity CLI）起草，Claude 核对。
- 本地工作目录 `.work/` 存放中间结果，已被 `.gitignore` 排除。
- C 题库程序核对：Apple clang 17（`-std=c99`），`C/汇总/check_code.py` 用标准库 `html.parser` 取出补全后的程序，编译运行并比对输出；中间文件放在 `.work/c_bank/`。
- 截图检查：`python3 .work/render_pages.py <pdf> <目录> <页码…>` 按 144 dpi 渲染 PNG，C 题库的截图与记录放在 `.agent/visual/c/`。
- 桌面应用内置浏览器预览本地 HTML 时不加载相对路径的脚本，排版测量和渲染用 Chrome 无界面模式。
- 本机没有安装 Markdown 解析库，C 题库排版源 `C/汇总/index.html` 为手工整理，答案由 `build.py` 与 `C/程序设计C复习题.md` 的平台答案逐题比对。
- 数学题 PDF：KaTeX（`Math/Calculus/汇总/katex`）由 Node.js 预渲染公式，Chrome 无界面模式输出；`check.mjs` 用数值积分核对解析。积分技巧题的最初排版源在 `HappaNotes/.scratch/integral-tricks`，只读取，不修改。
