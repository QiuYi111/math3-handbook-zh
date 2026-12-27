---
title: 函子与变换
---

从表示到向量空间的遗忘函子保留了张量积。从向量空间到集合的遗忘函子则不保留：张量不是一对元素。但每一对$(v, w)$对应一个张量$v \otimes w$。这样的单向映射常常就足够了。

## 松弛、余松弛与强

我们回顾@def:mcc-monoidal-functor。松弛单子函子$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$有自然变换$\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \otimes B)$和态射$\varphi_0 \colon I \to F(I)$，满足
$$ F(\alpha_{A, B, C}) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1) = \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \circ \alpha_{F(A), F(B), F(C)} , $$ {#eq:mnct-lax-assoc}
$$ F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1) = \lambda_{F(A)} , \qquad F(\rho_A) \circ \varphi_{A, I} \circ (1 \otimes \varphi_0) = \rho_{F(A)} . $$ {#eq:mnct-lax-unit}
@fig:mnct-lax展示了它们。如果$\varphi_0$和所有$\varphi_{A, B}$都是同构，这个函子就是强单子的，我们称之为*单子函子*。有些书用这些词指松弛的函子。

::: figure fig:mnct-lax {fig=f14-mnct-lax width=0.95}
一个懒单态函子的方程$F$，写作$FA$表示$F(A)$，以及$AB$表示$A \otimes B$。左侧：三个因子。从$(FA \, FB) FC$到$F(A(BC))$的两条路径一致。右侧：单位。经过$F(IA)$的路径给出$FA$的单位映射。一个反懒函子具有箭头$\varphi$和$\varphi_0$方向相反。
:::

::: definition def:mnct-oplax (可交换单调函子)
设$\mathcal{C}$和$\mathcal{D}$为单子范畴。一个**反单子函子**$(F, \psi, \psi_0) \colon \mathcal{C} \to \mathcal{D}$是函子$F$，带有自然变换$\psi_{A, B} \colon F(A \otimes B) \to F(A) \otimes F(B)$和一个态射$\psi_0 \colon F(I) \to I$，使得
$$ \alpha_{F(A), F(B), F(C)} \circ (\psi_{A, B} \otimes 1) \circ \psi_{A \otimes B, C} = (1 \otimes \psi_{B, C}) \circ \psi_{A, B \otimes C} \circ F(\alpha_{A, B, C}) , $$ {#eq:mnct-oplax-assoc}
$$ \lambda_{F(A)} \circ (\psi_0 \otimes 1) \circ \psi_{I, A} = F(\lambda_A) , \qquad \rho_{F(A)} \circ (1 \otimes \psi_0) \circ \psi_{A, I} = F(\rho_A) . $$ {#eq:mnct-oplax-unit}
:::

反范畴$\mathcal{C}^{\mathrm{op}}$的单子范畴具有相同的乘积，并且带有逆映射$\alpha^{-1}$、$\lambda^{-1}$和$\rho^{-1}$。一个斜函子$\mathcal{C} \to \mathcal{D}$等同于一个懒函子$\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$。因此，每一个关于懒函子的陈述都给出一个关于斜函子的陈述。如果$\varphi$和$\varphi_0$是同构，则$(F, \varphi, \varphi_0)$是懒函子当且仅当$(F, \varphi^{-1}, \varphi_0^{-1})$是斜函子。

::: example ex:mnct-functors (四个函子)
1. *表示法。* 忘记函子 $\operatorname{Rep}_K(G) \to \mathsf{Vect}_K$ 是单态的。这里 $\varphi$ 和 $\varphi_0$ 是恒等式。忘记次数的函子 $\mathsf{Vect}_K(G) \to \mathsf{Vect}_K$ 以同样的方式是单态的。
2. *幂集。* 设$P(X)$为$X$的所有子集构成的集合，对$f \colon X \to Y$定义$P(f)(S) = f(S)$。以$\varphi(S, T) = S \times T$和$\varphi_0(\ast) = \{\ast\}$为依据，这构成从$(\mathsf{Set}, \times, 1)$到自身的懒函子。它无法以任何其他映射成为强函子，因为$P(1)$有两个元素而$1$只有一个（@exr:mnct-power-set）。
3. *自由向量空间。* 函数 $X \mapsto K^{(X)}$ 从 $(\mathsf{Set}, \times, 1)$ 到 $(\mathsf{Vect}_K, \otimes, K)$ 是单子的，根据 @prop:mcc-free-strong。这里 $\varphi(e_x \otimes e_y) = e_{(x, y)}$。
4. *对偶空间。* 对偶空间反转箭头，因此它是一个从 $V \mapsto V^*$ 到 $\mathsf{Vect}_K^{\mathrm{op}}$ 的函子 $\mathsf{Vect}_K$。它是一个懒函子，且
$$ \varphi \colon V^* \otimes W^* \to (V \otimes W)^* , \qquad \varphi(f \otimes g)(v \otimes w) = f(v) g(w) , $$
并且通过将 $c$ 映射到乘以 $c$ 的同构 $\varphi_0 \colon K \to K^*$。在有限维空间中，$\varphi$ 是一个同构，因为它将对偶基的乘积映射到对偶基。对于 $V = W = K^{(\mathbb{N})}$，它不是满射。线性形式 $\beta$ 在 $\beta(e_i \otimes e_j) = 1$ 时为 $i = j$，其余情况为 $0$，不是若干个形式 $f \otimes g$ 的有限和，因为它的矩阵没有有限秩。
:::

一个常见误区：“$F$是单子的”并非$F$的性质：映射$\varphi$和$\varphi_0$是数据，一个函子可以有多个。取$\mathsf{Vect}_K$的恒等函子以及$K$中的元素$c \neq 0$，则$\varphi_{V, W} = c$和$\varphi_0 = c^{-1}$，作为乘法运算，满足@eq:mnct-lax-assoc，其中每边都有因子$c^2$，而@eq:mnct-lax-unit中因子相互抵消。

## 复合材料

::: proposition prop:mnct-compose (单子函子的复合)
设$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$和$(G, \gamma, \gamma_0) \colon \mathcal{D} \to \mathcal{E}$为松弛单态函子。则$G \circ F$为松弛单态函子，且
$$ \chi_{A, B} = G(\varphi_{A, B}) \circ \gamma_{F(A), F(B)} , \qquad \chi_0 = G(\varphi_0) \circ \gamma_0 . $$
如果$F$和$G$是强的，那么$G \circ F$是强的。如果$(F, \psi, \psi_0)$和$(G, \psi', \psi'_0)$是弱的，那么$G \circ F$是弱的，并且具有$\psi'_{F(A), F(B)} \circ G(\psi_{A, B})$和$\psi'_0 \circ G(\psi_0)$。
:::

::: proof
家族$\chi$作为自然变换的复合是自然的。对于三个因子，我们写作$\alpha'$表示$\alpha_{F(A), F(B), F(C)}$，$\alpha''$表示$\alpha_{GF(A), GF(B), GF(C)}$。$\gamma$关于$\varphi_{A, B}$和$1_{F(C)}$的自然性让我们能将$G(\varphi_{A, B}) \otimes 1$移到$\gamma$的左侧：
$$ \begin{aligned} GF(\alpha) \circ \chi_{A \otimes B, C} \circ (\chi_{A, B} \otimes 1) &= G\bigl( F(\alpha) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1) \bigr) \circ \gamma_{F(A) \otimes F(B), F(C)} \circ (\gamma_{F(A), F(B)} \otimes 1) \\ &= G\bigl( \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \bigr) \circ G(\alpha') \circ \gamma_{F(A) \otimes F(B), F(C)} \circ (\gamma_{F(A), F(B)} \otimes 1) \\ &= G\bigl( \varphi_{A, B \otimes C} \circ (1 \otimes \varphi_{B, C}) \bigr) \circ \gamma_{F(A), F(B) \otimes F(C)} \circ (1 \otimes \gamma_{F(B), F(C)}) \circ \alpha'' \\ &= \chi_{A, B \otimes C} \circ (1 \otimes \chi_{B, C}) \circ \alpha'' . \end{aligned} $$
第二步是@eq:mnct-lax-assoc对$F$，第三步是同一方程对$G$，最后一步是$\gamma$对$1$和$\varphi_{B, C}$的自然性。对于单位，$\gamma$对$\varphi_0$、@eq:mnct-lax-unit对$F$以及对$G$的自然性给出
$$ GF(\lambda_A) \circ \chi_{I, A} \circ (\chi_0 \otimes 1) = G\bigl( F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1) \bigr) \circ \gamma_{I, F(A)} \circ (\gamma_0 \otimes 1) = G(\lambda_{F(A)}) \circ \gamma_{I, F(A)} \circ (\gamma_0 \otimes 1) = \lambda_{GF(A)} . $$
$\rho$的方程因因子互换而相同。若所有映射都是同构，则$\chi$和$\chi_0$也是同构。反向范畴中的松泛情况相当于原范畴中的紧泛情况。
:::

## 物体的点

一个集合$X$的元素是映射$1 \to X$，一个$V$的向量是线性映射$K \to V$。在每一个单子范畴中，我们称态射$I \to A$为$A$的一个点。

::: proposition prop:mnct-points (点构成一个宽松的单态函子)
设$\mathcal{C}$是一个局部小的单子范畴。函子$\operatorname{Hom}(I, -) \colon \mathcal{C} \to \mathsf{Set}$对集合的乘积是懒惰单子的，其
$$ \varphi_{A, B}(x, y) = (x \otimes y) \circ \lambda_I^{-1} \colon I \to I \otimes I \to A \otimes B , \qquad \varphi_0(\ast) = 1_I . $$
:::

::: proof
自然性是交换律：$(f \otimes g) \circ (x \otimes y) = (f \circ x) \otimes (g \circ y)$。设$x \colon I \to A$，$y \colon I \to B$和$z \colon I \to C$。式@eq:mnct-lax-assoc的一边将$((x, y), z)$映射到
$$ \alpha_{A, B, C} \circ ((x \otimes y) \otimes z) \circ (\lambda_I^{-1} \otimes 1_I) \circ \lambda_I^{-1} = (x \otimes (y \otimes z)) \circ \alpha_{I, I, I} \circ (\lambda_I^{-1} \otimes 1_I) \circ \lambda_I^{-1} , $$
另一边将其发送至 $(x \otimes (y \otimes z)) \circ (1_I \otimes \lambda_I^{-1}) \circ \lambda_I^{-1}$。由三角形和 $\rho_I = \lambda_I$可得 $(1_I \otimes \lambda_I) \circ \alpha_{I, I, I} = \lambda_I \otimes 1_I$。因此 $\alpha_{I, I, I} \circ (\lambda_I^{-1} \otimes 1_I) = 1_I \otimes \lambda_I^{-1}$，且各边一致。对于单位元，由 $\lambda$的自然性得 $\lambda_A \circ (1_I \otimes y) \circ \lambda_I^{-1} = y$。同样地 $\rho_A \circ (x \otimes 1_I) \circ \rho_I^{-1} = x$，且再次得到 $\rho_I = \lambda_I$。
:::

对于$K$-空间，这是到带$\varphi(v, w) = v \otimes w$的集合的遗忘函子。对于表示，$V$的点是不变向量，即满足$gv = v$的所有$g$。该命题说明，若$v \otimes w$在$v$和$w$下不变。

## 变换

::: definition def:mnct-monoidal-transformation (单态自然变换)
设$(F, \varphi, \varphi_0)$和$(G, \gamma, \gamma_0)$是从$\mathcal{C}$到$\mathcal{D}$的懒单子函子。一个**单子自然变换**$\theta \colon F \Rightarrow G$是具有
$$ \theta_{A \otimes B} \circ \varphi_{A, B} = \gamma_{A, B} \circ (\theta_A \otimes \theta_B) , \qquad \theta_I \circ \varphi_0 = \gamma_0 $$ {#eq:mnct-transformation}
对所有对象 $A$ 和 $B$。
:::

两个单态自然变换的复合仍是单态的，如果每个 $\theta_A$ 都是同构，则 $\theta^{-1}$ 也是单态的。对于第一个命题，使用 @eq:mnct-transformation 之一，然后使用另一个。对于第二个命题，将 @eq:mnct-transformation 与 $\theta_{A \otimes B}^{-1}$ 相合，再与 $\theta_A^{-1} \otimes \theta_B^{-1}$ 相合。

::: example ex:mnct-transformations (两种变换)
1. 映射$X \to P(X)$、$x \mapsto \{x\}$构成从恒等函子到幂集函子的单态自然变换，因为$\{x\} \times \{y\} = \{(x, y)\}$。
2. 设$F$是$\mathsf{Vect}_K$在$\varphi = c$和$\varphi_0 = c^{-1}$上的恒等函子，如同陷阱所示，设$G$是带有恒等映射的恒等函子。乘以$t \in K$是一个自然变换$F \Rightarrow G$。方程@eq:mnct-transformation表示$tc = t^2$和$t c^{-1} = 1$。因此$t = c$是唯一的解。它是一个同构，因为$c \neq 0$。因此，不同$c$的陷阱结构各不相同，但都同构于$G$。
:::

::: check chk:mnct-functors
1. 有限维 $K$-空间上的函子 $F(V) = V \oplus V$ 的 $F(V) \otimes F(W)$ 维度为 $4mn$，$F(V \otimes W)$ 维度为 $2mn$，对应于 $\dim V = m$ 和 $\dim W = n$。$F$ 对某些 $\varphi$ 是否是强单态的？对某些 $\varphi$ 是否是松弛的？
2. 一个$G$-分级空间的点是什么？
3. 对于自由向量空间函子 $F$ 和 忘记函子 $U$，描述 $\chi_{X, Y}$ 在一对元素上的复合函子 $U \circ F$。
:::
