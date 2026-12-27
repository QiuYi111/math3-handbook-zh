---
title: 答案与解法
---

## 自我检测

::: answer chk:scc-opening
1. 只有一个类，因为每次平移都把两个角分别送到另外两个角上。总和是$4 \cdot 90° = 360°$。
2. 对面被转动了$36°$。转动$72°$后仍保留这个差值，所以这个五边形不会落到另一个五边形上。
3. 不对。曲率分别是$\frac{1}{4}$和$1$，而局部等距映射保持曲率。
:::

::: answer chk:scc-killing-hopf
1. 因为要求$\exp_p$在整个球$B$上都有定义。$\mathbb{R}^2$中的一个开圆盘满足$K = 0$。它不完备，所以它不是$\mathbb{R}^2$被这类群作用后得到的商空间。
2. 第一个映射$F$在$-\bar{p}$处未定义。
3. 只有$M_k^n$，即半径为$1/\sqrt{k}$的球面，因为$\Gamma \cong \pi_1(M)$是平凡的。
:::

::: answer chk:scc-models
1. 有无穷多个。$\mathbb{H}^3 \cap U$是$\dim U = 2$的直线，其中每个包含$U$的$3$维线性子空间都给出一个超平面。
2. $\cos c = \cos a \cos b$，球面上的毕达哥拉斯定理。
3. 由@eq:scc-angle-law$\cosh c = (\cos\frac{\pi}{4} + \cos^2\frac{\pi}{4})/\sin^2\frac{\pi}{4} = 1 + \sqrt{2}$。
:::

::: answer chk:scc-spherical
1. 只有$S^4$。其维数是偶数，且$\mathbb{R}P^4$不可定向。
2. 不对。旋转的平方在$x_3$、$x_4$张成的平面上是恒等变换，并且在$S^3$上有不动点，但它不等于$1$。
3. 不对。只有$-1$的阶是$2$。
:::

::: answer chk:scc-lens
1. $L(8, 3) \cong L(8, 5)$，因为$5 \equiv -3$。$L(8, 1)$与它们不等距，因为$3 \not\equiv \pm 1$模$8$。
2. 四。有$120$个胞腔、$120 \cdot 12/2 = 720$个面和$120 \cdot 30/3 = 1200$条边。$S^3$的欧拉示性数是$0$，所以有$1200 - 720 + 120 = 600$个顶点。每个胞腔有$20$个角，且$120 \cdot 20/600 = 4$。
3. $Q_8$的换位子群是$\{1, -1\}$，不是$Q_8$。像$\rho(Q_8)$是阿贝尔群。所以$H_1 = Q_8/\{1, -1\} \cong (\mathbb{Z}/2)^2$。
:::

::: answer chk:scc-bieberbach
1. 商空间不是紧致的，因为到轴的距离保持不变。
2. 在第一步中，换位子$h_i$是有限个元素；在第三步中，由$(A - 1)^kc$产生的平移趋于$0$。在第四步中，还要处理指数$m$的情况。
3. $L = \mathbb{Z}^2$，由$\alpha^2$和$\beta$张成，指数为$2$。
:::

::: answer chk:scc-flat
1. $a = b = 1$，面积是$\frac{1}{2}$。
2. 矩形格。该点是$it$，其中$t \ge 1$是边长之比。
3. $1 = |v_1|^2\operatorname{Im} z$，其中$|v_1| = \frac{1}{2}$。所以$\operatorname{Im} z = 4$。
:::

::: answer chk:scc-hyperbolic
1. 两个类，每个类包含三个顶点。每类的和是$3 \cdot 120° = 360°$，因此满足条件。结果是一个平直环面。
2. 四个顶点都在同一个类中，且$4 \cdot 90° = 360°$。因此条件得到满足。该字不可定向且$\chi = 1 - 2 + 1 = 0$，所以这个曲面是克莱因瓶。对于$aabbcc$，六个顶点都在同一个类中，因此角度必须是$60°$。这样的六边形位于$\mathbb{H}^2$中。
3. $\chi = 1 - 6 + 1 = -4$，所以亏格是$3$。角度是$\frac{2\pi}{12} = 30°$。
:::

