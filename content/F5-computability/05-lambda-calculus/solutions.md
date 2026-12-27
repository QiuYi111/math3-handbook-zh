---
title: 答案与解法
---

## 自测

::: answer chk:lcalc-terms
1. $(\lambda x.\, ((x y)\, (\lambda z.\, (z x))))$，仅含自由变量$y$。
2. 前两个在 de Bruijn 形式中都是$\lambda\, \lambda\, 1\, 0$。第三个是$\lambda\, \lambda\, 0\, 1$。
3. 必须先把约束变量$x$改名：$\lambda x'.\, x z x'$。
:::

::: answer chk:lcalc-beta
1. $(\lambda x y.\, y x) a (\lambda z.\, z) \to_\beta (\lambda y.\, y a)(\lambda z.\, z) \to_\beta (\lambda z.\, z) a \to_\beta a$，因此 $3$ 步。
2. $\lambda x.\, x x$和$x (\lambda y.\, y)\, z$。第三个包含可归约项（redex）$(\lambda y.\, y) x$。
:::

::: answer chk:lcalc-church-rosser
1. $M^* = (x x)[z/x] = z z$。这$6$个项在同时收缩所有可归约项时都到达$z z$。
2. 取$a \to b$、$a \to c$和$c \to d$，并以$b$与$d$为正常形式：$a$有两种正常形式$b$和$d$。
:::

::: answer chk:lcalc-numerals
1. $\mathsf{succ}\, c_1 \to_\beta \lambda f x.\, f (c_1 f x) \to_\beta \lambda f x.\, f ((\lambda x'.\, f x') x) \to_\beta \lambda f x.\, f (f x) = c_2$.
2. $\mathsf{iszero}\, c_2 \twoheadrightarrow_\beta (\lambda z.\, \mathsf{false})((\lambda z.\, \mathsf{false})\, \mathsf{true}) \to_\beta \mathsf{false}$，且$\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$。
:::

::: answer chk:lcalc-fixed-points
1. $X = \Theta\, (\lambda x.\, x a)$，因为$\Theta F =_\beta F (\Theta F) =_\beta (\Theta F)\, a$。
2. 正规序得到$\mathsf{Y}\, \mathsf{I} \to_\beta W W \to_\beta \mathsf{I} (W W) \to_\beta W W$，形成一个循环，因此由@thm:lcalc-standardization可知不存在正规形。
:::

::: answer chk:lcalc-equivalence
1. $\lambda x.\, \Omega$：$(\lambda x.\, \Omega)\, c_n$ 的每一个约简要么是它本身，要么是 $\Omega$，而两者都不是正规的。
2. 在$H$的公式中代入$F = \lambda x.\, x$和$G = \lambda x y z.\, \mathsf{succ}\, z$，就定义了加法。
:::

::: answer chk:lcalc-combinators
1. $[x]\, (y x) = \mathsf{S}\, (\mathsf{K} y)\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$，当它应用于$a$时得到$\mathsf{K} y a\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \to y\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \twoheadrightarrow y a$。同样，$[x]\, (x y) = \mathsf{S}\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})\, (\mathsf{K} y)$得到$a y$。
2. $\mathsf{K} a c\, (\mathsf{K} b c) \to a\, (\mathsf{K} b c) \to a b$.
:::

## 练习题

::: solution exr:lcalc-free
$\{x, y, z\}$：末尾的$x$以及正文中的$y$和$z$是自由的。它的一个 α-变体是$(\lambda u.\, u y)(\lambda v.\, v z)\, x$。
:::

