---
title: 答案与解法
---

## 自我检测

::: answer chk:dynk-opening
1. 行是$(2, -1, 0)$、$(-1, 2, -2)$和$(0, -1, 2)$。箭头从$2$指向$3$，所以$\alpha_3$较短。
2. $B_6$和$C_6$有$6 \cdot 13 = 78$，而$E_6$有$78$。方程$n(n + 2) = 78$没有整数解，$n(2n - 1) = 78$也没有整数解。
3. $A_1$有$2$个根，$A_3$有$12$个，$B_3$和$C_3$各有$18$个。$A_5$有$30$个根，$D_5$有$40$个，$B_5$和$C_5$各有$50$个，$E_7$有$126$个。
:::

::: answer chk:dynk-cartan-matrix
1. 行是$(2, -1, 0)$、$(-1, 2, -1)$和$(0, -2, 2)$。行列式是$2 \cdot (4 - 2) - (-1)(-2 - 0) = 4 - 2 = 2$。
2. 高度$2$：$r = 0$和$\langle\alpha_1, \alpha_2\rangle = -2$，所以$\alpha_1 + \alpha_2$是根。$\alpha_1$沿$\alpha_2$的根弦给出$q = 2$，所以$\alpha_1 + 2\alpha_2$是高度为$3$的根，而$\alpha_1 + 3\alpha_2$不是。$\alpha_2$沿$\alpha_1$的根弦给出$q = 1$，所以$2\alpha_1 + \alpha_2$不是根。对于$\beta = \alpha_1 + 2\alpha_2$和$\alpha_1$，有$\langle\beta, \alpha_1\rangle = 2 - 2 = 0$和$r = 0$，因为$2\alpha_2$不是根。所以$q = 0$。正根是$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$。
3. 不对。三列的和为$0$，所以行列式为$0$。科克斯特图会是一个三角形。
:::

::: answer chk:dynk-diagrams
1. 对于$B_2$，有两条带箭头的线从$1$指向$2$，因为$\varepsilon_2$较短。对于$C_2$，箭头从$2$指向$1$，因为$2\varepsilon_2$较长。两个顶点的交换是同构，因此这两个图相同。
2. 由@exr:rsys-dual可知，余根$\alpha_i^\vee$构成$\Phi^\vee$的一个基。对偶根之间的配对为$\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$。因此矩阵转置，边不变，每个箭头都反向。
3. 由@prop:dynk-connected可知，图是连通的。先取一个顶点，再逐个加入其他顶点，每个新顶点都与前面某个顶点相连。这$n - 1$步每一步都至少产生一对新的相连顶点。
:::

::: answer chk:dynk-admissible
1. 二。依规则4，没有其他边连接$u$或$v$，且该图是连通的。
2. 设图有$m$个组件，包含$n_1, \dots, n_m$个元素。根据规则1和规则2，组件$k$至多有$n_k - 1$个连接对。因此，图中至多有$n - m$个连接对。如果存在$n - 1$个连接对，则$m = 1$。
3. 选一条双边和一个分支点，使它们之间的路径尽可能短。这条路径上的边都是单边。把这条路径收缩成一个顶点。在这个顶点处，有双边的那两条边，还有来自分支点的至少两条边。所以至少有四条边，与规则4矛盾。如果双边就在分支点本身，那么一开始就至少有四条边从此处出发。
:::

::: answer chk:dynk-classification-diagrams
1. 由$p + q + r = 9$和$r = 2$可得$(5, 2, 2)$和$(4, 3, 2)$。它们分别是$D_7$和$E_7$。
2. 这里$p = 2$，且$q = 3$，所以$(p - 1)(q - 1) = 2$。在@thm:dynk-diagrams证明的第3步中，这个数必须小于$2$。
3. 矩阵由中间顶点的编号决定，因为所有边都是单边。所以共有$4$个矩阵。这等于$4!/6$，其中$6$是图的自同构数。
:::

::: answer chk:dynk-construction
1. 有$24$个正根，维数为$4 + 48 = 52$。
2. 最高根是 $\varepsilon_1 + \varepsilon_2$。与它正交的根是 $\pm(\varepsilon_1 - \varepsilon_2)$ 和 $\pm\varepsilon_3$。它们构成 $A_1 \times A_1$。
3. $\beta$的高度是$(\gamma, \beta)$。对于短根，最大值是$8$，出现在$\varepsilon_1$，因为半整数向量最多给出$\tfrac12(8 + 3 + 2 + 1) = 7$。因此，该根是$\varepsilon_1 = \alpha_1 + 2\alpha_2 + 3\alpha_3 + 2\alpha_4$。
:::

::: answer chk:dynk-isomorphism
1. 这里$c_{12} = -1$且$c_{21} = -3$。因此$(\operatorname{ad} e_1)^4(e_2) = 0$且$(\operatorname{ad} e_2)^2(e_1) = 0$，对$f_1$和$f_2$同理。
2. 映射$\varphi(\beta) = -\beta$是从$\Phi$到$\Phi$的同构。把@thm:dynk-isomorphism用于$L' = L$=$H' = H$，并把这个$\varphi$也一并代入。
3. 对于$i = 1$和$j = 2$，错误的指数是$1 - c_{12} = 2$。这样会得到$[e_1, [e_1, e_2]] = 0$，但这个元素是$2E_{13}$。含$i = 1$和$j = 2$的$f_i$的关系也以同样方式不成立。
:::