::: answer chk:scc-computing
1. $\cosh\ell = 7$，所以 $\ell = 2.63392$。
2. 不，因为$m = 2$是偶数。
3. $z = 5 + i$，且$z - 5 = i$位于$D$中。这就是正方形格。
:::

## 练习题

::: solution exr:scc-volume
$\mathrm{vol}(S^3) = 2\pi^2$，所以$\mathrm{vol}\,L(p, q) = \frac{2\pi^2}{p}$和$\mathrm{vol}(\mathbb{R}P^3) = \pi^2$。由@thm:lgp-su2-so3可知，$S^3$中旋转角为$\theta$的元素是$\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\,\mathbf{n}$。它到$1$的距离是$\frac{\theta}{2}$，到$-1$的距离是$\pi - \frac{\theta}{2} \ge \frac{\theta}{2}$。所以当$K = 1$时，该旋转到$1$的距离是$\frac{\theta}{2}$。所有长度都必须加倍。体积变为$8\pi^2$，且$K = \frac{1}{4}$。
:::

::: solution exr:scc-area
1. 由高斯-博内定理，$K \cdot \text{area} = 2\pi\chi = 4\pi(1 - g)$。所以当$K = -1$时面积为$4\pi(g - 1)$，当$K = k$时面积为$4\pi(g - 1)/|k|$。
2. 一个三角形的面积是$\pi - \frac{3\pi}{7} = \frac{4\pi}{7}$，曲面面积是$8\pi$。所以$N = 14$。验算：共有$21$条边和$14 \cdot 3/14 = 3$个顶点，且$3 - 21 + 14 = -4 = \chi$。
:::

::: solution exr:scc-seven
模$7$的单位在$q \mapsto -q$和$q \mapsto q^{-1}$作用下的类分别是$\{1, 6\}$和$\{2, 5, 4, 3\}$，因为$2 \cdot 4 \equiv 1$和$3 \cdot 5 \equiv 1$。由@prop:scc-lens-isometry可得两个不同的空间：$L(7, 1) \cong L(7, 6)$和$L(7, 2) \cong L(7, 3) \cong L(7, 4) \cong L(7, 5)$。
:::

::: solution exr:scc-spherical-triangle
1. 若$\alpha + \beta \ge \pi$，则结论成立，因为$\gamma > 0$。否则，由$\cos c < 1$和@eq:scc-angle-law得到$\cos\gamma < -\cos\alpha\cos\beta + \sin\alpha\sin\beta = \cos(\pi - \alpha - \beta)$。余弦在$[0, \pi]$上递减，所以$\gamma > \pi - \alpha - \beta$。
2. 由@thm:lgb-girard可知，面积为$3 \cdot \frac{2\pi}{3} - \pi = \pi$。四个这样的三角形填满球面，其面积为$4\pi$。它们是四面体的面，从中心向球面投影所得。边长为$\cos c = (-\frac{1}{2} + \frac{1}{4})/\frac{3}{4} = -\frac{1}{3}$，所以$c = 1.91063$，或$109.47°$。
:::

::: solution exr:scc-hyperboloid
设顶点$p \in \mathbb{H}^2$处的角为$\gamma$。设$u$、$v$是在$p$处沿两边的单位向量。由@eq:rgeo-models，另两个顶点是$x = \cosh a\,p + \sinh a\,u$和$y = \cosh b\,p + \sinh b\,v$。测地线上的两点$x$和$y = \cosh t\,x + \sinh t\,w$满足$\langle x, y \rangle = -\cosh t$。所以$\cosh c = -\langle x, y \rangle$。利用$\langle p, p \rangle = -1$、$\langle p, u \rangle = \langle p, v \rangle = 0$和$\langle u, v \rangle = \cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$，得到
$$ \cosh c = \cosh a\cosh b - \sinh a\sinh b\cos\gamma = \cosh(a - b) + 2\sinh a\sinh b\sin^2\tfrac{\gamma}{2} . $$
两边加上$\cosh t = 1 + 2\sinh^2\frac{t}{2}$，减去$1$，再除以$2$。
:::

