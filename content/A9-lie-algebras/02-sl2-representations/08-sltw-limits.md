---
title: 理论止步之处
---

证明用到了三个事实：$\dim V$有限，$h$有特征向量，且域中没有整数$k \ge 1$等于$0$。

## 特征 3

设$K$是特征为$3$的域。算子@eq:sltw-operators在$K$上有意义，并令次数为$3$的多项式构成$\mathfrak{sl}_2(K)$上的模。公式@eq:sltw-on-monomials成立，其中整数在$K$中理解。阶梯上的两个系数现在为$0$：
$$ f(x^3) = 3x^2y = 0, \qquad e(y^3) = 3xy^2 = 0 . $$
又$e(x^3) = 0$，$f(y^3) = 0$，$h(x^3) = 3x^3 = 0$，$h(y^3) = -3y^3 = 0$。因此这三个算子都消去整个张成空间$T = \langle x^3, y^3 \rangle$，而$T$是维数为$2$（@fig:sltw-char-three）的子模。三次多项式模不是不可约的。

::: figure fig:sltw-char-three {fig=a9-sltw-char-three width=0.95}
特征为 $3$ 的域上次数为 $3$ 的多项式。原来为 $3$ 的系数变为 $0$，因此没有箭头从 $x^3$ 或 $y^3$ 发出。阴影的单项式张成子模 $T$。
:::

指向$T$的箭头仍然存在：$e(x^2y) = x^3$和$f(xy^2) = y^3$。在模$T$的商中，$x^2y$和$xy^2$的类具有对应$f(x^2y) = 2xy^2$和$e(xy^2) = 2x^2y$的$h$-特征值$1$和$-1$。这些系数在$K$中不等于$0$。该商就是自然模$K^2$：将$x^2y$送到$\mathbf{e}_1$，将$xy^2$送到$2\mathbf{e}_2$，并在$K$中使用$2 \cdot 2 = 1$。因此，三次多项式构成一条链，其商依次为$T$和$K^2$。@exr:sltw-char-three表明$T$没有补子模，所以该模不是半单的。

两个证明在此停下。在@prop:sltw-primitive-exists的证明中，数字$\lambda, \lambda + 2, \lambda + 4, \lambda + 6 = \lambda$会重复。在@thm:sltw-classification的证明中，向量$v_i = f^iv_0/i!$对$i \ge 3$没有意义。Go 函数`Generated`求出一个多项式在$\mathbb{F}_p$上生成的子模。在$\mathbb{F}_3$上，$x^3$生成$1$维，而$x^2y$生成$4$维；而在$\mathbb{F}_5$上，多项式$x^3$生成全部$4$维。

## 无限维

再在$\mathbb{C}$上，公式@eq:sltw-action对每个$\lambda \in \mathbb{C}$都有意义，且向量不必终止。

::: proposition prop:sltw-infinite (无穷维不可约模) {lean="none: a construction of modules of infinite dimension in an explicit basis; Mathlib has no such modules"}
设 $\lambda \in \mathbb{C}$，设 $M$ 是复向量空间，以 $v_0, v_1, v_2, \dots$ 为基。令 $v_{-1} = 0$，并让 $e$、$h$、$f$ 的作用由 @eq:sltw-action 给出。则 $M$ 是$\mathfrak{sl}_2$上的模。若 $\lambda$ 不是非负整数（即不是整数 $\ge 0$），则 $M$ 不可约。
:::

::: proof
我们检查$v_i$中的括号。首先，
$$ (ef - fe)v_i = (i + 1)(\lambda - i)v_i - i(\lambda - i + 1)v_i = (\lambda - 2i)v_i = hv_i . $$
这也适用于$i = 0$，因为此时第二项为$0$。向量$ev_i$是$v_{i-1}$对应的$h$特征值更大，差为$2$，因此$(he - eh)v_i = 2ev_i$同样地，$(hf - fh)v_i = -2fv_i$。所以$M$是一个模。

设$\lambda$不是整数$\ge 0$，并设$W \ne 0$是子模。取$w = a_0v_0 + \dots + a_Nv_N \in W$使$a_N \ne 0$。如@eq:sltw-climb中那样，$e^Nw = a_N\lambda(\lambda - 1) \cdots (\lambda - N + 1)v_0$。没有因子为$0$，所以$v_0 \in W$。于是对所有$i$都有$f^iv_0 = i!\, v_i \in W$，且$W = M$。
:::

若$\lambda = m$为整数$\ge 0$，则链断裂。由于$ev_{m+1} = (m - m)v_m = 0$，向量$v_{m+1}, v_{m+2}, \dots$张成一个子模，其商模为$V(m)$。@exr:sltw-verma表明该子模无补模，因此@prop:sltw-complete-reducibility在无限维情形下也失效。第11章将$M$称为Verma模。

## 其他特征为0的域

设$K$为特征为$0$的域，例如$\mathbb{Q}$或$\mathbb{R}$，设$V \ne 0$是$\mathfrak{sl}_2(K)$上的有限维模。将标量扩张到一个包含$K$的代数闭域$\overline{K}$。本章的所有证明在$\overline{K}$代替$\mathbb{C}$时仍然成立。因此，$h$的特征多项式仅有整数根。这些根位于$K$中，所以$h$在$V$中有一个特征向量，且在$K$上证明依然成立，其中@exr:sltw-c-scalar代替了施尔引理。因此，$\mathfrak{sl}_2(\mathbb{R})$具有相同的不可约模$V(m)$，且系数为实数。

这个论证在 $K$ 上的代数中使用了元素 $e$、$h$、$f$。即使一个实李代数在 $\mathbb{C}$ 上成为 $\mathfrak{sl}_2$，它也可能缺少这些元素。由 @prop:lalg-so4、$\mathfrak{so}_3(\mathbb{C}) \cong \mathfrak{sl}_2(\mathbb{C})$。在实代数 $\mathfrak{so}_3(\mathbb{R})$ 中，由 @prop:lalg-so3-cross、$\operatorname{ad} u$ 得到 $u = \hat{\mathbf{u}}$ 的映射是 $w \mapsto \mathbf{u} \times w$ 的 $\mathbb{R}^3$。如果 $\mathbf{u} \times w = \mu w$ 与 $\mu$ 为实数且 $w \ne 0$，则
$$ \mu\, (w \cdot w) = (\mathbf{u} \times w) \cdot w = 0 , $$
所以$\mu = 0$。除$0$外，没有$\operatorname{ad} u$有实特征值。在$\mathbb{R}$上按相同规则@eq:sltw-triple定义的 sl2-三元组$(x, t, y)$中，映射$\operatorname{ad} t$的特征值为$2$。因此$\mathfrak{so}_3(\mathbb{R})$不包含 sl2-三元组，也没有实特征向量的阶梯。伴随模$\mathbb{R}^3$是不可约的：一个包含$w \ne 0$的子模包含$w$和所有$\mathbf{u} \times w$，这些向量填满平面$w^\perp$，因此它是$\mathbb{R}^3$。它只在$\mathbb{C}$上才成为$V(2)$。

::: check chk:sltw-limits
1. 特征为$5$时，次数为$5$的多项式阶梯中，哪些系数是$0$？
2. $M$是@prop:sltw-infinite的不可约模吗，当$\lambda = -2$时？它上面的标量是什么？$c$
3. 在$\mathfrak{so}_3(\mathbb{C})$的模$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}^3$中找一个本原向量，其中$e' = L_1 + iL_2$和$h' = 2iL_3$如@prop:lalg-so4所述。
:::
