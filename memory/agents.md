# 代理与工具

- 代理：Claude Code（桌面应用 Code 标签页），模型 Claude Opus 5.5。
- PDF 生成：HTML 源文件 + 内嵌 JavaScript 分页，Google Chrome 158 无界面模式 `--print-to-pdf` 输出。
- PDF 检查：Python 3.9 + PyMuPDF（`fitz`），读取页面文本、校验题目页与解析页的正反面关系，写入书签。
- 字体：macOS 自带 Songti SC（正文）、Kaiti SC（解析与老师批注）、PingFang SC（标题）、Menlo（代码）。
- 本地工作目录 `.work/` 存放中间结果，已被 `.gitignore` 排除。
