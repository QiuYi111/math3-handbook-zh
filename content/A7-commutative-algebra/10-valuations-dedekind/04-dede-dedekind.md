---
title: Dedekind 整环
---

仿射曲线无奇点时的坐标环与代数整数环具有三个共同性质，我们现在将其作为公理。

::: definition def:dede-dedekind (Dedekind 整环)
**Dedekind 整环**是维数不超过$1$的诺特整闭整环。
:::

::: lean def:dede-dedekind
:::

维度至多为$1$意味着每一个非零素理想都是极大理想。一个域是Dedekind环，其维度为$0$。有些书籍排除域的情况，而第五章在提及这些环时，是以维度为$1$的情形为背景的。我们包含域，以便局部化和平凡情形无需额外说明。当某条陈述需要非零素理想时，我们会明确指出。

::: example ex:dede-dedekind (是 Dedekind 整环与不是 Dedekind 整环的环)
- 每个主理想整环都是 Dedekind 整环。它是诺特环，也是唯一分解整环（A4，@thm:ufd-pid-ufd），所以由@prop:intx-ufd-normal知它整闭。非零素理想由素元生成，因而是极大的（A4，@prop:ufd-pid-irreducible-maximal）。所以$\mathbb{Z}$、$\mathbb{Z}[i]$、$k[x]$和每个 DVR 都是 Dedekind 整环。
- $\mathbb{Z}[\sqrt{-5}]$是 Dedekind 整环，但不是主理想整环。它是$\mathbb{Z}[x]$的商环，所以是诺特环。由@prop:intx-quadratic知它整闭，因为$-5 \equiv 3 \pmod 4$。它在$\mathbb{Z}$上整，所以由@cor:intx-dimension知其维数为$1$。
- $\mathbb{Z}[\sqrt{-3}]$和$k[x^2, x^3]$都是维数为$1$的诺特环，且不整闭。$k[x, y]$是诺特且整闭的，维数至少为$2$。这三个环都不是 Dedekind 整环。
:::

::: proposition prop:dede-local (Dedekind 整环局部是 DVR)
设$A$是诺特整环。则$A$是 Dedekind 整环，当且仅当对$A$的每个非零素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$都是离散赋值环。
:::

::: proof
设$A$是 Dedekind 整环，$\mathfrak{p} \ne 0$是素理想。环$A_{\mathfrak{p}}$是局部整环。由@prop:lclz-noetherian知它是诺特环，由@prop:intx-normal-local知它整闭。由@prop:lclz-height知其维数等于$\mathfrak{p}$的高度，即为$1$，因为$0 \subset \mathfrak{p}$且$\dim A \le 1$。所以由@thm:dede-dvr知它是 DVR。

反过来，设每个这样的$A_{\mathfrak{p}}$都是 DVR。域满足定义，所以设$A$不是域。DVR 的维数为$1$（@sec:dede-dvr）。由@prop:lclz-height，$A$的每个非零素理想高度为$1$，所以$\dim A = 1$。每个极大理想$\mathfrak{m}$都非零，所以$A_{\mathfrak{m}}$是 DVR 且整闭。由@prop:intx-normal-local，$A$整闭。
:::

::: lean prop:dede-local
:::

对于域，条件是空的，两边都成立。对于分式域为$K$的 Dedekind 整环$A$，每个非零素理想$\mathfrak{p}$给出$K$上的离散赋值$v_{\mathfrak{p}}$，其赋值环为$A_{\mathfrak{p}}$（@fig:dede-local）。当$A = \mathbb{Z}$时它是$v_p$；当$A = k[x]$且$\mathfrak{p} = (x - c)$时，它是$c$处的消失阶。第@sec:dede-opening节的指数为$v_P$、$v_Q$和$v_{Q'}$。元素$\alpha \in K$属于$A$，当且仅当对所有非零素理想$\mathfrak{p}$都有$v_{\mathfrak{p}}(\alpha) \ge 0$。事实上，假设对每个极大理想$\mathfrak{m}$都有$\alpha \in A_{\mathfrak{m}}$。那么理想$\{s \in A : s\alpha \in A\}$不属于任何极大理想，所以它包含$1$。

::: figure fig:dede-local {fig=a7-dede-local width=0.95}
Dedekind 整环$\mathbb{Z}[\sqrt{-5}]$的谱。每个实心点是一个极大理想，空心点是素理想$0$。在点$P$、$Q$、$Q'$和$(\sqrt{-5})$上方是局部环及其赋值和一个素元。在$P$、$Q$和$Q'$处，该素元不生成环本身的理想。
:::

## 整数环

新的 Dedekind 整环来自旧 Dedekind 整环的有限域扩张。

::: proposition prop:dede-closure (Dedekind 整环的整闭包)
设 $A$ 是一个 Dedekind 整环，其分式域为 $K$；设 $L/K$ 是一个有限可分扩张，设 $B$ 是 $A$ 在 $L$ 中的整闭包。则 $B$ 是一个 Dedekind 环，其分式域为 $L$，且 $B$ 是 $A$ 的有限生成模。
:::

::: proof
由@thm:intx-finite-closure知，$B$是有限生成$A$-模，且为诺特环。由@lem:intx-denominators知，每个$y \in L$都形如$b/a$，其中$b \in B$且$a \in A$非零，因此$L$是$B$的分式域。$L$中对$B$整的元素，由@prop:intx-tower的第4部分可知也对$A$整，故属于$B$。因此，$B$是整闭的。由@cor:intx-dimension知，$\dim B = \dim A \le 1$。
:::

::: lean prop:dede-closure
:::

对于$A = \mathbb{Z}$，这证明了第五章所预告的结论：每个数域$L$的整数环$\mathcal{O}_L$都是 Dedekind 环。对于$A = k[x]$，它给出了许多曲线的坐标环（@exr:dede-hyperelliptic）。

::: remark rem:dede-inseparable (不可分离的扩张)
证明仅通过@thm:intx-finite-closure使用可分性。对于任意有限扩张$L/K$，若$A$不是域，则选取$b_1, \dots, b_n \in B$生成$L$关于$K$。环$A' = A[b_1, \dots, b_n]$是有限生成的$A$-模。因此它是维数为$1$的诺特整域，其分式域为$L$，而$B$是它的整闭包。根据克鲁尔与阿基齐乌基定理（我们不证明，仅在此备注中使用），诺特整域的维数为$1$时，其整闭包是维数为$1$的诺特环[@swansonhuneke2006，定理4.9.2]。所以$B$是戴德金环。没有可分性条件时，$B$未必是有限生成的$A$-模。
:::

::: check chk:dede-dedekind
1. $\mathbb{Q}$、$\mathbb{Z}[1/6]$、$\mathbb{Z}[\sqrt 5]$、$\mathbb{Z}[\sqrt 6]$和$\mathbb{Z}[x]$中，哪些是 Dedekind 环？
2. 在$\mathbb{Z}[\sqrt{-5}]$中，当$\mathfrak{p} = P$和$\mathfrak{p} = (\sqrt{-5})$时，求$v_{\mathfrak{p}}(10)$。
3. 设$A$是一个戴德金环，$S \subset A$是一个乘法集，且$0 \notin S$。为什么$S^{-1}A$也是戴德金环？
:::
