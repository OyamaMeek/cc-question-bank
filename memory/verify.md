# 完成标准

- `python3 Python/汇总/build.py` 输出 `status: ok`，生成 `Python/期末复习汇总.pdf`。
- 校验：每页 768×576pt；每个题目页的下一页是解析页，题号一致；题目页不含“答案”；114 个作答点齐全无重复；分页脚本没有内容溢出警告。
- `python3 .work/check_keys.py Python/汇总/index.html` 无差异（答案与旧版答案总表一致）。
- 文档中新增代码的输出注释经 Python 3.9 实际运行核对。

## C 语言复习题 PDF

- `python3 C/汇总/check_code.py` 输出 `status: ok`：14 段补全程序与参考程序全部编译通过（clang -std=c99 -Wall），输出与预期一致。
- `python3 C/汇总/build.py` 输出 `status: ok`：97 题平台答案与题库一致；每页 768×576pt；每个题目页的下一页是解析页，题号一致；题目页不含“答案”；1–100 题各出现一次；分页脚本没有溢出警告，书写区不少于 15 行。
