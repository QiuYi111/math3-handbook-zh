---
title: 答案与解法
---

## 自我检测

::: answer chk:kan-induced
1. 由@eq:kan-counts得$|G \times_H X| = [G : H] \, |X| = 2 \cdot 2 = 4$。这里$X$是$H$作用于自身，因此$[g, h] \mapsto g + h$是到$G$作用于自身的同构，且轨道有$1$个。
2. 关系$(g h, x) \sim (g, h \cdot x)$使$x$留在$X$或$X'$中，因此每个类位于$G \times X$或$G \times X'$中。把$(g, x)$的类映到$G \times_H X$或$G \times_H X'$中同一个类的映射是双射，并与$G$的作用交换。
3. 若$H = \{e\}$，则条件$\varphi(h g) = h \cdot \varphi(g)$对所有映射成立。因此$\operatorname{Hom}_H(G, X)$是所有映射$G \to X$的集合，共有$2^3 = 8$个元素。
:::

::: answer chk:kan-definition
1. 变换$\alpha \colon F \Rightarrow S K$给出$\beta = \alpha K^{-1} \colon F K^{-1} \Rightarrow S$和$\beta K = \alpha$。反过来，$\beta K = \alpha$推出$\beta = \alpha K^{-1}$。因此$\beta \mapsto \beta K$是双射，它就是@eq:kan-left取$\eta = 1$的情形。右 Kan 扩张是对偶的。
2. 从空函子到$S \circ K$的变换恰好有一个。从常数函子$0$到$S$的变换也恰好有一个，因为每个分量$0 \to S(d)$都是唯一的。因此，@eq:kan-left的两边都只有一个元素。
3. 由@eq:kan-pointwise的对偶，$(\operatorname{Ran}_K F)(0)$是$(0 \downarrow K)$上的极限，它有且仅有一个对象，因此它是$1$。$\mathsf{2}$中不存在态射$1 \to 0$，因此$(1 \downarrow K)$是空的，而$(\operatorname{Ran}_K F)(1)$是终止对象$2$。因此$\operatorname{Ran}_K F$将$0 \to 1$送到$1 \le 2$。
:::

::: answer chk:kan-pointwise
1. 由于$0 \le K(c)$对每个$c$，这些对象是$x$、$y$和$z$，每个对象都有唯一的态射$0 \to K(c)$。态射是$3$恒等态射以及$x \to z$和$y \to z$。极限是满足$a = c$和$b = c$的三元组$(a, b, c)$的集合，因此它有$2$个元素。
2. $(K \downarrow d)$这个范畴是空的，因此$(\operatorname{Lan}_K F)(d)$是$\mathcal{E}$的初始对象。
3. 范畴$(i \downarrow \ast)$是作用在$G$的$2$个元素上的离散范畴，因此$(\operatorname{Lan}_i X)(\ast) = G \times X$有$6$个元素。对偶地，$(\operatorname{Ran}_i X)(\ast)$是$X$的$2$个拷贝的积，有$3^2 = 9$个元素。
:::

::: answer chk:kan-adjoints
1. 类别$(4 \downarrow G)$是$\{y : 4 \le 3 y\} = \{2\}$，其在$Q$中的极限是最小元素$2$。因此$(\operatorname{Ran}_G 1_Q)(4) = 2 = \lceil 4/3 \rceil = F(4)$。
2. 由@thm:kan-adjoints结合$F = \Delta$与$G$的乘积函子，$(A, B) \mapsto A \times B$是$\operatorname{Lan}_{\Delta} 1_{\mathsf{Set}}$。单位$X \to X \times X$是对角映射$x \mapsto (x, x)$。
3. 由@eq:kan-pointwise可知，$(\operatorname{Lan}_c \{\ast\})(d)$是每个态射$1 \to d$对应一个点的余积。因此，在$0$处为$\varnothing$，在$1$处为一个点，即为$\operatorname{Hom}(1, -)$。
:::

