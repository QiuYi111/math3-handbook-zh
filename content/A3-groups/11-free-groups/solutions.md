---
title: 答案与解法
---

## 自我检测

::: answer chk:pres-words
1. $a b b^{-1} a^{-1} b$化为$a a^{-1} b$，再化为$b$。单词$a^{-1} b a b^{-1} b a^{-1}$化为$a^{-1} b a a^{-1}$，再化为$a^{-1} b$。
2. 对$w$作初等约化时，会删去某个$x x^{-1}$。同一步骤也在镜像位置从$w^{-1}$中删去$x x^{-1}$。因此，$w$的每条约化链都给出$w^{-1}$的一条约化链，并且约化形式由@thm:pres-reduced-unique互为逆元。
3. 第一个字母有 4 种选择，第二个字母有 3 种选择，因为它不能是第一个字母的逆元。所以共有 12 种。
:::

::: answer chk:pres-free-group
1. $(a b^{-1})(b a^2) = a a^2 = a^3$，以及$(a b)^{-1} = b^{-1} a^{-1}$。
2. $\varphi(a^3 b a^{-1} b) = 6 + 3 - 2 + 3 = 10 = 4$在$\mathbb{Z}/6$中。这个映射是满射，因为$\varphi(ab) = 5$生成了$\mathbb{Z}/6$。
3. 在$F_3$中，长度为2的简化词，第一个字母有6种选择，第二个字母有5种选择，因此共有30个这样的顶点。
:::

::: answer chk:pres-presentations
1. 在$F_1 = \mathbb{Z}$中，以加法形式写出时，$\{4, 6\}$的正规闭包是子群$4\mathbb{Z} + 6\mathbb{Z} = 2\mathbb{Z}$。因此该群是$\mathbb{Z}/2\mathbb{Z}$。
2. 令$r \mapsto 0$、$s \mapsto 1$对应到$\mathbb{Z}/2$。关系元分别对应到$0$、$2 = 0$和$2 = 0$，因此冯·迪克定理给出同态，并且它是满射。当$n$为偶数时，令$r \mapsto (1, 0)$，$s \mapsto (0, 1)$。于是$r^n \mapsto (n, 0) = 0$，其他关系元也都对应到$0$。
3. 设$K$由$x$和$y$生成，满足$x y = y x$。映射$a \mapsto x$，$b \mapsto y$把$a b a^{-1} b^{-1}$送到$e$，所以冯·迪克定理给出同态，其像包含生成元$x$和$y$。
:::

::: answer chk:pres-todd-coxeter
1. 由第1行，$b$得到第2行，$a$得到第3行，$b$得到第3行，$a$得到第2行。所以$H b a b a = H b$，即第2行，而$H b a$是第3行。
2. 在表中，$1 \cdot b a b^{-1} = 6$。对每一行$i$，第$i \cdot b$行在第$b^{-1}$列处有$i$，这满足@def:pres-coset-table的条件1。
3. 方法停止时，表中对$H$的每个陪集都有一行。当$H = \{e\}$时，陪集就是群元素，无限群有无穷多个陪集。
:::

::: answer chk:pres-nielsen-schreier
1. $5 (3 - 1) + 1 = 11$.
2. $F_2$中指数为$n$的子群，其秩为$n + 1$。所以秩4出现在指数3处，秩10出现在指数9处。出现的恰好是秩$m \geq 2$：秩$m$需要指数$m - 1$，而$F_2$有每个有限指数的子群（$a \mapsto (1\ 2\ \cdots\ n)$下某点的稳定子群，$b \mapsto e$的指数为$n$）。
3. 现在$t_H = 1$、$t_{Ha} = a$和$t_{Hab} = a b^{-1}$，因为从$Ha$到$Hab$的树路径沿着箭头$b$逆向走。不在树上的箭头给出$a \cdot a \cdot 1 = a^2$、$1 \cdot b \cdot 1 = b$、$a \cdot b \cdot (a b^{-1})^{-1} = a b^2 a^{-1}$和$a b^{-1} \cdot a \cdot (a b^{-1})^{-1} = a b^{-1} a b a^{-1}$。
:::

