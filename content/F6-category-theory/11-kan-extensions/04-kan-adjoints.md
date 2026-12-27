---
title: 伴随作为Kan扩展
---

本节说明伴随函子就是Kan扩张，并说明左伴随保持左Kan扩张。

## 伴随

::: theorem thm:kan-adjoints (伴随是 Kan 扩展)
设$F \colon \mathcal{C} \to \mathcal{D}$是$G \colon \mathcal{D} \to \mathcal{C}$的左伴随，单位为$\eta \colon 1_{\mathcal{C}} \Rightarrow G F$，余单位为$\varepsilon \colon F G \Rightarrow 1_{\mathcal{D}}$。对每个函子$A \colon \mathcal{C} \to \mathcal{E}$，序对$(A G, A \eta)$是$A$沿$F$的左Kan扩张。特别地，
$$ G \cong \operatorname{Lan}_F 1_{\mathcal{C}} , \qquad F \cong \operatorname{Ran}_G 1_{\mathcal{D}} , $$ {#eq:kan-adjoints}
其单位为$\eta$，余单位为$\varepsilon$。
:::

::: proof
设$S \colon \mathcal{D} \to \mathcal{E}$是一个函子，且设$\alpha \colon A \Rightarrow S F$。满足$\beta F \circ A \eta = \alpha$的自然变换$\beta$就是$\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$。由@thm:adj-unit-counit的两条三角恒等式可知它满足@eq:kan-left，并且是唯一的；@exr:kan-prove-adjoints对此作了展开。对$A = 1_{\mathcal{C}}$，这是@eq:kan-adjoints的前一半。后一半是伴随$G^{\mathrm{op}} \dashv F^{\mathrm{op}}$的对偶陈述。
:::

::: lean thm:kan-adjoints
:::

如果每个函子$A$都保持某个Kan扩张，如同定理中那样，那么这个Kan扩张称为绝对的。对@eq:kan-adjoints的后一半有反过来的结论：函子$G \colon \mathcal{D} \to \mathcal{C}$有左伴随，当且仅当$\operatorname{Ran}_G 1_{\mathcal{D}}$存在且被$G$保持，此时左伴随为$\operatorname{Ran}_G 1_{\mathcal{D}}$[@maclane1998，第X.7节]。

在作为范畴的偏序集中，余极限就是最小上界。因此@eq:kan-pointwise和@eq:kan-adjoints给出Galois连接的上伴随公式$G(y) = \max \{ x : F(x) \le y \}$（@def:adj-galois）。@fig:kan-adjoints对某个$F$计算了这个公式。

::: figure fig:kan-adjoints {fig=f6-kan-adjoints width=0.95}
用于伽罗瓦连接 $F(x) = \lceil x/3 \rceil$ 的右伴随，看作左 Kan 扩张。左侧：链 $P = \{0, 1, 2, 3, 4, 5, 6\}$ 和 $Q = \{0, 1, 2\}$，其中 $F \colon P \to Q$ 用墨色表示，其右伴随 $G(y) = 3 y$ 用强调色表示。右侧：逗号范畴 $(F \downarrow 1) = \{x : F(x) \le 1\} = \{0, 1, 2, 3\}$。它的最大元素是 $3$，因此它在 $P$ 中的余极限是 $3 = G(1)$。在所有单调映射 $L \colon Q \to P$（$84$ 个）中，$G$ 是满足对所有 $x$ 都有 $x \le L(F(x))$ 的最小一个，这正是 $\operatorname{Lan}_F(1_P)$ 的普遍性质。在所有单调映射 $R \colon P \to Q$（$36$ 个）中，$F$ 是满足对所有 $y$ 都有 $R(G(y)) \le y$ 的最大一个，因此 $F = \operatorname{Ran}_G(1_Q)$。
:::

另外两个伴随关系给出另外两个实例。

1. *自由幺半群。* 设 $F \colon \mathsf{Set} \to \mathsf{Mon}$ 把集合映射到由该集合上所有词组成的自由幺半群，设 $U$ 是遗忘函子。则 $U \cong \operatorname{Lan}_F 1_{\mathsf{Set}}$，单位 $X \to U F(X)$ 把一个字母映射到长度为 $1$ 的词。
2. *指数。* 由 @prop:adj-exponential，在 $\mathsf{Set}$ 上有 $- \times Y \dashv (-)^Y$。因此 $(-)^Y \cong \operatorname{Lan}_{- \times Y} 1_{\mathsf{Set}}$ 和 $- \times Y \cong \operatorname{Ran}_{(-)^Y} 1_{\mathsf{Set}}$。

## 左伴随保持左 Kan 扩张

::: proposition prop:kan-preserve (左伴随保持左 Kan 扩张)
设 $(L, \eta)$ 是 $F \colon \mathcal{C} \to \mathcal{E}$ 沿 $K \colon \mathcal{C} \to \mathcal{D}$ 的左 Kan 扩张，并设 $A \colon \mathcal{E} \to \mathcal{E}'$ 是左伴随。则 $(A L, A \eta)$ 是 $A F$ 沿 $K$ 的左 Kan 扩张。对偶地，右伴随保持右 Kan 扩张。
:::

::: proof
设 $B$ 是 $A$ 的右伴随，单位是 $\nu$，余单位是 $\mu$。对函子 $S \colon \mathcal{D} \to \mathcal{E}'$，依次复合三个双射：$\beta \mapsto B \beta \circ \nu L$，从 $A L \Rightarrow S$ 到 $L \Rightarrow B S$；然后 @eq:kan-left，从 $(L, \eta)$ 到 $F \Rightarrow B S K$；然后 $\gamma \mapsto \mu S K \circ A \gamma$，到 $A F \Rightarrow S K$。该复合把 $\beta$ 映为
$$ \mu S K \circ A B \beta K \circ A \nu L K \circ A \eta = \beta K \circ \mu A L K \circ A \nu L K \circ A \eta = \beta K \circ A \eta , $$
由 $\mu$ 的自然性和三角恒等式 $\mu A \circ A \nu = 1$ 可知。因此 $\beta \mapsto \beta K \circ A \eta$ 是双射，这正是 $(A L, A \eta)$ 的 @eq:kan-left。
:::

::: lean prop:kan-preserve
:::

下面给出三个实例。

1. *余极限。* 取 @prop:kan-limits，该命题说明左伴随保持余极限，参见 @thm:adj-preserves-limits。
2. *$\mathsf{Set}$ 中的乘积。* 函子 $- \times Y$ 是左伴随。因此对每个 $F \colon \mathcal{C} \to \mathsf{Set}$，$(\operatorname{Lan}_K F) \times Y$ 是 $F \times Y$ 沿 $K$ 的左 Kan 扩张。
3. *自由阿贝尔群。* 函子 $\mathbb{Z}[-] \colon \mathsf{Set} \to \mathsf{Ab}$ 是遗忘函子的左伴随。因此，对 $H$-集 $X$，置换模 $\mathbb{Z}[G \times_H X]$ 是 $\mathbb{Z}[X]$ 沿 $\mathsf{B}H \to \mathsf{B}G$ 的左 Kan 扩张，也就是诱导表示。

## 所有概念都是 Kan 扩张

麦克莱恩把书中的一节命名为“所有概念都是 Kan 扩张”[@maclane1998, 第X.7节]。本书已经遇到五个实例。

1. 余极限与极限是沿 $\mathcal{C} \to \mathsf{1}$ 的 Kan 扩张（@prop:kan-limits）。
2. 伴随函子是恒等函子的 Kan 扩张（@thm:kan-adjoints）。
3. 可表函子与 Yoneda 引理。局部小范畴 $\mathcal{C}$ 中的对象 $c$ 是一个函子 $c \colon \mathsf{1} \to \mathcal{C}$，而 $(c \downarrow d)$ 是在 $\mathcal{C}(c, d)$ 上的离散范畴。因此 @eq:kan-pointwise 给出 $\operatorname{Lan}_c \{\ast\} = \operatorname{Hom}(c, -)$，而 @eq:kan-left 说明变换 $\operatorname{Hom}(c, -) \Rightarrow S$ 与 $S(c)$ 的元素一一对应，这就是协变 Yoneda 引理（@cor:yon-covariant）。
4. 诱导与余诱导的 $G$-集是沿 $\mathsf{B}H \to \mathsf{B}G$ 的 Kan 扩张（@sec:kan-induced）。
5. @sec:kan-density 的密度定理指出，预层范畴上的恒等函子是 Yoneda 嵌入沿自身的 Kan 扩张。

::: check chk:kan-adjoints
1. 对 @fig:kan-adjoints 中的伽罗瓦连接，用逐点公式计算 $(\operatorname{Ran}_G 1_Q)(4)$，并与 $F(4)$ 比较。
2. 对角函子 $\Delta \colon \mathsf{Set} \to \mathsf{Set} \times \mathsf{Set}$ 是乘积函子的左伴随。把乘积函子写成 $1_{\mathsf{Set}}$ 沿 $\Delta$ 的左 Kan 扩张，并给出它的单位。
3. 设 $\mathcal{C}$ 是偏序集 $0 < 1$，并设 $c = 1$。计算 $\operatorname{Lan}_c \{\ast\}$ 在两个对象处的值。
:::