::: solution exr:lcalc-first
$(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$，用$2$步。然后$(\lambda y.\, \lambda z.\, z)\, a b \to_\beta (\lambda z.\, z) b \to_\beta b$，用$3$步：$\mathsf{K}\, \mathsf{I}$选取两个参数中的第二个。
:::

::: solution exr:lcalc-add
项为$(\lambda n f x.\, c_2 f (n f x))\, c_3$，然后是$\lambda f x.\, c_2 f (c_3 f x)$、$\lambda f x.\, (\lambda y.\, f (f y)) (c_3 f x)$、$\lambda f x.\, f (f (c_3 f x))$、$\lambda f x.\, f (f ((\lambda y.\, f^3 y) x))$和$c_5$。
:::

::: solution exr:lcalc-and
$\mathsf{and} = \lambda p q.\, p q p$、$\mathsf{or} = \lambda p q.\, p p q$和$\mathsf{not} = \lambda p.\, p\, \mathsf{false}\, \mathsf{true}$。例如$\mathsf{and}\, \mathsf{true}\, q \twoheadrightarrow_\beta \mathsf{true}\, q\, \mathsf{true} \twoheadrightarrow_\beta q$和$\mathsf{and}\, \mathsf{false}\, q \twoheadrightarrow_\beta \mathsf{false}$；其余各行类似。
:::

::: solution exr:lcalc-strategies
正规序一步就能得到$z$。应用序化简$D D \to_\beta D D D \to_\beta D D D D$，每一步多出一个$D$，并且永远不会停止。
:::

::: solution exr:lcalc-exp-zero
1. $\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta c_0 c_m \twoheadrightarrow_\beta \lambda x.\, x$是一个不同于$c_1$的正规形，因此不与它 β-相等。
2. $c_n\, (\mathsf{mult}\, c_m)\, c_1 =_\beta (\mathsf{mult}\, c_m)^n c_1 =_\beta c_{m^n}$由@prop:lcalc-arithmetic得，对$n = 0$也同样成立。
:::

::: solution exr:lcalc-ackermann
1. $\mathsf{ack}\, c_0 =_\beta \mathsf{succ}$，以及$\mathsf{ack}\, c_{m + 1} =_\beta T\, (\mathsf{ack}\, c_m)$。取$g = \mathsf{ack}\, c_m$，得到$T g c_n =_\beta g^{n + 1} c_1$。因此得到$\mathsf{ack}\, c_{m + 1} c_0 =_\beta g c_1$和$\mathsf{ack}\, c_{m + 1} c_{n + 1} =_\beta g\, (\mathsf{ack}\, c_{m + 1} c_n)$，即@def:prec-ackermann中的方程。对$m$进行归纳，内层再对$n$进行归纳，即可得此结论。
2. 原始递归对函数在数上的迭代进行定义。这里$c_m$迭代的是$T$，它是一个作用于函数的映射，属于更强形式的递归。
:::

::: solution exr:lcalc-weak-cr
1. $M \Rightarrow N_1$和$M \Rightarrow N_2$，因此两者都在@thm:lcalc-church-rosser证明的第3步到达$M^*$，并且$\Rightarrow$包含于$\twoheadrightarrow_\beta$。
2. 设$b \to a$、$b \to c$、$c \to b$和$c \to d$。任意一对一步归约的结果都能汇合，但$b$有正规形$a$和$d$。因此，单步归约能汇合并不能推出合流性，@thm:lcalc-church-rosser的证明需要用到并行归约。
:::

::: solution exr:lcalc-eater
$M = \Theta\, \mathsf{K}$。于是$M =_\beta \mathsf{K} M$，所以$M N =_\beta \mathsf{K} M N =_\beta M$。又有$M =_\beta \lambda y.\, M$。如果$M$有正规形$P$，那么$\lambda y.\, P$也会是$M$的正规形，于是由@thm:lcalc-unique-normal-form可得$P = \lambda y.\, P$，而这对大小来说不可能。
:::

::: solution exr:lcalc-bracket-beta
首先对$c$归纳，证明$[x]\, c =_\beta \lambda x.\, c$。$\mathsf{S}\, \mathsf{K}\, \mathsf{K} \twoheadrightarrow_\beta \lambda z.\, \mathsf{K} z (\mathsf{K} z) \twoheadrightarrow_\beta \lambda z.\, z$。$\mathsf{K} c \to_\beta \lambda y.\, c$，当$x$不在$c$中时，它就是$\lambda x.\, c$。以及$\mathsf{S}\, (\lambda x.\, c)(\lambda x.\, d) \twoheadrightarrow_\beta \lambda z.\, c[z/x]\, d[z/x] = \lambda x.\, c d$。然后对$M$归纳，因为$=_\beta$在应用和$\lambda$下保持不变。
:::

::: solution exr:lcalc-undecidable
@prop:lcalc-recursive-definable和@thm:murec-normal-form的证明对程序是一致成立的。因此，有一个程序能把每个寄存器程序$e$转化为一个闭项$F_e$，该闭项 λ-定义$e$的函数。于是$F_e c_x$有正规形，当且仅当$e$在$x$上停机。能判定正规形的程序也就能判定停机问题。
:::

::: solution exr:lcalc-church1941
1. 一步把$(\lambda x.\, P) Q$替换为$P[Q/x]$。由于$x$在$P$和$\operatorname{FV}(P[Q/x]) = (\operatorname{FV}(P) \setminus \{x\}) \cup \operatorname{FV}(Q)$中是自由的，它就是被归约项的自由变量。每个$\lambda$都保留其变量，因此$N$是 λI-项。
2. $c_1$、$\mathsf{succ}$、$\mathsf{add}$和$\mathsf{mult}$是 λI-项。$c_0 = \lambda f x.\, x$和$\mathsf{K}$不是，因为它们舍弃了参数，因此丘奇正整数从$1$开始。
:::

::: solution exr:lcalc-schonfinkel1924
$\mathsf{B} = \mathsf{S}\, (\mathsf{K}\, \mathsf{S})\, \mathsf{K}$：$\mathsf{B} f g x \to \mathsf{K}\, \mathsf{S} f (\mathsf{K} f)\, g x \to \mathsf{S}\, (\mathsf{K} f)\, g x \twoheadrightarrow f (g x)$。以及$\mathsf{C} = \mathsf{S}\, (\mathsf{B}\, \mathsf{B}\, \mathsf{S})\, (\mathsf{K}\, \mathsf{K})$：$\mathsf{C} f x \twoheadrightarrow \mathsf{S} f (\mathsf{K} x)$，以及$\mathsf{S} f (\mathsf{K} x)\, y \to f y (\mathsf{K} x y) \to f y x$。
:::

::: solution exr:lcalc-compute
1. 步骤是 $12$、$45$、$248$、$1\,525$、$10\,384$ 和 $78\,831$。
2. 对于$m = 0, 1, 2, 3$和$n = 0, \dots, 3$，步骤是$6, 6, 6, 6$；$10, 13, 16, 19$；$17, 33, 55, 83$；和$37, 191, 881, 3\,795$，其中$\mathsf{ack}\, c_3 c_3$达到$c_{61}$。
3. $21$个弱步，而$c_2 f x$需要$2$个 β-步。
:::

::: solution exr:lcalc-lean
```lean
def Church.mul (m n : Church α) : Church α := fun f => m (n f)

example : Church.mul (two : Church α) three = fun f x => f (f (f (f (f (f x))))) := rfl

def Church.ofNat : ℕ → Church α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (Church.ofNat n f x)

theorem Church.ofNat_apply (n : ℕ) (f : α → α) (x : α) :
    Church.ofNat n f x = f^[n] x := by
  induction n with
  | zero => rfl
  | succ n ih =>
    show f (Church.ofNat n f x) = f^[n + 1] x
    rw [ih, Function.iterate_succ_apply']

theorem Church.ofNat_add (m n : ℕ) :
    Church.add (Church.ofNat m) (Church.ofNat n) = (Church.ofNat (m + n) : Church α) := by
  funext f x
  show Church.ofNat m f (Church.ofNat n f x) = Church.ofNat (m + n) f x
  simp only [Church.ofNat_apply, Function.iterate_add_apply]
```
:::
