---
title: 计算
---

边界公式将每一项计算转化为带符号的前像个数的计数。一种工具完成了大部分工作。设$f \colon S^n \to S^n$，设$g$是$S^n$到$f \circ g = f$的同胚。若$x$是某点的孤立前像，则$g(x)$也是。在$g(x)$附近，映射$f$等于$f \circ g^{-1}$，且$g^{-1}$将$g(x)$处的局部群映射到$x$处的局部群，其局部度为$\deg g^{-1} = \deg g$，由@lem:cell-local-sum可知，因为同胚每个点覆盖一次。所以
$$ \deg f |_{g(x)} = \deg g \cdot \deg f |_{x} . $$ {#eq:cell-symmetric}
换句话说，度为$1$的对称映射会复制局部度，度为$-1$的对称映射则会把它变号。

## 射影空间

由@prop:cw-projective可知，$\mathbb{R}P^n$在每个维数$0 \le k \le n$上有一个胞腔$e_k$，而$e_k$的附着映射是商映射$\varphi \colon S^{k-1} \to \mathbb{R}P^{k-1}$。因此对$0 \le k \le n$有$C^{\mathrm{CW}}_k(\mathbb{R}P^n) = \mathbb{Z}$，并且每个$d_k$都是乘以某个整数。

::: proposition prop:cell-rpn (实射影空间) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
胞腔边界$d_k \colon C^{\mathrm{CW}}_k(\mathbb{R}P^n) \to C^{\mathrm{CW}}_{k-1}(\mathbb{R}P^n)$是乘以$\pm (1 + (-1)^k)$，即$k$为奇数时乘以$0$，$k$为偶数时乘以$\pm 2$。因此
$$ H_k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ or } k = n \text{ odd}, \\ \mathbb{Z}/2 & k \text{ odd}, \ 0 < k < n, \\ 0 & \text{otherwise}. \end{cases} $$
:::

::: proof
当$k = 1$时，$1$-胞腔是位于唯一顶点上的一个环，所以由@thm:cell-boundary-formula的第2部分得$d_1 = 0$。设$k \ge 2$，并设$f = q \circ \varphi \colon S^{k-1} \to \mathbb{R}P^{k-1} / \mathbb{R}P^{k-2} \cong S^{k-1}$。映射$\varphi$把$x$和$-x$映到同一条线，所以对于$S^{k-1}$的对径映射$a$有$f \circ a = f$。开胞腔$e_{k-1}$中的点$y$有两个原像$x$和$-x$，分别位于两个开半球$x_{k-1} > 0$和$x_{k-1} < 0$中。

在开上半球面上，由@prop:cw-projective的证明可知，$\varphi$同胚地映到开胞腔$e_{k-1}$上。并且$q$同胚地映开胞腔到去掉坍缩点的球面上。所以$f$把$x$的邻域同胚地映到$y$的邻域上，且$\deg f |_x = \varepsilon = \pm 1$。由@eq:cell-symmetric和@prop:cell-antipodal的第1部分可知，$\deg f |_{-x} = \deg a \cdot \varepsilon = (-1)^k \varepsilon$。所以由@lem:cell-local-sum和@thm:cell-boundary-formula得$d_k = \deg f = \varepsilon (1 + (-1)^k)$。当$k \ge 3$为奇数时，有更简捷的方法：$d_{k-1} d_k = 0$，且$d_{k-1} = \pm 2$是单射，所以$d_k = 0$。

胞腔复形是
$$ 0 \to \mathbb{Z} \xrightarrow{d_n} \cdots \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
其中当$k$为奇数时$d_k = 0$。当$0 < k < n$为奇数时，$\ker d_k = \mathbb{Z}$且$\operatorname{im} d_{k+1} = 2 \mathbb{Z}$，从而得$\mathbb{Z}/2$。当$0 < k \le n$为偶数时，$\ker d_k = 0$。当$k = n$为奇数时，$\ker d_n = \mathbb{Z}$，且上面没有其他贡献。并且$H_0 = \mathbb{Z}$，因为$d_1 = 0$。由@thm:cell-cellular-singular得到奇异同调群。
:::

