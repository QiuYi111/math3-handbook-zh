---
title: 本章小结
---

- 证明助手会检查用形式语言写成的证明中的每一步，直到公理为止，并显示还需要证明什么（@def:ide-proof-assistant）。Lean 4 既是证明助手，也是编程语言。elan 安装 Lean 的各个版本，工具链包含`lean`和`lake`，Mathlib 是数学库。
- 安装 VS Code 和“Lean 4”扩展，用`lake new ... math`创建一个项目，运行`lake exe cache get`，然后打开项目文件夹。网页编辑器`live.lean-lang.org`无需安装。
- Lean 文件从顶部开始读。`import`放在最前面。`def`、`theorem`和`example`向文件添加内容；`#check`、`#eval`和`#print`提出问题。符号用反斜杠输入，比如`\N`表示`ℕ`。
- 信息视图显示光标处的目标：变量和假设组成的上下文、小横杠符号`⊢`，以及目标（@def:ide-goal）。每写一行就看一下它。一个点`·`开始证明多个目标中的一个。
- 四种常见错误是：类型不匹配、未知标识符、策略失败和未解决的目标。先修复文件中的第一个错误，并读错误消息里的目标。自动策略失败，既不说明命题是假的，也不说明它是真的。
- `sorry`会被当作任意一个证明接受，并在包含它的声明处给出警告（@def:ide-sorry）。`#print axioms`会为每个依赖于`sorry`的声明列出`sorryAx`，即使没有警告（@prop:ide-sorry-warning）。
- Lake 项目在`lean-toolchain`和`lakefile.toml`中指定版本，`lake-manifest.json`记录确切的提交。`lake build`检查整个项目。Mathlib 中的名称在不同版本间会变化，所以要把版本固定，并有意识地更新。
- 需要帮助时，先用悬停、`#check`、`#help tactic`和`exact?`，再看文档和源代码，然后在 Zulip 聊天中提出一个最小可运行示例。
