---
title: 非交换环
---

## 左右

一个环$R$是它自身的左模，其子模是左理想。它也是它自身的右模，其子模是右理想。

::: definition def:flen-left-artinian (左链条件与右链条件)
若$R$作为其自身的左模是诺特模（阿廷模），就称环$R$是*左诺特环*（*左阿廷环*）。若$R$作为其自身的右模是诺特模（阿廷模），就称它是*右诺特环*（*右阿廷环*）。
:::

::: lean def:flen-left-artinian
:::

右$R$-模就是反环$R^{\mathrm{op}}$上的左模（@prop:lmod-right-is-left）。因此@sec:flen-chains也适用于右模，且$R$是右阿廷环当且仅当$R^{\mathrm{op}}$是左阿廷环。对于交换环，左右理想都是理想，两种条件都是 A4 的条件。一般地，两侧可能不同。

## 仅单侧为诺特环的环

设$R$是矩阵环
$$ \begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \qquad (a \in \mathbb{Z},\ b, c \in \mathbb{Q}) , $$
（按通常的加法和乘法）。两个这样的矩阵的乘积的各元素为$aa'$、$ab' + bc'$、$cc'$，因此乘积仍属于$R$。

::: proposition prop:flen-left-not-right (仅右诺特性) {lean="none: the proof needs a description of the one-sided ideals of the triangular ring, a long argument that is not in Lean yet"}
上面的环$R$是右诺特环，不是左诺特环。它既不是左阿廷环，也不是右阿廷环。
:::

::: proof
对于$\mathbb{Q}$的子群$B$，设$L_B$是满足$a = c = 0$和$b \in B$的矩阵的集合。左乘给出
$$ \begin{bmatrix} a & b' \\ 0 & c \end{bmatrix} \begin{bmatrix} 0 & b \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & ab \\ 0 & 0 \end{bmatrix} , $$
且$ab \in B$，因为$a \in \mathbb{Z}$。所以$L_B$是左理想。链$\mathbb{Z} \subset \frac{1}{2}\mathbb{Z} \subset \frac{1}{4}\mathbb{Z} \subset \cdots$给出无限上升的左理想，$\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$给出无限下降的左理想。接下来，满足$a \in 2^k\mathbb{Z}$的矩阵构成右理想$J_k$，因为乘积的左上角元素是$aa'$。链$J_0 \supset J_1 \supset \cdots$没有尽头。

下面证明$R$是右诺特环。设$P$是满足$c = 0$的矩阵构成的右理想，$Q$是满足$a = b = 0$的矩阵构成的右理想。则$R = P \oplus Q$。在$Q$上右乘，就是把$c$与$\mathbb{Q}$中的元素相乘，所以$Q$的子模只有$0$和$Q$。在$P$中，满足$a = 0$的矩阵构成子模$P_0$。$P_0$的子模仍只有$0$和$P_0$。在$P/P_0 \cong \mathbb{Z}$中，右乘就是把$a$与整数相乘，所以子模就是$\mathbb{Z}$的理想。$Q$、$P_0$、$P/P_0$都是诺特模，所以应用@prop:flen-extension两次，得$R$是诺特模。
:::

@fig:flen-left-right展示了两种理想。左理想把$b$看作$\mathbb{Z}$-模$\mathbb{Q}$中的元素，该模有很长的链。右理想把$b$看作$\mathbb{Q}$-模$\mathbb{Q}$中的元素，该模是单模。

::: figure fig:flen-left-right {fig=a6-flen-left-right width=0.9}
设$R$是满足$a \in \mathbb{Z}$和$b, c \in \mathbb{Q}$的上三角矩阵环。左：对$B = \mathbb{Z}, \frac{1}{2}\mathbb{Z}, \frac{1}{4}\mathbb{Z}, \dots$，左理想$L_B$无限上升，因为左因子把$b$乘以整数。右：右理想$P$有链$P \supset P_0 \supset 0$，其中$P/P_0 \cong \mathbb{Z}$是诺特模，$P_0 \cong \mathbb{Q}$是单模，因为右因子把$b$乘以任意有理数。
:::

## 有限维代数

设$k$是域。有限维$k$-代数$A$（在$k$上有限维）是左右诺特环，也是左右阿廷环。事实上，每个左理想或右理想都在标量$\lambda \cdot 1$下封闭，因此是子空间；而子空间的严格链至多有$\dim A + 1$项。这适用于矩阵环$M_n(k)$、上三角$n \times n$矩阵环$T_n(k)$，以及有限群的群代数$k[G]$。由@cor:flen-finitely-generated，这样的代数上的每个有限生成模都是诺特模，也是阿廷模。

同样结论对除环$D$上的$M_n(D)$成立。$M_n(D)$的左理想$L$在左乘标量矩阵$dI$下封闭，所以它是$M_n(D) \cong D^{n^2}$在$D$上的子空间。$D^m$的子空间严格链至多有$m + 1$项，这由下文@prop:flen-vector-space可知。对于右理想，用$D$的右作用。

::: check chk:flen-rings
1. 设$R'$是满足$a, b \in \mathbb{Q}$和$c \in \mathbb{Z}$的上三角矩阵环。找出$R'$的一个类似$L_B$的右理想，并判断$R'$在哪一侧是诺特环。
2. 环$M_2(\mathbb{Z})$是左诺特环吗？是左阿廷环吗？
3. 找出$T_2(k)$中包含矩阵$E_{12}$的左理想。
:::
