---
title: 答案与解法
---

## 自我检测

::: answer chk:osm-ivp
1. 以$y_1 = u$、$y_2 = u'$、$y_3 = u''$：$y_1' = y_2$、$y_2' = y_3$、$y_3' = -y_1 y_3$，以及$y(0) = (0, 0, 1)$。
2. $f(y) = (y_2, -\sin y_1)$，和$\lvert \sin y_1 - \sin z_1 \rvert \le \lvert y_1 - z_1 \rvert$，所以$\lvert f(y) - f(z) \rvert_\infty \le \lvert y - z \rvert_\infty$，和$L = 1$。
3. @eq:osm-growth 至多为 $e^{10} \cdot 10^{-8} \approx 2.2 \cdot 10^{-4}$。
:::

::: answer chk:osm-one-step
1. $\Phi(t, y; h) = f(t + \frac{1}{2} h, y + \frac{1}{2} h f(t, y))$趋近于$f(t, y)$当$h \to 0$趋于时，因为$f$是连续的。
2. 错误与$C h^{3}$有关，因此减少到约$1.25 \cdot 10^{-5}$，为原来的八分之一。
3. 由@lem:osm-discrete-gronwall与$h \Lambda = 0.01$得：$a_{100} \le 10^{-6} (e - 1)/0.01 \approx 1.7 \cdot 10^{-4}$。
:::

::: answer chk:osm-taylor
1. $f^{[1]} = f_t + f_y f = 1 - (t - y) = 1 + y - t$，所以 $y_{n + 1} = y_n + h (t_n - y_n) + \frac{1}{2} h^{2} (1 + y_n - t_n)$。
2. 对于$f = y$每一个$f^{[k]}$等于$y$，所以$\Phi = (1 + \frac{1}{2} h + \dots + h^{p - 1}/p!) \, y$，而$y_{n + 1} = y_n + h \Phi$得出该结论。
3. $3 a_3 = 2 a_0 a_2 + a_1^{2} = 2 a_0^{4} + a_0^{4}$，所以 $a_3 = a_0^{4}$，和 $f^{[2]}/3! = 6 y^{4}/6 = y^{4}$。
:::

::: answer chk:osm-runge-kutta
1. $c = (0, \frac{1}{2})$，$a_{21} = \frac{1}{2}$，$b = (0, 1)$：$\sum b_i = 1$和$\sum b_i c_i = \frac{1}{2}$。
2. 不对，这是欧拉法，因为$k_2$得到权重为0，且$\sum b_i c_i = 0 \ne \frac{1}{2}$。
3. $\log_2 (4.1 \cdot 10^{-6} / 2.6 \cdot 10^{-7}) = \log_2 15.8 \approx 3.98$，所以是四阶。
:::

::: answer chk:osm-step-control
1. 由@eq:osm-half-steps与$p = 4$得：约$3 \cdot 10^{-8} / 15 = 2 \cdot 10^{-9}$。
2. 被拒绝，因为$\mathrm{err} > 1$。然后$0.9 \cdot 32^{-1/5} = 0.9 \cdot 0.5 = 0.45$，位于$0.2$和$5$之间，所以$h_{\mathrm{new}} = 0.45 h$。
3. 最后阶段的值是新的$y_{n + 1}$，所以$k_7$是下一步的$k_1$，且一个被接受的步长仅需6次新计算。
:::

::: answer chk:osm-implicit
1. 隐式欧拉法：$y_1 = 1 - 0.5 y_1$，所以$y_1 = \frac{2}{3} = 0.667$。梯形法：$y_1 = 1 - 0.25 (1 + y_1)$，所以$y_1 = 0.75/1.25 = 0.6$。解具有$e^{-0.5} = 0.607$，所以误差为$0.060$和$0.0065$。
2. 迭代 $z \mapsto y_n - 1000 h z$ 收敛当且仅当 $1000 h < 1$，即 $h < 10^{-3}$。
3. $G(z) = (I - hA) z - y_n$是仿射的。牛顿法用$G$的线性化代替它，而此处线性化就是$G$本身，因此$z^{(1)} = (I - hA)^{-1} y_n$是精确解。
:::

