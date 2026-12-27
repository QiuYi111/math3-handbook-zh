---
title: 克伦肖-柯蒂斯求积法
---

高斯公式具有最高阶数，但其节点必须计算，且$n$和$2n$节点的规则没有共享值。第四章表明，在切比雪夫点$x_j = \cos(j\pi/n)$上的插值接近最佳逼近，第五章利用一个FFT计算了插值的切比雪夫系数。对这个插值进行积分，可得到具有显式节点、正权重且算法快速的求积公式。对于大多数被积函数，其精度大约与高斯公式相当。

## 规则

每一个切比雪夫多项式都有一个简单的积分。与$x = \cos \theta$一起，
$$ \int_{-1}^{1} T_k(x) \, dx = \int_0^{\pi} \cos k\theta \, \sin \theta \, d\theta = \begin{cases} \dfrac{2}{1 - k^{2}} , & k \text{ even} , \\ 0 , & k \text{ odd} , \end{cases} $$ {#eq:qdr-chebyshev-moments}
因为$2 \cos k\theta \sin \theta = \sin(k + 1)\theta - \sin(k - 1)\theta$和$\int_0^{\pi} \sin m\theta \, d\theta = (1 - (-1)^{m})/m$可知$m \ne 0$。情形$k = 1$是直接的。

::: definition def:qdr-clenshaw-curtis (兰兰-库尔特规则)
设$n \ge 1$，令$p_n = \sum_{k = 0}^{n} c_k T_k$为$f$在@def:itp-chebyshev-points的$n + 1$个切比雪夫点$x_j = \cos(j\pi/n)$上的插值多项式。克伦肖-柯蒂斯规则为
$$ Q^{\mathrm{CC}}_{n}(f) = \int_{-1}^{1} p_n(x) \, dx = \sum_{\substack{k = 0 \\ k \text{ even}}}^{n} \frac{2 \, c_k}{1 - k^{2}} . $$
**克伦肖-柯蒂斯求积法**是用这些规则作积分，在其他区间上使用时先作线性变量替换。
:::

::: lean def:qdr-clenshaw-curtis
:::

系数$c_k$来自长度为$2n$的一个FFT，通过@prop:tgi-chebyshev-dct得到，因此该规则除$f$的$n + 1$个值外，还需$O(n \log n)$次运算。函数`ClenshawCurtis`调用第五章的`ChebCoeffsFFT`，并加上偶数项。该规则具有$n + 1$个节点，因此精确度至少为$n$，且对偶$n$具有$n + 1$的对称性。

## 权重

权重通过将@eq:bap-coeff-sum代入定义式得到。

::: proposition prop:qdr-clenshaw-curtis-weights (克伦肖-柯蒂斯权重) {lean="none: the proof is long: sums of cosines from the Chebyshev series of the interpolant"}
设$n$为偶数。克伦肖-柯蒂斯规则为$\sum_{j = 0}^{n} w_j f(x_j)$，其中
$$ w_j = \frac{\gamma_j}{n} \Bigl( 1 - \sum_{k = 1}^{n/2} \frac{b_k}{4k^{2} - 1} \cos \frac{2kj\pi}{n} \Bigr) , $$ {#eq:qdr-cc-weights}
其中$\gamma_0 = \gamma_n = 1$，否则$\gamma_j = 2$；并且当$k < n/2$时以及当$b_{n/2} = 1$时，$b_k = 2$。所有权重均为正。
:::

::: proof
由@eq:bap-coeff-sum得$c_k = \frac{2}{n} \sum''_{j} f(x_j) \cos(jk\pi/n)$，其中双撇号表示把$j = 0$和$j = n$两项各取一半，而$c_0$和$c_n$两项再取一半。将其代入定义式，收集$f(x_j)$的系数。项$k = 0$给出$\frac{2}{n} \cdot \frac{1}{2} \cdot 2 = \frac{2}{n}$。对偶数$k = 2m$且$0 < 2m < n$的情形，给出$\frac{2}{n} \cos(2mj\pi/n) \cdot \frac{2}{1 - 4m^{2}}$；$k = n$则给出它的一半。提出$\frac{2}{n}$，并对$j = 0$和$j = n$的情形分别乘上因子$\frac{1}{2}$，便得到@eq:qdr-cc-weights。为证权重为正，注意到$\frac{1}{4k^{2} - 1} = \frac{1}{2} \bigl( \frac{1}{2k - 1} - \frac{1}{2k + 1} \bigr)$，所以由裂项相消得$\sum_{k \ge 1} \frac{2}{4k^{2} - 1} = 1$。由于$b_{n/2} = 1 < 2$，和$\sum_{k} b_k/(4k^{2} - 1)$小于 1，所以对每个$j$，括号内的式子都为正。
:::

对于$n = 4$，权重为$\frac{1}{15}, \frac{8}{15}, \frac{4}{5}, \frac{8}{15}, \frac{1}{15}$。余弦变换在$O(n \log n)$次操作中计算所有权重。

```go file=examples/C1/quad/quad.go region=clenshaw-curtis
w := make([]float64, n+1)
for j := 0; j <= n; j++ {
    s := 1.0 // the term k = 0
    for k := 1; k <= n/2; k++ {
        b := 2.0
        if 2*k == n {
            b = 1 // the last term is halved
        }
        s -= b / float64(4*k*k-1) * math.Cos(float64(2*k*j)*math.Pi/float64(n))
    }
    w[j] = 2 * s / float64(n)
}
w[0] /= 2
w[n] /= 2
return w
```

Go测试检查权重为正且总和为2。切比雪夫点$n$包含在$2n$的点中，因此加倍$n$会复用所有旧值，从而获得免费的误差估计。

## 高斯与克伦肖-柯蒂斯的比较

用$f$的$N$个值时，高斯规则的精确度次数为$2N - 1$，而克伦肖-柯蒂斯规则约为$N$。人们预计高斯规则所需的函数值个数只有一半。@fig:qdr-gauss-vs-cc给出了三个函数的比较。

::: figure fig:qdr-gauss-vs-cc {fig=c1-qdr-gauss-vs-cc width=0.95}
在$[-1, 1]$上，高斯-勒让德规则（黑点）与克伦肖-柯蒂斯规则（空心圆）的误差随$f$的取值个数$N$的变化，$N = 3, 5, \dots, 65$。（a）$f = e^{x}$：高斯规则在$N = 7$处、克伦肖-柯蒂斯规则在$N = 13$处达到舍入误差水平。（b）$f = 1/(1 + 16x^{2})$：两种误差一直到约$10^{-10}$都相差不多，在$N = 65$处分别为$1.3 \cdot 10^{-14}$和$9.5 \cdot 10^{-13}$。（c）$f = \lvert x \rvert^{3}$：两种误差都按$N^{-4}$下降，在$N = 65$处分别为$8.8 \cdot 10^{-8}$和$9.7 \cdot 10^{-8}$。
:::

只有对整函数$e^{x}$，因子 2 才看得出来。下面的 Go 示例用$n$个高斯节点和$n + 1$个切比雪夫点，打印第二个函数的比较结果：

```text
4   1.5e-01  2.6e-01
8   2.3e-02  3.1e-02
16  4.4e-04  5.8e-04
32  1.6e-07  2.3e-07
```

Trefethen 解释过这一点 [@trefethen2008]。克伦肖-柯蒂斯规则的精确度次数只到$n + 1$，但它对$T_k$在$n < k < 2n$上的积分几乎正确。在点$x_j$处，$T_k$与$T_{2n - k}$取相同的值，这就是第五章所说的混叠，于是该规则返回$\int T_{2n - k} = 2/(1 - (2n - k)^{2})$而不是$2/(1 - k^{2})$。这两个数相差很大只在$k$接近$2n$时发生，而这时光滑函数中$T_k$的系数本来就已经小到与高斯的误差相当。所以该规则在$f = \sum a_k T_k$上的误差约为$\sum_{k > n} \lvert a_k \rvert$，再乘上一些小因子。对于在$E_\rho$内解析的函数，系数按$\rho^{-k}$下降，克伦肖-柯蒂斯的误差为$O(\rho^{-n})$，而高斯为$O(\rho^{-2n})$。Trefethen 还指出，克伦肖-柯蒂斯的误差起初大致按高斯的速率$\rho^{-2n}$下降，直到误差已经很小才转为较慢的速率；在（b）图中，这种转变出现在接近$10^{-10}$处。对于$k$阶导数有界的函数，两种误差都是$O(n^{-k})$，且常数相近 [@trefethen2008]。

反例：把切比雪夫点换成等距节点，克伦肖-柯蒂斯规则就变成牛顿-柯特斯规则，其权重为负。@prop:qdr-clenshaw-curtis-weights中权重的正性取决于节点在$\pm 1$附近的聚集。

::: pitfall pit:qdr-count-values
在$f$的函数值个数相同的条件下比较各规则，而不要在$n$相同时比较。Go 函数`ClenshawCurtis(f, n)`使用$n + 1$个函数值，`Gauss(f, a, b, n)`使用$n$个。对于计算代价高的被积函数，函数值个数就是成本；当$n$加倍时复用已有函数值，也对克伦肖-柯蒂斯规则有利。
:::

::: check chk:qdr-clenshaw-curtis
1. 利用@eq:qdr-cc-weights证明：当$n = 2$时，克伦肖-柯蒂斯规则就是辛普森规则。
2. 验证$n = 4$中的权重之和为 2。
3. 对于@fig:qdr-gauss-vs-cc中的三个函数，你会更倾向于哪个用高斯规则？为什么？
:::
