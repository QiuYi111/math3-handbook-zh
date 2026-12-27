---
title: 张量积与系数
---

本节定义了阿贝尔群的张量积以及系数意义下的同调，并计算了$H_n(\mathbb{R}P^2; \mathbb{Z}/2)$。

## 阿贝尔群的张量积

如同 A2（@def:tp-bilinear），若阿贝尔群之间的映射$\beta \colon A \times B \to C$在固定一个变量时对另一个变量是同态，就称它是*双线性的*。

::: definition def:coh-tensor (阿贝尔群的张量积)
设$A$和$B$为阿贝尔群。设$F$是以对$(a, b) \in A \times B$为基的自由阿贝尔群，设$R \subseteq F$是由以下元素生成的子群：
$$ (a + a', b) - (a, b) - (a', b) , \qquad (a, b + b') - (a, b) - (a, b') . $$
$A$与$B$的张量积是$A \otimes B = F / R$。$(a, b)$的类记作$a \otimes b$。
:::

这是**阿贝尔群的张量积**。它就是 A2（@def:tp-tensor-product）中的构造，把其中的$\mathbb{Z}$换成域。由$R$的选取，映射$(a, b) \mapsto a \otimes b$是双线性的。$A \otimes B$中的每个元素都是有限和$\sum_i a_i \otimes b_i$，并且对每个整数$n$有$(n a) \otimes b = n (a \otimes b) = a \otimes (n b)$。特别地，$0 \otimes b = a \otimes 0 = 0$。

如同 A2（@thm:tp-universal），对每个双线性映射$\beta \colon A \times B \to C$，恰有一个同态$\bar{\beta} \colon A \otimes B \to C$满足$\bar{\beta}(a \otimes b) = \beta(a, b)$。对同态$f \colon A \to A'$和$g \colon B \to B'$，它给出映射$f \otimes g \colon A \otimes B \to A' \otimes B'$，满足$a \otimes b \mapsto f(a) \otimes g(b)$。

::: lemma lem:coh-tensor-rules (张量积的规则)
设$A$、$A'$和$B$为阿贝尔群，且$n \ge 1$。

1. $\mathbb{Z} \otimes B \cong B$，由$k \otimes b \mapsto k b$得出。
2. $(A \oplus A') \otimes B \cong (A \otimes B) \oplus (A' \otimes B)$，且对任意族的群的直和也成立。
3. $\mathbb{Z}/n \otimes B \cong B / n B$，由$[k] \otimes b \mapsto k b + n B$得出。
4. $A \otimes B \cong B \otimes A$，由$a \otimes b \mapsto b \otimes a$得出。
:::