::: answer chk:osm-long-time
1. $(1 + 10^{-4})^{1000} = e^{0.09995} \approx 1.105$约增加$10.5$个百分点。
2. $R(z) = 1/(1 - z)$和$\lvert R(-ih) \rvert = 1/\sqrt{1 + h^{2}} < 1$，因此能量衰减。
3. $p_1 = -h$ 和 $q_1 = 1 - h^{2}$，所以 $p_1^{2} + q_1^{2} = 1 - h^{2} + h^{4} \ne 1$ 对于 $0 < h < 1$。
:::

## 练习题

::: solution exr:osm-by-hand
1. $y_1 = 1 + 0.5 (0 - 1) = 0.5$和$y_2 = 0.5 + 0.5 (0.5 - 0.5) = 0.5$。解具有$y(1) = 2/e = 0.7358$，因此误差为$0.236$。
2. $k_1 = f(0, 1) = -1$、$k_2 = f(0.5, 0.5) = 0$、$k_3 = f(0.5, 1) = -0.5$和$k_4 = f(1, 0.5) = 0.5$。所以$y_1 = 1 + (-1 + 0 - 1 + 0.5)/6 = 0.75$，误差为$0.0142$，约为欧拉法的1/17，计算次数为欧拉法的两倍。
:::

::: solution exr:osm-heun-tableau
1. $c = (0, 1)$, $a_{21} = 1$, $b = (\frac{1}{2}, \frac{1}{2})$。然后 $\sum b_i = 1$ 和 $\sum b_i c_i = \frac{1}{2}$。条件 $\sum b_i c_i^{2} = \frac{1}{3}$ 不成立，因为和为 $\frac{1}{2}$；另外 $\sum b_i a_{ij} c_j = 0 \ne \frac{1}{6}$。
2. 设 $k_2(y) = f(t + h, y + h f(t, y))$。则 $\lvert k_2(y) - k_2(z) \rvert \le L (\lvert y - z \rvert + h L \lvert y - z \rvert)$。因此 $\lvert \Phi(y) - \Phi(z) \rvert \le \frac{1}{2} (L + L + h L^{2}) \lvert y - z \rvert = L (1 + \frac{1}{2} h L) \lvert y - z \rvert$。
:::

::: solution exr:osm-midpoint-lte
1. 一步得到$y_{n + 1} = (1 + h\lambda + \frac{1}{2} h^{2} \lambda^{2}) \, y_n$，因此$\tau_{n + 1} = (e^{h\lambda} - 1 - h\lambda - \frac{1}{2} h^{2} \lambda^{2}) \, y(t_n) = (\frac{1}{6} h^{3} \lambda^{3} + O(h^{4})) \, y(t_n)$。
2. 这一步加上$h \cdot 3 (\frac{1}{2} h)^{2} = \frac{3}{4} h^{3}$，解加上$h^{3}$，所以得到$\tau_{n + 1} = \frac{1}{4} h^{3}$。

两个错误都是$O(h^{3})$而非$O(h^{4})$，因为恰好为二阶的要求。
:::

::: solution exr:osm-pendulum-system
由$y_1 = u$和$y_2 = u'$得：$y_1' = y_2$，$y_2' = -\sin y_1$，$y(0) = (1, 0)$。利普希茨常数是@sec:osm-ivp中检查2的结果。沿一条解，$E' = y_2 y_2' + \sin y_1 \, y_1' = -y_2 \sin y_1 + y_2 \sin y_1 = 0$。
:::

::: solution exr:osm-two-stage-order
$\sum b_i = 1$和$\sum b_i c_i = \frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$，所以阶至少为2。在阶为3的条件中，$\sum b_i c_i^{2} = \frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$成立，但$\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$不成立。因此阶为2。在$y' = y$、$k_1 = y_n$、$k_2 = (1 + \frac{2}{3} h) y_n$和$y_{n + 1} = (1 + h + \frac{1}{2} h^{2}) y_n$上，遗漏了$e^{h}$中的项$\frac{1}{6} h^{3}$。
:::