::: answer chk:kan-density
1. 这些对象是 $(0, b)$、$(1, a)$ 和 $(1, a')$。由于 $P(u)(a) = P(u)(a') = b$，非恒等的态射是 $u \colon (0, b) \to (1, a)$ 和 $u \colon (0, b) \to (1, a')$。
2. 元素范畴的对象是$(0, v)$和$(1, e)$，态射是$s, t \colon (0, v) \to (1, e)$。所以余极限把同一个区间两端粘到一个点上，得到一个圆周。
3. 从$x$到$x$的一条边是路径$\gamma \colon [0, 1] \to X$，具有$\gamma(0) = \gamma(1) = x$，即在$x$上的一个环。
:::

::: answer chk:kan-coends
1. 群 $\mathbb{Z}/3$是阿贝尔群，因此每个共轭类只有一个元素，中心就是整个群。余端和端都各有 $3$个元素。
2. 余端是在关系$u \colon 0 \to 1$下的$\{1_0, 1_1\}$，该关系用到$\mathcal{C}(1, 0) = \varnothing$的元素。所以余端有$2$个元素。端是满足$x_c = 1_c$的族$(x_0, x_1)$，而$u$的条件写成$u = u$，所以端有$1$个元素，即恒等变换。
3. 映射$[a, h] \mapsto a h$是良定义的，因为$(a h', h)$和$(a, h' h)$都映射到$a h' h$。映射$a \mapsto [a, e]$是它的逆，因为$[a, h] = [a h, e]$。
:::

::: answer chk:kan-compute
1. 每条链中的每个对象$c$都有一个态射$c \to 2$，而$(K \downarrow 2)$就是这条链本身，包含$3$个对象和$6$个态射。
2. $(0, 1)$与$(1, 2)$的余等化子把$0$与$1$粘合，把$1$与$2$粘合。所以 Lan 在锥顶点有$1$个元素。
3. 对于$g \colon d \to e$及$(e \downarrow K)$中的对象$(c, a)$，态射$a \colon e \to K(c)$仅在右侧与$g$复合。因此$a \circ g \colon d \to K(c)$是$(d \downarrow K)$中的对象，而$g \circ a$未定义。
:::

## 练习题

::: solution exr:kan-restriction-functor
$\beta K$ 的分量是 $\beta_{K(c)}$，并且它们是自然的，因为 $\beta$ 在态射 $K(f)$ 处是自然的。然后是 $(\beta' \circ \beta) K = \beta' K \circ \beta K$ 和 $1_S K = 1_{S K}$，这对每个分量都成立。一个 $G$-集是由 @prop:fnt-actions 给出的函子 $\mathsf{B}G \to \mathsf{Set}$，而等变映射是自然变换。所以限制是 $i \colon \mathsf{B}H \to \mathsf{B}G$ 的 $i^\ast$，并且它是一个函子。
:::

::: solution exr:kan-colimit-point
由@prop:kan-limits可知，$\operatorname{Lan}_{!} F$是余积，有$2 + 3 + 4 = 9$个元素，单位是三个余投影。右 Kan 扩张是积，有$2 \cdot 3 \cdot 4 = 24$个元素，余单位是三个投影。
:::

::: solution exr:kan-trivial-induced
映射$[g, x] \mapsto (g H, x)$是良定义的，因为$(g h, x)$和$(g, h \cdot x) = (g, x)$映射到$(g H, x)$。映射$(g H, x) \mapsto [g, x]$是良定义的，因为$[g h, x] = [g, h \cdot x] = [g, x]$，且它是逆映射。两者都与$G$的作用相容。对于$|X| = 3$，$G$-集有$3 \cdot 3 = 9$个元素，分为$3$个$G/H \times \{x\}$个$3$元素的轨道。
:::

::: solution exr:kan-comma-identity
一个对象$(1_{\mathcal{D}} \downarrow d)$是有序对$(c, a)$带有$a \colon c \to d$。一个态射$(c, a) \to (d, 1_d)$是带有$h$的$1_d \circ h = a$，因此$h = a$是唯一的。所以$(d, 1_d)$是终对象。在一个具有终对象的范畴$t$上取余极限，就是取在$t$处的值，因此@eq:kan-pointwise给出$(\operatorname{Lan}_{1} F)(d) = F(d)$，其中$\eta$是恒等态射。同样地，$(d, 1_d)$在$(d \downarrow 1_{\mathcal{D}})$中是始对象，极限是$F(d)$。
:::

::: solution exr:kan-induced-orbits
关系$(g h, x) \sim (g, h \cdot x)$本身就是等价关系，因为$H$是一个群。所以$[g, x] = [e, x']$当且仅当$g \in H$且$x' = g \cdot x$。每个类$[g, x] = g \cdot [e, x]$都在$[e, x]$的轨道中。$[e, x]$和$[e, x']$的轨道相交，当且仅当对某个$g$有$[e, x'] = [g, x]$，也就是$x' \in H x$。这就给出了轨道间的双射。另外，$g \cdot [e, x] = [e, x]$当且仅当$g \in H$且$g \cdot x = x$，所以稳定子是$H_x$。由轨道-稳定子双射，$[e, x]$的轨道同构于$G/H_x$。所以$|G \times_H X| = \sum [G : H_x] = [G : H] \sum [H : H_x] = [G : H] \, |X|$，其中每一项对应一个$H$-轨道$H x$，因为$[H : H_x] = |H x|$。
:::

::: solution exr:kan-coinduced
设 $s = (1\,2)$ 和 $t = (1\,2\,3)$。$H$ 的右陪集为 $H$、$H t$ 和 $H t^2$。映射 $\varphi$ 由值 $(\varphi(e), \varphi(t), \varphi(t^2)) \in \{0, 1\}^3$ 决定，然后得到 $\varphi(s g) = 1 - \varphi(g)$。因此共有 $8$ 个映射。群作用于 $(g' \cdot \varphi)(g) = \varphi(g g')$。在 $\{e, t, t^2\}$ 上恒定的两个映射被 $t$ 固定，它们构成一个包含 $2$ 个元素的轨道。其余 $6$ 个映射构成一个轨道，在该轨道上 $S_3$ 作用自由。
:::

::: solution exr:kan-discrete-inclusion
范畴$(K \downarrow 0)$只有一个对象$(0, 1_0)$，所以$(\operatorname{Lan}_K F)(0) = A$。范畴$(K \downarrow 1)$是离散的，对象为$(0, u)$和$(1, 1_1)$，所以$(\operatorname{Lan}_K F)(1) = A \sqcup B$，且$u$上的映射是$A$的包含。对偶地，$(0 \downarrow K)$是离散的，有两个对象，而$(1 \downarrow K)$只有一个，所以$\operatorname{Ran}_K F$是投影$A \times B \to B$。Lan 的大小是$2$和$5$，Ran 的大小是$6$和$3$。
:::

::: solution exr:kan-discrete-presheaf
$\operatorname{el}(P)$的态射是$\mathcal{C}$的态射，因此是恒等态射，所以$\operatorname{el}(P)$是离散的。离散范畴上的余极限是余积。所以@eq:kan-density就是$P \cong \coprod_c \coprod_{p \in P(c)} \mathsf{y}(c)$，其中$\mathsf{y}(c)$有$|P(c)|$个拷贝。
:::

::: solution exr:kan-end-nat-compute
积有$2^2 \cdot 2 = 8$个族$(\alpha_0, \alpha_1)$。$u$的条件是$G(u) \circ \alpha_0 = \alpha_1 \circ F(u)$，即对两个$x$都成立$\alpha_0(x) = \alpha_1(0)$。所以$\alpha_0$是常值的，值为$\alpha_1(0)$，端有$2$个族。
:::

::: solution exr:kan-adjoint-pointwise
为每个$F$选择@thm:kan-pointwise的余极限，得到$(\operatorname{Lan}_K F, \eta^F)$。对于$\tau \colon F \Rightarrow F'$，@eq:kan-left恰好给出一个$\operatorname{Lan}_K \tau$，满足$(\operatorname{Lan}_K \tau) K \circ \eta^F = \eta^{F'} \circ \tau$。唯一性给出$\operatorname{Lan}_K(\tau' \circ \tau) = \operatorname{Lan}_K \tau' \circ \operatorname{Lan}_K \tau$和$\operatorname{Lan}_K 1 = 1$。每个$(\operatorname{Lan}_K F, \eta^F)$都是从$F$到$K^\ast$的万有箭头，因此@thm:adj-universal-arrows给出$\operatorname{Lan}_K \dashv K^\ast$，其单位为$\eta$。
:::

::: solution exr:kan-ran-pointwise
对于每一个$d$，令$(R(d), \rho^d)$是$F \circ P_d$在$(d \downarrow K)$上的极限。对于$g \colon d \to d'$，族$\rho^d_{(c, a \circ g)}$在对象$(c, a)$上属于$(d' \downarrow K)$构成一个锥，且$R(g) \colon R(d) \to R(d')$是具有$\rho^{d'}_{(c, a)} \circ R(g) = \rho^d_{(c, a \circ g)}$的唯一态射。唯一性使$R$成为一个函子。设定$\varepsilon_c = \rho^{K(c)}_{(c, 1_{K(c)})}$。给定$S$和$\alpha \colon S K \Rightarrow F$，态射$\alpha_c \circ S(a) \colon S(d) \to F(c)$构成一个锥，因为$F(h) \circ \alpha_c \circ S(a) = \alpha_{c'} \circ S(K(h) \circ a)$。因此存在唯一的$\beta_d$满足$\rho^d_{(c, a)} \circ \beta_d = \alpha_c \circ S(a)$。$R(g) \circ \beta_d$和$\beta_{d'} \circ S(g)$在每个$\rho^{d'}_{(c, a)}$下都给出$\alpha_c \circ S(a \circ g)$，所以$\beta$是自然的。在$(c, 1_{K(c)})$处得到$\varepsilon_c \circ \beta_{K(c)} = \alpha_c$。反过来，每个满足$\varepsilon \circ \beta K = \alpha$的$\beta$都满足$\rho^d_{(c, a)} \circ \beta_d = \varepsilon_c \circ R(a) \circ \beta_d = \varepsilon_c \circ \beta_{K(c)} \circ S(a)$，因此就是上面那个。
:::

::: solution exr:kan-density-covariant
函子 $F$ 是定义在 $\mathcal{C}^{\mathrm{op}}$ 上的预层。对它而言，范畴元素中的态射 $(c', p') \to (c, p)$ 是 $\mathcal{C}$ 中的态射 $f \colon c \to c'$，且满足 $F(f)(p) = p'$。在 @def:yon-elements 的意义下，这是 $\operatorname{el}(F)$ 中的态射 $(c, p) \to (c', p')$，所以索引范畴是 $\operatorname{el}(F)^{\mathrm{op}}$。$c$ 在 $\mathcal{C}^{\mathrm{op}}$ 上的可表示预层是 $\operatorname{Hom}_{\mathcal{C}}(c, -)$。因此，对 $\mathcal{C}^{\mathrm{op}}$ 有 @thm:kan-density，得到 $\operatorname{el}(F)^{\mathrm{op}}$ 上的 $F \cong \operatorname{colim} \operatorname{Hom}(c, -)$。在 $(c, p)$ 处的余投射是 @cor:yon-covariant 的变换 $f \mapsto F(f)(p)$。
:::

::: solution exr:kan-yoneda-unique
在第二部分中，从余极限 @eq:kan-realization 到 $e$ 的态射是一个余锥。它是一个族 $\varphi_{(c, p)} \in \mathcal{E}(F(c), e) = R(e)(c)$，对每个 $f \colon (c, p) \to (c', p')$ 都满足 $\varphi_{(c', p')} \circ F(f) = \varphi_{(c, p)}$。当 $P(f)(p') = p$ 时，该条件表示 $R(e)(f)(\varphi_{(c', p')}) = \varphi_{(c, p)}$。因此，族 $p \mapsto \varphi_{(c, p)}$ 是自然变换 $P \Rightarrow R(e)$，而每个变换对应一个余锥。这个双射在 $P$ 和 $e$ 中都是自然的。

现在由 @exr:kan-adjoint-pointwise，并利用 @eq:kan-left 中的唯一性，令 $\Phi(F) = \operatorname{Lan}_{\mathsf{y}} F$ 为 $F$ 的函子。由 @thm:kan-yoneda-extension，它是左伴随，因此保持余极限。令 $\Psi(L) = L \circ \mathsf{y}$。由第1部分，单位给出 $F \cong \Psi \Phi(F)$，它关于 $F$ 是自然的。第3部分给出 $\Phi \Psi(L) \cong L$。这个同构是对同构 $L \circ \mathsf{y} \cong L \circ \mathsf{y}$ 应用 @eq:kan-left 得到的，所以它关于 $L$ 是自然的。保持余极限的函子构成满子范畴，所以 $\Phi$ 和 $\Psi$ 是互逆的等价。
:::

::: solution exr:kan-prove-adjoints
映射 $\beta_Y$ 从 $A G(Y)$ 到 $S(Y)$，作为自然变换的复合，它关于 $Y$ 是自然的。$\alpha$ 在 $\eta_X$ 处的自然性和 @thm:adj-unit-counit 的三角恒等式 $\varepsilon_{F(X)} \circ F(\eta_X) = 1$ 给出
$$ \beta_{F(X)} \circ A(\eta_X) = S(\varepsilon_{F(X)}) \circ S F(\eta_X) \circ \alpha_X = \alpha_X . $$
因此 $\beta F \circ A \eta = \alpha$。反过来，设 $\beta'$ 为任意满足 $\beta' F \circ A \eta = \alpha$ 的变换。另一个三角恒等式 $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ 和 $\beta'$ 在 $\varepsilon_Y$ 处的自然性给出
$$ \beta'_Y = \beta'_Y \circ A G(\varepsilon_Y) \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \beta'_{F G(Y)} \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \alpha_{G(Y)} . $$
所以 $\beta' = \beta$。
:::

::: solution exr:kan-realization
让 $F$ 将 $[n]$ 映射到标准单纯复形 $\Delta^n = \{t \in \mathbb{R}^{n+1} : t_i \ge 0, \sum t_i = 1\}$，并将单调映射映射到顶点上的仿射映射。根据 @eq:kan-realization，一个单纯复形 $X$ 的实现是所有单纯形 $\Delta^n$ 的余极限，每个对应于 $X$ 中的一个 $n$-单纯形 $x$，沿面和退化关系粘合而成。对于 $X = \mathsf{y}([n])$，范畴的元素具有终对象 $([n], 1_{[n]})$，因此余极限是 $\Delta^n$。根据 @thm:kan-yoneda-extension 的第2部分，右伴随将一个空间 $T$ 映射到具有 $n$-单纯形 $\operatorname{Hom}(\Delta^n, T)$ 的单纯复形，即奇异复形。
:::

::: solution exr:kan-nerve
由 @thm:kan-yoneda-extension 的第2部分，$R(\mathcal{A})([n]) = \operatorname{Hom}([n], \mathcal{A})$，即 $\mathcal{A}$ 中 $n$ 个可合成态射组成的弦。这就是神经。神经的映射把对象映到对象，把态射映到态射，而 $2$-单纯形迫使它保持复合。一个 $n$-单纯形由其 $n$ 条边确定，所以该映射恰好来自一个函子，神经是全忠实的。左伴随是链 $[n]$ 在 $X$ 的单纯形上的余极限。每条链 $[n]$ 由其边 $i \to i + 1$ 生成。所以余极限是由 $1$-单纯形生成的范畴，对每个具有边 $f$、$g$ 和 $h$ 的 $2$-单纯形有 $h = g \circ f$，且每个退化 $1$-单纯形对应恒等态射。
:::

::: solution exr:kan-compute
程序构建 $K$ 和测试 `TestCoequalizerAsLan` 中的随机映射，调用 `Lan` 和 `Ran`，并将 `L.Size[2]` 与 `finlim.Coequalizer` 的计数结果进行比较。没有从 $2$ 到 $0$ 或到 $1$ 的态射，因此 $(2 \downarrow K)$ 为空。对空范畴的极限是一个终对象，所以 Ran 在 $2$ 处有一个元素。
:::

::: solution exr:kan-lean
伴随是 `L.lanAdjunction H`:

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) :=
  ⟨L.lanAdjunction H⟩
```

该陈述使用了`Nonempty`，因为伴随是数据，而`lanAdjunction`是不可计算的。

:::
