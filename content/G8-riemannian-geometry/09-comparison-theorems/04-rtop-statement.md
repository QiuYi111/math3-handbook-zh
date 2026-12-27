---
title: 托普诺戈夫定理
---

## 两种形式

::: theorem thm:rtop-toponogov (托普诺戈夫)
设$M$为一个维数为$n \ge 2$、具有$K \ge k$的完备连通黎曼流形。下述所有测地线均为单位速度。

1. *铰链。* 设$\gamma \colon [0, a] \to M$是从$q$到$p$的最短测地线，$c \colon [0, b] \to M$是从$q$出发的任意测地线，且$b \le D_k$。设$\alpha$是$\gamma'(0)$与$c'(0)$之间的夹角。则
$$ d(p, c(b)) \le \operatorname{side}_k(a, b, \alpha) . $$ {#eq:rtop-toponogov}
2. *三角形。* 用三条最短测地线连接$M$中三个不同的点，其周长小于$2D_k$。则在$M_k^2$中存在边长相同的三角形，且$M$中三角形的每个角不小于$M_k^2$中三角形在相应位置的角。
:::

这就是**托普诺戈夫定理**（@fig:rtop-toponogov）。若$k \le 0$，则$D_k = \infty$，条件$b \le D_k$和周长条件都自动满足。在第1部分中，由@thm:svar-bonnet-myers得$a \le D_k$，所以$\operatorname{side}_k(a, b, \alpha)$有定义。

在第二部分中，三角形$M_k^2$存在：每条边最多等于其他两条边之和，因此每条边至多为周长的一半，且小于$D_k$。然后由@prop:rtop-cosines可得角度。

::: lemma lem:rtop-equivalent (两种形式是等价的)
设 $0 < a, b < D_k$，且设 $d > 0$满足 $|a - b| \le d \le a + b$ 和 $a + b + d < 2D_k$。则对 $\alpha \in [0, \pi]$
$$ d \le \operatorname{side}_k(a, b, \alpha) \quad \Longleftrightarrow \quad \alpha \ge \angle_k(a, b, d) . $$ {#eq:rtop-equivalent}
:::

证明是 @exr:rtop-equivalent。假设第一部分成立。取三角形的两条边，其长度为 $a$ 和 $b$，夹角为 $\alpha$，设第三边的长度为 $d$。由第一部分得 $d \le \operatorname{side}_k(a, b, \alpha)$，因此 $\alpha \ge \angle_k(a, b, d)$。这证明了第二部分。所以，在下一节中只需证明第一部分。

## 假设的作用是什么

*一条边最短。* 另一边可以是任意测地线，也可以不是最短的。但如果两边都不是最短的，定理就不成立。在半径为$\frac23$的球面上有$K = \frac94 \ge 1$。从一点出发、长度均为$\pi$且夹角为直角的两条测地线，其端点距离为$\frac{\pi}{3}$。按$k = 1$的模型计算得到$0$（@exr:rtop-long-sides）。

*另一边的长度。* 当$k = 1$且$b = 2\pi$时，模型中的边$c$闭合，而$S^2$中的端点距离为$a$。在半径为$\frac23$的球面上，点$c(2\pi)$在$-q$处。它到$p$的距离为$\frac{2\pi}{3} - a$，大于$a < \frac{\pi}{3}$中的$a$。

*周长。* 当$K \ge k > 0$时，各边都是最短测地线的三角形，其周长总不超过$2D_k$。@exr:rtop-perimeter用下一节的方法说明了这一点。若周长为$2D_k$且各边都短于$D_k$，则模型中的三角形是一个大圆，它的所有角都是$\pi$。

*维数。* 当$n = 1$时没有平面，$K \ge k$什么也没说。长度为$10$的圆，其最短测地线的长度为$5 > \pi$。

*完备性。* 证明需要从$p$到$c$中所有点的最短测地线。

## 例

::: example ex:rtop-paraboloid-hinge (抛物面上的铰链)
取抛物面$z = \frac12(x^2 + y^2)$，取其最低点$q$，再取两边为$1$、$1$、夹角为$60°$的铰链。这两条边是子午线，都是最短的。曲率在$q$处为$1$，且处处为正。于是由$k = 0$得$d \le 1$。程序（@sec:rtop-computing）求得$d = 0.910548$。这也大于$0.86851$，即曲率为$1$时的值。
:::

::: figure fig:rtop-toponogov {fig=g8-rtop-toponogov width=1.0}
(a) 在$K \ge 0.30864$的旋转椭球面上取一个各边都是最短测地线的三角形，其半轴为$1$、$1.2$、$1.5$。两条边长为$1$，第三条为$0.92143$。三个角为$60°$、$69.60°$和$68.15°$。(b) 在$k = 0.30864$的模型平面中取边长相同的三角形，即半径为$1.8$的球面上的三角形。它的角更小：$57.37°$、$65.07°$和$65.07°$。
:::

::: example ex:rtop-cpn (某些方向上的相等)
在$\mathbb{C}P^n$中，当$n \ge 2$时有$K \ge 1$。取两条长为$a < \frac{\pi}{2}$的测地线$[\cos t \, z + \sin t \, w]$和$[\cos t \, z + \sin t \, w']$，其单位向量为$z$、$w$、$w'$，它们在$z$处都沿$w$和$w'$水平，而$w' \perp w$表示实内积。两端的距离为$\arccos |\cos^2 a + \sin^2 a \, \langle w, w' \rangle_{\mathbb{C}}|$（@ex:rgeo-cpn）。若$\langle w, w' \rangle_{\mathbb{C}} = 0$，则距离为$\arccos(\cos^2 a) = \operatorname{side}_1(a, a, \frac{\pi}{2})$，即取到等号。若$w' = iw$，则距离为$\arccos \sqrt{\cos^4 a + \sin^4 a}$，更小。这是$\operatorname{side}_4(a, a, \frac{\pi}{2})$：该铰链位于一个$\mathbb{C}P^1$中，即半径为$\frac12$的球面上。
:::

::: check chk:rtop-statement
1. 设$K \ge 0$，设$\gamma$是一条长度为$3$的最短测地线，$c$是一条长度为$4$的测地线，且夹角为直角。最大可能的端点距离是多少？
2. 一个最短边长为$1$的三角形位于一个具有$K \ge 1$的流形上。你知道它的角度吗？
3. 这个定理对$K \le k$有什么说法吗？
:::
