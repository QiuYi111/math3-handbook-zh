---
title: Hénon 映射
---

第9.1节的马蹄是手工构造的。本节在一个由单个二次公式给出的映射，即@ex:hgr-henon的Hénon映射中，找到一个马蹄，并证明它在映射的小扰动下仍存在。证明是序列上的压缩，并给出求每个周期点的算法。

## 映射

::: definition def:hors-henon-map (Hénon 映射)
对于实数 $a$ 和 $b \ne 0$，**Hénon 映射**是
$$ H(x, y) = (1 - a x^2 + y, \ b x) , \qquad H^{-1}(x, y) = \Big( \frac{y}{b}, \ x - 1 + \frac{a y^2}{b^2} \Big) . $$ {#eq:hors-henon}
:::

将（@exr:hors-henon-inverse）复合即可验证$H^{-1}$的公式，所以$H$是平面的微分同胚。它的导数在每一点的行列式都是$-b$，所以$H$把面积乘以$\lvert b \rvert$，并在$b > 0$时反转定向。

当$a > 0$时，变量代换$L(x, y) = (ax, ay/b)$给出$L \circ H = F \circ L$，其中
$$ F(u, w) = (a - u^2 + b w, \ u) , \qquad F^{-1}(u, w) = \Big( w, \ \frac{u - a + w^2}{b} \Big) . $$ {#eq:hors-henon-f}
确实，两边都把$(x, y)$映到$(a - a^2 x^2 + ay, \ ax)$。所以$H$和$F$共轭，我们改用$F$。轨道$F^k(z) = (u_k, u_{k-1})$与一个满足下述条件的双边序列是一回事：
$$ u_{k+1} = a - u_k^2 + b u_{k-1} \qquad (k \in \mathbb{Z}) . $$ {#eq:hors-henon-recurrence}

## 马蹄形

设$\beta = 1 + \lvert b \rvert$，设$R > 0$解$R^2 = a + \beta R$，所以$R = (\beta + \sqrt{\beta^2 + 4a})/2$，且设$Q = [-R, R]^2$。若整个轨道位于$Q$，则由@eq:hors-henon-recurrence
$$ u_k^2 = a - u_{k+1} + b u_{k-1} \ge a - \beta R = m^2 , \qquad m = \sqrt{a - \beta R} , $$ {#eq:hors-floor}
只要$a > \beta R$。所以$Q$中没有轨道靠近直线$u = 0$，而$u_k$的符号是一种编码。@fig:hors-henon-square展示了这一点的直观图，取$a = 5$和$b = 0.3$，此时$R = 2.97863$，$m = 1.06197$。图中$F(Q)$是一条弯曲的带，它以两条水平带穿过$Q$；$F^{-1}(Q)$则以两条竖直带穿过它，如@fig:hors-opening所示。

::: figure fig:hors-henon-square {fig=n10-hors-henon-square panels=2 width=1.0}
$F$是@eq:hors-henon-f中的映射，其中$a = 5$，$b = 0.3$，作用于正方形$Q = [-R, R]^2$，其中$R = 2.97863$。（a）$Q$（虚线）及其像$F(Q)$，是一条弯得像抛物线的带。（b）水平带$F(Q) \cap Q$和竖直带$F^{-1}(Q) \cap Q$，以及$256$个点$z$，满足$F^8(z) = z$，它们位于四个交叠处。
:::

::: theorem thm:hors-henon (赫诺映射中的马蹄形)
设 $b \ne 0$ 和
$$ a > \tfrac14 (5 + 2\sqrt5)\, \beta^2 . $$ {#eq:hors-threshold}
设$\Lambda_F$是所有满足对一切$k \in \mathbb{Z}$都有$F^k(z) \in Q$的点$z$的集合。对$z \in \Lambda_F$，若$F^k(z)$的第一坐标$u_k$为负，令$h(z)_k = 0$；若为正，令$h(z)_k = 1$。则$h$是从$\Lambda_F$到$\Sigma_2^{\mathbb{Z}}$的同胚，满足$h \circ F = \sigma \circ h$，且$\Lambda_F$是$F$的双曲集。
:::

::: proof
首先，@eq:hors-threshold就是条件$m > \beta/2$。$a - \beta R$随$a$增大，因为$dR/da = 1/(2R - \beta)$且$R > \beta$。在$a = \frac14 (5 + 2\sqrt5) \beta^2$处得$\beta^2 + 4a = (1 + \sqrt5)^2 \beta^2$，所以$R = \frac12 (2 + \sqrt5) \beta$，$a - \beta R = \frac14 \beta^2$。因此，@eq:hors-threshold成立当且仅当$m^2 > \frac14 \beta^2$。设$\theta = \beta / (2m) < 1$。

固定$s \in \Sigma_2^{\mathbb{Z}}$。令$\epsilon_k = -1$当且仅当$s_k = 0$，令$\epsilon_k = 1$当且仅当$s_k = 1$。令$X_s$为所有实数序列$u$的集合，其中$\epsilon_k u_k \in [m, R]$对所有$k$成立，距离定义为$\lVert u - u' \rVert = \sup_k \lvert u_k - u'_k \rvert$。该集合是完备的。定义
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1}} . $$ {#eq:hors-contraction}
对于$u \in X_s$，根号下的数位于$a - \beta R = m^2$与$a + \beta R = R^2$之间，因此$T_s$把$X_s$映射到自身。由$\lvert \sqrt{A} - \sqrt{B} \rvert = \lvert A - B \rvert / (\sqrt{A} + \sqrt{B}) \le \lvert A - B \rvert / (2m)$可得$\lVert T_s(u) - T_s(u') \rVert \le \theta \lVert u - u' \rVert$。根据@thm:cmap-banach，$T_s$在$X_s$中恰好有一个不动点。

$T_s$在$X_s$中的不动点满足@eq:hors-henon-recurrence，因此它是$Q$中符号为$s$的轨道。反之，$Q$中符号为$s$的轨道由@eq:hors-floor可知位于$X_s$中，并且它是$T_s$的不动点。所以$h$是双射。$F(z)$的码是$z$的码平移所得，因此$h \circ F = \sigma \circ h$。每个$u_k$都是$z$的连续函数，且在$\Lambda_F$上不为零，因此每个$h(z)_k$是局部常数，且$h$连续。集合$\Lambda_F = \bigcap_k F^{-k}(Q)$闭且有界，因此是紧集，且$h$是同胚。

超双曲性用@prop:hors-cones来验证。导数为
$$ DF(u, w) = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix} , \qquad DF^{-1}(u, w) = \begin{pmatrix} 0 & 1 \\ 1/b & 2w/b \end{pmatrix} . $$
在$\Lambda_F$的每一点处，$\lvert u \rvert$和$\lvert w \rvert$都至少为$m$。若$\lvert v_2 \rvert \le \lvert v_1 \rvert$，则$DF\,v$的第一个坐标的模至少为$(2m - \lvert b \rvert) \lvert v_1 \rvert$，第二个坐标为$v_1$。若$\lvert v_1 \rvert \le \lvert v_2 \rvert$，则$DF^{-1} v$的第一个坐标为$v_2$，第二个坐标的模至少为$(2m - 1) \lvert v_2 \rvert / \lvert b \rvert$。两个因子都大于$1$，因为$2m > \beta$。因此（U）和（S）在$\mu = \min(2m - \lvert b \rvert, (2m - 1)/\lvert b \rvert) > 1$下成立。
:::

该定理及其阈值归功于 Devaney 和 Nitecki [@devaney1979]。当$a = 5$和$b = 0.3$时，阈值@eq:hors-threshold为$4.00198$，且$\theta = 0.61207$、$2m - \lvert b \rvert = 1.82395$、$(2m - 1)/\lvert b \rvert = 3.74648$。@fig:hors-cones展示了锥$C^u$及其在不动点$p_1 = (1.91329, 1.91329)$处的像。

::: figure fig:hors-cones {fig=n10-hors-cones panels=2 width=1.0}
$F$在$a = 5$、$b = 0.3$处的锥检验。(a) 正方形$Q$；包含$\Lambda_F$的带$m \le \lvert u \rvert \le R$；满足$F^8(z) = z$的$256$个点；以及不动点$p_0$和$p_1$。(b) 锥$C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$及其在$DF(p_1)$下的像，是一个绕不稳定直线$E^u$的细锥。
:::

## 计算马蹄映射

该证明就是一个算法。周期码给出周期序列，而$T_s$作用于$n$个数$u_0, \ldots, u_{n-1}$上，下标按模$n$读取。收缩以速率$\theta$收敛，再做几步牛顿法即可达到完全精度。

::: algorithm alg:hors-periodic (具有给定码的周期点)
1. 检查@eq:hors-threshold，并为$k = 0, \ldots, n - 1$设定$u_k = \epsilon_k R$。
2. 将$u$替换为@eq:hors-contraction的$T_s(u)$，下标按模$n$取，重复六十次。
3. 对$G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}$做三步牛顿法。其雅可比矩阵的对角元为$2 u_k$，位置$(k, k + 1)$处为$1$，位置$(k, k - 1)$处为$-b$。
4. 返回该轨道（其点为$(u_k, u_{k-1})$）以及最大的$\lvert G(u)_k \rvert$。

```go file=examples/N10/horseshoe/horseshoe.go region=periodic
u := make([]float64, n)
sign := func(k int) float64 {
    if w[k] == 0 {
        return -1
    }
    return 1
}
for k := range u {
    u[k] = sign(k) * Radius(a, b)
}
// the contraction T(u)_k = s_k sqrt(a - u_{k+1} + b u_{k-1})
for it := 0; it < 60; it++ {
    v := make([]float64, n)
    for k := range v {
        v[k] = sign(k) * math.Sqrt(a-u[(k+1)%n]+b*u[(k+n-1)%n])
    }
    u = v
}
// Newton's method on G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}
for it := 0; it < 3; it++ {
    du := newton(a, b, u)
    for k := range u {
        u[k] -= du[k]
    }
}
```
:::

当$a = 5$和$b = 0.3$时，码$0$和$1$给出不动点，其中$u = -2.61329$和$u = 1.91329$，它们是$u^2 + (1 - b) u - a = 0$的根。码$01$给出周期为$2$的轨道，其中$u_0 = -1.80232$和$u_1 = 2.50232$；$001$给出$(-2.65265, -1.22687, 2.69900)$。所有残差都小于$10^{-15}$。遍历全部$2^n$个码后，程序找到$2^n$个不同的点，每个都满足$F^n(z) = z$（对每个$n \le 12$），正如@prop:symb-two-sided所预测的。

第二个算法把$Q$切成小盒，并将每个盒子向前、向后追踪，从而在精度范围内求出$\Lambda_F$本身。

::: algorithm alg:hors-henon (保留下来的盒子)
1. 从盒子$Q$开始。
2. 用区间算术将盒子向前、向后各映射$n$次，其中将@eq:hors-henon-f中的每个运算替换为其在区间上的取值。若某个像不落在$Q$内，就舍去该盒子。
3. 将各像的第一个坐标的符号记为码$s_{-n} \ldots s_{n-1}$；若某个区间包含$0$，就在该处做标记。
4. 若盒子大于容差，就沿其较长的一边切成两半，并对每一半执行第2步。若码中有标记且盒子大于容差的六十四分之一，也照此处理。否则输出该盒子。

```go file=examples/N10/horseshoe/horseshoe.go region=boxes
var visit func(B Box)
visit = func(B Box) {
    c := make([]int, 2*n)
    for _, back := range []bool{false, true} {
        C := B
        for k := 0; k <= n; k++ {
            if k > 0 {
                C = image(a, b, C, back)
            }
            if !meets(C, r) {
                return
            }
            i := n + k
            if back {
                i = n - k
            }
            if i >= 0 && i < 2*n {
                c[i] = signOf(C.U)
            }
        }
    }
    side := math.Max(B.U.Hi-B.U.Lo, B.W.Hi-B.W.Lo)
    if side <= tol && (decided(c) || side <= tol/64) {
        out, codes = append(out, B), append(codes, c)
        return
    }
    if B.U.Hi-B.U.Lo >= B.W.Hi-B.W.Lo {
        mid := (B.U.Lo + B.U.Hi) / 2
        visit(Box{Interval{B.U.Lo, mid}, B.W})
        visit(Box{Interval{mid, B.U.Hi}, B.W})
    } else {
        mid := (B.W.Lo + B.W.Hi) / 2
        visit(Box{B.U, Interval{B.W.Lo, mid}})
        visit(Box{B.U, Interval{mid, B.W.Hi}})
    }
}
visit(Box{Interval{-r, r}, Interval{-r, r}})
```
:::

当$a = 5$、$b = 0.3$且容差为$0.01$时，程序对$n = 1$保留$74847$个盒子，带有$4$个长度为$2$的码。它对$n = 2$保留$6433$个盒子，涵盖全部$16$个码；对$n = 3$保留$1755$个盒子，涵盖全部$64$个码。没有盒子处于未定状态。程序采用最近舍入，因此这只是数值检验，而非证明；若改用向外舍入，就能成为证明。

## 持久性

::: theorem thm:hors-persistence (马蹄映射具有持续性)
设$a$满足@eq:hors-threshold，且设$\varphi \colon \mathbb{R}^2 \to \mathbb{R}$为$C^1$，在处处具有$\lvert \varphi \rvert \le \varepsilon$和$\lvert \partial_u \varphi \rvert + \lvert \partial_w \varphi \rvert \le \varepsilon$。设$G(u, w) = (a - u^2 + b w + \varphi(u, w), \ u)$。若$\varepsilon$足够小，则存在一个紧集$\Lambda_G$，使得$G$在该紧集上与一维双边移位按第一坐标的符号共轭。因此，$G$在$\Lambda_G$上与$F$在$\Lambda_F$上共轭。
:::

::: proof
设$R'^2 = a + \beta R' + \varepsilon$和$m'^2 = a - \beta R' - \varepsilon$。对于小的$\varepsilon$，我们仍然有$\varepsilon < \lvert b \rvert$和$\theta' = (\beta + \varepsilon)/(2m') < 1$，因为两者在$\varepsilon = 0$处成立。映射$G$是一一对应的：$G(u, w)$给出$u$，然后得到$b w + \varphi(u, w)$，它在$w$上严格单调，因为$\lvert \partial_w \varphi \rvert < \lvert b \rvert$。设$Q' = [-R', R']^2$和$\Lambda_G$为轨道始终留在$Q'$内的点的集合。重复证明@thm:hors-henon的步骤。
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1} + \varphi(u_k, u_{k-1})} . $$
根号下的数位于$[m'^2, R'^2]$，而$\varphi$的导数的界使其变化至多增加$\varepsilon \lVert u - u' \rVert$，因此$T_s$是压缩映射，压缩常数为$\theta'$。
:::