::: solution exr:scc-orientable
设$n$为奇数，$A \in O(n+1)$满足$\det A = -1$。由于$n + 1$是偶数，
$$ \det(A - 1) = \det A\,\det(1 - A^T) = -\det(1 - A) = -\det(A - 1) . $$
所以$\det(A - 1) = 0$，且$A$在$S^n$上有不动点。因此$\Gamma$不包含这样的$A$，并且$\Gamma \subset SO(n+1)$。$\Gamma$的元素保持$S^n$的定向，所以$S^n/\Gamma$有定向。这是@thm:svar-synge中关于$K = 1$的第 2 部分。
:::

::: solution exr:scc-rpn
每个$A \in O(n+1)$都与$-1$交换，因此诱导出$\mathbb{R}P^n$的等距变换。这给出从$O(n+1)$到等距群的同态。它是满射，因为由@thm:scc-killing-hopf的证明，商空间的每个等距变换都能提升为$S^n$上的等距变换。设$A$诱导恒等变换。则对每个$x \in S^n$都有$Ax = \pm x$；因为$S^n$连通，符号是常数。所以$A = \pm 1$，核是$\{1, -1\}$。

当$n$为偶数时，矩阵$-1$的行列式为$-1$。因此每个类$\{A, -A\}$恰好包含$SO(n+1)$中的一个元素，且$SO(n+1) \to O(n+1)/\{1, -1\}$是同构。
:::

::: solution exr:scc-even-order
1. 对于$g \ne 1$，由@prop:lef-free-action得 Lefschetz 数$L(g) = \sum_k (-1)^k\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big)$等于$0$，且$L(1) = \chi(X)$。所以
$$ \frac{\chi(X)}{|G|} = \frac{1}{|G|}\sum_{g \in G} L(g) = \sum_k (-1)^k\,\frac{1}{|G|}\sum_{g \in G}\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big) = \sum_k (-1)^k\dim H_k(X; \mathbb{Q})^G , $$
这是个整数。
2. 有$\chi(S^n) = 2$和$\chi(S^n \times S^n) = 4$。所以$|G|$整除$2$，也整除$4$。这里不假定是等距变换，所以$S^n$上阶为$2$的同胚不必是$-1$。
3. 四个映射$(x, y) \mapsto (\pm x, \pm y)$都是等距变换。除$1$外，每个映射都会把$x$变成$-x$，或把$y$变成$-y$，因此没有不动点。
:::

::: solution exr:scc-klein-group
1. $\alpha^{-1}(x, y) = (x - \frac{a}{2}, -y)$，所以$\alpha\beta\alpha^{-1}(x, y) = \alpha(x - \frac{a}{2}, -y + b) = (x, y - b) = \beta^{-1}(x, y)$。因此$\alpha\beta = \beta^{-1}\alpha$和$\alpha^{-1}\beta = \beta^{-1}\alpha^{-1}$。利用这些规则，$\alpha$的所有幂都可以移到右边。映射$\beta^l\alpha^m$由$(x, y) \mapsto (x + \frac{ma}{2}, (-1)^my + lb)$决定，因此它确定了$l$和$m$。
2. $\alpha^2$和$\beta$分别是按$(a, 0)$和$(0, b)$的平移。它们生成按一个格进行的平移。这就是$m$为偶数的元素$\beta^l\alpha^m$，所以指数为$2$。
3. $\alpha$和$\beta^2$是$K_{a,2b}$的生成元。$\langle \alpha, \beta^2 \rangle$的元素就是$l$为偶数的$\beta^l\alpha^m$，所以指数为$2$。因此$K_{a,2b}$以两叶覆盖$K_{a,b}$，而克莱因瓶作为拓扑空间覆盖自身。
:::

::: solution exr:scc-quaternion
1. $\mathrm{vol}(M) = \frac{2\pi^2}{8} = \frac{\pi^2}{4}$。因为$iji^{-1}j^{-1} = -1$，$Q_8$的换位子群是$\{1, -1\}$，所以$H_1(M) \cong (\mathbb{Z}/2)^2$。右乘一个单位四元数可以与左乘交换，因此它诱导出$M$的等距变换。这些映射在$S^3$上传递，所以在$M$上也传递。

