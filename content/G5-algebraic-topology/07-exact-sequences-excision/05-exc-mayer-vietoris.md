---
title: Mayer-Vietoris 序列
---

第7.1节把$S^2$的一个圈分成两块，分别位于两个球冠中。Mayer-Vietoris 序列把这一想法推广为：对任何两个开集之并的空间，都给出一个正合序列。它是第3章 van Kampen 定理在同调中的类比，也是手工计算同调的常用方法。

## 该序列

::: theorem thm:exc-mayer-vietoris (Mayer-Vietoris 序列) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
1. 设$A, B \subseteq X$是内部覆盖$X$的子空间。设$i \colon A \cap B \to A$、$j \colon A \cap B \to B$、$k \colon A \to X$和$l \colon B \to X$为包含映射。存在同态$\partial \colon H_n(X) \to H_{n-1}(A \cap B)$，使得序列
$$ \cdots \to H_n(A \cap B) \xrightarrow{\Phi} H_n(A) \oplus H_n(B) \xrightarrow{\Psi} H_n(X) \xrightarrow{\partial} H_{n-1}(A \cap B) \to \cdots \to H_0(X) \to 0 $$
是正合的，其中$\Phi(x) = (i_* x, -j_* x)$和$\Psi(y, z) = k_* y + l_* z$。若$A \cap B$非空，约化同调也成立。
2. 设$A, B \subseteq X$，且$X = A \cup B$。假设$A$和$B$分别是开集$U$和$V$的形变收缩核，且$A \cap B$是$U \cap V$的形变收缩核。则第1部分的序列对$A$和$B$是正合的。
:::

::: proof
1. 设$\mathcal{U} = \{ A, B \}$。一个$C^{\mathcal{U}}_n(X)$链是$a + b$，它是$a$中$A$的一个链与$B$中$b$的一个链之和。因此序列
$$ 0 \to C_\bullet(A \cap B) \xrightarrow{x \mapsto (x, -x)} C_\bullet(A) \oplus C_\bullet(B) \xrightarrow{(a, b) \mapsto a + b} C^{\mathcal{U}}_\bullet(X) \to 0 $$
在右端正合。若$a + b = 0$，则$a = -b$既是$A$的链，也是$B$的链，所以它是$A \cap B$的链。因此序列在中间正合，在左端也正合。这些映射与$\partial$可交换。由@thm:exc-long-exact得到长正合序列，且@prop:exc-small-chains把$H^{\mathcal{U}}_n(X)$换成$H_n(X)$。对约化同调，可在$-1$次加入映到$\mathbb{Z}$、$\mathbb{Z} \oplus \mathbb{Z}$和$\mathbb{Z}$的增广映射。这些群的这一行是正合的，同样的论证也适用。
2. 由于$A \cup B$是$X$，$U \cup V$也是，且$U$与$V$的内部覆盖$X$。第1部分给出$U$和$V$的序列。$A$、$B$和$A \cap B$的包含映射都是同伦等价，因此由@thm:shom-homotopy-invariance诱导出同构。它们与$\Phi$和$\Psi$可交换。把序列中的每个群换成$A$、$B$或$A \cap B$的同构群，序列仍然正合。
:::

这是**同调中的 Mayer-Vietoris 序列**。映射$\partial$来自@fig:exc-zigzag的锯齿图。设$z$是$X$的一个圈，细分后写成$z = u + v$，其中$u$在$A$中，$v$在$B$中。则$\partial [z] = [\partial u]$。链$\partial u = -\partial v$位于$A \cap B$中。这就是第7.1节的计算。对$S^n$（$n \ge 1$），取@fig:exc-opening的两个球冠$U = \{ x_{n+1} > -\frac{1}{2} \}$和$V = \{ x_{n+1} < \frac{1}{2} \}$。它们都可缩，且$U \cap V$形变收缩到赤道$S^{n-1}$。因此约化序列给出$\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$，这是@thm:exc-spheres的第二种证明。

第2部分不需要开集，也适用于子复形。若$A$和$B$是 Delta 复形$X$的子复形，且$X = A \cup B$，则它们的单纯链给出证明中的短正合序列，无需细分。因此该序列对单纯同调也成立。取第2部分中的$U$和$V$，并设$\mathcal{U} = \{ U, V \}$。映射$\theta$源于@thm:shom-simplicial-singular，它把$A \cap B$、$A$、$B$和$X$的单纯链分别映入$C_\bullet(U \cap V)$、$C_\bullet(U)$、$C_\bullet(V)$和$C^{\mathcal{U}}_\bullet(X)$。由@thm:exc-long-exact的第2部分，它把单纯链序列映到奇异链序列，并与$\partial$可交换。它在$A \cap B$、$A$和$B$的群上是同构，因此五项引理（@prop:exc-five-lemma）使它在$X$的群上也是同构。所以两个序列相同。

