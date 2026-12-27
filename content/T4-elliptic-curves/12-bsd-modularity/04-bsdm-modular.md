---
title: 模形式
---

为什么$L(E, s)$要延续到$\operatorname{Re} s > 3/2$之后？对于$\zeta$，N5中的答案是一个θ函数。对于一条曲线来说，它是一个定义在上半平面$\mathbb{H}$上的函数，具有模群的一个子群下的对称性（@def:ell-modular-group）。

## 群 Gamma_0(N)

设$N \ge 1$。将$\mathrm{SL}_2(\mathbb{Z})$中的矩阵按模$N$同余于$I$的那些矩阵构成到$\mathrm{SL}_2(\mathbb{Z}/N\mathbb{Z})$的约化映射的核$\Gamma(N)$。若$\mathrm{SL}_2(\mathbb{Z})$的一个子群包含某个$N$下的$\Gamma(N)$，则它是**同余子群**。我们需要的是
$$ \Gamma_0(N) = \Bigl\{ \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{SL}_2(\mathbb{Z}) : N \mid c \Bigr\} . $$
它是子群，因为乘积的左下角元素是$ca' + dc'$，并且它包含$\Gamma(N)$。它也包含$T$和$-I$，但当$N > 1$时不包含$S$。

对素数$p$，$\Gamma_0(p)$在$\mathrm{SL}_2(\mathbb{Z})$中的指数是$p + 1$。为此，把$\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$映到射影直线$\mathbb{P}^1(\mathbb{F}_p)$上的点$(c : d)$。该点有定义，因为$ad - bc = 1$使$c$与$d$互素。$\gamma$的逆是$\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$，所以$\gamma'\gamma^{-1}$的左下角元素是$c'd - d'c$。因此$\gamma'\gamma^{-1} \in \Gamma_0(p)$当且仅当$(c' : d') = (c : d)$。所以右陪集$\Gamma_0(p)\gamma$与得到的点一一对应。每个点都得到，因为互素对$(c, d)$是$\mathrm{SL}_2(\mathbb{Z})$中某个矩阵的底行。而$\mathbb{P}^1(\mathbb{F}_p)$有$p + 1$个点。

当$p = 11$时，十二个点是$(0 : 1)$和$(1 : j)$，其中$-5 \le j \le 5$。这些矩阵
$$ I \quad \text{and} \quad ST^j = \begin{pmatrix} 0 & -1 \\ 1 & j \end{pmatrix} , \qquad ST^j\tau = \frac{-1}{\tau + j} , $$
的底行如下，所以它们表示这十二个陪集。设$F$是$\mathrm{SL}_2(\mathbb{Z})$的基本域（@prop:ell-fundamental-domain）。每个$\tau \in \mathbb{H}$都可写成$g\tau_0$，其中$g \in \mathrm{SL}_2(\mathbb{Z})$，$\tau_0 \in F$。把$g = h\gamma_i$写成$h \in \Gamma_0(11)$的形式，其中$\gamma_i$是十二个代表元之一，则$\tau$在$\Gamma_0(11)$下等价于$\gamma_i\tau_0$。所以
$$ D = F \cup \bigcup_{j = -5}^{5} ST^jF $$
包含$\Gamma_0(11)$每个轨道的一个点。反过来，设$\tau_0, \tau_1$是$F$的内点，且对某个$h \in \Gamma_0(11)$有$h\gamma_i\tau_0 = \gamma_k\tau_1$。由@prop:ell-fundamental-domain，得$\tau_0 = \tau_1$；而$F$的内点只被$\pm I$固定[@diamond2005，第2章]。所以$\gamma_k^{-1}h\gamma_i = \pm I$，且$\gamma_i$，故$\gamma_k$位于同一陪集。于是$i = k$，且$D$的各部分不重叠。@fig:bsdm-upper-half-plane画出$D$。它只与实轴相交于$0$，结合$\infty$，这些就是$\Gamma_0(11)$的尖点。

::: figure fig:bsdm-upper-half-plane {fig=t4-bsdm-upper-half-plane width=0.9}
$\Gamma_0(11)$在$\mathbb{H}$中的一个基本域。它是12块区域的并：$\mathrm{SL}_2(\mathbb{Z})$的基本域$F$(阴影较深)，以及它的11个像$ST^jF$，其中$-5 \le j \le 5$，这些像聚集在尖点$0$附近。区域$F$一直延伸到尖点$\infty$，图中只画到$\operatorname{Im} \tau = 1.75$。在$0$处的白色圆盘是被舍去部分的像。
:::