::: solution exr:osm-two-stage-family
以$c_2 = a_{21} = \alpha$为条件，要求满足$b_1 + b_2 = 1$和$b_2 \alpha = \frac{1}{2}$。因此得到$\alpha \ne 0$、$b_2 = 1/(2\alpha)$和$b_1 = 1 - 1/(2\alpha)$。对于$\alpha = 1$，得到欧嫩法；对于$\alpha = \frac{1}{2}$，得到中点法。没有成员具有三阶精度，因为$\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$，由于$c_1 = 0$。
:::

::: solution exr:osm-taylor-two
1. $f^{[1]} = f_t + f_y f = 1 + 2 y (t + y^{2})$，所以 $y_{n + 1} = y_n + h (t_n + y_n^{2}) + \frac{1}{2} h^{2} \big( 1 + 2 y_n (t_n + y_n^{2}) \big)$。
2. 由$(0, 0)$得：$y_1 = 0 + 0 + 0.005 \cdot 1 = 0.005$。
3. $y(0.1) = 0.005 + 5 \cdot 10^{-7} + \dots$，因此局部误差约为$5 \cdot 10^{-7}$，远小于$h^{3} = 10^{-3}$。该误差界包含因子$y'''(\xi)/6$，此处$y''' = 2 y'^{2} + 2 y y''$在$t = 0$处为$0$，而在$[0, 0.1]$上较小。
:::

::: solution exr:osm-implicit-newton
1. $z = 1 - 0.1 z^{2}$，所以 $0.1 z^{2} + z - 1 = 0$ 和 $z = (\sqrt{1.4} - 1)/0.2 = 0.9160798$。
2. 由$G(z) = z - 1 + 0.1 z^{2}$和$G'(z) = 1 + 0.2 z$：$z^{(1)} = 1 - 0.1/1.2 = 0.9166667$，以及$G(z^{(1)}) = 6.94 \cdot 10^{-4}$，得$z^{(2)} = 0.9166667 - 6.94 \cdot 10^{-4}/1.18333 = 0.9160798$。误差从$5.9 \cdot 10^{-4}$降至低于$10^{-7}$，呈二次收敛速率。解具有$y(0.1) = 0.9090909$，因此该方法的局部误差$7.0 \cdot 10^{-3}$远大于牛顿迭代的误差。
3. $\Phi(y) = f(t + h, y + h \Phi(y))$，所以 $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert + h L \lvert \Phi(y) - \Phi(z) \rvert$，和 $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert / (1 - hL)$。
:::

::: solution exr:osm-discrete-gronwall
由归纳法。对于$n = 0$，该命题为$a_0 \le a_0$。若它对$n$成立，则结合$1 + h_n \Lambda \le e^{h_n \Lambda}$
$$ a_{n + 1} \le e^{h_n \Lambda} e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j < n} \delta_j \Big) + \delta_n \le e^{\Lambda (t_{n + 1} - t_0)} \Big( a_0 + \sum_{j \le n} \delta_j \Big) , $$
因为$e^{\Lambda (t_{n + 1} - t_0)} \ge 1$。对于固定的步长和$\delta_j = C h^{p + 1}$，该和为$n C h^{p + 1} = (t_n - t_0) C h^{p}$，所以$a_n \le e^{\Lambda (t_n - t_0)} (a_0 + (t_n - t_0) C h^{p})$。这与$h^{p}$是同一阶。常数略逊于@eq:osm-gronwall中的情况，因为$(e^{x} - 1)/x \le e^{x}$。
:::

::: solution exr:osm-half-steps
写出$C = C(t_n)$。一步得到$y(t_n + h) - y_h = C h^{p + 1} + O(h^{p + 2})$。两个半步产生两个局部误差$C (h/2)^{p + 1} + O(h^{p + 2})$。第一个局部误差传到第二个半步，被改变一个因子$1 + O(h)$，并且$C(t_n + h/2) = C + O(h)$。所以$y(t_n + h) - w = 2 C (h/2)^{p + 1} + O(h^{p + 2})$。相减得$w - y_h = C h^{p + 1} (1 - 2^{-p}) + O(h^{p + 2})$。因此$y(t_n + h) - w = 2^{-p} C h^{p + 1} + O(h^{p + 2}) = (w - y_h)/(2^{p} - 1) + O(h^{p + 2})$，即@eq:osm-half-steps，这也表明$w + (w - y_h)/(2^{p} - 1)$的局部误差是$O(h^{p + 2})$。
:::

