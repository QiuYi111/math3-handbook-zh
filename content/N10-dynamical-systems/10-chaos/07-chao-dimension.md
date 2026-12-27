---
title: 吸引子的维度
---

亨诺吸引子的面积为$0$，但它又不止是一条曲线。一个介于$1$和$2$之间的维数可以描述它。其思想是数一数该集合需要多少个边长为$\varepsilon$的方格来覆盖。一条线段大约需要$\varepsilon^{-1}$个，一个正方形大约需要$\varepsilon^{-2}$个，维数为$D$的集合大约需要$\varepsilon^{-D}$个。

::: definition def:chao-box-dimension (盒计数维数)
设$X \subseteq \mathbb{R}^d$有界且非空，设$N(\varepsilon)$为覆盖$X$的边长为$\varepsilon$的立方体的最少个数。若极限
$$ \dim_B X = \lim_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{\log (1/\varepsilon)} $$
若存在，则它是$X$的**盒计数维数**。
:::

有两条注记使这个定义切实可用。第一，当$\varepsilon$增大时$N$减小，所以只要让$\varepsilon$取遍满足$0 < r < 1$的序列$r^k$即可。对于$r^{k+1} < \varepsilon \le r^k$，该商的值介于两端值之间，最多相差因子$k/(k+1)$和$(k+1)/k$。第二，边长为$\varepsilon$的立方体最多碰到网格$\varepsilon \mathbb{Z}^d$的$2^d$个立方体。因此，与$X$相交的网格立方体数介于$N(\varepsilon)$和$2^d N(\varepsilon)$之间，并给出同样的极限。

::: proposition prop:chao-box-cantor (康托集)
由@def:cpt-cantor-set给出的三分康托尔集$C$满足$\dim_B C = \log 2 / \log 3 = 0.6309$。
:::

::: proof
集合$C$包含在第$k$阶段构造的$2^k$个区间中，每个区间长度为$3^{-k}$，因此$N(3^{-k}) \le 2^k$。其中任意两个区间之间的空隙至少长$3^{-k}$。所以长度为$3^{-k-1}$的区间至多与其中一个相交，而每个区间都含有$C$中的点。因此$N(3^{-k-1}) \ge 2^k$，又因
$$ \frac{k \log 2}{(k + 1) \log 3} \le \frac{\log N(3^{-k-1})}{\log 3^{k+1}} \le \frac{(k + 1) \log 2}{(k + 1) \log 3} . $$
两个界都趋向于$\log 2 / \log 3$，再由第一条注记完成证明。
:::

对于计算得到的集合，极限由在一段尺寸范围内的拟合代替。

::: algorithm alg:chao-box (点集的盒维数)
1. 输入：平面中的有限点集$P$以及尺寸$\varepsilon_1 > \cdots > \varepsilon_m$
2. 对每个$j$：把$N_j \leftarrow$的对数记为$(x, y) \in P$，其中不同的数对$(\lfloor x/\varepsilon_j \rfloor, \lfloor y/\varepsilon_j \rfloor)$的个数
3. 求过点 $(\log(1/\varepsilon_j), \log N_j)$ 的最小二乘直线的斜率
:::

`chaos`包中的函数`BoxDimension`实现了该算法，步骤 2 中使用`BoxCount`。

```go file=examples/N10/chaos/chaos.go region=box
var sx, sy, sxx, sxy float64
for _, eps := range sizes {
    x := math.Log(1 / eps)
    y := math.Log(float64(BoxCount(pts, eps)))
    sx, sy, sxx, sxy = sx+x, sy+y, sxx+x*x, sxy+x*y
}
m := float64(len(sizes))
return (m*sxy - sx*sy) / (m*sxx - sx*sx)
```

@fig:chao-box-counting展示了这两个集合的拟合。对于亨诺吸引子，$10^6$个点和边长从$2^{-3}$到$2^{-10}$的方框给出计数$63, 148, 349, 833, 1930, 4548, 10551, 25457$和斜率$1.23$。

