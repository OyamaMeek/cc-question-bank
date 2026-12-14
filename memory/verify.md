# 完成标准

- `python3 Python/汇总/build.py` 输出 `status: ok`，生成 `Python/期末复习汇总.pdf`。
- 校验：每页 768×576pt；每个题目页的下一页是解析页，题号一致；题目页不含“答案”；114 个作答点齐全无重复；分页脚本没有内容溢出警告。
- `python3 .work/check_keys.py Python/汇总/index.html` 无差异（答案与旧版答案总表一致）。
- 文档中新增代码的输出注释经 Python 3.9 实际运行核对。