## 由两块拼成的曲面

::: example ex:exc-mv-torus (环面)
记$T^2 = S^1 \times S^1$。设$U$为$T^2$去掉圆$S^1 \times \{ -1 \}$，设$V$为$T^2$去掉$S^1 \times \{ 1 \}$（@fig:exc-mv-torus）。它们各自都是$S^1$与一个开弧的乘积，因此形变收缩到一个圆$S^1 \times \{ y \}$。其群$H_1$由@thm:shom-hurewicz可得为$\mathbb{Z}$。重叠部分$U \cap V$是$S^1$与两条弧的乘积，因此与两个圆$\alpha$和$\beta$同伦等价。这两个圆在$U$中都同伦于核心圆，在$V$中也一样。约化序列为
$$ 0 \to H_2(T^2) \to \mathbb{Z}^2 \xrightarrow{\Phi} \mathbb{Z} \oplus \mathbb{Z} \xrightarrow{\Psi} H_1(T^2) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0 , $$
由于$H_2(U) = H_2(V) = 0$和$\tilde{H}_0(U) = \tilde{H}_0(V) = 0$。取$[\alpha], [\beta]$为基点，并取两个核心圆，则$\Phi(s, t) = (s + t, -(s + t))$。它的核由$(1, -1)$生成，所以$H_2(T^2) \cong \mathbb{Z}$。它的余核是$\mathbb{Z}^2 / \langle (1, -1) \rangle \cong \mathbb{Z}$，且$\tilde{H}_0(U \cap V) \cong \mathbb{Z}$。所以$0 \to \mathbb{Z} \to H_1(T^2) \to \mathbb{Z} \to 0$正合。由于$\mathbb{Z}$是自由的，该序列分裂，且$H_1(T^2) \cong \mathbb{Z}^2$。
:::

::: figure fig:exc-mv-torus {fig=g5-exc-mv-torus width=0.85}
环面可视为两个圆柱体。（a）开圆柱体$U$是环面去掉其内圈后的部分，开圆柱体$V$是环面去掉其外圈后的部分。（b）它们的重叠部分$U \cap V$是两个开放带状区域，即上半部分和下半部分，包含核心圆圈$\alpha$和$\beta$。在每个圆柱体中，$\alpha$和$\beta$都同伦于核心圆圈。
:::

$H_2(T^2)$的生成元映到$[\alpha] - [\beta]$。在锯齿图中，它是$u + v$中的一个$2$圈，其中$u$是$U$的一条链，边界为$\alpha - \beta$。映射$\partial$把圆$z = \{ x \} \times S^1$的类映到生成元。这里$u$是$z$中$U$内的弧，从一条带上的点$p$到另一条带上的点$q$，且$\partial u = q - p$。

::: example ex:exc-mv-klein (克莱因瓶)
将$K$切成两个开莫比乌斯带$U$和$V$（@fig:exc-mv-klein）。每个带都与其核心圆同伦等价（@ex:htpy-mobius）。重叠部分$U \cap V$是以圆$\gamma$为核的开环带。莫比乌斯带的边界圆沿带绕两圈。因此适当选取生成元后，$i_* [\gamma] = 2$在$H_1(U) \cong \mathbb{Z}$中，$j_* [\gamma] = 2$在$H_1(V)$中。现在$\Phi(1) = (2, -2)$是单射，所以$H_2(K) = 0$。它的余核是$\mathbb{Z}^2 / \langle (2, -2) \rangle$。取$\mathbb{Z}^2$的基$(1, -1)$和$(0, 1)$，这个余核是$\mathbb{Z}/2 \oplus \mathbb{Z}$。这里$\tilde{H}_0(U \cap V) = 0$，所以$H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$。
:::

::: figure fig:exc-mv-klein {fig=g5-exc-mv-klein width=0.85}
克莱因瓶可看作两个莫比乌斯带。（a）克莱因瓶的正方形：左右两边直接粘合，上下两边翻转后粘合。关于粘合边的带$U$和关于中间竖直线的带$V$都是莫比乌斯带，因为翻转使它们各自反转。（b）重叠部分是两条竖直条带，翻转把它们粘成一个环带。其核心圆$\gamma$沿每个带的核心绕两圈。
:::