::: answer chk:dynk-classification
1. $\mathfrak{so}_9$和$\mathfrak{sp}_8$，因为$4 \cdot 9 = 36$。秩为$4$的其他代数的维数是$24$、$28$和$52$。求根系并数短根：在$B_4$中有$8$个短根，在$C_4$中有$24$个短根。
2. 第一步：在$\mathbb{R}$上，环面子代数中的元素，其$\operatorname{ad}$在$\mathbb{C}$上可对角化，但特征值不一定是实数。因此在$\mathbb{R}$上可能没有根空间分解。例如，$\mathfrak{so}_3(\mathbb{R})$中不存在$\operatorname{ad}$在$\mathbb{R}$上可对角化的非零元素。它不与$\mathfrak{sl}_2(\mathbb{R})$同构，但在$\mathbb{C}$上两者都变成$\mathfrak{sl}_2$。
3. 维数不超过$11$的单代数，其维数为$3$、$8$和$10$。唯一等于$11$的和是$8 + 3$。所以唯一的代数是$\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$。
:::

::: answer chk:dynk-ade
1. $12$，即$D_4$的正根个数。
2. $q(d) = 4 + 4 - 8 = 0$。这小于$1$，所以具有这个维数向量的表示类有无穷多个。这个图是带四条边的顶点，不在列表中。
3. 设 $\beta_1 = \tfrac12(\alpha_1 + \alpha_3)$ 和 $\beta_2 = \alpha_2$。则 $(\beta_1, \beta_1) = 1$、$(\beta_2, \beta_2) = 2$和$(\beta_1, \beta_2) = -1$。这个矩阵的两行是$(2, -1)$和$(-2, 2)$，这就是$C_2$。
:::

## 练习题

::: solution exr:dynk-b3-c3
各基的取法是：$B_3$的基先是$\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3$，然后是$\varepsilon_3$；$C_3$的基是$2\varepsilon_3$。
$$ B_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -2 \\ 0 & -1 & 2 \end{pmatrix}, \qquad C_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -2 & 2 \end{pmatrix} . $$
两者互为转置。$\varepsilon_i \pm \varepsilon_j$的对偶根是它自身，$\varepsilon_3$的对偶根是$2\varepsilon_3$。所以$B_3$的基的对偶根是$C_3$的基。由$\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$可得转置矩阵。
:::

::: solution exr:dynk-det-an
对于$n = 1$，行列式是$2$，对于$n = 2$它为$4 - 1 = 3$。对于较大的$n$，使用不改变行列式的初等行变换。将$\tfrac12$倍的第$1$行加到第$2$行。第$2$行的对角元素$2$变为$2 - \tfrac12 = \tfrac32$，它前面的元素变为$0$。将$\tfrac23$倍的新第$2$行加到第$3$行，其对角元素变为$2 - \tfrac23 = \tfrac43$。将$\tfrac34$倍的新第$3$行加到第$4$行，得到$2 - \tfrac34 = \tfrac54$。矩阵现在是上三角矩阵。因此行列式分别为$2$、$2 \cdot \tfrac32 = 3$、$3 \cdot \tfrac43 = 4$和$4 \cdot \tfrac54 = 5$。它们在每种情况下都是$n + 1$。
:::

::: solution exr:dynk-rank-two-dim
单代数的根系是不可约的。由@thm:rsys-rank-two，秩为$2$的不可约根系是$A_2$、$B_2$和$G_2$，分别有$6$、$8$和$12$个根。维数是$2$加上根的个数，所以是$8$、$10$或$14$。这三种都出现，分别对应$\mathfrak{sl}_3$、$\mathfrak{so}_5$和$\mathfrak{g}_2$。半单但不单的代数的根系是$A_1 \times A_1$，有$4$个根。它是$\mathfrak{sl}_2 \oplus \mathfrak{sl}_2$，维数为$6$。
:::

::: solution exr:dynk-delete
图是链$1, 3, 4, 5, 6, 7, 8$，其中顶点$2$与$4$相连。

| 删除的顶点 | 连通分量 | 类型 |
| --- | --- | --- |
| $1$ | $\{2, \dots, 8\}$ | $D_7$ |
| $2$ | $\{1, 3, 4, 5, 6, 7, 8\}$ | $A_7$ |
| $3$ | $\{1\}$, $\{2, 4, 5, 6, 7, 8\}$ | $A_1$, $A_6$ |
| $4$ | $\{1, 3\}$, $\{2\}$, $\{5, 6, 7, 8\}$ | $A_2$, $A_1$, $A_4$ |
| $5$ | $\{1, 2, 3, 4\}$, $\{6, 7, 8\}$ | $A_4$, $A_3$ |
| $6$ | $\{1, 2, 3, 4, 5\}$, $\{7, 8\}$ | $D_5$, $A_2$ |
| $7$ | $\{1, \dots, 6\}$, $\{8\}$ | $E_6$, $A_1$ |
| $8$ | $\{1, \dots, 7\}$ | $E_7$ |
:::

::: solution exr:dynk-connected
1. 图是连通的。所以我们可以把简单根排序为$\beta_1, \dots, \beta_n$，使每个$\beta_k$（$k \geq 2$）都与前面的某个根相连。我们用归纳法证明$\sigma_k = \beta_1 + \dots + \beta_k$是根。当$k = 1$时成立。若$\sigma_k$是根，则$(\sigma_k, \beta_{k+1})$是若干$\leq 0$的数之和，其中至少一个是负数。由于简单根线性无关，另有$\beta_{k+1} \neq \pm\sigma_k$。所以由@cor:rsys-difference，$\sigma_{k+1} = \sigma_k + \beta_{k+1}$是根。这就证明了$k = n$的情形。

