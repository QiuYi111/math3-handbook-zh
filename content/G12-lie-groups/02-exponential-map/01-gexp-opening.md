---
title: 两个旋转的乘积
---

对向量$\mathbf{a} \in \mathbb{R}^3$，令$\hat{\mathbf{a}} \in \mathfrak{so}(3)$为$\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$的矩阵。由罗德里格公式（@prop:lgp-rodrigues），$\exp \hat{\mathbf{a}}$是绕轴$\mathbf{a}$转角$|\mathbf{a}|$的转动。称$\mathbf{a}$为该转动的旋转向量。转角小于$\pi$的转动恰好有一个长度小于$\pi$的旋转向量。

取$\mathbf{a} = (\frac{\pi}{2}, 0, 0)$和$\mathbf{b} = (0, \frac{\pi}{2}, 0)$。乘积$\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$先绕$y$轴转动，再绕$x$轴转动。第一次转动把$\mathbf{e}_1$送到$-\mathbf{e}_3$，第二次把$-\mathbf{e}_3$送到$\mathbf{e}_2$。同时$\mathbf{e}_2$变为$\mathbf{e}_3$，$\mathbf{e}_3$变为$\mathbf{e}_1$。这就是绕$(1, 1, 1)$转角$120^\circ$的转动。其旋转向量$\mathbf{c} = \frac{2\pi}{3\sqrt{3}} (1, 1, 1)$是$(1.2092, 1.2092, 1.2092)$。和$\mathbf{a} + \mathbf{b} = (1.5708, 1.5708, 0)$的长度为$\pi/\sqrt{2}$，即转角$127.28^\circ$。交换转动顺序会改变$\mathbf{c}$第三个坐标的符号，而和完全看不出顺序。

## 单位四元数给出向量

旋转有闭式公式。单位四元数$q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$表示绕单位向量$\mathbf{n}$转角$\theta$的转动，且乘积对应乘积（@thm:lgp-su2-so3）。对于$\mathbf{a} = (\alpha, 0, 0)$和$\mathbf{b} = (0, \beta, 0)$，其乘积为
$$ \big( \cos\tfrac{\alpha}{2} + i \sin\tfrac{\alpha}{2} \big) \big( \cos\tfrac{\beta}{2} + j \sin\tfrac{\beta}{2} \big) = \cos\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + i \sin\tfrac{\alpha}{2} \cos\tfrac{\beta}{2} + j \cos\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} + k \sin\tfrac{\alpha}{2} \sin\tfrac{\beta}{2} . $$ {#eq:gexp-quaternion}
所以，乘积的角度$\theta$满足$\cos\frac{\theta}{2} = \cos\frac{\alpha}{2} \cos\frac{\beta}{2}$，轴是另外三项的方向。转两次$90^\circ$得到$\cos\frac{\theta}{2} = \frac{1}{2}$，也就是又得到$\theta = 120^\circ$。

::: example ex:gexp-small-turns (两次较小的旋转)
设$\mathbf{a} = (0.3, 0, 0)$，$\mathbf{b} = (0, 0.4, 0)$。由@eq:gexp-quaternion可知，该乘积的旋转向量为
$$ \mathbf{c} = (0.29598, 0.39698, 0.06000) . $$
和$(0.3, 0.4, 0)$相差$0.0602$。误差的主要部分是第三个坐标$0.06000$，它是$\mathbf{a} \times \mathbf{b} = (0, 0, 0.12)$的一半。由@prop:lgp-so3-cross可知，叉积是$\mathfrak{so}(3)$中的括号。和$\mathbf{a} + \mathbf{b} + \frac{1}{2} \, \mathbf{a} \times \mathbf{b}$与$\mathbf{c}$只相差$0.00503$。
:::

其余误差也是由括号构成的。两个含三个因子的括号分别是$\frac{1}{12} \, \mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = (0, -0.003, 0)$和$\frac{1}{12} \, \mathbf{b} \times (\mathbf{b} \times \mathbf{a}) = (-0.004, 0, 0)$。加上这两项后，和为$(0.296, 0.397, 0.06)$，误差为$0.0000307$。四元数对应旋转，但每个李代数中都有括号运算。因此，对一个李代数$\mathfrak{g}$对应的李群$G$，我们提出三个问题。

1. 对于哪些$X$和$Y$成立$\exp X \exp Y = \exp(X + Y)$？这说明了阿贝尔群的什么性质？
2. 当$X$远离$0$时，$\exp X$如何变化？G4只求出了$X = 0$处的导数。
3. 是否存在只用$\mathfrak{g}$中括号表示的$\log(\exp X \exp Y)$公式？如果存在，李代数就能知道群在$e$附近的全部乘积。

::: check chk:gexp-opening
1. 先绕$x$轴旋转$90^\circ$，再绕$y$轴旋转$90^\circ$。$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$会到达何处？旋转轴是什么？
2. 连续绕$x$轴和$y$轴各转$180^\circ$。利用@eq:gexp-quaternion求出乘积的角度和轴。
3. 对于哪些向量 $\mathbf{b}$，当取小向量 $\mathbf{a} \ne \mathbf{0}$ 时，$\exp\hat{\mathbf{a}}$ 和 $\exp\hat{\mathbf{b}}$ 会得到 $\exp(\hat{\mathbf{a}} + \hat{\mathbf{b}})$？根据上述公式猜测。
:::