@fig:cell-rpn-boundary展示了$k = 2$和$k = 3$的两个原像。当$k = 3$时，$S^2$的对径映射度为$-1$，所以两个半球以相反符号覆盖胞腔$e_2$而相互抵消。当$k = 2$时，$S^1$的对径映射是旋转，圆盘的边界圈沿同一方向绕$\mathbb{R}P^1$两圈。这就是@fig:cw-rp2的字$a a$。

::: figure fig:cell-rpn-boundary {fig=g5-cell-rpn-boundary width=0.9}
从两个半球看$\mathbb{R}P^n$的$k$-胞腔的附着映射。(a) 当$k = 2$时，圆$S^1$的两半沿同一方向各绕$\mathbb{R}P^1$一圈，所以$d_2 = 2$。(b) 当$k = 3$时，$S^2$的两个半球映到$2$-胞腔上，而度为$-1$的对径映射以相反定向使它们相配，所以$d_3 = 1 - 1 = 0$。
:::

所以$\mathbb{R}P^5$的同调群依次是$\mathbb{Z}$、$\mathbb{Z}/2$、$0$、$\mathbb{Z}/2$、$0$、$\mathbb{Z}$，$\mathbb{R}P^4$的同调群依次是$\mathbb{Z}$、$\mathbb{Z}/2$、$0$、$\mathbb{Z}/2$、$0$。最高维同调群$H_n(\mathbb{R}P^n)$在$n$为奇数时是$\mathbb{Z}$，在$n$为偶数时是$0$。第11章把它解释为可定向性：$\mathbb{R}P^n$可定向，当且仅当$n$为奇数。

::: proposition prop:cell-cpn (复射影空间) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
当$k = 0, 2, \ldots, 2n$时，$H_k(\mathbb{C}P^n) \cong \mathbb{Z}$；对所有其他的$k$，$H_k(\mathbb{C}P^n) = 0$。
:::

::: proof
由@prop:cw-projective可知，$\mathbb{C}P^n$在每个偶数维$0, 2, \ldots, 2n$上有一个胞腔，奇数维上没有胞腔。每个$d_k$的一端是零群，所以所有边界都是$0$，从而$H^{\mathrm{CW}}_k = C^{\mathrm{CW}}_k$。再用@thm:cell-cellular-singular。
:::

这个证明没有考察任何附着映射。奇异链不能这么快给出$H_k(\mathbb{C}P^n)$，而且$\mathbb{C}P^2$顶点最少的单纯复形也有$9$个顶点和$36$个四维单纯形。程序包`cellular`构造了这两类复形。

::: algorithm alg:cell-projective (射影空间的细胞复形)
1. 输入：$n \ge 1$，以及域$\mathbb{R}$或$\mathbb{C}$
2. 对$\mathbb{R}$：对$0 \le k \le n$令$c_k = 1$，并对$1 \le k \le n$令$D_k$为$1 \times 1$矩阵$(1 + (-1)^k)$
3. 对$\mathbb{C}$：对偶数$k$令$c_k = 1$（其中$0 \le k \le 2n$），对奇数$k$令$c_k = 0$，并令每个$D_k$为尺寸$c_{k-1} \times c_k$的空矩阵或零矩阵。
4. 用@alg:shom-homology求复形$(c, D)$的同调。
:::

`examples/G5/cellular/cellular.go`中的函数`RPn`和`CPn`按@alg:cell-projective实现，而`Homology`调用第6章的Smith标准形。测试用@prop:cell-rpn和@prop:cell-cpn核对$\mathbb{R}P^3$、$\mathbb{R}P^4$、$\mathbb{R}P^5$和$\mathbb{C}P^3$的同调。这些测试还核对由$\mathbb{R}P^n$和$\mathbb{C}P^n$的胞腔算出的$\chi$对$n \le 10$是否正确。

## 透镜空间