2. 假设$\Phi$是两个非空集$\Phi_1$和$\Phi_2$的并，这两个集合彼此正交。每个简单根都在其中一个集合里。两个集合都含简单根：若$\Phi_2$不含任何简单根，则它的元素与$E$的基正交。把根$\sigma = \alpha_1 + \dots + \alpha_n$写成$\sigma_1 + \sigma_2$，其中$\sigma_k$是$\Phi_k$中简单根的和。由(B1)，两者都非零。可设$\sigma \in \Phi_1$。则$\sigma$与$\Phi_2$正交，所以$0 = (\sigma, \sigma_2) = (\sigma_2, \sigma_2) > 0$，矛盾。

3. 设 $\Delta = \Delta_1 \cup \Delta_2$ 为两部分，它们正交。我们断言每一个正根都是 $\Delta_1$ 的线性组合或 $\Delta_2$ 的线性组合。否则，对 @prop:rsys-add-simple 第二部分中不属于这两类的某个正根，取其部分和。第一个部分和是一个简单根。因此，在某个步骤上，我们从一个根 $\beta$（是某一部分的组合，比如 $\Delta_1$）变为一个根 $\beta + \alpha$，其包含 $\alpha \in \Delta_2$。在沿 $\alpha$ 的 $\beta$ 序列中，由于 $\beta - \alpha$ 的系数具有正负号，故有 $r = 0$，也有 $\langle\beta, \alpha\rangle = 0$。因此由 @prop:rsys-strings 得到 $q = r - 0 = 0$，而 $\beta + \alpha$ 不是根。这产生矛盾。因此，$\Phi$ 是 $\Delta_1$ 的张成空间中的根与 $\Delta_2$ 的张成空间中的根的并集。这两个集合均非空且正交，且 $\Phi$ 是可约的。
:::