两个结果都与@prop:shom-torus和@prop:shom-klein的 Delta 复形一致，无需矩阵。同样的方法适用于这样的空间$Y$：它由空间$X$沿圆$\varphi$粘上一个$2$维胞腔得到。设$c$为胞腔的中心。取$U$为空间去掉$c$，$V$为开胞腔，如@thm:svk-attach-cell的证明中那样。则$U$形变收缩到$X$，$V$可缩，而$U \cap V$是去掉中心的开圆盘。绕$c$的圆在$U$中同伦于$\varphi$，因此由@thm:shom-hurewicz知它映到$H_1(X)$中的类$[\varphi]$。若$H_2(X) = 0$，约化序列给出
$$ 0 \to H_2(Y) \to \mathbb{Z} \xrightarrow{1 \mapsto [\varphi]} H_1(X) \to H_1(Y) \to 0 . $$ {#eq:exc-two-cell}

## 楔和

设$x_0 \in X$和$y_0 \in Y$是点，且$(X, \{ x_0 \})$和$(Y, \{ y_0 \})$是良对。则$(X \sqcup Y, \{ x_0, y_0 \})$是良对，其商空间为楔和$X \vee Y$（@def:spq-wedge）。由@prop:exc-good-pair-quotient、@prop:exc-pair-sequence以及不交并的链的直和，
$$ \tilde{H}_n(X \vee Y) \cong H_n(X \sqcup Y, \{ x_0, y_0 \}) \cong H_n(X, x_0) \oplus H_n(Y, y_0) \cong \tilde{H}_n(X) \oplus \tilde{H}_n(Y) . $$ {#eq:exc-wedge}
由归纳法，$k$个圆的楔和有$H_1 \cong \mathbb{Z}^k$，且对$n \ge 2$有$H_n = 0$；而维数为$n_1, \dots, n_k$的球的楔和在每个$n_i$次只有一个$\mathbb{Z}$。此同构来自$X$和$Y$到$X \vee Y$的包含映射。

## 亏格为 g 的曲面

由@lem:svk-polygon和@prop:svk-surfaces，曲面$M_g$是由$2 g$个圆组成的 bouquet$X$【X】，它带有一个$2$-胞腔，沿词$w = a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$粘合。由@eq:exc-wedge，$H_1(X)$在字母上自由，并且对$n \ne 1$，$\tilde{H}_n(X) = 0$。类$[\varphi]$是$w$在自由群阿贝尔化中的像，阿贝尔化按带符号的方式计数每个字母。每个字母以每种符号各出现一次，所以$[\varphi] = 0$，而@eq:exc-two-cell给出
$$ H_2(M_g) \cong \mathbb{Z} , \qquad H_1(M_g) \cong \mathbb{Z}^{2 g} . $$
对$N_h$，词是$a_1 a_1 \cdots a_h a_h$，所以$[\varphi] = 2 (a_1 + \cdots + a_h)$，它不为$0$。因此$H_2(N_h) = 0$。以$a_1, \dots, a_{h-1}, a_1 + \cdots + a_h$为$\mathbb{Z}^h$的基，商是
$$ H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
在所有情形下，由序列知对$n \ge 3$有$H_n = 0$。同调区分了$M_g$和$N_h$：$H_2$区分两个族，而$H_1$给出$g$和$h$。这是@prop:svk-surfaces的同调形式，$H_1$的自由部分与第6.7节的贝蒂数一致。

## 四点圆

设$S$为第1.7节的四点圆，开点为$a$和$b$，闭点为$c$和$d$，且$a, b < c, d$。$c$和$d$的最小开集分别是$U_c = \{ a, b, c \}$和$U_d = \{ a, b, d \}$。它们覆盖$S$且都是开集，所以@thm:exc-mayer-vietoris的第1部分适用。在$U_c$中，点$c$是最大元。常值映射到$c$位于恒等映射之上，所以由@lem:htpy-finite-order-homotopy，这两个映射同伦，且$U_c$可缩。对$U_d$同样成立。交叠$U_c \cap U_d = \{ a, b \}$是两个开点，构成一个离散空间。约化序列给出
$$ 0 \to H_1(S) \xrightarrow{\partial} \tilde{H}_0(\{ a, b \}) \cong \mathbb{Z} \to 0 , $$
且对$n \ne 1$有$\tilde{H}_n(S) = 0$。因此$S$的同调与$S^1$相同，正如第1.7节所预言的，尽管没有映射$S \to S^1$是同伦等价。麦科德证明了更多[@mccord1966]。对每个有限的$T_0$空间$X$，存在一个单纯复形$\mathcal{K}_X$，其单纯形是$X$的链，以及一个映射$|\mathcal{K}_X| \to X$，它在所有同伦群和所有同调群上诱导同构。对四点圆，$\mathcal{K}_S$是一个正方形（@exr:htpy-mccord）。

## 用序列计算

这个序列也用来检验计算。设$A$和$B$是有限单纯复形的子复形，且$X = A \cup B$。使用有理系数的单纯链时，所有群都是域$\mathbb{Q}$上的向量空间，而@thm:exc-long-exact的长正合序列是向量空间的正合序列。有限复形的第$n$个群的维数是$c_n - r_n - r_{n+1}$，即@def:shom-betti的贝蒂数$b_n$。记$\varphi_n$为$\Phi$在度$n$处的秩。在三个群处围绕$H_n(X)$和@cor:quo-alternating-sum的正合性给出
$$ b_n(X) = b_n(A) + b_n(B) - \varphi_n + b_{n-1}(A \cap B) - \varphi_{n-1} . $$ {#eq:exc-mv-ranks}
各项$\varphi_n$的交错和抵消，所以$\chi(X) = \chi(A) + \chi(B) - \chi(A \cap B)$。这也可由计数单纯形得到。

::: algorithm alg:exc-subdivide (单纯复形的重心细分)
1. 输入：一个单纯复形$\mathcal{K}$，以面列表给出，每个面是顶点的集合
2. 列出所有面的所有面，不重复；这些是$\operatorname{Sd} \mathcal{K}$的顶点
3. 对每个面$\tau$，列出满足$\dim \sigma_i = i$的面链$\sigma_0 \subset \sigma_1 \subset \cdots \subset \sigma_d = \tau$
4. 将这些链作为$\operatorname{Sd} \mathcal{K}$的面返回
:::

维数为$d$的面有$(d + 1)!$条这样的链，每个对应其顶点的一种顺序。对一个维数为$2$、有$f_0$个顶点、$f_1$条边、$f_2$个三角形的复形，其细分有$f_0 + f_1 + f_2$个顶点、$2 f_1 + 6 f_2$条边、$6 f_2$个三角形。对一个三角形，这就是$7$、$12$和$6$，如@fig:exc-subdivision所示。

::: algorithm alg:exc-mv (梅耶-维托里斯序列的秩)
1. 两个有限的单纯复形 $A$ 和 $B$，以面的列表形式给出
2. 由$X = A \cup B$和$A \cap B$可知，同时位于两个中的面是
3. 由边界矩阵在$\mathbb{Q}$上的秩，计算$A \cap B$、$A$、$B$和$X$的贝蒂数$b_n$
4. 对于每一个$n$，找出$n$-循环空间$A \cap B$在$\mathbb{Q}$上的一个基$z_1, \dots, z_m$。
5. 设$\varphi_n$为向量$(z_i, -z_i)$连同$A$和$B$的边界的秩，减去这些边界的秩
6. 由@eq:exc-mv-ranks预测$b_n(X)$，与第3步比较，并返回所有数值
:::

程序包`examples/G5/mayervietoris`实现了这两个算法。其中函数`Subdivide`给出三角形第二次细分的$25$、$60$和$36$个单纯形。函数`Sequence`将具有$7$个顶点（@fig:cw-triangulation）的环面分成一个顶点的星和其余部分。第6.3节说明$7$个顶点是环面的最少顶点数。程序从这些部分求出贝蒂数$1$、$2$和$1$。

顶点$A$的星是一个分成$6$个三角形的六边形，是一个圆盘。其余部分$B$是环面去掉一个开圆盘，同伦等价于$S^1 \vee S^1$。它们在顶点的链环处相交，链环是一个由$6$条边组成的圈。它的类映到$H_1(B)$中的$0$，因为它是边界词$a b a^{-1} b^{-1}$，所以$\varphi_1 = 0$。

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | 由@eq:exc-mv-ranks得$b_n(X)$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $2$ | $0$ | $0 + 2 - 0 + 1 - 1 = 2$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 0 = 1$ |

::: check chk:exc-mayer-vietoris
1. 用两个开弧覆盖$S^1$，它们在两个弧处相交。约化序列对$H_1(S^1)$给出什么？
2. 射影平面是一个点加上一个$1$-胞腔和一个$2$-胞腔，沿环路$a a$粘合。@eq:exc-two-cell给出什么？
3. $S^1 \vee S^2$的同调是什么？
:::