::: figure fig:chao-box-counting {fig=n10-chao-box-counting panels=1 width=0.8}
$\log N(\varepsilon)$对$\log(1/\varepsilon)$。下方直线：康托尔集，取第$14$阶段的$2^{14}$个区间的左端点，用边长为$3^{-k}$的三进制方框在$k = 1, \ldots, 8$时计数。计数为$2^k$，落在斜率为$0.6309$的直线上。上方直线：亨诺吸引子，由$10^6$个点构成，用边长为$2^{-k}$的方框在$k = 3, \ldots, 10$时计数；拟合斜率为$1.23$。
:::

::: pitfall pit:chao-box-range
有限点集的盒计数维数为$0$。只有在方框尺寸大于点间距、小于集合尺寸的区间内，拟合才有意义。有$10^6$个点时，从边长$2^{-12}$到边长$2^{-13}$再到边长$2^{-14}$，计数分别增长$2.1$倍和$1.7$倍，而不是$2^{1.23} = 2.3$倍。轨道还没有访问吸引子所接触的许多格子，所以斜率下降。
:::

Kaplan 和 Yorke 提出了一种由李雅普诺夫指数计算的维数[@kaplan1979]。设$\lambda_1 \ge \cdots \ge \lambda_d$，并设$j$是满足$\lambda_1 + \cdots + \lambda_j \ge 0$的最大指标。若$j = d$，则$D_{KY} = d$。否则
$$ D_{KY} = j + \frac{\lambda_1 + \cdots + \lambda_j}{|\lambda_{j+1}|} . $$ {#eq:chao-kaplan-yorke}
平面上的理由如下。吸引子上的一个小正方形，边长为$\varepsilon$，经过$n$步后变成一条细长条带，长度为$e^{n\lambda_1} \varepsilon$，宽度为$e^{n\lambda_2} \varepsilon$。吸引子是不变的，所以用$N(\varepsilon)$个正方形覆盖它，就变成用条带覆盖，进而变成用$N(\varepsilon) e^{n(\lambda_1 - \lambda_2)}$个边长为$e^{n\lambda_2} \varepsilon$的盒子覆盖。若$N(\varepsilon) \approx \varepsilon^{-D}$，比较数量可得$D = 1 + \lambda_1/|\lambda_2|$。对于赫农吸引子$D_{KY} = 1 + 0.4195/1.6235 = 1.258$，其值接近盒子计数。对于洛伦兹吸引子$D_{KY} = 2 + 0.908/14.57 = 2.06$：吸引子近似为一个曲面。函数`KaplanYorke`计算@eq:chao-kaplan-yorke。

N3中的吸引子也符合同样的图景。设$f_1, \ldots, f_m$是一个迭代函数系统，其哈钦森算子为$H$（@def:cmap-ifs）。由@thm:cmap-hutchinson可知，$H$是非空紧集空间上关于豪斯多夫距离的压缩映射，它的吸引子$F$吸引每个紧集：$H^n(B) \to F$。所以$F$是映射$H$的一个吸引不动点，它比点高一个层级。康托尔集是$f_1(x) = x/3$和$f_2(x) = x/3 + \frac23$的吸引子。同样，由$m$个比例为$r$且像集互不相交的相似映射构成的系统，其吸引子的盒计数维数为$\log m / \log(1/r)$。

::: check chk:chao-dimension
1. 求线段、正方形的$\dim_B$，并估计集合$\{ 0, 1, \frac12, \frac13, \ldots \}$和$\varepsilon = 1/(k(k+1))$的$N(\varepsilon)$。
2. 求指数$D_{KY}$时，指数为$(0.5, 0, -2)$，以及猫映射的指数。
3. 由四个映射$f_i(x) = x/4 + i/4$，$i = 0, 1, 2, 3$所生成的吸引子，以及$[0, 1]$的吸引子，维数分别是多少？
:::
