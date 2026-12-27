---
title: 反射子范畴
---

在@prop:adj-abelianization中，右伴随是阿贝尔群到群的包含函子。阿贝尔群构成$\mathsf{Grp}$的一个满子范畴，左伴随以最佳方式使每个群变为阿贝尔群。本节研究这类伴随。

::: definition def:adj-reflective (反射子范畴)
设$\mathcal{A}$是范畴$\mathcal{C}$的一个满子范畴，包含函子为$I \colon \mathcal{A} \to \mathcal{C}$。当$I$具有左伴随函子$R \colon \mathcal{C} \to \mathcal{A}$时，$\mathcal{A}$是$\mathcal{C}$的**反射子范畴**。我们称$R(X)$为$X$在$\mathcal{A}$中的反射。
:::

::: lean def:adj-reflective
:::

由@thm:adj-universal-arrows可知，$\mathcal{A}$是反射的，当且仅当$\mathcal{C}$的每个对象$X$都有一个态射$\eta_X \colon X \to R(X)$映入$\mathcal{A}$的某个对象，并满足一个性质。从$X$到$\mathcal{A}$中任一对象的每个态射，都以恰好一种方式通过$\eta_X$分解。下一定理表明，反射不改变$\mathcal{A}$中的对象。这对右伴随为完全忠实的每个伴随都成立。

::: theorem thm:adj-reflective (完全忠实的伴随)
设$F \dashv G$为一个伴随，其中$F \colon \mathcal{C} \to \mathcal{D}$，单位为$\eta$，余单位为$\varepsilon$。

1. $G$完全忠实当且仅当每个$\varepsilon_Y$是同构。
2. $F$完全忠实当且仅当每个$\eta_X$是同构。
:::