该证明还说明了新点在哪里。若$u$和$u'$分别是两个映射$T_s$的不动点，则$\lVert u - u' \rVert \le \lVert T'_s(u) - T_s(u) \rVert / (1 - \theta')$，当$\varepsilon$时它很小，因此共轭只把每个点移动一点点。

## $a = 1.4$处的吸引子

Hénon 选择了$a = 1.4$和$b = 0.3$，远低于阈值@eq:hors-threshold；当$b = 0.3$时，该阈值为$4.0020$[@henon1976]。他想要一个洛伦兹系统的庞加莱映射的简单模型（@eq:dep-lorenz）。@fig:hors-henon-attractor展示了他的发现。他给出一个四边形$Q$，$H$把它映射到自身，因此$H^n(Q)$是紧集的嵌套序列。由于$H$把面积乘以$0.3$，集合$A = \bigcap_n H^n(Q)$的面积为$0$，且从$Q$出发的每条轨道都趋近于$A$。放大后，$A$看起来像由曲线构成的康托尔集，这是马蹄映射中所见折叠的标志。

::: figure fig:hors-henon-attractor {fig=n10-hors-henon-attractor panels=2 width=1.0}
$a = 1.4$和$b = 0.3$处的 Hénon 映射。(a) Hénon 的四边形$Q$（虚线）、它的像$H(Q)$（阴影），以及由一条轨道的$300000$个点绘出的吸引子，轨道经过越多的地方颜色越深。(b) 放大后的盒子$[0.60, 0.66] \times [0.17, 0.195]$，由四百万个点绘出：曲线成组出现，每组有一、二或三条；@ex:hgr-henon的鞍型不动点$p = (0.6314, 0.1894)$位于其中一条曲线上。
:::

这些图片并不能证明$A$是混沌的。目前还不知道如何证明：在这些参数值下，轨道不会落到某个周期极长的周期轨道上，其周期之长是计算机无法发现的。第10章将借助李雅普诺夫指数再次讨论这个吸引子。

::: check chk:hors-henon
1. 在点$(x, y) = (1, 1)$处，对$a = 2$和$b = \frac12$检验$L \circ H = F \circ L$。
2. 对于$b = 0.3$，计算$\beta$、阈值@eq:hors-threshold，以及$a = 6$的$R$和$m$。
3. 为什么@thm:hors-henon的证明对$a = 4$和$b = 0.3$不成立？
:::