::: proof
1. 映射$(k, b) \mapsto k b$是双线性的，因此给出$\mu \colon \mathbb{Z} \otimes B \to B$。映射$b \mapsto 1 \otimes b$是同态$B \to \mathbb{Z} \otimes B$。两个复合都是恒等映射：$\mu(1 \otimes b) = b$，且对每个生成元有$k \otimes b = 1 \otimes k b$。
2. 双线性映射$((a, a'), b) \mapsto (a \otimes b, a' \otimes b)$给出到右边的映射。由包含关系诱导的映射$A \otimes B \to (A \oplus A') \otimes B$和$A' \otimes B \to (A \oplus A') \otimes B$给出回来的映射。两个复合都固定生成元。对一族$(A_i)$，$\bigoplus_i A_i$中的元素只有有限多个非零项，同样的证明适用。
3. 映射$([k], b) \mapsto k b + n B$是良定义的，因为$k$和$k + n$给出的值相差$n b \in n B$。它是双线性的，因此给出映射$\mathbb{Z}/n \otimes B \to B / n B$。映射$b \mapsto [1] \otimes b$在$n B$上为零，因为$[1] \otimes n b = [n] \otimes b = 0$。所以它给出回来的映射，且两个复合都固定生成元。
4. 映射$(a, b) \mapsto b \otimes a$是双线性的，其逆映射也是双线性的。
:::

所以，两个有限生成阿贝尔群的张量积可由它们的循环因子得出（@thm:fab-structure）。由规则3，$\mathbb{Z}/m \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n) \cong \mathbb{Z}/d$，其中$d = \gcd(m, n)$。又$\mathbb{Q} \otimes \mathbb{Z}/n = 0$，因为$\mathbb{Q} = n \mathbb{Q}$；而由规则1和规则2，$\mathbb{Z}^m \otimes \mathbb{Z}^k \cong \mathbb{Z}^{m k}$。

张量积不保持单射。在$\mathbb{Z}$上乘以$2$是单射，但张量上$\mathbb{Z}/2$后，它变成在$\mathbb{Z}/2$上乘以$2$，即零映射。它保持的是正合性的另一半。

::: lemma lem:coh-right-exact (张量积是右正合的)
设$A' \xrightarrow{i} A \xrightarrow{j} A'' \to 0$正合，$B$为阿贝尔群。则$A' \otimes B \xrightarrow{i \otimes 1} A \otimes B \xrightarrow{j \otimes 1} A'' \otimes B \to 0$正合。若$0 \to A' \to A \to A'' \to 0$是分裂正合的，则序列$0 \to A' \otimes B \to A \otimes B \to A'' \otimes B \to 0$也分裂正合。
:::

::: proof
映射$j \otimes 1$是满射，因为当$j(a) = a''$时有$a'' \otimes b = j(a) \otimes b$。又$(j \otimes 1)(i \otimes 1) = j i \otimes 1 = 0$。设$Q$是$A \otimes B$模$i \otimes 1$的像所得的商，于是$j \otimes 1$诱导映射$\bar{j} \colon Q \to A'' \otimes B$。我们来构造$\bar{j}$的逆。对$a'' \in A''$和$b \in B$，选取$a$使$j(a) = a''$，并把$(a'', b)$送到$a \otimes b$在$Q$中的类。另一种选法$a + i(a')$使$a \otimes b$改变$i(a') \otimes b$，而这是像中的元素。所以该映射是良定义的，并且是双线性的。它诱导的同态在生成元上是$\bar{j}$的逆。所以$\bar{j}$是同构，且$j \otimes 1$的核是$i \otimes 1$的像。

对于分裂序列，$A \cong A' \oplus A''$，其中$i$和$j$是包含和投影，再由@lem:coh-tensor-rules的规则2即得结论。
:::

## 带系数的同调

设$C$为链复形，$G$为阿贝尔群。群$C_n \otimes G$连同映射$\partial \otimes 1$构成链复形$C \otimes G$，因为$(\partial \otimes 1)(\partial \otimes 1) = \partial \partial \otimes 1 = 0$。它的同调称为系数在$G$中的**带系数同调**，记作$H_n(C; G)$。对空间$X$，我们记$C_n(X; G) = C_n(X) \otimes G$，并记
$$ H_n(X; G) = H_n(C(X) \otimes G) , \qquad H_n(X, A; G) = H_n(C(X, A) \otimes G) . $$ {#eq:coh-coefficients}
由于$C_n(X)$以奇异单纯形为基是自由的，@lem:coh-tensor-rules的规则1和规则2把$C_n(X; G)$等同于奇异单纯形的有限和$\sum_i g_i \sigma_i$，系数在$G$中。边界是$\partial (g \sigma) = g \, \partial \sigma$，其中$\partial \sigma$如@eq:shom-singular-boundary。映射$f \colon X \to Y$给出链映射$f_\sharp \otimes 1$和$H_n(X; G)$上的映射$f_*$。

第六章和第七章的结果对系数也成立，证明相同：链同伦$s$给出$s \otimes 1$，链分裂序列在$\otimes G$之后仍保持正合（@lem:coh-right-exact）。

在$\mathbb{Z}/2$上，一条链是有限个单纯形组成的集合，其边界是出现奇数次的面的集合。

## 模二的射影平面

取第6.3节中$\mathbb{R}P^2$的 Delta 复形（@prop:shom-rp2）。它有两个顶点$v$和$w$，三条边$a$、$b$、$c$，以及两个三角形$\sigma$和$\tau$，其中
$$ \partial \sigma = b - a + c , \quad \partial \tau = a - b + c , \quad \partial a = \partial b = w - v , \quad \partial c = 0 . $$ {#eq:coh-rp2-boundary}

::: proposition prop:coh-rp2 (系数为$\mathbb{Z}/2$的射影平面) {lean="none: the statement uses simplicial homology with coefficients, which this library has not defined yet"}
对于这个 Delta 复形，当$n = 0, 1, 2$时，$H^\Delta_n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$，并且当$n \ge 3$时，这些群是$0$。度数为$2$的类是$\sigma + \tau$的类。
:::

::: proof
在模$2$的意义下，边界是$\partial \sigma = \partial \tau = a + b + c$、$\partial a = \partial b = v + w$和$\partial c = 0$。在度数为$2$时，闭链是$0$和$\sigma + \tau$，因此$H_2 \cong \mathbb{Z}/2$。在度数为$1$时，闭链$x a + y b + z c$是满足$x + y = 0$（在$\mathbb{Z}/2$中）的那些。它们在$\mathbb{Z}/2$上构成一个维数为$2$的空间，基为$a + b$和$c$。边界们张成由$a + b + c$张成的一条直线。因此$H_1$的维数是$2 - 1 = 1$，而$c$的类生成它。在度数为$0$时，边界由$v + w$张成，因此$H_0 \cong (\mathbb{Z}/2)^2 / \langle v + w \rangle \cong \mathbb{Z}/2$。
:::

整数群$H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0$与$\mathbb{Z}/2$作张量积得到$\mathbb{Z}/2, \mathbb{Z}/2, 0$。因此$H_2(\mathbb{R}P^2; \mathbb{Z}/2)$不是$H_2(\mathbb{R}P^2) \otimes \mathbb{Z}/2$。新类$\sigma + \tau$是模$2$下的一个闭链，但它的整数边界是$2 c$。第9.5节用下一节的群$\operatorname{Tor}$来衡量这种效应。

::: check chk:coh-coefficients
1. 计算$\mathbb{Z}/4 \otimes \mathbb{Z}/6$和$(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$。
2. $2 \otimes 1 = 0$在$\mathbb{Z} \otimes \mathbb{Z}/2$中吗？$2 \otimes 1 = 0$在$2 \mathbb{Z} \otimes \mathbb{Z}/2$中吗，其中$2 \mathbb{Z} \subseteq \mathbb{Z}$？
3. 由只有一个顶点和一条边的 Delta 复形，计算$H_n(S^1; \mathbb{Z}/2)$。
:::