设$L$为@prop:cw-lens的透镜空间，它是$\mathbb{Z}/m$通过映射$g(z) = (\zeta^{r_1} z_1, \ldots, \zeta^{r_n} z_n)$作用在$S^{2n-1} \subseteq \mathbb{C}^n$上的轨道空间，其中$\zeta = e^{2 \pi i / m}$，且每个$r_i$都与$m$互素。它在每个维数$0, 1, \ldots, 2n - 1$上有一个胞腔，而$L(m, r)$是情形$n = 2$、$r_1 = 1$、$r_2 = r$。第$(2k - 2)$-胞腔由轨道$\pi(z)$组成，其中对$j > k$有$z_j = 0$，且$z_k$是实正数。正实数$z_k$在$g$作用下的轨道由$m$条射线组成，因为$r_k$与$m$互素。

所以开$(2k - 1)$-胞腔是$\pi(W)$，其中$W$是$S^{2k-1}$中满足$0 < \arg z_k < 2 \pi / m$的点的集合。$W$中同一轨道的两个点相差$g^j$，其中$j r_k \equiv 0 \pmod m$，因此$g^j$是恒等映射。于是$\pi$把$W$同胚地映到开胞腔上，且$g^0 W, \ldots, g^{m-1} W$两两不交。

第$2k$-胞腔通过轨道映射$\pi \colon S^{2k-1} \to \pi(S^{2k-1})$附着（@prop:cw-lens）。把开$(2k - 1)$-胞腔的补集坍缩掉，记复合映射为$f$。开胞腔中的点$y$有$m$个原像，每个集合$g^j W$中各有一个。由$t \mapsto (e^{2 \pi i t j r_1 / m} z_1, \ldots, e^{2 \pi i t j r_k / m} z_k)$可知，每个映射$g^j$都同伦于恒等映射，所以$\deg g^j = 1$。映射$f$把$W$同胚地映到去掉坍缩点的球面上，所以它在$W$中原像处的局部度是某个$\varepsilon = \pm 1$。由于$f \circ g = f$，@eq:cell-symmetric表明所有$m$个局部度都等于$\varepsilon$。因此当$1 \le k \le n - 1$时$d_{2k} = \pm m$。

奇数边界$d_{2k-1}$为$0$。当$k = 1$时，这是@thm:cell-boundary-formula的第2部分，因为$L$只有一个顶点。当$k \ge 2$时，$d_{2k-2} d_{2k-1} = 0$，且$d_{2k-2} = \pm m$是单射，所以$d_{2k-1} = 0$。@exr:cell-lens通过@prop:cw-lens第3部分的两个半球得到同样的结果。因此，$L$的胞腔复形是
$$ 0 \to \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \cdots \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
并且$H_k(L)$对于$k = 0$和$k = 2n - 1$是$\mathbb{Z}$，对于$k$为奇数的$\mathbb{Z}/m$是带$0 < k < 2n - 1$的，否则为$0$。对于$L(m, r)$，无论$r$为何值，这些都是$\mathbb{Z}$，$\mathbb{Z}/m$，$0$，$\mathbb{Z}$。同调不能区分$L(5, 1)$与$L(5, 2)$，尽管它们甚至没有相同的同伦型。对于$m = 2$，这个列表就是$\mathbb{R}P^{2n-1}$的列表。函数`Lens`仅由$m$和$n$构造这个复形，因为边界不依赖于$r_i$。测试检查$m = 5$、$n = 2$两种情形，覆盖了所有$L(5, r)$，以及$m = 3$、$n = 3$。

## 闭合曲面

设$w$是一个多边形的字（@def:cw-polygon-word），它有$E$个字母，并设$X_w$为其曲面。由@prop:cw-word-surface，$X_w$是一个CW复形，它有$V$个顶点、标号为$E$的边和一个$2$维胞腔。若字母$x$在$w$中出现两次且指数相同，就称它是*扭转*的。这样，当没有字母扭转时，$w$是可定向的。

