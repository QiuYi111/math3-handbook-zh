---
title: 模的扩张
---

## 等价扩张

给定两个模$A$和$C$，我们要求所有包含$A$的副本、商为$C$的模$E$。A3 曾对群提出过同样的问题。对模而言，答案更有规律；本节对$A = C = \mathbb{Z}/p$推出这一答案。

::: definition def:exsq-module-extension (模的扩张)
设$A$和$C$是左$R$-模。$C$由$A$构成的**模的扩张**是一个短正合序列$0 \to A \xrightarrow{f} E \xrightarrow{g} C \to 0$。两个扩张$E$和$E'$都是$C$由$A$构成的，若存在一个同态$\varphi: E \to E'$，满足$\varphi f = f'$和$g' \varphi = g$，使得下图
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & E & \xrightarrow{g} & C & \to & 0 \\ & & \| & & \downarrow{\scriptstyle \varphi} & & \| & & \\ 0 & \to & A & \xrightarrow{f'} & E' & \xrightarrow{g'} & C & \to & 0 \end{array} $$ {#eq:exsq-equivalence}
交换。
:::

::: lean def:exsq-module-extension
:::

由短五引理(@prop:exsq-short-five)，映射$\varphi$是同构，其逆仍是这样的映射。所以等价是一个等价关系：自反，取$\varphi = \mathrm{id}$；对称，取$\varphi^{-1}$；传递由复合得到。*分裂扩张*是$0 \to A \to A \oplus C \to C \to 0$，而一个扩张等价于它当且仅当它分裂，由@thm:modh-split。

等价所要求的比$E \cong E'$更多。这个同构必须在$A$上是恒等映射，并且在$C$上是恒等。我们现在看到，这确实是一个实质性的限制。

## ℤ/p 被 ℤ/p 的扩张

::: proposition prop:exsq-zp-extensions (ℤ/p 被 ℤ/p 的扩张) {lean="none: the classification needs a count of all equivalence classes of extensions, a long case analysis that is not in Lean yet"}
设$p$是素数。作为$\mathbb{Z}$-模，$\mathbb{Z}/p$被$\mathbb{Z}/p$的扩张恰好有$p$个等价类。一类是分裂的，中间模为$\mathbb{Z}/p \oplus \mathbb{Z}/p$。其余$p - 1$类的中间模都是$\mathbb{Z}/p^2$。
:::

::: proof
设$0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/p \to 0$为一个扩张。选取$e \in E$满足$g(e) = 1$。则$g(pe) = p \cdot 1 = 0$，因此$pe \in \ker g = \operatorname{im} f$，且$pe = f(c)$对唯一的$c \in \mathbb{Z}/p$成立，因为$f$是单射。

*这个数$c$不依赖于$e$。* 另一种选择是$e + f(a)$，其中$a \in \mathbb{Z}/p$，并且$p(e + f(a)) = pe + f(pa) = pe$，因为$pa = 0$在$\mathbb{Z}/p$中。

*$E$的每个元素都具有形式$f(a) + je$。* 对$x \in E$，取整数$j$满足$g(x) = j \bmod p$。则$g(x - je) = 0$，所以$x - je = f(a)$，其中$a$。

*等价的扩张有相同的$c$。* 设$\varphi: E \to E'$是一个等价。则$g'(\varphi(e)) = g(e) = 1$，所以$\varphi(e)$是$1$在$E'$中的一个提升，且$p\varphi(e) = \varphi(f(c)) = f'(c)$。所以$c' = c$。

具有相同$c$的扩张是等价的。设$e'$是$1$在$E'$中的一个提升，且满足$pe' = f'(c)$。定义$\varphi(f(a) + je) = f'(a) + je'$。为说明其良定义性，假设$f(a) + je = f(b) + ke$。应用$g$：则得$j \equiv k \pmod p$，记为$k = j + tp$。于是$f(a) = f(b) + tpe = f(b + tc)$，因此$a = b + tc$，且$f'(a) + je' = f'(b) + tf'(c) + je' = f'(b) + tpe' + je' = f'(b) + ke'$。映射$\varphi$是可加的，且$\varphi f = f'$与$g'\varphi = g$由其表达式成立。

*每个$c$都出现。* 对$c = 0$，取分裂扩张，其中$e = (0, 1)$满足$pe = 0$。对$c \neq 0$，取$E = \mathbb{Z}/p^2$，其中$g(x) = x \bmod p$、$f(a) = p c^{-1} a$，这里$c^{-1}$是$c$模$p$的逆元，而$c^{-1}a$按整数理解。这个$f$良定义且为一一对应，其像是$p\mathbb{Z}/p^2 = \ker g$，取$e = 1$便得到$pe = p = f(c)$。

所以这些类与$\mathbb{Z}/p$中的元素$c$一一对应。当$c \neq 0$时，元素$f(c)$的阶为$p$，所以$e$的阶为$p^2$，而$E$的阶为$p^2$。所以$E$是循环群，$E \cong \mathbb{Z}/p^2$。
:::

@fig:exsq-extensions画出了$p = 3$的三个等价类。

::: figure fig:exsq-extensions {fig=a6-exsq-extensions width=0.95}
$\mathbb{Z}/3$被$\mathbb{Z}/3$的扩张的三个等价类。左：$\mathbb{Z}/3 \oplus \mathbb{Z}/3$，分裂扩张。中图和右图：$\mathbb{Z}/9$，其中$f(x) = 3x$，并且$g(1) = 1$或$g(1) = 2$；彩色点位于$1$上方。后两个有相同的中间模，但它们不等价。
:::

::: example ex:exsq-same-middle (同一个中间模，两个等价类)
取$p = 3$和$E = E' = \mathbb{Z}/9$，其中$f(x) = f'(x) = 3x$。令$g(x) = x \bmod 3$和$g'(x) = 2x \bmod 3$。两行都是正合的。在$E$中，$1$的提升是$e = 1$，且$3e = 3 = f(1)$，所以$c = 1$。在$E'$中，$1$的提升是$e' = 2$，因为$g'(2) = 4 \bmod 3 = 1$，且$3e' = 6 = f'(2)$，所以$c' = 2$。这两个扩张不等价，尽管它们的中间模相同。$\mathbb{Z}/9$到$\varphi f = f'$的同构$\varphi$必须固定$3$，所以它是乘以一个单位$u \equiv 1 \pmod 3$。于是$g'\varphi(1) = 2u \bmod 3 = 2$，而$g(1) = 1$。
:::

## Baer 和

$C$被$A$的扩张类构成一个阿贝尔群。Baer 于 1934 年定义了两个扩张的和[@baer1934]。取$E \oplus E' \to C \oplus C$在$C$的对角线上的拉回，再除以$A$的反对角线。零元是分裂类。对$C = A = \mathbb{Z}/p$，Baer 和把不变量相加：$c$的类加$c'$的类等于$c + c'$的类。所以类群是$\mathbb{Z}/p$。A10 将这个群命名为$\operatorname{Ext}^1_R(C, A)$，并由$C$的投射分解计算它。第 3 章给出了该方法的第一步。

::: check chk:exsq-extensions
1. 求扩张$0 \to \mathbb{Z}/5 \xrightarrow{f} \mathbb{Z}/25 \xrightarrow{g} \mathbb{Z}/5 \to 0$的不变量$c$，其中包含$f(x) = 10x$和$g(x) = x \bmod 5$。
2. 扩张$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$都等价吗？共有多少个等价类？
3. 为什么$0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$(其中$f(x) = (x, x)$、$g(x, y) = x + y$)分裂？
:::
