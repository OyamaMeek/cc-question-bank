# 完成标准

- `python3 Python/汇总/build.py` 输出 `status: ok`，生成 `Python/期末复习汇总.pdf`。
- 校验：每页 768×576pt；每个题目页的下一页是解析页，题号一致；题目页不含“答案”；114 个作答点齐全无重复；分页脚本没有内容溢出警告。
- `python3 .work/check_keys.py Python/汇总/index.html` 无差异（答案与旧版答案总表一致）。
- 文档中新增代码的输出注释经 Python 3.9 实际运行核对。

## C 语言复习题 PDF

- `python3 C/汇总/check_code.py` 输出 `status: ok`：14 段补全程序与参考程序全部编译通过（clang -std=c99 -Wall），输出与预期一致。
- `python3 C/汇总/build.py` 输出 `status: ok`：97 题平台答案与题库一致；每页 768×576pt；每个题目页的下一页是解析页，题号一致；题目页不含“答案”；1–100 题各出现一次；分页脚本没有溢出警告，书写区不少于 15 行。

## C 语言知识清单与按知识点排序版

- `clang -std=c99 -Wall` 编译运行 `.work/c_bank/knowledge_check.c` 输出 `status: ok`：知识卡片中示例程序的注释结果全部核对。
- `python3 C/汇总/build_review.py` 两份都为 `status: ok`：每页 768×576pt；重点知识页→题目页→解析页依次出现，三页题号一致；题目顺序与知识点顺序一致；重点知识页和题目页不含“答案”；33 个知识点在清单中各出现一次；没有溢出警告和脚本错误。
- `python3 .work/c_bank/compare_bank.py` 输出 `status: ok`：原题序版重新渲染后逐页文字与 `C/程序设计C复习题.pdf` 相同（只渲染到 `.work`，不覆盖原文件）。

## 积分技巧题（一题一页）PDF

- `node Math/Calculus/汇总/check.mjs` 输出 `status: ok`：解析的中间式子和答案与数值积分、数值求导一致。
- `python3 Math/Calculus/汇总/build.py` 输出 `status: ok`：92 页，每页 768×576pt；每题的题目页后紧跟解析页，题号一致；题目页不含解析内容，留白不少于 380px；没有公式过宽和内容溢出；跳转链接目标正确。

## C 语言模拟试卷 PDF

- `python3 C/试卷/模拟卷/verify.py` 两卷都为 `status: ok`：程序类题目的输出只与答案选项一致，编译类选项的通过与否符合答案，填空题补全程序与题目程序一致，编程题样例与多组数据通过；单选答案 A、B、C、D 各 5 个。
- `python3 C/试卷/模拟卷/build.py` 两卷都为 `status: ok`：每页 768×576pt；题目页的下一页是解析页，题号一致；1–38 题各出现一次；没有溢出警告。
