---
title: 固定版本
---

Lean 和 Mathlib 每个月都在变化。今天能编译的证明，在下一个版本中可能失败；而书中印出的陈述不能对读者变来变去。所以 math3-lean 和本书固定它们所用的版本。

## 三个文件固定版本

math3-lean 的文件`lean-toolchain`只有一行：`leanprover/lean4:v4.36.0`。工具`elan`读取它，并在该文件夹中运行那个版本的 Lean；需要时会先下载该版本 [@elan2026]。在`lakefile.toml`中，`require`块要求使用标签为`v4.36.0`的 Mathlib。Lake 写出的文件`lake-manifest.json`保存了 Mathlib 以及 Mathlib 所需每个包的确切提交。下面是 Mathlib 条目的四行：

```text
   "rev": "fc4f59e577feb1a4956671bc04ac18aaaf8cd842",
   "name": "mathlib",
   "manifestFile": "lake-manifest.json",
   "inputRev": "v4.36.0",
```

手册不构建 Lean。它的文件`EDITION`指定了 math3-lean 的一个提交及其版本，手册的文件夹`lean/`保存了该提交的`book.json`。

```yaml
lean_repo: tamnd/math3-lean
lean_commit: 58fce46914a4e237680aecf00e44d60c7614a55e
lean_tag: v0.2.8
mathlib_tag: v4.36.0
lean_toolchain: leanprover/lean4:v4.36.0
```

::: definition def:m3l-toolchain-pin (工具链固定) {lean="none: a set of version numbers in files, not a Lean object"}
Lean 项目的**工具链固定**是选定一个 Lean 版本和项目所用每个包的一个提交，写在项目文件中。有了它，每次检出项目的同一个提交，都用相同的版本构建。本书某一版的固定，是`EDITION`中 math3-lean 的提交，加上该提交处 math3-lean 的固定。
:::

手册的工具`mhb check`把`EDITION`与`lean/book.json`的字段`commit`、`toolchain`和`mathlib`比对，它们不同就报错。

## 每月升级

Lean 大约每月一次发布：2026 年 10 月 12 日的 v4.35.0，2026 年 11 月 16 日的 v4.36.0，2026 年 12 月 14 日的 v4.37.0 [@leanreleases2026]。Mathlib 为每次发布创建一个同名标签。项目规定，固定版本不能比最新版落后超过两个发布版本。写作时它落后一个发布版本。

每次升级在 math3-lean 中都是一个单独的拉取请求。它改动`lean-toolchain`和`lakefile.toml`中的标签，运行`lake update`写出新的清单，运行`lake exe cache get`获取编译好的 Mathlib，然后运行`scripts/ci.sh`。所有检查通过后，math3-lean 打上新的标签。手册中的第二个拉取请求会更新`EDITION`，复制新的`book.json`，并通过`mhb check`。

## 升级会破坏什么

大多数破坏来自引理改名。Mathlib 重命名一个引理时，会暂时保留旧名作为已弃用别名：另一个名称，指向新名，并带有改名日期 [@mathlibstyle2026]。例如，Mathlib 在 2026 年 7 月 9 日把`Nat.infinite_setOf_prime`改名为`Nat.infinite_setOfPred_prime`：

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

使用旧名称的证明仍然可以编译，但会发出警告。

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead
```

在`--wfail`下，警告会使构建失败，所以弃用问题会在改名后的第一次升级中暴露出来。解决办法是使用新名称。

```lean
example : {p | Nat.Prime p}.Infinite :=
  Nat.infinite_setOfPred_prime
```

Mathlib 的风格指南允许在六个月后删除别名。跳过警告的项目之后会遇到错误：旧名成了未知常量，而错误信息不再给出新名。@fig:m3l-pin-bump展示了三个阶段。这是"两个发布版本"规则的一个原因。

::: figure fig:m3l-pin-bump {fig=f4-m3l-pin-bump width=1.0}
Mathlib 不同版本之间改名的引理。改名之前，旧名就是该引理。改名之后，旧名是已弃用的别名：证明能编译，但会有警告，且`--wfail`会使构建失败。别名删除后，证明失败。青色标出的修复在每个改名后的阶段都有效。
:::

其他破坏较少见：`simp`之类的策略所用的引理集合变了，实例换了位置，或者证明变慢了。

::: check chk:m3l-pin
1. 哪个文件告诉`elan`运行哪个 Lean，哪个文件保存 Mathlib 的提交？
2. 证明使用了一个已被 Mathlib 在 3 月 1 日弃用的引理。Mathlib 从哪一天开始可以删除旧名称？
3. 为什么项目用`--wfail`构建，即使已弃用的名称仍然可用？
:::