2. 如同@thm:scc-killing-hopf中那样，$M$的等距是由满足$\lambda_g(x) = gx$（$g \in Q_8$）的映射构成的群的正规化群中的$\psi \in O(4)$诱导的。对$\psi(x) = pxq^{-1}$，我们有$\psi\lambda_g\psi^{-1} = \lambda_{pgp^{-1}}$。所以$p$必须属于$N = \{p : pQ_8p^{-1} = Q_8\}$，$q$是自由的。对$\psi(x) = p\bar{x}q^{-1}$，由计算得到$\psi\lambda_g\psi^{-1}(x) = x\,qg^{-1}q^{-1}$。如果它等于$\lambda_h$，那么由$x = 1$得$h = qg^{-1}q^{-1}$，对所有$x$都有$hx = xh$，于是$h = \pm 1$。这对$g = i$不成立。所以这些$\psi$不会出现。

映射$x \mapsto pxq^{-1}$诱导$M$的恒等映射，当且仅当它是某个$\lambda_g$。于是$x = 1$给出$g = pq^{-1}$，而对所有$x$都有$gx = pxq^{-1}$给出$qx = xq$，所以$q = \pm 1$且$p \in Q_8$。因此等距群是$(N \times S^3)/(Q_8 \times \{1, -1\}) \cong N/Q_8 \times SO(3)$。

元素$p$属于$N$当且仅当$\rho(p)$将三个坐标轴以某种顺序映射到自身。因此，$\rho(N)$是立方体的$24$旋转群，且$|N| = 48$。群$N/Q_8$有$6$个元素。它作用于三个坐标轴上。若一个元素保持每个坐标轴不变，则该元素属于$\rho(Q_8)$，因此该作用是单射的，且$N/Q_8 \cong S_3$。
:::

::: solution exr:scc-noncompact
$M = \mathbb{R}^2/\Gamma$，且$\Gamma$是离散的，并作用自由。设$L$为其平移群。若$L$有两个独立的平移，则商空间将是紧致的。因此$L$是平凡的，或是由一个平移$t \ne 1$生成。如同在@prop:scc-flat-surfaces的证明中一样，$\Gamma$的其他元素是滑动反射，且滑动反射的平方是一个不是$1$的平移。