::: answer chk:pres-word-problem
1. 词$a b a^{-1} b^{-1} a b^{-1} a^{-1} b$中没有相邻字母互为逆元，所以它是约化词。它非空，所以在$F_2$中不等于$1$。在$\mathbb{Z}^2$中，$a$的指数之和为$1 - 1 + 1 - 1 = 0$，$b$的也是如此。所以该词在$\mathbb{Z}^2$中等于$e$。
2. 在$S_3$中，两个像分别是$(1\ 2)(2\ 3)$和$(2\ 3)(1\ 2)$，它们是两个不同的3-轮换。所以$\sigma_1 \sigma_2 \neq \sigma_2 \sigma_1$。
3. 在$\mathbb{Z}$中，两者的像都是6。在$S_3$中，$\sigma_1 \sigma_2$的像是一个3-轮换，它的三次方是$e$。$\sigma_1 \sigma_2 \sigma_1$的像是$(1\ 3)$，它的平方是$e$。事实上这两个辫子相等（@exr:pres-braid-center）。
:::

## 练习题

::: solution exr:pres-reduce-words
1. $b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a \to a^{-1} b a a^{-1} b^{-1} a \to a^{-1} b b^{-1} a \to a^{-1} a \to 1$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1} \to a b a^{-1} a b^{-1} a^{-1} \to a b b^{-1} a^{-1} \to a a^{-1} \to 1$.
4. 该词是$u u^{-1}$与$u = (ab)^3$的乘积，因此从中间向外约化为$1$。

所以词2、3和4都等于$1$。
:::

::: solution exr:pres-small-orders
1. 循环群 $\mathbb{Z}/6$，阶为 6。
2. 生成元可交换且阶至多为2，因此每个元素都是$a^i b^j$与$i, j \in \{0, 1\}$的乘积。群$\mathbb{Z}/2 \times \mathbb{Z}/2$满足这些关系，因此由冯·迪克定理可知该群是$\mathbb{Z}/2 \times \mathbb{Z}/2$，阶为4。
3. 关系元$a$给出$a = e$，所以该群是$\langle b \mid b^3 \rangle \cong \mathbb{Z}/3$，阶为3。
4. 关系元$b$给出$b = e$，进而得到$(ab)^2 = a^2$。所以该群是$\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$，阶为2。
:::

::: solution exr:pres-dihedral-check
旋转$2\pi/5$的阶为5，反射的阶为2。元素$s r$改变定向，所以它是反射，且$(s r)^2 = e$。这还给出$s r s = r^{-1}$，所以$s r^2 s = (s r s)^2 = r^{-2}$。因此$r s r^2 s r = r \cdot r^{-2} \cdot r = e = r^0 s^0$。
:::

::: solution exr:pres-rank-count
在$F_2$中指数4给出秩$4 \cdot 1 + 1 = 5$。在$F_5$中指数2给出秩$2 \cdot 4 + 1 = 9$。在$F_3$中秩为$2n + 1$，它是奇数，所以永远不是4。
:::

::: solution exr:pres-torsion-free
把约化词$w \neq 1$写成$u v u^{-1}$，其中$u$尽可能长。则$v$非空：否则$w = u u^{-1}$，而这只在$u$为空时才是约化词，于是$w = 1$。$v$的首字母不是末字母的逆元，否则$u$可以再长一个字母。当$v$只有一个字母时，这成立，因为字母不是自己的逆元。所以$v^m$在$m \geq 1$下是约化词。词$u v^m u^{-1}$也是约化词，因为$u v u^{-1}$是约化词，且$v^m$与$v$的首尾字母相同。它非空，所以$w^m = u v^m u^{-1} \neq 1$。由$w^{-m} = (w^m)^{-1}$，$w$的任何非零次幂都不等于$1$。
:::

::: solution exr:pres-two-reflections
设$G$为该呈示群，令$c = ab$。因为$a^2 = b^2 = e$，所以$a c a^{-1} = a a b a = b a = b^{-1} a^{-1} = c^{-1}$。于是$a c = c^{-1} a$，$a$和$c$中的任何词都能写成$c^m a^\epsilon$，其中$0 \leq m < n$，$\epsilon \in \{0, 1\}$，因为$c^n = e$。元素$a$和$c$生成$G$，因为$b = a c$。所以$|G| \leq 2n$。

在$D_n$中，元素$s$和$s r$是反射，所以它们的阶为2。它们的乘积$s \cdot s r = r$的阶为$n$。所以$a \mapsto s$，$b \mapsto s r$保持这些关系，其像包含$s$和$r$，因此是整个$D_n$。由冯·迪克定理，$|G| \geq 2n$。因此该映射是同构。当$n = 2$时，$D_2$是群$\mathbb{Z}/2 \times \mathbb{Z}/2$，即@exr:pres-small-orders。
:::

