---
title: 听鼓的面积
---

正方形$Q = (0, \pi)^2$的狄利克雷特征值是满足$j, k \ge 1$的数$j^2 + k^2$（@ex:qfrm-box）。计算那些小于$\lambda$的特征值，等价于计算四分之一圆盘内的格点个数，而该格点个数没有闭式表达。其平滑计数则有闭式表达。

::: example ex:trid-square-trace (正方形的热迹)
对于$0 < t \le 1$，
$$ \sum_{j, k \ge 1} e^{-t(j^2 + k^2)} = \frac{\pi}{4t} - \frac12 \sqrt{\frac{\pi}{t}} + \frac14 + r(t) , \qquad 0 < r(t) \le \frac{2\pi}{t} \, e^{-\pi^2/t} . $$ {#eq:trid-square-trace}
和是 $S(t)^2$ 加上 $S(t) = \sum_{j \ge 1} e^{-tj^2}$。在 @thm:psum-theta 的记号下，$2S(t) + 1 = \vartheta(t/\pi) = \sqrt{\pi/t} \, \vartheta(\pi/t)$，因此 $S(t) = a + \delta$ 等于 $a = \frac12 \sqrt{\pi/t} - \frac12$ 与 $\delta = \sqrt{\pi/t} \sum_{m \ge 1} e^{-\pi^2 m^2/t}$。然后 $a^2$ 得到三项，且 $r = \delta (2a + \delta)$。对于 $t \le 1$，在 $\delta$ 中的和至多为 $1.01 \, e^{-\pi^2/t}$，从而得到界。
:::

正方形的面积是$|Q| = \pi^2$，周长是$|\partial Q| = 4\pi$。因此，第一项是$|Q| / (4\pi t)$，第二项是$-|\partial Q| / (8\sqrt{\pi t})$，常数项$\frac14$来自四个角（@exr:trid-polygon）。所以，特征值决定了面积和周长。1966年，Kac 提出，平面区域的狄利克雷特征值能确定多少信息[@kac1966]。1992年，Gordon、Webb 和 Wolpert 发现了两个具有相同特征值的不同多边形[@gordonwebbwolpert1992]。

对于一般的开集$U$，在$|U| < \infty$的情形下没有公式，但第一项仍然存在（@sec:trid-heat-trace），这已足以得到韦伊定律（@sec:trid-weyl）。第2至4节构建迹理想，第5节利用它们来计算束缚态。

::: check chk:trid-opening
1. 在 $t = 0.1$ 处求 @eq:trid-square-trace 的三项值。
2. 边长为$a$的正方形具有特征值$(\pi/a)^2 (j^2 + k^2)$。求出其三项，并验证常数与$a$无关。
:::