::: proof
1. 设$Y$和$Y'$是$\mathcal{D}$中的对象，并设$b \colon Y \to Y'$。余单位是$\varepsilon_Y = \varphi^{-1}(1_{G(Y)})$。在@eq:adj-natural中令$u = 1$、$h = \varepsilon_Y$和$k = b$：
$$ \varphi(b \circ \varepsilon_Y) = G(b) \circ \varphi(\varepsilon_Y) = G(b) . $$
所以从$\mathcal{D}(Y, Y')$到$\mathcal{C}(G(Y), G(Y'))$的映射$b \mapsto G(b)$是先做映射$\varepsilon_Y^\ast \colon b \mapsto b \circ \varepsilon_Y$，再做双射$\varphi$。因此$G$完全忠实当且仅当对所有$Y$和$Y'$，$\varepsilon_Y^\ast \colon \mathcal{D}(Y, Y') \to \mathcal{D}(F(G(Y)), Y')$都是双射。如果$\varepsilon_Y$是同构，那么与$\varepsilon_Y^{-1}$复合是$\varepsilon_Y^\ast$的逆。反之，设每个$\varepsilon_Y^\ast$都是双射。在$Y' = F(G(Y))$的条件下，存在一个$s \colon Y \to F(G(Y))$，使得$s \circ \varepsilon_Y = 1_{F(G(Y))}$。于是$(\varepsilon_Y \circ s) \circ \varepsilon_Y = \varepsilon_Y = 1_Y \circ \varepsilon_Y$，并且由于$\varepsilon_Y^\ast$对$Y' = Y$是一一的，$\varepsilon_Y \circ s = 1_Y$。所以$\varepsilon_Y$是同构，其逆为$s$。
2. 设$a \colon X \to X'$在$\mathcal{C}$中。单位是$\eta_{X'} = \varphi(1_{F(X')})$。在@eq:adj-natural-inverse中令$k = 1$、$f = \eta_{X'}$和$u = a$：$\varphi^{-1}(\eta_{X'} \circ a) = F(a)$。所以$a \mapsto F(a)$是先做映射$a \mapsto \eta_{X'} \circ a$，再做双射$\varphi^{-1}$。如同第一部分，这些映射对所有$X$和$X'$都是双射，当且仅当每个$\eta_{X'}$都是同构。
:::

::: lean thm:adj-reflective
:::

对于反射子范畴，@thm:adj-reflective说明，对$\mathcal{A}$中的每个对象$A$，余单位$\varepsilon_A \colon R(I(A)) \to A$都是同构。由第二个三角恒等式$I(\varepsilon_A) \circ \eta_{A} = 1_A$，$\eta_A$也是同构。已经在$\mathcal{A}$中的对象是它自己的反射。

## 代数与拓扑中的四个反射

阿贝尔群构成$\mathsf{Grp}$的一个反射子范畴，其反射为$G \mapsto G^{\mathrm{ab}}$，单位为$\pi_G$。在@prop:adj-abelianization中，余单位是同构的，正如@thm:adj-reflective所预测的那样。

无挠阿贝尔群构成$\mathsf{Ab}$的一个反射子范畴。设$T(A)$是阿贝尔群$A$的挠子群，即有限阶元素的集合。商$A/T(A)$是无挠的：如果$n(a + T(A)) = 0$且$n \ge 1$，那么$na$有有限阶$m$，所以$mn a = 0$且$a \in T(A)$。映入无挠群的同态$f \colon A \to B$把有限阶元素映为有限阶元素，而这样的元素是$0$。所以$f$在$T(A)$上为零，它通过商映射$A \to A/T(A)$以恰好一种方式分解。例如，$\mathbb{Z} \oplus \mathbb{Z}/6$的反射是$\mathbb{Z}$。

豪斯多夫空间构成$\mathsf{Top}$的一个反射子范畴$\mathsf{Haus}$。这个反射把任何连续映入豪斯多夫空间的映射都无法区分的点识别为同一类。

::: proposition prop:adj-hausdorff (豪斯多夫反射)
设$X$为拓扑空间，设$E$为$X$上满足商空间$X/{\sim}$是豪斯多夫空间的等价关系${\sim}$的集合。设$R$为$E$中所有关系的交集，设$q \colon X \to X/R$为商映射。则$X/R$是豪斯多夫空间，每个映入豪斯多夫空间$H$的连续映射$f \colon X \to H$都恰好以一种方式写成$\bar f \circ q$，其中$\bar f \colon X/R \to H$是连续映射。
:::

::: proof
对于$E$中的${\sim}$，商映射$X \to X/{\sim}$在$R$的每个类上为常数，因此通过$q$由连续映射$X/R \to X/{\sim}$分解（G1，@thm:spq-quotient-universal）。这些映射共同给出一个连续映射$j \colon X/R \to \prod_{\sim \in E} X/{\sim}$（@thm:spq-product-universal）。映射$j$是一一的：如果$R$的两个类有相同的像，那么它们的点被$E$中的每个${\sim}$所关联，因此它们被$R$关联。豪斯多夫空间的乘积仍是豪斯多夫空间，而连续单射映入豪斯多夫空间的空间也是豪斯多夫空间，因为不相交的开集拉回为不相交的开集。所以$X/R$是豪斯多夫空间。

设$f \colon X \to H$连续，并当$f(x) = f(x')$时令$x \sim_f x'$。由@thm:spq-quotient-universal知，$f$诱导出一个连续单射$X/{\sim_f} \to H$，所以$X/{\sim_f}$是豪斯多夫空间，且${\sim_f}$在$E$中。因此$R \subseteq {\sim_f}$，且$f$在$R$的每个类上为常数。再由@thm:spq-quotient-universal知，对恰好一个连续映射$\bar f$有$f = \bar f \circ q$。
:::

::: lean prop:adj-hausdorff
:::

第四个反射是 G1 中的 Stone-Čech 紧化。设$\mathsf{CHaus}$是$\mathsf{Top}$中紧致豪斯多夫空间构成的满子范畴。G1 为完全正则空间$X$构造了$\beta X$，但这个构造对每个空间都适用。

::: proposition prop:adj-stone-cech (紧致豪斯多夫空间是反射的)
设$X$为拓扑空间，设$J$为连续映射$X \to [0, 1]$的集合，设$e \colon X \to [0, 1]^J$为映射$e(x) = (u(x))_{u \in J}$。设$\beta X$为$e(X)$的闭包。则$\beta X$是紧致豪斯多夫空间，每个映入紧致豪斯多夫空间$K$的连续映射$f \colon X \to K$都恰好以一种方式写成$\bar f \circ e$，其中$\bar f \colon \beta X \to K$是连续映射。所以$\mathsf{CHaus}$是$\mathsf{Top}$的反射子范畴。
:::

::: proof
阅读@thm:tych-stone-cech的证明中的存在性部分，其中$X$取这个空间。这个证明只用$X$的完全正则性来证明$e$是嵌入。其余部分，即$\beta X$的紧致性、$\bar f = e_K^{-1} \circ \varphi$的构造，以及由$e(X)$的稠密性得到的唯一性，对每个空间$X$都成立。所以$(\beta X, e)$是从$X$到包含函子$\mathsf{CHaus} \to \mathsf{Top}$的泛箭头，而@thm:adj-universal-arrows给出左伴随$\beta$。
:::

::: lean prop:adj-stone-cech
:::

当$X$是完全正则空间时，$e$是嵌入，$\beta X$是G1的Stone–Čech紧化。当$X$不完全正则时，单位$e$可能把不同的点等同起来。@fig:adj-stone-cech展示了有限空间这一极端情形。有限Hausdorff空间是离散空间，到离散空间的连续映射在每个连通分支上是常值映射（G1，@thm:tcon-image）。有限空间只有有限多个连通分支，每个连通分支都是闭集，因此也都是开集。所以从$X$到紧Hausdorff空间的映射是连续的，当且仅当它在每个连通分支上是常值的，而有限空间的反射是其连通分支构成的离散集。

::: figure fig:adj-stone-cech {fig=f6-adj-stone-cech width=0.85}
普遍映射 $X \to \beta X$ 以及一个映射到紧豪斯多夫空间的扩张。左图：单位 $\eta \colon X \to \beta X$，一个从 $X$ 到紧豪斯多夫空间 $K$ 的连续映射 $f$，以及一条用虚线表示的连续映射 $\bar f \colon \beta X \to K$，满足 $\bar f \circ \eta = f$。右图：有限空间的反射。有限豪斯多夫空间是离散的，因此 $\beta X$ 是 $X$ 的连通分支的集合，而 $\eta$ 将每个点映到它所在的分支。这里 $X$ 的点为 $1$、$2$、$3$、$4$，开集由 $\{1\}$、$\{1, 2\}$、$\{3\}$ 和 $\{3, 4\}$ 生成。程序列出了不超过 $3$ 个点的所有拓扑，并验证其中豪斯多夫拓扑都是离散的。然后，它对 $3$ 个点上的 $29$ 种拓扑逐一处理，也处理图中所示的空间 $X$。对每一种情况，它检查到至多 $3$ 个点的离散空间 $K$ 的连续映射恰好是映射 $k \circ \eta$，并且每个这样的映射恰好对应唯一的映射 $k$，把它从各分支映到 $K$。
:::

在这些情形中，反射是 $X$ 的商，或是 $X$ 的像的闭包。这是普遍现象：反射的单位通过把元素等同起来或加入极限，来强制得到某种性质。

## 一个非反射的子范畴

这些域构成$\mathsf{Field}$的满子范畴$\mathsf{CRing}$，因为域之间的环同态是域同态。这个子范畴不具备反射性。若存在$\mathbb{Z}$的反射，则应有一个域$K$，以及一个同态$\mathbb{Z} \to K$，使得每个同态$\mathbb{Z} \to L$到域都可经由该同态分解。由于$\mathbb{Z}$在$\mathsf{CRing}$中是初始对象，这样的$K$将对每个域恰好有一个同态。如同@sec:adj-free所示，$K$将同时映射到$\mathbb{F}_2$和$\mathbb{Q}$，这是不可能的。对于一个整环$D$，其分式域是另一种类型的反射，其态射为单同态（@exr:adj-fractions）。

::: check chk:adj-reflective
1. 计算$\mathbb{Z}/4 \oplus \mathbb{Z}^2 \oplus \mathbb{Q}/\mathbb{Z}$在无挠阿贝尔群中的反射。
2. 设 $X = \{1, 2\}$，其开集为 $\varnothing$、$\{1\}$ 和 $X$。计算 $X$ 的豪斯多夫反射，以及从 $X$ 到具有 $3$ 个点的离散空间的连续映射数目。
3. 在 @prop:adj-discrete-indiscrete 的伴随 $D \dashv U$ 中，$D$ 是否完全忠实？$U$ 呢？请用 @thm:adj-reflective。
:::