::: solution exr:pres-quaternion
设$G$为该呈示群。关系$j i j^{-1} = i^{-1}$给出$j i = i^{-1} j$，再把$j i^{-1} j^{-1} = i$两边取逆，也给出$j i^{-1} = i j$。所以可以把每个$j^{\pm 1}$移到右边，每个元素都是$i^m j^n$，其中$m, n \in \mathbb{Z}$。由$j^2 = i^2$和$i^4 = e$，可以取$0 \leq n < 2$和$0 \leq m < 4$。所以$|G| \leq 8$。

在$Q_8$中，有$i^4 = 1$和$i^2 = -1 = j^2$。又有$j i = -k$和$j^{-1} = -j$，因此有$j i j^{-1} = k j = -i = i^{-1}$。元素$i$和$j$生成$Q_8$，因为$k = i j$。由冯·迪克定理，$|G| \geq 8$，且$G \cong Q_8$。
:::

::: solution exr:pres-abelianize-free
设$x_1, \dots, x_n$为自由生成元，$e_1, \dots, e_n$为$\mathbb{Z}^n$的标准基。由泛性质，存在同态$\varphi : F_n \to \mathbb{Z}^n$，满足$\varphi(x_i) = e_i$。由于$\mathbb{Z}^n$是阿贝尔群，$F_n'$包含在核中，所以$\varphi$诱导出$\bar\varphi : F_n / F_n' \to \mathbb{Z}^n$。反过来，$\psi(m_1, \dots, m_n) = x_1^{m_1} \cdots x_n^{m_n} F_n'$是同态，因为$F_n / F_n'$是阿贝尔群。于是$\bar\varphi \psi$是恒等映射，而$\psi \bar\varphi$固定$F_n / F_n'$的每个生成元$x_i F_n'$，所以它也是恒等映射。
:::

::: solution exr:pres-tc-small
第1行是$H$，且$1 \cdot a = 1$，因为$a \in H$。定义$1 \cdot b = 2$。第1行的关系式$b^2$给出$2 \cdot b = 1$。第1行的关系式$abab$变为$1 \xrightarrow{a} 1 \xrightarrow{b} 2$，于是$2 \cdot a$必落在第$j$行，且$j \cdot b = 1$，所以$j = 2$和$2 \cdot a = 2$。现在每个关系式从第1行和第2行都回到所在行，所以用两行就能封闭表格：

| 行 | $a$ | $b$ |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 2 | 1 |

所以$[G : H] = 2$，且$|G| \leq 2 \cdot 3 = 6$。在$S_3$中，元素$(1\ 2\ 3)$和$(1\ 2)$满足这些关系，因为它们的乘积是一个对换，且它们生成$S_3$。所以$G \cong S_3$且$|G| = 6$。
:::

::: solution exr:pres-braid-center
利用辫子关系，有$\sigma_2 \Delta = \sigma_2 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_1 = \Delta \sigma_1$和$\sigma_1 \Delta = \sigma_1 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 = \Delta \sigma_2$。所以$\Delta^2 \sigma_1 = \Delta \sigma_2 \Delta = \sigma_1 \Delta^2$，同样地$\Delta^2 \sigma_2 = \sigma_2 \Delta^2$。由于$\sigma_1$和$\sigma_2$生成$B_3$，元素$\Delta^2$与每个元素都可交换。展开写为$\Delta^2 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 \sigma_1 \sigma_2 = (\sigma_1 \sigma_2)^3$。它在到$\mathbb{Z}$的映射下的像是6，所以$\Delta^2 \neq e$。
:::

::: solution exr:pres-compute
1. 阶数是$4, 6, 8, 10, 12, 14, 16$，即$2n$。这个表示就是@exr:pres-two-reflections的那个，只是$a$和$b$所起的作用不同：$a^n = e$、$b^2 = e$和$b a b^{-1} = a^{-1}$。
2. 阶为168，且$\langle b \rangle$的指数为56。这个群是$\mathrm{PSL}_2(\mathbb{F}_7)$，第12章还会再次遇到它。
3. 该函数报错停止，错误信息显示需要的行数过多。这个群是无限群。取$\omega = e^{2\pi i/3}$时，平面上的映射$z \mapsto \omega z$和$z \mapsto \omega z + 1$的阶都是3，它们的乘积的阶也是3，因为它具有形式$z \mapsto \omega^2 z + c$。所以它们满足这些关系，并生成平移$z \mapsto z + 1$，该平移的阶是无限的。
:::

