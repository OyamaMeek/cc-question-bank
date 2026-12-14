# 代理与工具

- 代理：Claude Code（桌面应用 Code 标签页），模型 Claude Opus 5.5。
- PDF 生成：HTML 源文件 + 内嵌 JavaScript 分页，Google Chrome 158 无界面模式 `--print-to-pdf` 输出（使用 `.work/chrome-profile` 独立配置，避免连到已打开的 Chrome）。
- PDF 检查：Python 3.9 + PyMuPDF（`fitz`），读取页面文本与链接、校验页面尺寸和题目页与解析页的对应关系、写入书签。
- 字体：macOS 自带 Songti SC（正文）、Kaiti SC（解析与老师批注）、PingFang SC（标题与标签）、Menlo（代码）。
- 文字起草：开发记录由 agy（Antigravity CLI）起草，Claude 核对。
- 本地工作目录 `.work/` 存放中间结果，已被 `.gitignore` 排除。