::: proposition prop:cell-surfaces (闭合曲面) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
设$w$为多边形的一个词，含$E$个字母，其曲面$X_w$有$V$个顶点，设$e$为$2$维胞。

1. $d_2(e) = \sum \pm 2 x$，即对扭字母$x$求和$w$，当$x$以$x \ldots x$形式出现时符号为$+$，当它以$x^{-1} \ldots x^{-1}$形式出现时为$-$。
2. 若$w$可定向，则$H_2(X_w) \cong \mathbb{Z}$，且满足$j_2 [X_w] = e$的类$[X_w]$生成它。另外$H_1(X_w) \cong \mathbb{Z}^{E - V + 1}$。
3. 如果$w$不可定向，则$H_2(X_w) = 0$和$H_1(X_w) \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$。

特别地，$H_*(S^2) = (\mathbb{Z}, 0, \mathbb{Z})$，$H_*(M_g) = (\mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z})$和$H_*(N_h) = (\mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0)$。
:::

::: proof
对第1部分，应用@thm:cell-boundary-formula，并用@sec:cell-cellular的局部度。边$x$内部的一点，在标记为$x$的两侧各有一个原像。在每个原像附近，粘贴映射沿边行进，对字母$x$为正向，对$x^{-1}$为反向。由此得到局部度$+1$和$-1$，所以$x$的系数是这两个指数之和。对以$x \ldots x$形式出现的字母为$2$，对以$x^{-1} \ldots x^{-1}$形式出现的为$-2$，对非扭字母为$0$。

$1$-骨架是连通图，因为多边形的边界是经过所有顶点和边的一条闭路。所以$H_0 \cong \mathbb{Z}$，且$d_1$的秩为$V - 1$。它的核$K$的秩为$E - V + 1$。它是$\mathbb{Z}^E$的直和项，因为$\mathbb{Z}^E / K$嵌入自由阿贝尔群$\mathbb{Z}^V$中。

若$w$可定向，则$d_2 = 0$。所以$H_2 = \ker d_2 = \mathbb{Z} e$，且@thm:cell-cellular-singular的证明中的单射映射$j_2$把生成元映到$e$。另外$H_1 = K \cong \mathbb{Z}^{E - V + 1}$。

若$w$不可定向，令$u = \sum \pm x$为其扭字母之和，符号按第1部分取。则$d_2(e) = 2 u \neq 0$，所以$\ker d_2 = 0$和$H_2 = 0$。因为$d_1(2 u) = 0$，也有$u \in K$。向量$u$有一个分量$\pm 1$，所以$\mathbb{Z}^E / \mathbb{Z} u$是自由的，其子群$K / \mathbb{Z} u$也是自由的。因此$\mathbb{Z} u$是$K$的直和项，其余项为秩$E - V$的自由群，并且$H_1 = K / 2 \mathbb{Z} u \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$。

关于列表，$S^2$是词$a a^{-1}$，其中$V = 2$且$E = 1$；$M_g$和$N_h$则满足$V = 1$（@sec:svk-surfaces），其中$E = 2 g$且$E = h$。
:::

@fig:cell-genus-two展示了$M_2$的八边形。它的八条边依次为$a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$，每个字母正向、反向各出现一次，所以$d_2 = 0$。曲面$M_g$是@sec:svk-surfaces列表中闭的可定向曲面。在每个这样的曲面上，$[M_g]$是$H_2$中我们用来计算度的生成元。

::: figure fig:cell-genus-two {fig=g5-cell-genus-two width=0.9}
亏格为$2$的曲面$M_2$作为CW复形。(a) 词为$a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$的八边形；八个角都是同一个顶点。(b) 胞腔：一个顶点，四条环路$a_1, b_1, a_2, b_2$和一个$2$-胞。每条环路沿每个方向各走一次，所以$d_2 = 0$，且$H_1 \cong \mathbb{Z}^4$。
:::