::: solution exr:osm-arenstorf-work
在Linux服务器上运行该软件包得到这些数据。

1. 兰兰用$20{,}000$步（$80{,}000$次函数求值）只能将轨道逼近到$0.46$，用$40{,}000$步（$160{,}000$次函数求值）可逼近到$0.023$。误差比$20$接近$2^{4} = 16$。对于$10^{-6}$，误差必须再减少$23{,}000 \approx 12.3^{4}$，因此需要约$490{,}000$步，或$2 \cdot 10^{6}$次函数求值。
2. `DoPri`搭配$\mathrm{tol} = 10^{-8}$需要$2{,}113$次评估以计算误差$1.5 \cdot 10^{-4}$；搭配$10^{-10}$，需$4{,}771$次评估用于$3.3 \cdot 10^{-6}$；搭配$10^{-11}$，需$7{,}561$次评估用于$3.6 \cdot 10^{-7}$。
3. 对于六位数字，自适应步长需要约$7{,}600$次计算，而固定步长的RK4方法需要约$2 \cdot 10^{6}$次，大约多出260倍。固定步长必须足够小，以确保在月球附近的所有路径中都能满足要求。此外，全局误差约为容差的30,000倍，正如@pit:osm-tolerance所警告的：在月球附近，轨道对微小变化极为敏感。
:::

::: hint exr:osm-order-three
顺序为3的四个条件，结合$c = (0, \frac{1}{2}, 1)$可由$\sum b_i c_i^{k}$上的三个条件得到$b = (\frac{1}{6}, \frac{2}{3}, \frac{1}{6})$，然后$b_3 a_{32} c_2 = \frac{1}{6}$得出$a_{32} = 2$，再由$c_3 = a_{31} + a_{32}$得到$a_{31} = -1$。该方法是唯一的。对于$f$与$y$相互独立的情况，权重$\frac{1}{6}, \frac{2}{3}, \frac{1}{6}$在$0, \frac{1}{2}, 1$处采用辛普森法则。
:::

::: hint exr:osm-stage-barrier
在$y' = y$上，对$i$进行归纳，证明$k_i = P_i(h) y_n$成立，其中$P_i$是次数不超过$i - 1$的多项式。然后$y_{n + 1} = P(h) y_n$满足$\deg P \le s$，且$e^{h} - P(h)$中含有项$h^{s + 1}/(s + 1)!$，该项$P$无法抵消。对于阶数$s$的多项式，它必须与$e^{h}$在$h^{s}$处一致。
:::

::: hint exr:osm-trapezoid-energy
写步骤为$y_{n + 1} - y_n = \frac{1}{2} h A (y_n + y_{n + 1})$，左乘以$(y_n + y_{n + 1})^{\mathsf T}$（在第2部分中左乘以$(y_n + y_{n + 1})^{\mathsf T} S$）。第3部分使用$\lvert R(-ih) \rvert$从@sec:osm-long-time得到。
:::

::: hint exr:osm-step-formula
用$C = \mathrm{err}/h^{q + 1}$解$C h_{\mathrm{new}}^{q + 1} = 1$。在精确模型下，下一个$\mathrm{err}$是$0.9^{q + 1}$，这是$0.59$对于$q = 4$。用$\mathrm{err}/h \approx C h^{q}$后，指数变为$1/q$。
:::

::: hint exr:osm-rooted-trees
一棵树的权重是其所有顶点标签的总和。根节点携带$b_i$，每条从顶点$j$指向顶点$k$的边携带$a_{jk}$。对一个叶节点的标签求和会得到因子$c_j$。参见[@butcher1963]和[@hairer1993, 第II.2节]。有9棵5个顶点的树。
:::

::: hint exr:osm-dormand-prince
在计算机代数系统或Python中使用分数。论文@dormand1980列出了$b$满足的五阶额外条件，并解释了为何这些系数能最小化五阶方法的误差。
:::
