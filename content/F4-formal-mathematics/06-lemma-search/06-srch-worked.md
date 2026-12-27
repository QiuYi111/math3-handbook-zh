---
title: 一次搜索的完整过程
---

本节跟随一个从命题到最终证明的搜索过程，每一步及其结果均按服务器给出的内容呈现。该事实源自N1，@exr:elem-exp-inequalities：对每个实数$x > -1$满足$x \ne 0$，
$$
\ln(1 + x) < x .
$$
@fig:srch-worked把各步骤显示在一行上。

::: figure fig:srch-worked {fig=f4-srch-worked width=1.0}
本节的搜索步骤。前三步都失败了：猜名称、对目标用`exact?`，以及为目标写一个 Loogle 模式。第四步把目标改写成$\ln y < y - 1$的形式，然后`exact?`找到了第 6.1 节的引理。策略`linarith`完成证明。
:::

## 步骤1：猜名字

结论是`Real.log (1 + x) < x`。按照约定，它读作`log`、`one_add`、`lt`和`self`，因为右边是提到左边变量的式子。所以第一个猜测是`Real.log_one_add_lt_self`。

```text
#check Real.log_one_add_lt_self
```

```text
error: Unknown constant `Real.log_one_add_lt_self`
```

## 步骤2：精确吗？

```text
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

## 第 3 步：模式

Loogle 查询`⊢ Real.log (1 + _) < _`在使用其常量的 27 个声明中一个也没找到。更宽松的查询`Real.log (1 + _)`找到了 15 个引理。其中一个是`Real.log_one_add_le_self`，它断言对$x > -1$有$\ln(1 + x) \le x$。但这是弱不等式，而且在该固定版本处，`#check`报告`Unknown constant`：这个引理比固定版本更新，正如第 6.3 节提醒过的。所以三次搜索都没有找到能用于这个目标（按其陈述形式）的引理。

## 第4步：改变目标

第 6.1 节找到了关于$\ln y < y - 1$的引理，两者是同一事实。用$y = 1 + x$代换后，假设$x > -1$和$x \ne 0$变成$y > 0$和$y \ne 1$，结论变成$\ln(1 + x) < (1 + x) - 1 = x$。

那么为什么`exact?`没有找到它？该引理的结论是`Real.log ?y < ?y - 1`。为了让它与`Real.log (1 + x) < x`统一，搜索将`?y`设为`1 + x`，然后`1 + x - 1`必须等于`x`。这两个项作为实数是相等的，但它们不是同一个项，统一不会对实数做代数运算。搜索只能按库中目标的形式找到引理。所以，把目标写成这种形式，并把$y$的条件放在上下文中：

```lean
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < 1 + x - 1 := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  exact?
```

```text
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos h1 h2
```

## 第5步：证明

其余是算术。引理给出$\ln(1 + x) < 1 + x - 1$，而`linarith`将它转化为$\ln(1 + x) < x$。

```lean
theorem F4.log_one_add_lt_self {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) :
    Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  have h3 := Real.log_lt_sub_one_of_pos h1 h2
  linarith
```

两个`have`步证明了该引理的前提，而`linarith`同时完成了这两步。由于所固定的 Mathlib 版本中没有这个定理，它沿用了第1步的名称，位于命名空间`F4`中。

## 这次搜索的启示

算一算代价。三个失败的步骤加起来不到一分钟，而第4步只需要一个想法：作代换$y = 1 + x$。这是常见的情形。库里有事实的简洁形式，这里是$\ln y < y - 1$，而目标的形式经过了代换或代数恒等式的变形。搜索看不穿这种变形，但你能看出来，然后剩下的交给搜索。

N1 从$e^x > 1 + x$出发，通过取两边的对数证明了同一事实。@exr:srch-worked-exp要求你在 Lean 中沿此路径操作，使用`Real.add_one_lt_exp`。

::: check chk:srch-worked
1. 为什么`exact?`在`Real.log (1 + x) < x`上失败，在`Real.log (1 + x) < 1 + x - 1`上却成功了？
2. `linarith`在第5步结束时用什么来关闭目标？
3. Loogle 所用的较新版本 Mathlib 里已有`Real.log_one_add_le_self`。为什么它证明不了本节的目标？
:::
