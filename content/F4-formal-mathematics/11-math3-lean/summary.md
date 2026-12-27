---
title: 本章小结
---

- math3-lean是一个Lake包，包含每卷一个的库、库`Math3Core`，以及库`Exercises`和`Solutions`。文件`volumes.json`给出了各卷的依赖图，一个文件只能导入其所在卷直接或通过其他卷间接收到的卷。
- 书本关联（@def:m3l-tie）把手册中的标签与命名空间`Math3`中带属性`@[book "label"]`的声明连接起来。该属性检查形式`kind:slug`。正文只写出标签，因此在Lean中重命名不会改变正文。
- `bookexport`把每个关联都写入`book.json`，其中包括名称、文件、行号、陈述、公理、类别和状态。状态为`sorry`、`axiom`、`proved`、`stated`或`defined`。
- `checkaxioms`接受主库的声明，当且仅当`#print axioms`只列出三个标准公理（即@prop:m3l-axioms-check中checkaxioms所接受的条件）。只有`Exercises`中不带标签的占位声明可以使用`sorry`。`checkimports`会对照`volumes.json`检查导入项，另有一个黄金测试检查`bookexport`。
- `scripts/ci.sh`在每个拉取请求上按顺序运行所有检查。主库使用`--wfail`构建，因此任何警告（包括弃用警告）都会中止构建。
- 工具链钉（@def:m3l-toolchain-pin）用于固定 Lean 及其各个包。在 math3-lean 中，它为 `lean-toolchain`，位于 `lakefile.toml` 和 `lake-manifest.json` 中的标签。`EDITION` 固定了 math3-lean 的提交版本，以供手册使用。
- Lean和Mathlib每月发布一次。每次版本更新都有自己的拉取请求，大多数问题是引理重命名造成的：先是弃用的别名，六个月后变成未知名称。修复方法就是使用新名称。
- 带`lean=true`的习题，是`Exercises`中类型为`Prop`的陈述，并带有一个占位声明，以及`Solutions`中的一个证明，它们都由同一个标签连接。
