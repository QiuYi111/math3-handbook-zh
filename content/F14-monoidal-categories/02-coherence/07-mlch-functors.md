---
title: 函子的相容性
---

设$F$是幺半函子，$X$、$Y$、$Z$是三个对象。我们能构造多少个从$F(X) \otimes F(Y) \otimes F(Z)$到$F(X \otimes Y \otimes Z)$的映射？我们可以先连接$X$和$Y$，或先连接$Y$和$Z$。我们也可以通过$\varphi_0$插入单位，再把它去掉。这些做法结果都一致吗？

## 迭代结构映射

我们考虑一个松弛幺半函子$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$。设对每个$s \in S$，$X_s$是$\mathcal{C}$中的对象，并设$F X$是$\mathcal{D}$中对象$F(X_s)$组成的族。对一个词$v$，有$\mathcal{C}$中的对象$v(X)$和$\mathcal{D}$中的对象$v(F X)$。当$v = (a \otimes b) \otimes I$时，它们分别是$(X_a \otimes X_b) \otimes I$和$(F(X_a) \otimes F(X_b)) \otimes I$。*标准映射*$\varphi_v \colon v(FX) \to F(v(X))$用递归定义，与@thm:mlch-coherence的证明中一样：
$$ \varphi_s = 1 , \qquad \varphi_I = \varphi_0 , \qquad \varphi_{v \otimes w} = \varphi_{v(X), w(X)} \circ (\varphi_v \otimes \varphi_w) . $$ {#eq:mlch-standard-map}

还能构造哪些映射？考虑$\mathcal{D}$中的对象，例如$F(X \otimes Y) \otimes (F(Z) \otimes I)$。这样的对象由一个词$u$给出，其中字母互不相同；对$u$中的每个字母$t$，给出一个词$w_t$：在$t$的位置放入$F(w_t(X))$。我们称它为*混合词*$P$。若把$F(w_t(X))$换成$w_t(FX)$，就得到由字母$S$组成、不含$F$的词，即$P$的*展开*$P^\circ$。在例子$P = F(X \otimes Y) \otimes (F(Z) \otimes I)$中，它就是$(x \otimes y) \otimes (z \otimes I)$。一个*步*$P \to Q$是下列映射之一，再与恒等映射作张量积：

- $\mathcal{D}$中的映射$\alpha$、$\lambda$或$\rho$，或它们的逆；
- 某一个因子内部的映射$F(g(X))$，其中$g$是形式态射；
- 一个映射 $\varphi \colon F(v(X)) \otimes F(w(X)) \to F((v \otimes w)(X))$，或这个映射 $\varphi_0 \colon I \to F(I)$。

::: theorem thm:mlch-iterated (幺半函子的相容性)
设$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$是松弛幺半函子，并对每个$s \in S$，设$X_s$是$\mathcal{C}$中的对象。

1. 对每个$S$上的形式态射$f \colon v \to w$，
$$ F(f(X)) \circ \varphi_v = \varphi_w \circ f(FX) . $$ {#eq:mlch-iterated}
2. 设$v$和$w$是去掉括号后相同的词，$c \colon v \to w$是形式态射。那么从$v(FX)$到$F(w(X))$的任一步的复合都等于$\varphi_w \circ c(FX)$。特别地，任意两个这样的复合相等。

若$F$是强的，则把$\varphi$和$\varphi_0$的逆也允许作为步时，第2部分仍成立。
:::

::: proof
*第1部分。* 证明与命题@eq:mlch-claim的证明相同，只是把恒等映射换成了$f(FX)$。当$f = \alpha_{u, v, w}$时，方程是@def:mcc-monoidal-functor对对象$u(X)$、$v(X)$、$w(X)$的第一个方程，再与$(\varphi_u \otimes \varphi_v) \otimes \varphi_w$复合。这里，$\alpha$对$\mathcal{D}$的自然性使三个映射$\varphi_u$、$\varphi_v$、$\varphi_w$穿过$\alpha$。当$f = \lambda_v$时，有
$$ F(\lambda) \circ \varphi_{I \otimes v} = F(\lambda) \circ \varphi_{I, v(X)} \circ (\varphi_0 \otimes 1) \circ (1_I \otimes \varphi_v) = \lambda \circ (1_I \otimes \varphi_v) = \varphi_v \circ \lambda , $$
由@def:mcc-monoidal-functor的第二个方程和$\lambda$的自然性可得。映射$\rho_v$的情形类似。若@eq:mlch-iterated对$f$成立，则在左边复合$F(f(X))^{-1}$、在右边复合$f(FX)^{-1}$，就得到它对$f^{-1}$成立。这里不需要$\varphi$的逆。对复合，对两部分分别用方程。对$f \otimes f'$，用$\varphi$的自然性和交换律。

*第2部分。* 对由$u$和词$w_t$给出的混合词$P$，设$\varphi_P \colon P^\circ(FX) \to P$是映射$\varphi_{w_t}$按$u$的括号方式作的张量积。我们断言，对每一步$h \colon P \to Q$，都存在一个形式态射$h^\circ \colon P^\circ \to Q^\circ$，使得
$$ h \circ \varphi_P = \varphi_Q \circ h^\circ(FX) . $$ {#eq:mlch-step}
对$\mathcal{D}$的映射$\alpha$、$\lambda$、$\rho$或其逆，这由自然性得到，展开上的映射取为$h^\circ$。对$F(g(X))$，这是第1部分取$h^\circ = g$的情形。对$\varphi$和$\varphi_0$，这是定义@eq:mlch-standard-map，而$h^\circ$是恒等映射。若$h$与恒等映射作张量积，$h^\circ$也一样。

性质@eq:mlch-step对复合保持。于是设$h$是从$P = v(FX)$到$Q = F(w(X))$的一串步的复合。这里$\varphi_P = 1$且$\varphi_Q = \varphi_w$，所以$h = \varphi_w \circ h^\circ(FX)$，其中$h^\circ \colon v \to w$是形式态射。由@thm:mlch-coherence知这样的形式态射只有一个，即$h^\circ = c$。若$F$是强的，则所有$\varphi_P$都是同构，且满足@eq:mlch-step的步$h$有逆，逆也有同样的性质。
:::

对于一个所有括号都在右边且没有单位的词$v$，我们得到一个标准映射
$$ F(X_1) \otimes F(X_2) \otimes \dots \otimes F(X_n) \to F(X_1 \otimes X_2 \otimes \dots \otimes X_n) , $$
当$n = 0$时，它就是$\varphi_0$。对自由向量空间函子，它把$e_{x_1} \otimes \dots \otimes e_{x_n}$映为$e_{(x_1, \dots, x_n)}$。松弛函子不给出反方向的映射，即从乘积的$F$到各因子。Epstein 对带对称结构的范畴证明了这类定理[@epstein1966b]。

## 严格函子

由@thm:mlch-strictification，我们可以把幺半范畴换成严格范畴。我们也能把强幺半函子换成严格函子吗？构造$\mathcal{E}(\mathcal{C})$帮不上忙：函子$F \colon \mathcal{C} \to \mathcal{D}$不会把$\mathcal{C}$的自函子映成$\mathcal{D}$的自函子。我们用另一种严格化，它的对象是有限序列。

::: proposition prop:mlch-strict-functor (函子的严格化)
设$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$是强幺半函子。则存在严格幺半范畴$\mathcal{C}'$和$\mathcal{D}'$，幺半等价$E \colon \mathcal{C} \to \mathcal{C}'$和$E' \colon \mathcal{D} \to \mathcal{D}'$，以及严格幺半函子$G \colon \mathcal{C}' \to \mathcal{D}'$，使得作为幺半函子有$G \circ E = E' \circ F$。
:::

::: proof
*范畴$\mathcal{C}'$。* 对象是$\mathcal{C}$中对象$\mathbf{X} = (X_1, \dots, X_n)$的有限序列，其中$n \ge 0$。令$[\mathbf{X}] = X_1 \otimes (X_2 \otimes (\cdots \otimes X_n))$是所有括号都在右边的乘积，且$[()] = I$。态射$\mathbf{X} \to \mathbf{Y}$是$\mathcal{C}$中的态射$[\mathbf{X}] \to [\mathbf{Y}]$。乘积$\mathbf{X} \otimes \mathbf{Y}$是拼接后的序列$(X_1, \dots, X_n, Y_1, \dots, Y_m)$。由@thm:mlch-coherence，恰好存在一个形式同构
$$ c_{\mathbf{X}, \mathbf{Y}} \colon [\mathbf{X}] \otimes [\mathbf{Y}] \to [\mathbf{X} \otimes \mathbf{Y}] , $$
其中我们为两个序列的每个位置使用一个字母，即使某些对象相等。对于态射$f \colon \mathbf{X} \to \mathbf{X}'$和$g \colon \mathbf{Y} \to \mathbf{Y}'$令
$$ f \otimes' g = c_{\mathbf{X}', \mathbf{Y}'} \circ (f \otimes g) \circ c_{\mathbf{X}, \mathbf{Y}}^{-1} . $$ {#eq:mlch-word-product}
这是一个函子，因为$\otimes$是函子。对象的乘积严格满足结合律，且$()$是严格单位元。

对于态射$f$、$g$和$h$，我们比较$(f \otimes' g) \otimes' h$与$f \otimes' (g \otimes' h)$。由@eq:mlch-word-product，前者等于$d' \circ ((f \otimes g) \otimes h) \circ d^{-1}$，其中$d \colon ([\mathbf{X}] \otimes [\mathbf{Y}]) \otimes [\mathbf{Z}] \to [\mathbf{X} \otimes \mathbf{Y} \otimes \mathbf{Z}]$是形式上的，$d'$是目标对象上的同一个映射。后者是$e' \circ (f \otimes (g \otimes h)) \circ e^{-1}$，其形式映射为$e$和$e'$，来自另一种加括号方式。相干性说明$d = e \circ \alpha$和$d' = e' \circ \alpha$。由$\alpha$的自然性，两者相等。结合$c_{(), \mathbf{X}} = \lambda$和$c_{\mathbf{X}, ()} = \rho$，由$\lambda$和$\rho$的自然性得到$1_{()} \otimes' f = f = f \otimes' 1_{()}$。因此$\mathcal{C}'$是严格幺半范畴。

*函子 $E$。* 设 $E(X) = (X)$，即只有一个项的序列，并设 $E(f) = f$。设 $(X, Y) \to (X \otimes Y)$和$() \to (I)$是$\mathcal{C}'$中的态射，分别由$X \otimes Y$和$I$的恒等态射给出。它们是自然同构。在@def:mcc-monoidal-functor中关于$E$的方程里，所有映射都是$\mathcal{C}$中的形式态射，每个因子对应一个字母。因此这些方程由@cor:mlch-diagrams成立。由态射的定义，函子$E$是满的且忠实的。由$[\mathbf{X}]$的恒等态射，每个$\mathbf{X}$都同构于$E([\mathbf{X}])$。因此$E$是幺半等价。范畴$\mathcal{D}'$和函子$E'$以同样的方式由$\mathcal{D}$构造。

*函子 $G$。* 设$G(X_1, \dots, X_n) = (F(X_1), \dots, F(X_n))$。设$\varphi_{\mathbf{X}} \colon [F\mathbf{X}] \to F([\mathbf{X}])$为所有括号都在右侧的词的标准映射@eq:mlch-standard-map。它是同构，因为$F$是强的。对$f \colon \mathbf{X} \to \mathbf{Y}$，设
$$ G(f) = \varphi_{\mathbf{Y}}^{-1} \circ F(f) \circ \varphi_{\mathbf{X}} \colon [F\mathbf{X}] \to [F\mathbf{Y}] . $$
这是一个函子，在对象上保持$()$和积。对于态射的积，我们需要形式态射$c_{\mathbf{X}, \mathbf{Y}}$的@thm:mlch-iterated的第一部分：
$$ F(c_{\mathbf{X}, \mathbf{Y}}) \circ \varphi_{[\mathbf{X}], [\mathbf{Y}]} \circ (\varphi_{\mathbf{X}} \otimes \varphi_{\mathbf{Y}}) = \varphi_{\mathbf{X} \otimes \mathbf{Y}} \circ c_{F\mathbf{X}, F\mathbf{Y}} . $$
我们用它来取$f$和$g$的源与目标，并用到它们之间$\varphi$的自然性：
$$ \begin{aligned} \varphi_{\mathbf{X}' \otimes \mathbf{Y}'} \circ (G(f) \otimes' G(g)) &= \varphi_{\mathbf{X}' \otimes \mathbf{Y}'} \circ c_{F\mathbf{X}', F\mathbf{Y}'} \circ (G(f) \otimes G(g)) \circ c_{F\mathbf{X}, F\mathbf{Y}}^{-1} \\ &= F(c_{\mathbf{X}', \mathbf{Y}'}) \circ \varphi_{[\mathbf{X}'], [\mathbf{Y}']} \circ (F(f) \otimes F(g)) \circ (\varphi_{\mathbf{X}} \otimes \varphi_{\mathbf{Y}}) \circ c_{F\mathbf{X}, F\mathbf{Y}}^{-1} \\ &= F(c_{\mathbf{X}', \mathbf{Y}'}) \circ F(f \otimes g) \circ F(c_{\mathbf{X}, \mathbf{Y}})^{-1} \circ \varphi_{\mathbf{X} \otimes \mathbf{Y}} = F(f \otimes' g) \circ \varphi_{\mathbf{X} \otimes \mathbf{Y}} . \end{aligned} $$
因此$G(f) \otimes' G(g) = G(f \otimes' g)$，且$G$是严格幺半函子。

*正方形。* 在对象上，$G(E(X)) = (F(X)) = E'(F(X))$。对只有一个项的序列，标准映射是恒等映射，因此$G(E(f)) = F(f) = E'(F(f))$。由@prop:mnct-compose，$G \circ E$的结构是把$G$作用于$X \otimes Y$的恒等映射所得的态射$(X, Y) \to (X \otimes Y)$。这正是$1^{-1} \circ F(1) \circ \varphi_{X, Y} = \varphi_{X, Y}$。$E' \circ F$的结构也是$\varphi_{X, Y}$。对于单位，两者都是$\varphi_0$。
:::

沿正方形的两条路径相等，不只是同构。代价是要用一个大范畴：序列$(X, Y)$与序列$(X \otimes Y)$同构，但不相等。

::: check chk:mlch-functors
1. 设$F$是松弛的。写出从$F(X) \otimes F(Y)$到$F(X \otimes Y)$两条由各步骤复合而成的路径，一条只用$\varphi$，一条在两个因子之间插入单位。
2. 设$F$是幺半同态，看作幺半函子。对幺半范畴$\mathcal{C}'$，$M$是什么？$G$又是什么？
:::
