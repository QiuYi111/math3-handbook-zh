---
title: 严格化
---

我们有一个严格范畴$\mathcal{E}(\mathcal{C})$，以及一个到其中的函子候选$A \mapsto A \otimes -$。对幺半群$M$，映射$a \mapsto L_a$是同构。这里我们得到什么？

## 定理

::: theorem thm:mlch-strictification (严格化)
设$\mathcal{C}$是一个幺半范畴。对对象$A$和态射$f \colon A \to B$，令
$$ \Lambda(A) = (A \otimes - , \, \alpha_{A, -, -}) , \qquad \Lambda(f)_X = f \otimes 1_X . $$
其中映射$\varphi_{A, B} \colon \Lambda(A) \otimes \Lambda(B) \to \Lambda(A \otimes B)$和$\varphi_0 \colon 1 \to \Lambda(I)$由它们在$X$处的值为
$$ (\varphi_{A, B})_X = \alpha_{A, B, X}^{-1} , \qquad (\varphi_0)_X = \lambda_X^{-1} , $$ {#eq:mlch-lambda-structure}
$\Lambda \colon \mathcal{C} \to \mathcal{E}(\mathcal{C})$是幺半等价。特别地，每个幺半范畴都幺半等价于一个严格范畴。
:::

证明的计划分四步：

1. 由五边形公理和凯利定理，$\Lambda(A)$是模自函子。
2. $\varphi$和$\varphi_0$是$\mathcal{E}(\mathcal{C})$的态射，并且满足幺半函子的规则。
3. $\Lambda$是满忠实函子，因为$\mathcal{E}(\mathcal{C})$的态射由它在$I$处的值确定。
4. 每个$(F, \gamma)$都同构于$\Lambda(F(I))$。

@fig:mlch-strictify展示了第3步和第4步的思想：$I$处的值会回到$\mathcal{C}$。

::: figure fig:mlch-strictify {fig=f14-mlch-strictify width=0.95}
证明写成函子的正方形，对单个对象$A$也得到同一个正方形。上方的函子$\Lambda$把$A$送到左乘$A$。左边的箭头是恒等映射，右边的箭头取在$I$处的值。这个正方形在相差同构$\rho_A \colon A \otimes I \to A$的意义下交换。
:::

::: proof
*第一步.* 对于$F = A \otimes -$和$\gamma_{X, Y} = \alpha_{A, X, Y}$，规则@eq:mlch-module-pentagon是
$$ (1_A \otimes \alpha_{X, Y, Z}) \circ \alpha_{A, X \otimes Y, Z} \circ (\alpha_{A, X, Y} \otimes 1_Z) = \alpha_{A, X, Y \otimes Z} \circ \alpha_{A \otimes X, Y, Z} , $$
这是$A$、$X$、$Y$、$Z$的五边形。规则@eq:mlch-module-unit是$(1_A \otimes \rho_X) \circ \alpha_{A, X, I} = \rho_{A \otimes X}$，即@thm:mnct-kelly的第二个等式。对于$f \colon A \to B$，规则@eq:mlch-module-morphism是$(f \otimes 1_{X \otimes Y}) \circ \alpha_{A, X, Y} = \alpha_{B, X, Y} \circ ((f \otimes 1_X) \otimes 1_Y)$，即$\alpha$的自然性。所以$\Lambda$是到$\mathcal{E}(\mathcal{C})$的函子。

*第二步.* 我们使用逆映射 $\psi_{A, B} = \varphi_{A, B}^{-1}$ 和 $\psi_0 = \varphi_0^{-1}$，所以
$$ (\psi_{A, B})_X = \alpha_{A, B, X} \colon (A \otimes B) \otimes X \to A \otimes (B \otimes X) , \qquad (\psi_0)_X = \lambda_X \colon I \otimes X \to X . $$
它们对$X$是自然的，而$\psi_{A, B}$对$A$和$B$是自然的。它们是$\mathcal{E}(\mathcal{C})$的态射吗？根据@eq:mlch-module-product，对象$\Lambda(A) \otimes \Lambda(B)$的结构映射是$(1_A \otimes \alpha_{B, X, Y}) \circ \alpha_{A, B \otimes X, Y}$。所以$\psi_{A, B}$的规则@eq:mlch-module-morphism是
$$ \alpha_{A, B, X \otimes Y} \circ \alpha_{A \otimes B, X, Y} = (1_A \otimes \alpha_{B, X, Y}) \circ \alpha_{A, B \otimes X, Y} \circ (\alpha_{A, B, X} \otimes 1_Y) , $$
这是$A$、$B$、$X$、$Y$的五边形。对$\psi_0$的规则是$\lambda_{X \otimes Y} \circ \alpha_{I, X, Y} = \lambda_X \otimes 1_Y$，即@thm:mnct-kelly的第一个等式。

接下来我们检验@def:mcc-monoidal-functor中的方程。其中的映射都是同构，且$\mathcal{E}(\mathcal{C})$是严格的，所以可以两边取逆。第一个方程变为
$$ (\psi_{A, B} \otimes 1) \circ \psi_{A \otimes B, C} = (1 \otimes \psi_{B, C}) \circ \psi_{A, B \otimes C} \circ \Lambda(\alpha_{A, B, C}) . $$
在$X$处，因子$\psi_{A, B} \otimes 1$是$\alpha_{A, B, C \otimes X}$，而$1 \otimes \psi_{B, C}$是$1_A \otimes \alpha_{B, C, X}$，根据@prop:mlch-endofunctors-strict中$\theta \otimes \kappa$的公式。因此，位于$X$的方程是
$$ \alpha_{A, B, C \otimes X} \circ \alpha_{A \otimes B, C, X} = (1_A \otimes \alpha_{B, C, X}) \circ \alpha_{A, B \otimes C, X} \circ (\alpha_{A, B, C} \otimes 1_X) , $$
关于$A$、$B$、$C$、$X$的五边形。关于单位的两个方程变为$(\psi_0 \otimes 1) \circ \psi_{I, A} = \Lambda(\lambda_A)$和$(1 \otimes \psi_0) \circ \psi_{A, I} = \Lambda(\rho_A)$。在$X$处，它们是
$$ \lambda_{A \otimes X} \circ \alpha_{I, A, X} = \lambda_A \otimes 1_X , \qquad (1_A \otimes \lambda_X) \circ \alpha_{A, I, X} = \rho_A \otimes 1_X . $$
第一个是@thm:mnct-kelly中的方程，第二个是三角形。所以$(\Lambda, \varphi, \varphi_0)$是强单函子。

*第3步。* 设$f, g \colon A \to B$满足$\Lambda(f) = \Lambda(g)$。则$f \otimes 1_I = g \otimes 1_I$。$\rho$的自然性给出$f \circ \rho_A = \rho_B \circ (f \otimes 1_I)$，且$\rho_A$是同构。所以$f = g$，且$\Lambda$是忠实的。现在设$\theta \colon \Lambda(A) \to \Lambda(B)$是$\mathcal{E}(\mathcal{C})$中的一个态射。令$f = \rho_B \circ \theta_I \circ \rho_A^{-1}$。再由$\rho$的自然性，得$\rho_B \circ (f \otimes 1_I) = f \circ \rho_A = \rho_B \circ \theta_I$。所以$\Lambda(f)$和$\theta$在$I$处的取值相同。由@lem:mlch-value，它们相等。因此$\Lambda$是满的。

*第4步。* 设$(F, \gamma)$是模自函子。我们断言
$$ \tau_Y = F(\lambda_Y) \circ \gamma_{I, Y} \colon F(I) \otimes Y \to F(I \otimes Y) \to F(Y) $$
是同构$\Lambda(F(I)) \to (F, \gamma)$。它是自然同构，且@eq:mlch-module-morphism成立，因为
$$ \begin{aligned} \tau_{X \otimes Y} \circ \alpha_{F(I), X, Y} &= F(\lambda_{X \otimes Y}) \circ \gamma_{I, X \otimes Y} \circ \alpha_{F(I), X, Y} \\ &= F(\lambda_{X \otimes Y} \circ \alpha_{I, X, Y}) \circ \gamma_{I \otimes X, Y} \circ (\gamma_{I, X} \otimes 1_Y) \\ &= F(\lambda_X \otimes 1_Y) \circ \gamma_{I \otimes X, Y} \circ (\gamma_{I, X} \otimes 1_Y) \\ &= \gamma_{X, Y} \circ ((F(\lambda_X) \circ \gamma_{I, X}) \otimes 1_Y) = \gamma_{X, Y} \circ (\tau_X \otimes 1_Y) . \end{aligned} $$
步骤是 @eq:mlch-module-pentagon对 $I$，$X$，$Y$，然后是 @thm:mnct-kelly的第一个方程，再然后是 $\gamma$对 $\lambda_X$的自然性。

由第3步、第4步和@thm:eqv-criterion，$\Lambda$是范畴等价。
:::

严格幺半范畴连同从$\mathcal{C}$出发的幺半等价，叫做$\mathcal{C}$的一个**严格化**。由@thm:mnct-equivalence，还存在回到$\mathcal{C}$的幺半等价。

*大小。* 如果$\mathcal{C}$是大的，它的函子不构成一个类。于是我们只保留$\Lambda(A_1) \otimes \dots \otimes \Lambda(A_n)$（$n \ge 0$），每个有限对象序列保留一个。它们在$\otimes$下封闭，包含单位，且第1步到第4步对它们成立。在@sec:mlch-coherence中，我们只把小范畴$\mathcal{F}(S)$代入定理。

## 两种严格化

对于空间而言，存在一个严格的模型，且其规模要小得多。

::: example ex:mlch-matrices (矩阵作为严格模型)
设$K$是域。范畴$\mathrm{Mat}_K$的对象是$0, 1, 2, \dots$，态射$m \to n$是$n \times m$矩阵。函子$n \mapsto K^n$是到有限维空间（@thm:eqv-mat-vect）的等价。在 Kronecker 积下，$\mathrm{Mat}_K$是严格幺半的。这些映射
$$ K^m \otimes K^n \to K^{mn} , \qquad e_i \otimes e_k \mapsto e_{in + k} \qquad (0 \le i < m, \; 0 \le k < n) $$
使此函子成为强单态的。对于三个因子，对基向量$e_i \otimes e_k \otimes e_l$的$K^m \otimes K^n \otimes K^p$两种编号方式得到$(in + k)p + l$和$i(np) + (kp + l)$，数值相同。
:::

在这个模型中，每一个同构空间类有一个对象，即数$n$。在下一个例子中，严格化必须保持不同的同构对象。

::: example ex:mlch-graded-strict (带 3-余循环的分次空间的严格化)
设$\omega$是$G$的规范 3-余循环，$\mathcal{C} = \mathsf{Vect}_K(G, \omega)$。我们考虑对象$K_a$，它是$K$的一份拷贝，位于次数$a$。函子$\Lambda(K_a) = K_a \otimes -$将次数平移$a$，它的$\gamma$是在次数$x$和$y$的向量上乘以$\omega(a, x, y)$。由@eq:mlch-module-product，乘积$\Lambda(K_a) \otimes \Lambda(K_b)$平移$ab$，它的$\gamma$是乘以
$$ \omega(b, x, y) \, \omega(a, bx, y) . $$
对象$\Lambda(K_{ab})$也平移$ab$，但带有$\omega(ab, x, y)$。二者由次数$x$上的标量$\omega(a, b, x)$同构，但一般并不相等。

取$G = \mathbb{Z}/2$和@prop:mnct-z2的符号，于是$\omega(a, b, c) = (-1)^{abc}$。我们把$K_1 \otimes (K_1 \otimes V)$和$V$作为空间等同起来。于是$\Lambda(K_1) \otimes \Lambda(K_1)$是带$\gamma = (-1)^{xy + (1 + x)y} = (-1)^y$的恒等函子。单位对象是带$\gamma = 1$的恒等函子。标量$\theta_x = \omega(1, 1, x) = (-1)^x$给出它们之间的同构$\theta$，因为$\theta_{x + y} = (-1)^y \, \theta_x$。严格范畴的结合子是恒等。符号去哪儿了？看$T \otimes T \otimes T$的$T = \Lambda(K_1)$。我们可以把$\theta$作用于前两个因子，也可以作用于后两个因子。由态射乘积公式，这两个到$T$的映射在次数$x$上分别是$\theta_{1 + x} = (-1)^{1 + x}$和$\theta_x = (-1)^x$。它们相差$-1$。
:::

严格化把符号从结合子移到了同构的选择中。@prop:mlch-skeletal表明这个符号无法去掉。

::: check chk:mlch-strictification
1. 证明中哪里用到了三角形？
2. 设$\mathcal{C}$是严格的。$\Lambda \colon \mathcal{C} \to \mathcal{E}(\mathcal{C})$是一个严格的函子吗？它是范畴的同构吗？
3. 把单幺半范畴看作只有恒等态射的幺半范畴时，@thm:mlch-strictification对幺半群$M$说了什么？
:::
