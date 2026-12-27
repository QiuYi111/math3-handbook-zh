---
title: 两个方向上的链
---

本章的环都是交换环，且满足 $1$。所谓环是诺特环，是指其理想的每个上升链都终止（A4，@def:noeth-acc）。由 A4，@thm:noeth-equivalent，这等价于每个非空理想集都有极大元，也等价于每个理想都有限生成。所谓环是阿廷环，是指其理想的每个下降链都终止（A4，@def:noeth-artinian）。

阿廷条件还有第二种形式，即极小条件：每个非空理想集都有极小元。A4 中证明从 1 到 2 的一步（@thm:noeth-equivalent）把每个包含关系反向，便得到其中一个方向。反过来，下降链各项组成的集合有极小元 $I_n$，链在 $n$ 处终止。下面我们不加说明地使用这两种形式，对模也一样。

为什么 $\mathbb{Z}$ 中的上升链会终止？理想形如 $(a)$，其中 $a \ge 0$，而 $(a) \subsetneq (b)$ 意味着 $b$ 整除 $a$，且当 $a \neq 0$ 时 $b < a$。所以，从 $(a) \neq 0$ 开始的严格上升链，其步数至多为 $a$ 的素因子个数（按重数计）。从 $(0)$ 开始的链第一步就到达非零理想。下降链则不同，因为对每个 $n$ 都有 $(2^n) \supsetneq (2^{n + 1})$。所以 $\mathbb{Z}$ 是诺特环但不是阿廷环，$k[x]$ 也是，其链为 $(x) \supsetneq (x^2) \supsetneq \cdots$。

在 $\mathbb{Z}/12$ 中，理想是 $(d)$，其中 $d$ 取遍 $12$ 的六个因子；$(d) \subseteq (e)$ 当且仅当 $e \mid d$。有限环只有有限多个理想，所以满足两条链条件。@fig:nart-lattice-z12 画出了这六个理想。每条极大链的长度都是 $3$，例如
$$ (0) \subsetneq (4) \subsetneq (2) \subsetneq (1) , $$ {#eq:nart-chain-z12}
这样的链共有三条。数 $3$ 计数 $12 = 2 \cdot 2 \cdot 3$ 的素因子个数。用 A6 的语言说，它是 $\mathbb{Z}/12$ 作为自身模的长度（A6，@def:flen-length）。@sec:nart-akizuki 表明，每个阿廷环在这种意义下都有有限长度。

::: figure fig:nart-lattice-z12 {fig=a7-nart-lattice-z12 width=0.5}
$\mathbb{Z}/12$的理想，较大的理想位于上方。两个极大理想$(2)$和$(3)$已填满。从$(0)$到$(1)$的每条路径都有三步。
:::

可数多个变量的多项式环 $k[x_1, x_2, \dots]$ 两条链条件都不满足。链 $(x_1) \subsetneq (x_1, x_2) \subsetneq (x_1, x_2, x_3) \subsetneq \cdots$ 无限上升。链 $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ 无限下降。在商环 $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ 中只有一个素理想。但链 $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ 仍无限上升，$(x_1, x_2, \dots) \supsetneq (x_2, x_3, \dots) \supsetneq \cdots$ 仍无限下降。它会在 @sec:nart-noetherian 和 @sec:nart-artinian 中再次出现，作为警示。

::: example ex:nart-four (四个测试环)
1. $\mathbb{Z}$ 和 $k[x]$：是诺特环，但不是阿廷环，维数为 $1$。
2. $\mathbb{Z}/12$、$k[x]/(x^n)$ 以及每个有限环：既是诺特环又是阿廷环，维数为 $0$。
3. $k[x_1, x_2, \dots]$：两者都不是，维数无穷。
4. $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$：两者都不是，维数为 $0$。
:::

这个列表中的规律是 @sec:nart-akizuki 定理：阿廷环就是维数为 $0$ 的诺特环。环 4 表明，维数为 $0$ 但没有诺特条件是不够的。

::: check chk:nart-opening
1. 找出一个严格递增的理想链，该链属于$\mathbb{Z}$，长度为$6$，且从$(360)$开始，并证明不存在更长的链。
2. $\mathbb{Q}$是阿廷环吗？$\mathbb{Z}_{(p)}$是吗？
3. 为什么链 $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ 和 $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ 不终止？
:::