现在可以兑现@sec:cell-degree的承诺了。设$X = M_g$，并让$c \colon X \to X / X^1$把$1$-骨架坍缩掉。商空间是边界坍缩掉的圆盘，即球面，其生成元由$\iota_2$给出。由@prop:exc-good-pair-quotient和配对序列的自然性，$c_*$是复合
$$ H_2(X) \xrightarrow{j_2} H_2(X, X^1) \cong \tilde{H}_2(X / X^1) , $$
它先把$[X]$映到$e$，再映到生成元。所以$c$的度为$1$。同样，令$1 \le h < g$，并把$M_g$的最后$g - h$个柄夹掉：把环路$a_{h+1}, b_{h+1}, \ldots, a_g, b_g$收缩到顶点。商空间有一个顶点、$2 h$条边和一个$2$-胞，该胞沿$M_h$的词粘上，因此它是$M_h$。商映射把$e$映到$e$，所以这个挤压映射$M_g \to M_h$的度为$1$。

## 球面与环面的乘积

对有限CW复形$X$和$Y$，胞的乘积$e_\alpha \times e_\beta$构成$X \times Y$上CW结构的胞[@hatcher2002，定理A.6]。其特征映射为$D^p \times D^q \cong D^{p+q}$上的$\Phi_\alpha \times \Phi_\beta$。球面$S^n$有胞$e^0$和$e^n$，所以$S^n \times S^m$有四个胞$e^0$，$e^n \times e^0$，$e^0 \times e^m$和$e^n \times e^m$。

对$n, m \ge 1$，$S^n \times S^m$的所有胞腔边界都是$0$。胞$e^n \times e^0$由常值映射粘到顶点上，度为$0$，当$n = 1$时为$d_1 = 0$。对$e^0 \times e^m$同理。顶层胞只能与低一维的胞相交，且仅在$m = 1$或$n = 1$时。设$m = 1$，设$f$为其在$\partial (D^n \times D^1)$上的粘贴映射，再与坍缩到球面$e^n \times e^0$的映射复合。这个开胞中的一点有两个原像$(x, -1)$和$(x, 1)$。边界球面的反射$r(x, t) = (x, -t)$交换它们，度为$-1$，且满足$f \circ r = f$。所以两个局部度按@eq:cell-symmetric相消。因此
$$ H_k(S^n \times S^m) \cong \mathbb{Z}^{\#\{ i : k_i = k \}}, \qquad (k_1, k_2, k_3, k_4) = (0, n, m, n + m) , $$ {#eq:cell-sphere-product}
这是以维数为$k$的胞生成的自由群。例如$S^2 \times S^2$有$\mathbb{Z}$，$0$，$\mathbb{Z}^2$，$0$，$\mathbb{Z}$，而$S^2 \times S^1$是@exr:cell-s2-s1。

$n$-环面$T^n = S^1 \times \cdots \times S^1$对$\{ 1, \ldots, n \}$的每个子集$I$有一个维数为$|I|$的胞$e_I$。胞$e_I$当$i \in I$时可以与$e_{I \setminus i}$相交，坐标$t_i$中的同一反射表明局部度成对相消。所以所有边界都是$0$，并且
$$ H_k(T^n) \cong \mathbb{Z}^{\binom{n}{k}} . $$ {#eq:cell-torus}
这里$C^{\mathrm{CW}}_*(T^n)$是$n$个度为$1$的生成元的外代数，是作为分次群而言；第10章也会求出其乘积。函数`Product`构造乘积的胞，其边界$d(e \times f) = d e \times f + (-1)^{\dim e} e \times d f$，这由[@hatcher2002，第3.B节]证明。测试检查$T^3$，$T^4$，$\mathbb{R}P^2 \times S^1$和$\mathbb{R}P^2 \times \mathbb{R}P^2$。

::: check chk:cell-computations
1. 写出$\mathbb{R}P^6$的细胞复形，并读出其同调群。
2. 克莱因瓶是$N_2$，其词为$a a b b$。求$d_2$和$H_1$，并与@sec:cell-examples的词$a b a b^{-1}$比较。
3. 由@eq:cell-sphere-product和同样的反射论证求$S^3 \times S^1 \times S^1$的同调。
:::