如果$L = 1$，那么$\Gamma = 1$，而$M$是平面。如果$\Gamma = L \ne 1$，那么$M$是圆柱面，$c$是$t$的长度。否则设$\gamma(x, y) = (x + s, -y)$在$\Gamma$中。那么$\gamma^2 \in L$沿$x$轴方向，所以$L$由某个$(c', 0)$的整数倍所给出的平移组成，且$2s \in c'\mathbb{Z}$。如果$s \in c'\mathbb{Z}$，那么是$L$倍的平移$\gamma$有不动点。所以$s \in \frac{c'}{2} + c'\mathbb{Z}$，把$\gamma$改变$L$之后，我们有$s = \frac{c'}{2}$。于是$\gamma^2$生成$L$，且$\Gamma = L \cup L\gamma = \langle\gamma\rangle$。所以$M$是莫比乌斯带，$c = \frac{c'}{2}$。

平面收缩为一个点。在其他情况下，映射$f_t(x, y) = (x, (1 - t)y)$、$0 \le t \le 1$与$\Gamma$相容。因此，它们定义了$M$到直线$y = 0$的变形收缩，这条直线是长度为$c$的闭测地线。
:::

::: solution exr:scc-hw-homology
我们以加法形式书写$H_1$。@prop:scc-hantzsche-wendt的证明给出了$2[e_i] = 0$、$2[a] = [e_1]$、$2[b] = [e_2]$、$2[c] = [e_3]$和$[a] + [b] = -[e_3] + [c] = -[c]$。因此$[a]$和$[b]$生成$H_1$，且它们的阶都整除$4$。故$H_1$是$(\mathbb{Z}/4)^2$的一个商群。

现在定义$f \colon \Gamma \to \mathbb{Z}/4$为$f(vw) = 2(v_1 + v_3) + f(w)$，对$v \in \mathbb{Z}^3$和$w \in \{1, a, b, c\}$，并满足$f(1) = 0$、$f(a) = 1$、$f(b) = 0$和$f(c) = -1$。旋转部分仅改变$\mathbb{Z}/4$中$v$和$2 = -2$的符号。因此$f(wv) = f(vw)$，只需检验$a$、$b$、$c$的乘积。

| 产品 | $a^2$ | $b^2$ | $c^2$ | $ab$ | $ba$ | $ac$ | $ca$ | $bc$ | $cb$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 译文 $v$ | $e_1$ | $e_2$ | $e_3$ | $(0,0,-1)$ | $(-1,1,0)$ | $(1,0,-1)$ | $(0,-1,0)$ | $(-1,0,0)$ | $(0,-1,1)$ |
| 元素 $w$ | $1$ | $1$ | $1$ | $c$ | $c$ | $b$ | $b$ | $a$ | $a$ |
| $f$ | $2$ | $0$ | $2$ | $1$ | $1$ | $0$ | $0$ | $-1$ | $-1$ |

每列的最后一行是两个因数值的和。所以$f$是一个同态。循环坐标变换$x \to y \to z \to x$将$a$变为$b$，将$b$变为$c$，将$c$变为$a$。因此也存在一个同态$f'$，对应于$f'(b) = 1$、$f'(c) = 0$和$f'(a) = -1$。映射$(f, f')$将$a$映射到$(1, -1)$，将$b$映射到$(0, 1)$，因此它是满射$(\mathbb{Z}/4)^2$。故$H_1 \cong (\mathbb{Z}/4)^2$。
:::

::: solution exr:scc-opposite
设 $s_j = v_jv_{j+1}$，模 $N$。翻译将 $s_{j+N/2}$映射为 $s_j$，并将 $v_{j+N/2}$映射为 $v_{j+1}$。因此 $v_i$与 $v_{i - (N/2 - 1)}$被粘合，类的数量是 $\frac{N}{2} - 1$与 $N$的最大公约数。它也是 $\frac{N}{2} - 1$与 $2$的最大公约数，因为 $N = 2(\frac{N}{2} - 1) + 2$。由平移产生的配对构成一个可定向词。

1. $\frac{N}{2} - 1 = 2g - 1$是奇数，因此只有一个类，角度为$\frac{2\pi}{4g} = \frac{\pi}{2g}$。由@eq:scc-regular$\cosh R = \cot^2\frac{\pi}{4g}$得。进一步$\chi = 1 - 2g + 1$，所以亏格为$g$。
2. $\frac{N}{2} - 1 = 2g$是偶数，因此有两类，每类包含$2g + 1$个顶点。角度为$\frac{2\pi}{2g + 1}$。进一步$\chi = 2 - (2g + 1) + 1 = 2 - 2g$，所以亏格为$g$。对于$g = 1$，角度为$120°$，我们有一个$\mathbb{R}^2$的六边形和一个平直的环面。
:::

::: solution exr:scc-seifert-weber
$1$的相邻面是$0$、$2$、$5$、$3'$、$4'$，其他面$2, \dots, 5$的相邻面由此沿循环$1, 2, 3, 4, 5$逐步得到。我们采用这样的转向：它使得粘合$0' \to 0$把与相邻面$2'$的边映到与相邻面$1$的边。于是它把$(i + 1)'$映到$i$。粘合$1' \to 1$把$1'$的相邻面$0', 2', 3, 4, 5'$映到$1$的相邻面$2, 4', 5, 3', 0$。其他粘合沿循环逐步得到。相反的转向给出镜像。

写出连接面$f$与面$g$的边$fg$。每次穿过第二个面。我们得到这条链
$$ 01 \to 1'5' \to 53' \to 32 \to 2'0' \to 01 , $$
这五条边属于一类。循环中的各个步骤又产生四类这样的结构。它们包含五条边$0i$，五条边$0'i'$，五条边$i(i+1)$，五条边$i'(i+1)'$，以及十条边中的五条$ij'$。剩下的五条边属于最后一类。
$$ 13' \to 35' \to 52' \to 24' \to 41' \to 13' . $$
程序`Dodecahedron`找出相同的数值。由@thm:scc-gluing可知，结果$X$是一个维度为$3$的闭合流形，因此$\chi(X) = 0$由@thm:pdual-closed。它有一个维度为$3$的胞，六个面和六条边。所以顶点数$V$满足$V - 6 + 6 - 1 = 0$，且$V = 1$。
:::

::: solution exr:scc-buser
设 $\mu = |A - 1| \le \frac12$。矩阵 $(A - 1)^T(A - 1) = 2 - A - A^T$是对称的，并且与 $A$可交换。$E$是对应最大特征值 $\mu^2$的特征子空间。因此，$A$保持 $E$和 $E^\perp$，且存在一个 $\mu' < \mu$在 $E^\perp$上满足 $|(A - 1)x| \le \mu'|x|$。选取 $\eta > 0$满足 $\eta < \frac{1}{12}(\mu - \mu')$。特别地，$\eta < \frac{1}{24}$成立。将 $b = b' + b''$表示为 $b' \in E$与 $b'' \in E^\perp$的和。

设$S$是满足$|B - 1| \le \eta$和$|b''| < |b'|$的$h \in \Gamma$组成的集合。由第 2 步（取单位向量$u \in E$），它不是空集。因为$\Gamma$是离散的，存在使$|b|$最小的$h \in S$，且$b \ne 0$。设$[g, h]$分解为$C$和$c$。由@eq:scc-commutator，$|C - 1| \le 2\mu\eta \le \eta$。由@eq:scc-commutator-shift，$c = (A - 1)b + e$，其中$|e| \le \eta|a| + 2\mu\eta(|a| + |b|)$。如果$B = 1$，那么$e = 0$。如果$B \ne 1$，那么$h$也有一个小的旋转部分，它不等于$1$，所以由$g$的选取，$|a| \le |b|$，并且$|e| \le 3\eta|b|$。两种情形下
$$ |c'| - |c''| \ge \mu|b'| - \mu'|b''| - 2|e| \ge (\mu - \mu')|b'| - 6\eta|b| \ge (\mu - \mu' - 12\eta)|b'| > 0 , $$
因为 $|b| \le \sqrt{2}\,|b'| \le 2|b'|$。所以 $[g, h] \in S$。但 $|c| \le (\frac12 + 3\eta)|b| < |b|$，与 $h$的选择矛盾。

每个具有$|A - 1| \le \frac12$的元素都是一个平移。该证明使用了两个最短元素和一个交换子，且无需关于矩阵可交换性的引理。课本中的证明使用了许多交换子，首先证明小旋转部分可交换，并需要$|A - 1| < \frac14$。当你阅读论文时，请注意三点：哪些旋转被视为小旋转，哪个元素被选为最短元素，以及紧凑商空间在何处被使用。
:::

::: solution exr:scc-wolf
这些群（至同构意义下）是以下群，以及它们与一个阶与群的阶互素的循环群$\mathbb{Z}/m$的直积。

1. 平凡群。带因子$\mathbb{Z}/m$时，它产生所有循环群。
2. 阶为$4n$的群$Q_{4n}$、$n \ge 2$，由$e^{i\pi/n}$和$j$在$SU(2)$中生成。
3. 它们是四面体、立方体和二十面体的旋转群在$SU(2)$中的原像$\mathcal{T}^*$，$\mathcal{O}^*$，$\mathcal{I}^*$，阶分别为$24$，$48$，$120$。
4. 这些群具有$D_{2^k(2n+1)} = \langle x, y \mid x^{2^k} = y^{2n+1} = 1,\ xyx^{-1} = y^{-1} \rangle$、$k \ge 3$和$n \ge 1$。
5. 这些群是$T'_{8 \cdot 3^r}$与$r \ge 2$。它们由$Q_8$以及一个阶为$3^r$的元素$z$生成，且满足$ziz^{-1} = j$、$zjz^{-1} = k$、$zkz^{-1} = i$。

这个列表的完整性是原著中的定理。我们检验这些作用。映射$x \mapsto pxq$在单位四元数$p$、$q$下的作用具有固定点$x$当且仅当$p = xq^{-1}x^{-1}$，即当且仅当$\operatorname{Re} p = \operatorname{Re} q$。于是$p$和$q$具有相同的阶。

第1至第3组是$SU(2)$的子群，它们从左边进行乘法作用。

*群 4。* 设$y$从左作用，作用为$p = e^{2\pi i/(2n+1)}$；设$x$从左作用为$p = j$，从右作用为$q = e^{2\pi i/2^k}$。这些关系成立，因为对$k \ge 2$有$j^{2^k} = 1$。考虑$y^sx^t$。如果$t$是奇数，那么$p$与$1$正交，阶为$4$，但$q$的阶是$2^k \ge 8$。如果$t$是偶数，那么$p = \pm e^{2\pi is/(2n+1)}$，且$q$的阶是$2$的幂。如果两者阶相等，那么$p = \pm 1$，所以$q = p$。现在$p = (-1)^{t/2}$，且$q = e^{2\pi it/2^k}$。如果$q = 1$，那么$2^k$整除$t$，该元素是$1$。如果$q = -1$，那么$t$是$2^{k-1}$的奇数倍，所以$\frac{t}{2}$是偶数，且$p = 1$，矛盾。所以作用是自由的，并且是忠实的。

*群 5。* 设$Q_8$从左作用。设$z$从左作用为$p = -\frac{1}{2}(1 + i + j + k)$，它的阶为$3$，并给出$pip^{-1} = j$，$pjp^{-1} = k$，$pkp^{-1} = i$，同时从右作用为$q = e^{2\pi i/3^r}$。考虑形如$hz^t$的元素，其中$h \in Q_8$。如果$3$不整除$t$，那么$p \in \mathcal{T}^*$的阶为$3$或$6$，且$q$的阶为$3^r \ge 9$。如果$3$整除$t$，那么$p = h$的阶为$1$，$2$或$4$，且$q$的阶是$3$的幂。所以两者都是$1$，该元素是$1$。

因子$\mathbb{Z}/m$从右作用于$e^{2\pi i/m}$。这与其他映射可交换，因为它们的右因子是复数。对于$g$与$\mathbb{Z}/m$中一个元素的乘积，我们比较$p$与$qq'$，其中$q'$是$1$的$m$次根。$p$和$q$的阶都与$m$互素。因此，$p$和$qq'$的阶相同可推出$q' = 1$，于是$g$有不动点，所以$g = 1$。
:::

::: solution exr:scc-words
使用包`examples/G8/spaceforms`中的`Lengths(8)`。它在$8(1 + 7 + \dots + 7^7) = 7\,686\,400$个词上运行。@prop:scc-octagon-lengths的数$\alpha$和$\beta/\sqrt{u}$保持为$1, \varepsilon, \varepsilon^2, \varepsilon^3$的整数组合，因此相等的长度能被精确识别。

| $(m, n)$ | $\ell$ | 字母 | | $(m, n)$ | $\ell$ | 字母 |
| --- | --- | --- | --- | --- | --- | --- |
| $(1, 1)$ | $3.05714$ | $1$ | | $(9, 6)$ | $7.10738$ | $4$ |
| $(3, 2)$ | $4.89690$ | $2$ | | $(9, 7)$ | $7.26316$ | $4$ |
| $(5, 3)$ | $5.82807$ | $2$ | | $(11, 8)$ | $7.59569$ | $4$ |
| $(5, 4)$ | $6.11428$ | $2$ | | $(13, 9)$ | $7.88069$ | $3$ |
| $(7, 5)$ | $6.67201$ | $3$ | | $(15, 10)$ | $8.13008$ | $4$ |

由@prop:scc-octagon-lengths，每个长度都属于一个对偶，其中$m$为奇数且$|m - n\sqrt{2}| \le 1$。函数`Candidates`按$m + n\sqrt{2}$的顺序列出这些对偶。表中十个对偶就是它的前十个，且每个都出现。所以这个列表没有空缺。至多$4$个字母的词已经足够。长度$6.11428$是最短长度的两倍：它是最短测地线长度的两倍。
:::

::: solution exr:scc-lean
由$AA^T = 1$得$A - 1 = A(1 - A)^T$。转置的行列式不变，而大小为$3$的矩阵满足$\det(-X) = -\det X$。

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  have h₁ : A - 1 = A * (1 - A)ᵀ := by
    rw [transpose_sub, transpose_one, mul_sub, mul_one, h]
  have h₂ : (A - 1).det = (1 - A).det := by
    conv_lhs => rw [h₁, det_mul, hd, one_mul, det_transpose]
  have h₃ : (1 - A).det = -(A - 1).det := by
    rw [← neg_sub A 1, det_neg]
    norm_num
  linarith
```
:::
