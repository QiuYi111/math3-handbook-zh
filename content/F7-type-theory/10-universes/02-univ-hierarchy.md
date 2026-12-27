---
title: 层级
---

可以以两种方式构建宇宙的塔，每种方式都可能允许某种类型自行攀爬至塔的更高层级。本节阐述了Coq、Agda和Lean的选择，并说明Lean如何在不启用累积性的情况下将一个类型提升到更高层级。

## 宇宙作为类型与作为代码

在*罗素式*宇宙中，宇宙的项是类型。由$A : \mathrm{Type}$可以直接写出$x : A$，而Π类型的规则是：若在$x : A$下$A : \mathrm{Type}$且$B : \mathrm{Type}$，则$\Pi x{:}A.\,B : \mathrm{Type}$。纯类型系统的类型类型正是这类宇宙，Lean 的宇宙也是如此。

在*塔斯基式*宇宙中，宇宙$V$的项是编码，族$\mathrm{El} : V \to \mathrm{Type}$把每个编码变成它所命名的类型。该宇宙有一个编码$\hat{\mathbb{N}}$，满足$\mathrm{El}\,\hat{\mathbb{N}} = \mathbb{N}$；对每个$a : V$和$b : \mathrm{El}\,a \to V$，都有一个编码$\hat{\Pi}\,a\,b$，满足
$$ \mathrm{El}\,(\hat{\Pi}\,a\,b) = \Pi x{:}\mathrm{El}\,a.\,\mathrm{El}\,(b\,x). $$
马丁-勒夫用这种风格表述了他后来的宇宙。塔斯基式宇宙是一个归纳的类型编码，带有一个递归族$\mathrm{El}$，因此可以在不增加新类型的类型论中构造出来。@sec:univ-girard-paradox用这种风格在 Lean 中表述吉拉德悖论：一个类型$V$，为`Type`的每个类型提供一个编码，就得到`False`。

## 累积宇宙

::: definition def:univ-cumulative (累积宇宙)
一个宇宙的层级结构$U_0 : U_1 : U_2 : \cdots$是**累积型宇宙**层级，如果每个宇宙的类型也是所有在其上方的宇宙的类型：由$\Gamma \vdash A : U_i$和$i \le j$我们可以推导出$\Gamma \vdash A : U_j$。
:::

::: lean def:univ-cumulative
:::

有了累积性，一个项可以有许多类型：从某一层级起，每个宇宙中都有一个。Coq 具有累积宇宙：`Type@{i}`中的一个类型在$i \le j$时也是`Type@{j}`中的一个类型，转换规则变成子类型规则。Lean 不是累积的，Agda 默认也不是。在 Lean 中，每个项在定义相等意义下只有一个类型，所以是`ℕ : Type`而不是`ℕ : Type 1`。

没有累积性的塔需要一种方式将类型提升。Agda 在其标准库中有一个记录类型`Lift`，Lean 有用于类型的`ULift`和用于命题的`PLift`。@fig:univ-cumulative将这两个塔并列放置。

::: figure fig:univ-cumulative {fig=f7-univ-cumulative width=1.0}
两座宇宙之塔。左侧是累积型塔：每个宇宙包含其下方的宇宙，因此在最小的宇宙中画出的`ℕ`，也存在于`Type 1`和`Type 2`中。右侧是Lean的塔：每个类型对应一个宇宙，`ULift.{1} ℕ`是位于`Type 1`中的一个新类型，通过`ULift.up`和`ULift.down`与`ℕ`相连。
:::

## Lean 中的提升

`ULift`是一个具有一个字段的结构。在核心库中的声明如下，名为`MyULift`：

```lean
structure MyULift.{r, s} (α : Type s) : Type (max s r) where
  up ::
  down : α
```

所以`ULift.{r} α`包含`α`的一个项，它的宇宙是`α`的宇宙和层级`r`中较大的那个。`PLift`对每个类型都做同样的事，它使用`PLift : Sort u → Type u`，因此把一个命题变成`Type`中的一个类型。

::: proposition prop:univ-ulift (提升类型)
设`α : Type u`，并设`v`为一个层级。那么`ULift.{v} α : Type (max u v)`，且映射`ULift.up`和`ULift.down`在定义相等意义下互为逆映射：对每个`a : α`有`(ULift.up a).down ≡ a`，对每个`x : ULift.{v} α`有`ULift.up x.down ≡ x`。`PLift`也成立，其中`α : Sort u`，结果在`Type u`中。
:::

::: proof
每个宇宙中可以声明一个结构，以限定每个域的宇宙范围。域`down : α`存在于`Type u`和$u \le \max\,u\,v$中，因此声明的宇宙`Type (max u v)`是有效的。投影`down`是动机`fun _ => α`上的递归器，其情形为`fun a => a`。它的ι规则（@def:indt-recursor）给出`(ULift.up a).down ≡ a`。对于第二个等式，Lean具有结构的η规则：一个结构类型的项`x`在定义上等于其投影应用构造函数的结果，即`ULift.up x.down`。`PLift`的证明相同，使用`PLift.up`和`PLift.down`。
:::

::: lean prop:univ-ulift
:::

Mathlib 将该命题表述为等价关系 `Equiv.ulift` 和 `Equiv.plift`。Lean 要求用户在累积系统本应留空的地方插入 `ULift.up` 和 `ULift.down`。作为交换，每个项的类型都是唯一的，转换检查无需子类型判断。

::: check chk:univ-hierarchy
1. `ULift.{3} Bool`的宇宙是什么？
2. 在`Type`中，`PLift (1 = 1)`是命题还是类型？
:::