::: solution exr:pres-universal-unique
将$F(S)$的泛性质应用于$\iota$，得到一个同态$\varphi : F(S) \to G$，满足对每个$x \in S$都有$\varphi(x) = \iota(x)$。将$G$的性质应用于$S$到$F(S)$的包含映射，得到$\psi : G \to F(S)$，满足$\psi(\iota(x)) = x$。同态$\psi \varphi : F(S) \to F(S)$固定每个$x \in S$。恒等映射也这样，由@thm:pres-universal中的唯一性，$\psi \varphi$是恒等映射。同理，$\varphi \psi \circ \iota = \iota$，而$G$的性质中的唯一性给出$\varphi \psi = \mathrm{id}_G$。所以$\varphi$是同构。
:::

::: solution exr:pres-rank-abelianize
同构$\theta : F(S) \to F(T)$把换位子映为换位子，所以$\theta(F(S)') = F(T)'$，且$\theta$诱导同构$F(S) / F(S)' \to F(T) / F(T)'$。由@exr:pres-abelianize-free，这两个群是$\mathbb{Z}^{|S|}$和$\mathbb{Z}^{|T|}$。由@thm:fab-rank-invariant，$|S| = |T|$。
:::

::: solution exr:pres-index-two
指数为2的子群是正规子群，它也是到商群$\mathbb{Z}/2$的满同态的核。同态$F_2 \to \mathbb{Z}/2$由$a$和$b$的像唯一确定，四种选择中有三种是满射。所以恰好有三个指数为2的子群。

1. $a \mapsto 1$的核是$b \mapsto 0$。Schreier 图的顶点是$H$和$Ha$，它们之间有两条$a$箭头，每个顶点上有一条$b$自环。取树$H \xrightarrow{a} Ha$，基为$a^2$、$b$、$a b a^{-1}$。
2. $a \mapsto 0$的核是$b \mapsto 1$。同样地，基为$b^2$、$a$、$b a b^{-1}$。
3. $a \mapsto 1$的核是$b \mapsto 1$，即长度为偶数的字。顶点是$H$和$Ha = Hb$，每个标签各给出一个方向的箭头。取树$H \xrightarrow{a} Ha$，基为$a^2$、$b a^{-1}$、$a b$。

两者的秩都是3，因为@eq:pres-schreier-rank对$n = 2$和$k = 2$给出了这个结果。
:::

::: solution exr:pres-commutator-infinite
1. 设$\varphi$是到$\mathbb{Z}^2$的映射。由于$\mathbb{Z}^2$是阿贝尔群，有$F_2' \subseteq \ker \varphi$。由@exr:pres-abelianize-free，诱导映射$F_2 / F_2' \to \mathbb{Z}^2$是同构，所以$\ker \varphi = F_2'$。
2. 由第一同构定理，陪集$N g$对应于$\varphi(g) \in \mathbb{Z}^2$中的点。箭头$a$从$N g$指向$N g a$，即从$(i, j)$指向$(i + 1, j)$；箭头$b$从$(i, j)$指向$(i, j + 1)$。这就是@fig:pres-z2-cells的网格。
3. 取树为水平线$j = 0$和所有竖直线。它连接所有顶点，且没有环。@prop:pres-schreier-index的证明用到有限性只是为了给箭头计数，所以$N$是自由群，基$B$由对应树外箭头$e$的元素$\gamma_e$组成。这些是满足$j \neq 0$的水平箭头，有无穷多个。由泛性质，同态$N \to \mathbb{Z}/2$可以是任意映射$B \to \mathbb{Z}/2$，所以有无穷多个。由$m$个元素生成的群到$\mathbb{Z}/2$的同态至多有$2^m$个。所以$N$不是有限生成的。
:::

::: solution exr:pres-von-dyck
1. 在$\langle b \rangle$上的 Todd-Coxeter 方法以$2$、$4$、$8$和$20$行结束，分别对应$n = 2, 3, 4, 5$。由于$b^3 = e$，阶数至多为$6$、$12$、$24$和$60$。下界则用冯·迪克定理和这些元素：
   - $S_3$：$a = (1\ 2)$和$b = (1\ 2\ 3)$，它们的乘积是一个对换。
   - $A_4$：$a = (1\ 2)(3\ 4)$和$b = (1\ 2\ 3)$，它们的乘积的阶为3。
   - $S_4$：$a = (1\ 2)$和$b = (2\ 3\ 4)$，它们的乘积是一个4-循环。它们生成一个子群，其中包含阶为3和4的元素以及一个奇置换，所以它是$S_4$。
   - $A_5$：$a = (1\ 2)(3\ 4)$和$b = (1\ 3\ 5)$，它们的乘积是一个5-循环。它们生成$A_5$的一个子群，其阶可被2、3和5整除。阶为30的子群指数为2，从而是正规的，而$A_5$是单群，所以该子群是$A_5$。
2. 映射$\alpha$和$\beta$是$\mathbb{C}$与$\alpha^2 = \beta^3 = \mathrm{id}$之间的双射。它们的连乘（无论按何种次序）都具有形式$z \mapsto c - \omega z$，而$-\omega$是本原六次单位根。满足$\mu \neq 1$的映射$z \mapsto \mu z + c$固定点$z_0 = c/(1 - \mu)$，并作用为$z - z_0 \mapsto \mu (z - z_0)$，所以它的阶是$\mu$的阶，此处为 6。因此$a \mapsto \alpha$，并且$b \mapsto \beta$保持$G_6$的关系。像包含$\beta \alpha \beta^{-1} : z \mapsto \omega - z$，进而包含$\alpha \circ \beta \alpha \beta^{-1} : z \mapsto z + 1 - \omega$。这个平移具有无限阶，所以$G_6$是无限的。用三种颜色给正三角形平面铺砌的顶点$\mathbb{Z}[\omega]$染色，使相邻顶点颜色不同。那么$G_6$作为该铺砌的旋转与平移群起作用，并保持$-\omega$（$\alpha \circ \beta$的中心）的颜色类。$\alpha$交换另外两个颜色类。
:::

::: solution exr:pres-schreier-transversal
1. 从$H$到$v$的树路径没有折返，所以$t_v$是约化的；它的行走终止于$v$，所以$t_v$属于陪集$v$。路径的初始段终止于某顶点$u$，它是通向$u$的树路径，因为树中两点之间只有一条无折返路径。所以$t_v$的每个初始段都是$t_u$。
2. 设$T$是 Schreier 横截。对$t \in T$，写$v_t = H t$。对$t \neq 1$，写$t = t' x$，其中最后一个字母为$x$。于是$t' \in T$，而$t$给出从$v_{t'}$到$v_t$、标签为$x$的箭头；当$x$是逆字母时，给出从$v_t$到$v_{t'}$、标签为$x^{-1}$的箭头。这些$n - 1$条箭头互不相同，因为它们通向不同的顶点$v_t$。对$t$的长度作归纳，每个顶点$v_t$都通过这些箭头与$H$相连。有$n$个顶点和$n - 1$条箭头的连通图没有环，所以这些箭头构成生成树，其中通向$v_t$的路径读出$t$。
3. 取第2部分的树。元素$t x (\overline{tx})^{-1}$是$H t$处带标签$x$的箭头$e$所对应的$\gamma_e$。对树中的箭头，它是$1$。对不在树中的箭头，由@prop:pres-schreier-index证明的最后部分，它不是$1$。所以非平凡元素是树外箭头对应的$\gamma_e$，它们构成$H$的一组基。
:::

::: solution exr:pres-tc-octahedral
枚举以8行结束，函数`Enumerate`也证实了这一点。由$b^3 = e$，有$|H| \leq 3$和$|G| \leq 24$。在$S_4$中，元素$(1\ 2)$和$(2\ 3\ 4)$满足这些关系并生成$S_4$（@exr:pres-von-dyck），所以$|G| = 24$且$G \cong S_4$。

立方体的旋转群置换四条长对角线，由此得到与$S_4$的同构。固定一个顶点的旋转是绕通过该顶点的对角线的旋转，所以该顶点的稳定子群阶为3，8个顶点构成一个轨道。在$S_4$中，每个阶为3的子群都是 Sylow 3-子群，所以它们彼此共轭。因此$H$对应某个顶点$v$的稳定子群，映射$H g \mapsto v \cdot g$把8个陪集与8个顶点对应起来。
:::