::: solution exr:dynk-rules
1. 设这个环有$k$个顶点。它至少有$k$对相连的顶点，每一对都满足$2(u, u') \leq -1$。所以$(x, x) \leq k - k = 0$。但$x \neq 0$，因为$U$线性无关。所以不存在环。

2. 两个顶点$v_i$和$v_j$，若$j > i + 1$，则不相连，因为不存在环。所以$v = \sum v_i$的值为$(v, v) = k - (k - 1) = 1$。由第1部分，每个$u_j$也只与链中一个顶点相连，所以$(v, u_j) = -\sqrt{m_j}/2$。我们得到
$$ (x, x) = 4(v, v) + 4\sum_j \sqrt{m_j}\,(v, u_j) + \Bigl(\sum_j \sqrt{m_j}\,u_j, \sum_j \sqrt{m_j}\,u_j\Bigr) . $$
第一项是$4$，第二项是$-2\sum m_j$。两个不同的$u_j$连到链上时，彼此不相连，否则会形成环。所以最后一项是$\sum m_j$。合起来是$(x, x) = 4 - \sum m_j$。由于$x \neq 0$，这个值是正的，且$\sum m_j \leq 3$。

3. 对于$k = 1$，链只有一个顶点，$\sum m_j$是该顶点处的边数。这是规则4。在@thm:dynk-diagrams证明的第2步中，有两个特殊位置，以及一条连接它们的单边链。链的每一端至少伸出两条边，或者链只有一个顶点时，该顶点处至少伸出四条边。所以$\sum m_j \geq 4$，第2部分由此得出矛盾，不需要新的合法集。
:::

::: solution exr:dynk-highest-g2
我们有$\langle\alpha_1, \alpha_2\rangle = -1$和$\langle\alpha_2, \alpha_1\rangle = -3$。根串$\alpha_2$沿$\alpha_1$的方向有$r = 0$和$q = 3$。所以$\alpha_1 + \alpha_2$、$2\alpha_1 + \alpha_2$和$3\alpha_1 + \alpha_2$都是根。设$\beta = 3\alpha_1 + \alpha_2$。则$\langle\beta, \alpha_2\rangle = -3 + 2 = -1$，而$\beta - \alpha_2 = 3\alpha_1$不是根。所以$q = 1$，且$\theta = 3\alpha_1 + 2\alpha_2$也是根。

现在检验$\theta$。我们有$\langle\theta, \alpha_1\rangle = 6 - 6 = 0$，而$\theta - \alpha_1 = 2(\alpha_1 + \alpha_2)$不是根。所以$r = q = 0$，且$\theta + \alpha_1$不是根。我们有$\langle\theta, \alpha_2\rangle = -3 + 4 = 1$。这里$\theta - \alpha_2$是根，$\theta - 2\alpha_2$不是，所以$r = 1$和$q = 0$。所以$\theta + \alpha_2$不是根。由@prop:dynk-highest，$\theta$是最高根。

共有$12$个根，所以正根是$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$、$2\alpha_1 + \alpha_2$、$3\alpha_1 + \alpha_2$和$\theta$。取$(\alpha_1, \alpha_1) = 2$、$(\alpha_2, \alpha_2) = 6$和$(\alpha_1, \alpha_2) = -3$。则$a\alpha_1 + b\alpha_2$的平方长度是$2a^2 - 6ab + 6b^2$。这对$\alpha_1$、$\alpha_1 + \alpha_2$和$2\alpha_1 + \alpha_2$等于$2$，对其余三个等于$6$。所以$2\alpha_1 + \alpha_2$是最高短根。
:::

::: solution exr:dynk-so6
1. $\Lambda^4V$由$e_1 \wedge e_2 \wedge e_3 \wedge e_4$张成，因此$B$有定义，且是双线性的。我们有$(v \wedge w) \wedge (v' \wedge w') = (v' \wedge w') \wedge (v \wedge w)$，因为把两个向量移过另两个向量，共换位四次。所以$B$是对称的。在基$e_i \wedge e_j$（$i < j$）下，每个向量与对应另外两个指标的那个向量有$B = \pm1$，与其余所有向量有$B = 0$。所以$B$是非退化的。

2. 矩阵$x$通过四个因子之和作用于$\Lambda^4V$，这就是乘以$\operatorname{tr}(x) = 0$。这个作用满足乘积法则，所以$x\omega \wedge \omega' + \omega \wedge x\omega' = x(\omega \wedge \omega') = 0$。

3. 由第2部分可知，该作用给出一个同态，从$\mathfrak{sl}_4$到满足第2部分方程的线性映射构成的代数$\mathfrak{so}(\Lambda^2V, B)$。它的核是一个理想。核不是$\mathfrak{sl}_4$的全部，因为$E_{12}(e_2 \wedge e_3) = e_1 \wedge e_3 \neq 0$。由于$\mathfrak{sl}_4$是单的，核为$0$。空间$\Lambda^2V$的维数为$6$。在$\mathbb{C}$上，任意两个非退化的对称形式都可通过换基互相转化，因此$\mathfrak{so}(\Lambda^2V, B) \cong \mathfrak{so}_6$。两个代数的维数都是$15$，所以该单射是同构。
:::

::: solution exr:dynk-serre-sl3
有$h_1 = E_{11} - E_{22}$和$h_2 = E_{22} - E_{33}$。它们都是对角矩阵，因此（S1）成立。对于（S2），计算$[E_{12}, E_{32}] = 0$和$[E_{23}, E_{21}] = 0$。对于（S3），对对角矩阵$h$使用$[h, E_{ij}] = (h_{ii} - h_{jj})E_{ij}$。于是$[h_1, e_1] = 2e_1$、$[h_1, e_2] = -e_2$、$[h_2, e_1] = -e_1$和$[h_2, e_2] = 2e_2$。$f_i$的符号相反。对于（S4），指数是$2$。有$[e_1, e_2] = E_{13}$。于是$[E_{12}, E_{13}] = 0$和$[E_{23}, E_{13}] = 0$。取转置得到$f_i$的关系式。

这些元素生成$\mathfrak{sl}_3$：有$E_{13} = [e_1, e_2]$和$E_{31} = [f_2, f_1]$。连同$e_1, e_2, f_1, f_2, h_1, h_2$，共有$8$个线性无关的元素。
:::

::: solution exr:dynk-serre-so5
$B_2$的根是$\pm\varepsilon_1 \pm \varepsilon_2$、$\pm\varepsilon_1$和$\pm\varepsilon_2$。使用@prop:rtsp-string的第3部分：若两个根的和仍是根，则这两个根空间的括号就是该和根对应的整个根空间。若这个和既不是根也不是$0$，则括号为$0$。

- $\alpha_1 + \alpha_2 = \varepsilon_1$是根，但$2\alpha_1 + \alpha_2 = 2\varepsilon_1 - \varepsilon_2$不是。所以$[e_1, [e_1, e_2]] = 0$。
- $\alpha_1 + 2\alpha_2 = \varepsilon_1 + \varepsilon_2$是根。所以$[e_2, [e_2, e_1]] \neq 0$。
- $\alpha_1 + 3\alpha_2 = \varepsilon_1 + 2\varepsilon_2$不是根。所以$[e_2, [e_2, [e_2, e_1]]] = 0$。

$h_1$作用在$e_2$上，作用效果为$\langle\alpha_2, \alpha_1\rangle = c_{21} = -1$；$h_2$作用在$e_1$上，作用效果为$\langle\alpha_1, \alpha_2\rangle = c_{12} = -2$。在@ex:dynk-serre-sp4中，这两个数分别是$-2$和$-1$。两个代数同构，但该同构交换了简单根的$1$和$2$这两个数。
:::

::: solution exr:dynk-diagrams
1. 依规则3，图中没有环。假设存在两种情形之一：多重边，或度为3的顶点。如同@exr:dynk-rules第3部分的解答所述，最近的两个此类位置之间的链至少连接四个其他顶点，与该题第2部分矛盾。因此，这种位置至多有一个。由规则4可知，没有顶点的度为4。若存在三重边，则由规则4，没有其他边与它相接，于是图是一对顶点。若存在双重边，则图是一条链。若存在一个度为3的顶点，则图是$T_{p,q,r}$。若不存在上述情形，则图是由单边构成的链。

2. 设$x = \sum c_u u$，且只含单边。则$2(x, u) = 2c_u - \sum c_{u'}$，其中对$u$的邻点$u'$求和。若这些数都为$0$，则$(x, x) = \sum c_u(x, u) = 0$。因此需要找一组系数，使每个顶点的系数等于其邻点系数之和的一半。令各条臂从中心旁边开始，向外延伸到末端。

| 树 | 中心 | 第一条臂 | 第二条臂 | 第三条臂 |
| --- | --- | --- | --- | --- |
| $T_{3,3,3}$ | $3$ | $2, 1$ | $2, 1$ | $2, 1$ |
| $T_{4,4,2}$ | $4$ | $3, 2, 1$ | $3, 2, 1$ | $2$ |
| $T_{6,3,2}$ | $6$ | $5, 4, 3, 2, 1$ | $4, 2$ | $3$ |

在中心处，我们检查$6 = 2 + 2 + 2$、$8 = 3 + 3 + 2$和$12 = 5 + 4 + 3$。沿各条臂，该条件显然成立。

3. 设这条链为$u_1, u_2, u_3, v_2, v_1$，其中双边在$u_3$和$v_2$之间。令$x = u_1 + 2u_2 + 3u_3 + 2\sqrt2\,v_2 + \sqrt2\,v_1$。则$(x, u_1) = 1 - 1 = 0$和$(x, u_2) = 2 - \tfrac12 - \tfrac32 = 0$。在双边处
$$ (x, u_3) = 3 - \tfrac12 \cdot 2 - \tfrac{\sqrt2}{2} \cdot 2\sqrt2 = 0, \qquad (x, v_2) = 2\sqrt2 - \tfrac{\sqrt2}{2} \cdot 3 - \tfrac12\sqrt2 = 0 . $$
又有$(x, v_1) = \sqrt2 - \tfrac12 \cdot 2\sqrt2 = 0$。所以$(x, x) = 0$。

4. 可容许集是独立的，因此它的张成空间中没有非零向量$x \neq 0$的平方长度为$0$。由规则1，该图不含第2部分和第3部分中的四个图。考虑$T_{p,q,r}$，其中$p \geq q \geq r \geq 2$。它不含$T_{3,3,3}$，所以$r = 2$。它不含$T_{4,4,2}$，所以$q \leq 3$。若$q = 3$，则它不含$T_{6,3,2}$，所以$p \leq 5$。于是有$T_{p,2,2}$、$T_{3,3,2}$、$T_{4,3,2}$和$T_{5,3,2}$，它们分别是$D_n$、$E_6$、$E_7$和$E_8$。现在考虑一条带双边的链，双边一边有$p$个顶点，另一边有$q \leq p$个顶点。它不含第3部分中的链，所以$q = 1$或$p = q = 2$。只含单边的链是$A_n$。

单边不带箭头。含三重边的顶点对和含双边的顶点对各有一个图示，因为交换两个顶点会使箭头反向。它们分别是$G_2$和$B_2$。有$n \geq 3$个顶点且双边在一端的链有两个箭头。箭头指向链端时得到$B_n$，箭头背离链端时得到$C_n$。该图的唯一同构是恒等映射，所以两者不同。当$p = q = 2$时，链的翻转会交换两个箭头，因此只有一个图示$F_4$。
:::

::: solution exr:dynk-cartan-determines
设$C$为公共的卡坦矩阵。则$s_i(\alpha_j) = \alpha_j - c_{ji}\alpha_i$和$s'_i(\alpha'_j) = \alpha'_j - c_{ji}\alpha'_i$成立。因此对所有$j$有$f(s_i(\alpha_j)) = s'_i(f(\alpha_j))$。$\alpha_j$构成一组基，所以$f \circ s_i = s'_i \circ f$。

由@prop:rsys-add-simple的第3部分可知，正根可写成$\beta = w(\alpha_j)$，其中$w = s_{i_1} \cdots s_{i_p}$。令$w' = s'_{i_1} \cdots s'_{i_p}$。则由(R3)可知$f(\beta) = w'(\alpha'_j)$是$\Phi'$的根。再考虑它们的负向量，得到$f(\Phi) \subseteq \Phi'$。对$f^{-1}$作同样的论证，得到$f(\Phi) = \Phi'$。

映射$s_\beta$是$w s_j w^{-1}$，因为$w$保持内积。同样地，有$s'_{f(\beta)} = w' s'_j w'^{-1}$。由$f \circ w = w' \circ f$得到$f \circ s_\beta = s'_{f(\beta)} \circ f$。对于根$\gamma$，把两边都作用在$\gamma$上，得到
$$ f(\gamma) - \langle\gamma, \beta\rangle f(\beta) = f(\gamma) - \langle f(\gamma), f(\beta)\rangle f(\beta) . $$
所以$\langle\gamma, \beta\rangle = \langle f(\gamma), f(\beta)\rangle$。对负的$\beta$，两边都变号。因此$f$是根系的一个同构。
:::

::: solution exr:dynk-f4
1. 有$|T(x)|^2 = \tfrac14\bigl((x_1 + x_2)^2 + (x_1 - x_2)^2 + (x_3 + x_4)^2 + (x_3 - x_4)^2\bigr) = \tfrac12|x|^2$。长向量的像为$T(\varepsilon_1 + \varepsilon_2) = \varepsilon_1$、$T(\varepsilon_1 - \varepsilon_2) = \varepsilon_2$、$T(\varepsilon_3 + \varepsilon_4) = \varepsilon_3$和$T(\varepsilon_3 - \varepsilon_4) = \varepsilon_4$。对于$i \in \{1, 2\}$和$j \in \{3, 4\}$，$T(\pm\varepsilon_i \pm \varepsilon_j)$的所有坐标都是$\pm\tfrac12$。映射$T$是单射，所以这$16$个向量有$16$个不同的像。因此$T(\Phi_l) = \Phi_s$。经计算得$T(T(x)) = \tfrac12x$。所以$2T(\Phi_s) = 2T(T(\Phi_l)) = \Phi_l$。

2. 设$\Phi = \Phi_l \cup \Phi_s$。条件（R1）成立。长度分别为$1$和$\sqrt2$，且所有坐标都是有理数。因此，若$v$和$cv$都在$\Phi$中，则$c = \pm1$，从而（R2）成立。

设$\alpha$是长根。对$\varepsilon_i - \varepsilon_j$的反射交换两个坐标；对$\varepsilon_i + \varepsilon_j$的反射交换这两个坐标并把两者都变号。所以$s_\alpha$把$\Phi_l$和$\Phi_s$都映到自身。配对$\langle\beta, \alpha\rangle = (\beta, \alpha)$是$\beta$两个坐标的和或差，因此对$\beta \in \Phi$来说它是整数。

设$\alpha$是短根，因此$\alpha = T(\alpha')$，其中$\alpha'$是长根。映射$T$把所有内积都乘以$\tfrac12$。所以$s_\alpha = T s_{\alpha'} T^{-1}$和$\langle\beta, \alpha\rangle = \langle T^{-1}(\beta), \alpha'\rangle$成立。由第1部分可知，$T^{-1}(\Phi_s) = \Phi_l$和$T^{-1}(\Phi_l) = 2\Phi_s$成立。第一种情形适用于$\alpha'$。因此配对数都是整数，即$s_\alpha(\Phi_s) = T s_{\alpha'}(\Phi_l) = T(\Phi_l) = \Phi_s$和$s_\alpha(\Phi_l) = T s_{\alpha'}(2\Phi_s) = 2T(\Phi_s) = \Phi_l$。所以（R3）和（R4）成立。

3. $\Phi_l$是根系$D_4$，它不可约，且张成$\mathbb{R}^4$。若$\Phi$分成两个非空正交部分，则$\Phi_l$会包含在其中一个部分里，另一部分便与$\mathbb{R}^4$正交，这是不可能的。所以$\Phi$不可约，秩为$4$，有$48$个根。同秩$4$的其他类型分别有$20$、$32$、$32$和$24$个根。所以类型是$F_4$。
:::

::: solution exr:dynk-e8
1. 有$9 \cdot 8 = 72$个向量$\varepsilon_i - \varepsilon_j$和$2 \cdot \binom93 = 168$个其他向量，因此共有$240$个。设$M$为$E$中所有形如$ch + a$的向量构成的集合，其中$c \in \mathbb{Z}$，$a \in \mathbb{Z}^9$。它对加法和减法封闭。$M$中的一个向量坐标和为$0$，所以$\sum a_i = -3c$，且$(h, a) = -c$。还有$(h, h) = 1$。对$M$中的$x = ch + a$和$y = dh + b$，得到
$$ (x, y) = cd + c(h, b) + d(h, a) + (a, b) = cd - cd - cd + (a, b) = (a, b) - cd \in \mathbb{Z} . $$

现在设$(x, x) = 2$。由于$3h$的坐标都是整数，可取$c \in \{0, 1, -1\}$。若$c = 0$，则$x$的坐标都是整数，坐标和为$0$，平方长度为$2$，所以$x = \varepsilon_i - \varepsilon_j$。若$c = 1$，则$\sum a_i^2 = 3$和$\sum a_i = -3$。所以$\sum(a_i^2 + a_i) = 0$。每一项都是$\geq 0$的整数，因此$a_i \in \{0, -1\}$，且恰有三项为$-1$。所以$x = h - \varepsilon_i - \varepsilon_j - \varepsilon_k$。对$c = -1$，得到这些向量的相反数。所以$\Psi$是所有满足$(x, x) = 2$的$x \in M$构成的集合。

由正文中$E_8$的情形可推出这些公理。$\Psi$是有限的，张成$E$，且不包含$0$。所有向量长度相同，因此（R2）成立。我们有$\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$。向量$s_\alpha(\beta) = \beta - (\beta, \alpha)\alpha$在$M$中，长度为$\sqrt2$，因此它在$\Psi$中。

2. 设$\gamma \in E$的坐标为$\gamma_i = \tfrac53 - i$，其中$i \leq 8$，$\gamma_9 = \tfrac{68}{3}$。其和为$\tfrac{40}{3} - 36 + \tfrac{68}{3} = 0$，所以$(\gamma, h) = 0$。我们计算与$\Psi$的内积，只计到符号。

- 对于$i < j \leq 8$：$(\gamma, \varepsilon_i - \varepsilon_j) = j - i$。
- 对于$i \leq 8$：$(\gamma, \varepsilon_9 - \varepsilon_i) = 21 + i$。
- 对于$i < j < k \leq 8$：$(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_k) = i + j + k - 5 \geq 1$。
- 对于$i < j \leq 8$：$(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_9) = i + j - 26 \leq -11$。

所有数都是整数，且不是 $0$。七个向量 $\varepsilon_i - \varepsilon_{i+1}$ 的值为 $1$，$h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$ 也具有相同的值。由 @lem:dynk-base-test 可知，这些 $8$ 根构成一组基。前七个根形成一条单边链。最后一个根与 $\varepsilon_3 - \varepsilon_4$ 和 $0$ 的乘积分别为 $-1$，并与其余六个根相作用。因此该图是 $T_{5,3,2}$，其中链的第三个顶点位于中间，这即是 $E_8$。

3. 第2部分的@prop:dynk-exceptional-roots系统的底图相同。由@thm:dynk-cartan-determines可知，这两个系统是同构的。
:::

::: solution exr:dynk-octonions
我们使用规则$x \times (y \times z) = (x \cdot z)y - (x \cdot y)z$和$u \cdot (x \times u') = -x \cdot (u \times u')$。对任意$3 \times 3$矩阵$A$，我们还使用
$$ A^\mathsf{T}(v \times v') + Av \times v' + v \times Av' = \operatorname{tr}(A)\,(v \times v') . $$
我们称之为迹法则。左式与向量$v''$的乘积为$\det(v, v', Av'') + \det(Av, v', v'') + \det(v, Av', v'')$，即$\operatorname{tr}(A)\det(v, v', v'')$。

*第 1 部分.* 设$X = (a, b, u, w)$，$X' = (a', b', u', w')$，$XX' = (P, Q, U, W)$。

对于$D_A$：$D_A(X)X' + XD_A(X')$的前两个分量是$Au \cdot w' - u \cdot A^\mathsf{T}w' = 0$和$-A^\mathsf{T}w \cdot u' + w \cdot Au' = 0$。第三个分量是$A(au' + b'u) + A^\mathsf{T}w \times w' + w \times A^\mathsf{T}w'$。由$A^\mathsf{T}$和$\operatorname{tr}(A) = 0$的迹法则可知它是$AU$。第四个分量同样为$-A^\mathsf{T}W$。

对于$D_x$我们计算$D_x(X)X' + XD_x(X')$。

- 第一个分量：$-(x \cdot w)a' + (a - b)x \cdot w' - a(x \cdot w') + u \cdot (x \times u')$。这是$-x \cdot (a'w + bw' + u \times u') = -x \cdot W$。第二个分量是$x \cdot W$，通过类似的计算可得。
- 第三分量：$-(x \cdot w)u' + (a - b)b'x - (x \times u) \times w' + a(a' - b')x + (x \cdot w')u - w \times (x \times u')$。这里$(x \times u) \times w' = (x \cdot w')u - (u \cdot w')x$，$w \times (x \times u') = (w \cdot u')x - (w \cdot x)u'$。剩下的是$(aa' - bb' + u \cdot w' - w \cdot u')x = (P - Q)x$。
- 第四分量：$a'(x \times u) + (x \cdot w)w' + (a - b)(x \times u') - (x \cdot w')w + b(x \times u') + (a' - b')(u \times x)$。即$x \times (au' + b'u) - \bigl((x \cdot w')w - (x \cdot w)w'\bigr) = x \times U$。

所以$D_x$是导子。由乘积公式可知，映射$\tau(a, b, u, w) = (b, a, -w, -u)$是$\mathbb{O}$的自同构，且$\tau^2 = 1$。我们有$\tau D_y \tau = D^y$。所以$D^y$也是导子。

*第 2 部分.* 设$D$是导子。由$1 \cdot 1 = 1$得$D(1) = 0$。设$D(p) = (\alpha, \beta, x, y)$。由$p^2 = p$得$D(p) = D(p)p + pD(p) = (\alpha, 0, 0, y) + (\alpha, 0, x, 0)$。所以$\alpha = \beta = 0$。由于$D_x(p) = (0, 0, x, 0)$，$D^y(p) = (0, 0, 0, y)$，导子$D' = D - D_x - D^y$满足$D'(p) = 0$，也满足$D'(m) = D'(1) - D'(p) = 0$。

向量$(0, 0, u, 0)$是那些$X$具有$pX = X$和$Xp = 0$的向量。因此$D'$将这个空间映射到自身，并且$D'(0, 0, u, 0) = (0, 0, Au, 0)$对矩阵$A$成立。同样地，$D'(0, 0, 0, w) = (0, 0, 0, Bw)$也成立。$(0, 0, u, 0)$与$(0, 0, 0, w')$的乘积是$(u \cdot w')p$。所以对所有$u, w'$都有$Au \cdot w' + u \cdot Bw' = 0$，并且$B = -A^\mathsf{T}$成立。$(0, 0, u, 0)$与$(0, 0, u', 0)$的乘积是$(0, 0, 0, u \times u')$。所以$-A^\mathsf{T}(u \times u') = Au \times u' + u \times Au'$成立。根据迹的规则，$\operatorname{tr}(A) = 0$成立。因此$D' = D_A$成立。若$D_A + D_x + D^y = 0$，我们将它作用于$p$，得到$x = y = 0$，然后得到$A = 0$。所以维度是$8 + 3 + 3 = 14$。

*第 3 部分.* 设$\mathfrak{g} = \operatorname{Der}(\mathbb{O})$。由第2部分，导子由其作用在$p$上的值以及在所有向量$(0, 0, u, 0)$上的作用决定。我们据此求括号。

- $[D_A, D_{A'}] = D_{[A, A']}$。所以$D_A$构成$\mathfrak{sl}_3$的一个副本。
- $[D_A, D_x] = D_{Ax}$。两边都把$p$映到$(0, 0, Ax, 0)$。左式在$(0, 0, u, 0)$上的第四分量为$-A^\mathsf{T}(x \times u) - x \times Au$，由迹法则它等于$Ax \times u$。利用$\tau$得$[D_A, D^y] = D^{-A^\mathsf{T}y}$，因为$\tau D_A \tau = D_{-A^\mathsf{T}}$。
- $[D_x, D_{x'}]$把$p$映到$(0, 0, 0, 2x \times x')$。所以对某个$B$有$D^{2x \times x'} + D_B$。
- $[D_x, D^y] = D_B$，其中$B = (x \cdot y)I - 3xy^\mathsf{T}$。它把$p$映到$0$。在$(0, 0, u, 0)$上，第三分量为$-2(y \cdot u)x - y \times (x \times u) = (x \cdot y)u - 3(y \cdot u)x$。

设$H$为迹为$0$的对角矩阵$A$所对应的$D_A$的集合，其对角元为$a_1, a_2, a_3$。则$H$是交换的，维数为$2$。它在$D_{E_{ij}}$上以$a_i - a_j$作用，在$D_{e_i}$上以$a_i$作用，在$D^{e_i}$上以$-a_i$作用。这$6 + 3 + 3 = 12$个$H$上的函数不为$0$，且两两不同。所以只有$H$中的元素与$H$交换。因此$H$是极大交换子代数，$\mathfrak{g}$是具有不同函数值的$12$条直线的和，并加上$H$。

设$I \neq 0$是理想。它是$H$的若干权空间之和。若它只包含$H$中的元素，则对$I$中的某个$h \neq 0$，有函数取值$\lambda(h) \neq 0$，其直线就在$I$中。所以$I$包含$12$条直线中的一条。若它包含$D_{E_{ij}}$，就包含$[D_{E_{ij}}, D_{e_j}] = D_{e_i}$。若它包含某个$D_{e_i}$，则通过$\mathfrak{sl}_3$的作用，它包含所有$D_x$。于是对一切$x$和$y$，它包含$[D_x, D^y]$。取$x = e_i$，当$i \neq j$时，$y = e_j$等于$-3D_{E_{ij}}$；当$i = j$时，它等于$D_B$，其中$B = I_3 - 3E_{ii}$，而$I_3$是单位矩阵。这些张成$\mathfrak{sl}_3$的一个副本。最后，$[D_A, D^y] = D^{-A^\mathsf{T}y}$给出全部$D^y$。所以$I = \mathfrak{g}$。若$I$包含某个$D^{e_i}$，则把$\tau$作用于它后，同样论证适用。所以$\mathfrak{g}$是单的。它的秩为$2$，有$12$个根，因此类型为$G_2$。由@thm:dynk-classification可知，它同构于$\mathfrak{g}_2$。
:::

::: solution exr:dynk-gabriel
1. 设$K_1 = \ker f$，$K_2 = \ker(g \circ f)$。则$K_1 \subseteq K_2$。选取$A$和$B$，使$K_2 = K_1 \oplus A$，$V_1 = K_2 \oplus B$。映射$f$在$A \oplus B$上是单射，且$f(A) \subseteq \ker g$。若$b \in B$且$g(f(b)) = 0$，则$b \in K_2$，$b = 0$。所以$g$在$f(B)$上是单射，且$f(B) \cap \ker g = 0$。选取$C$，使$\ker g = f(A) \oplus C$；选取$D$，使$V_2 = \ker g \oplus f(B) \oplus D$。则$g$在$f(B) \oplus D$上是单射。选取$F$，使$V_3 = g(f(B)) \oplus g(D) \oplus F$。所以该表示是六个表示的直和
$$ \begin{gathered} K_1 \to 0 \to 0, \quad A \to f(A) \to 0, \quad B \to f(B) \to g(f(B)), \\ 0 \to C \to 0, \quad 0 \to D \to g(D), \quad 0 \to 0 \to F . \end{gathered} $$
其中不是必然为$0$的映射都是同构。$K_1$、$A$、$B$、$C$、$D$或$F$的基把其中每一个分解成表中某个表示的若干副本。

2. 在六个表示中的每一个里，各空间的维数为$0$或$1$。假设其中一个是两个表示的直和。那么每个空间为$k$的顶点属于其中一个直和项。若两个这样的顶点相连，它们之间的映射不为$0$，所以它们属于同一个直和项。空间为$k$的顶点依次相连，没有间隔。所以它们都属于同一个直和项，另一个直和项为$0$。$A_3$的正根是$\varepsilon_i - \varepsilon_j = \alpha_i + \dots + \alpha_{j-1}$，其中$i < j \leq 4$。它们的系数就是那六个维数向量。

3. 现在设$f \colon V_1 \to V_2$，$g \colon V_3 \to V_2$。取$P = f(V_1)$，$Q = g(V_3)$，$J = P \cap Q$。选取$P'$，$Q'$，$R$，使$P = J \oplus P'$，$Q = J \oplus Q'$，$V_2 = J \oplus P' \oplus Q' \oplus R$。在$V_1$中取$\ker f$的一个补空间。映射$f$把它同构地映到$J \oplus P'$，所以它是$A_1 \oplus A_2$，其中$f(A_1) = J$，$f(A_2) = P'$。同样，$V_3 = \ker g \oplus B_1 \oplus B_2$，其中$g(B_1) = J$，$g(B_2) = Q'$。所以该表示是以下各表示的直和
$$ \begin{gathered} \ker f \to 0 \leftarrow 0, \quad 0 \to 0 \leftarrow \ker g, \quad 0 \to R \leftarrow 0, \\ A_2 \to P' \leftarrow 0, \quad 0 \to Q' \leftarrow B_2, \quad A_1 \to J \leftarrow B_1 . \end{gathered} $$
在两边空间都不为$0$的映射中，所有映射都是同构。在最后一种情形中，我们取$J$的一组基及其在$A_1$和$B_1$中的原像。我们得到六个表示的副本，其维数向量如表所示。由第2部分的论证，它们是不可分解的。
:::

::: solution exr:dynk-compute
本章 Go 包中的函数`FiniteType`进行搜索。当新的主子式为正时，它保留该矩阵。`Connected`测试图是否连通，`Canonical`为矩阵的所有重排找一个共同形式。计数分别为$1, 5, 15, 88$和$1, 3, 3, 5$。

一个重排给出相同矩阵，当且仅当它是图的对称。所以一个类型的矩阵个数为$n!$除以对称数。

| 秩 | 每种类型的矩阵 | 总和 |
| --- | --- | --- |
| $2$ | $A_2$: $2/2$, $B_2$: $2$, $G_2$: $2$ | $5$ |
| $3$ | $A_3$: $6/2$, $B_3$: $6$, $C_3$: $6$ | $15$ |
| $4$ | $A_4$: $24/2$, $B_4$: $24$, $C_4$: $24$, $D_4$: $24/6$, $F_4$: $24$ | $88$ |
:::

::: solution exr:dynk-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 :=
  RootPairing.EmbeddedG2.card_index_eq_twelve P
```

根由有限型`ι`编号，因此`Nat.card ι`是根的个数。该命题说明，一个带配对$-3$的不可约根系有$12$个根。根据分类，它是$G_2$。在我们的证明中，这是@thm:dynk-diagrams的第一步：没有其他边与三重边相接。
:::
