---
title: 补充阅读
---

## 历史

Lean 3 中，第6.2节的搜索名为`library_search`。当时 Mathlib 的搜索策略已能打印出找到的结果，这种形式比直接调用更快、更不容易出错，因此可以在编辑器里用找到的结果替代这次调用[@mathlib2020]。在 Lean 4 中，搜索变成了`exact?`和`apply?`，现在已是 Lean 本身的一部分，就在参考文献给出的源文件里[@lean2026librarysearch]。它的索引是一棵判别树，这种结构来自一阶逻辑证明器，能在许多项中找出与给定项匹配的那些项。

Joachim Breitner 开发的 Loogle 把按模式搜索带进了 Mathlib [@breitner2026loogle]。它的名字让人想起 Hoogle，一个按类型搜索 Haskell 语言函数的搜索引擎。LeanSearch [@gao2024leansearch] 是2024年出现的几个文字搜索引擎之一。它们都依赖语言模型在形式化和非形式化命题之间做转换。库`LeanSearchClient`[@gadgil2024leansearchclient]把这些服务接入编辑器，它的更新历史显示这些服务变化有多快：该服务关闭后，它对 Moogle 的支持已于2025年10月移除。

## 后续内容

第七章给出了同时结合多条引理的策略：`simp`、`linarith`、`nlinarith`、`positivity`和`aesop`。借助这些策略，往往完全不必再搜索引理。第九章用本章的搜索方法形式化 A1 的一章内容。第十一章展示 math3-lean 如何陈述并放置 Mathlib 中缺少的引理，第 6.5 节曾在小范围内做过这件事。

## 其他书籍

*Mathematics in Lean* [@avigad2020mil] 从开篇几章起就使用`exact?`和`apply?`，其中的练习很适合用本章的方法来搜索。Mathlib 的文档 [@mathlib2026] 和 Loogle 的网页各自说明了各自的查询写法，形式比第 6.3 节给出的更多。