## 模形式与尖点形式

对于$\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$及定义在$\mathbb{H}$上的函数$f$，记作$j(\gamma, \tau) = c\tau + d$。

::: definition def:bsdm-modular-form (权为2的模形式)
设$N \ge 1$。关于$\Gamma_0(N)$的权为2的**模形式**是定义在$\mathbb{H}$上的全纯函数$f$，满足：

（a）$f(\gamma\tau) = j(\gamma, \tau)^2 f(\tau)$对所有$\gamma \in \Gamma_0(N)$和$\tau \in \mathbb{H}$成立；

（b）对每一个$\gamma \in \mathrm{SL}_2(\mathbb{Z})$，函数$j(\gamma, \tau)^{-2}f(\gamma\tau)$在$\operatorname{Im}\tau \ge 1$上有界。

它们构成复向量空间$M_2(\Gamma_0(N))$。
:::

条件(b)控制$f$在每个尖点附近的行为：$\gamma$把$\infty$移到尖点$\gamma\infty = a/c$，所以$j(\gamma, \tau)^{-2}f(\gamma\tau)$在$\infty$附近刻画了$f$在$a/c$附近的行为。由于$T \in \Gamma_0(N)$和$j(T, \tau) = 1$，条件(a)给出$f(\tau + 1) = f(\tau)$。令$q = e^{2\pi i\tau}$，它把$\mathbb{H}$映到去心圆盘$0 < |q| < 1$，并把$\tau$等同于$\tau + 1$。于是$f(\tau) = \tilde{f}(q)$，其中$\tilde{f}$是去心圆盘上的全纯函数。取$\gamma = I$用(b)，知$\tilde{f}$在$q = 0$附近有界；由N5中的黎曼可去奇点定理，它可延拓过0点。其泰勒级数给出$q$-展开
$$ f(\tau) = \sum_{n \ge 0} b_n q^n , $$ {#eq:bsdm-q-expansion}
它对所有$\tau \in \mathbb{H}$都收敛。

::: definition def:bsdm-cusp-form (权为2的尖点形式)
关于$\Gamma_0(N)$的权为2的**尖点形式**是模形式$f$，且对每个$\gamma \in \mathrm{SL}_2(\mathbb{Z})$有：$\operatorname{Im}\tau \to \infty$时$j(\gamma, \tau)^{-2}f(\gamma\tau) \to 0$。它们构成$M_2(\Gamma_0(N))$的子空间$S_2(\Gamma_0(N))$。
:::

当$\gamma = I$时，该条件为$b_0 = 0$；其他$\gamma$在其他尖点处给出同样的条件。这些空间是有限维的，我们引用两个事实[@diamond2005，第3章]：
$$ S_2(\Gamma_0(N)) = 0 \quad \text{for } 1 \le N \le 10 , \qquad \dim S_2(\Gamma_0(11)) = 1 . $$ {#eq:bsdm-small-levels}
其维数是由$\Gamma_0(N)$构造的黎曼面的亏格，如第12.5节所述。

## 水平11的形式

空间$S_2(\Gamma_0(11))$由以下的函数张成：
$$ f_{11}(\tau) = q\prod_{n \ge 1}(1 - q^n)^2(1 - q^{11n})^2 = \sum_{n \ge 1} b_n q^n , $$ {#eq:bsdm-f11}
由Dedekind eta函数在$\tau$和$11\tau$处构造[@diamond2005，第3章]。我们引用这一点。把各因子相乘可得整数系数，前二十个是$1, -2, -1, 2, 1, 2, -2, 0, -2, -2, 1, -2, 4, 4, -1, -4, -2, 4, 0, 2$。

手工计算可知，$q^2$的系数来自$q \cdot (-2q)$中一次项$(1 - q)^2 = 1 - 2q + q^2$，因此$b_2 = -2$。$q^3$的系数是$q^2$在$(1 - q)^2(1 - q^2)^2$中的系数，即$1 - 2 = -1$。现在计算 11a3 的点数，共$y^2 + y = x^3 - x^2$个。模 2 时右边在$x = 0$和$x = 1$处为$0$，而$y^2 + y = 0$的根为$0$和$1$，因此加上$O$后共有 5 个点，且$a_2 = 3 - 5 = -2$成立。模 3 时右边在$x = 0, 1, 2$处为$0$，$0$，$1$。前两项各给出两个$y$的值，而$y^2 + y = 1$无根，因为其判别式$5 \equiv 2$不是平方数。因此共有 5 个点，且$a_3 = 4 - 5 = -1$成立。系数一致。

::: proposition prop:bsdm-level-11 (导子为 11 的曲线和级为 11 的形式)
设$E$为$y^2 + y = x^3 - x^2$，系数为$a_n$，再设$b_n$为@eq:bsdm-f11的系数。则当$1 \le n < 100$时，$b_n = a_n$。
:::

::: proof
这是整数范围内的有限计算。把@eq:bsdm-f11模$q^{100}$乘开，只需用到$n \le 99$的因子。对每个素数$p < 100$，数出$E$模该素数的点数，得到$a_p$，其中$a_{11} = 1$取第12.2节分裂约化给出的值。然后由@prop:bsdm-local-factor和乘性构造$n < 100$的$a_n$。`examples/T4/lseries`中的测试`TestLevelEleven`比较这两个列表，发现它们相等。
:::

@fig:bsdm-q-expansion展示了在素数处的一致性。对所有$n$都成立的情形，就是第12.5节模性定理中$N = 11$的情形。这一结论早已为人所知，来自下面的 Eichler-Shimura 构造。

::: figure fig:bsdm-q-expansion {fig=t4-bsdm-q-expansion width=0.9}
级为 11 的尖点形式的系数$b_p$（条形）与曲线$y^2 + y = x^3 - x^2$的数值$a_p = p + 1 - N_p$（圆点），对应 25 个素数$p < 100$。在每一个素数处，包括$a_{11} = 1$，两者都一致。灰色曲线为$\pm 2\sqrt{p}$。
:::

## 从形式到曲线，再回到形式

$f_{11}$的系数是乘性的。Hecke 在$S_2(\Gamma_0(N))$上定义了算子$T_n$。与$b_1 = 1$对应的公共特征向量，其系数是乘性的，并满足@prop:bsdm-local-factor中的递推关系。*新形式* 就是这样一种不从更低级数来的特征形式。Eichler 和 Shimura 证明：系数为整数的特征形式$f \in S_2(\Gamma_0(N))$给出$\mathbb{Q}$上的椭圆曲线$E_f$，且对每个素数$p \nmid N$都有$a_p(E_f) = b_p$。它的导子是$N$，并且对所有$p$有$a_p(E_f) = b_p$，这是 Igusa 和 Carayol 的结果 [@diamond2005, 第8章]。它是$\Gamma_0(N)$的黎曼曲面的商。

所以形式给出曲线，第12.5节则反过来。如果存在级为$N$的新形式$f$，使它对所有$n$都有$a_n = b_n$，其中$N$是$E$的导子，那么曲线$E$称为*模的*。

对模曲线，函数方程来自$\tau \mapsto -1/(N\tau)$，它对$\Gamma_0(N)$起了归一化作用。一个新形式满足
$$ f\Bigl(\frac{-1}{N\tau}\Bigr) = \varepsilon N\tau^2 f(\tau) $$ {#eq:bsdm-fricke}
其中符号为$\varepsilon = \pm 1$[@diamond2005, 第5章]。令$\tau = it/\sqrt{N}$，其中$t > 0$。则$-1/(N\tau) = i/(t\sqrt{N})$，且$N\tau^2 = -t^2$。函数$f(it/\sqrt{N}) = \sum b_n e^{-2\pi nt/\sqrt{N}}$是第12.2节的 theta 级数$g(t)$，于是@eq:bsdm-fricke变为$g(1/t) = -\varepsilon\,t^2 g(t)$。这就是@eq:bsdm-theta-identity，其中$w = -\varepsilon$。由第12.2节 Hecke 的论证，由模性可推出@thm:bsdm-continuation。对 37a，$S_2(\Gamma_0(37))$的维数为 2，其中包含一个具有 37a 的$a_n$的新形式 [@cremona1997]。

::: check chk:bsdm-modular
1. $\begin{pmatrix} 3 & 1 \\ 11 & 4 \end{pmatrix}$是否在$\Gamma_0(11)$中？哪个陪集代表元$I$或$ST^j$与$\begin{pmatrix} 2 & 1 \\ 3 & 2 \end{pmatrix}$共享同一个陪集？
2. $\Gamma_0(37)$在$\mathrm{SL}_2(\mathbb{Z})$中的指数是多少？
3. 用上面的二十个系数来检验 $b_4 = b_2^2 - 2$ 和 $b_6 = b_2b_3$。
:::
