---
title: 计算 f(A)
---

由@prop:spub-laplacian，在直线上$f(-\frac{d^2}{dx^2}) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$成立。计算机把直线替换为一个周期盒子$[-\frac L2, \frac L2)$，并把变换替换为在$N$个点上的离散变换。盒子上的算子$A_L$，即区间长度为$L$的周期算子@ex:spub-periodic，有紧预解式，其特征向量$L^{-1/2} e^{2\pi i k x/L}$正交归一，特征值为$4\pi^2 k^2/L^2$。因此，$f(A_L)$把第$k$个傅里叶系数乘以$f(4\pi^2 \xi_k^2)$，其中$\xi_k = k/L$。

## 周期性盒子

在$x_j = -\frac L2 + j h$、$h = L/N$、$j = 0, \dots, N-1$处对$u$取样，其中$N$是 2 的幂。频率为$k/L$、$-\frac N2 \le k < \frac N2$的三角多项式由其样本唯一确定，快速傅里叶变换可用$O(N \log N)$次运算精确算出其系数。

::: algorithm alg:spub-fft-calculus (周期盒子上的 f(A))
1. 输入：$[0, \infty)$上函数$f$，长度$L$，以及$j = 0, \dots, N-1$时的样本$u_j = u(x_j)$
2. 用快速傅里叶变换计算$c_k = \sum_j u_j e^{-2\pi i j k/N}$
3. 把$c_k$乘以$f(4\pi^2 \xi_k^2)$，其中$k < \frac N2$时$\xi_k = k/L$，否则$\xi_k = (k - N)/L$
4. 返回$v_j = \frac1N \sum_k c_k e^{2\pi i j k/N}$
:::

```go file=examples/N12/functionalcalculus/functionalcalculus.go region=periodic
for k := range c {
    xi := Frequency(k, n, l)
    c[k] *= complex(f(4*math.Pi*math.Pi*xi*xi), 0) // the multiplier f(4 pi^2 xi^2)
}
```

索引$k \ge \frac N2$对应负频率$k - N$，因为在网格上$e^{2\pi i j k/N} = e^{2\pi i j (k - N)/N}$。若对所有$k$都用$k/L$，就会把变化缓慢的函数当成变化很快的函数。

盒子离直线有多远？设$\Pi g(x) = \sum_m g(x + m L)$为$g \in \mathcal{S}(\mathbb{R})$的周期化。逐项积分可得$\Pi g$的第$k$个傅里叶系数为$L^{-1/2} \hat g(k/L)$。因此，若$f$有界连续，且像热算子那样有$f(A) g \in \mathcal{S}(\mathbb{R})$，则$\Pi f(A) g$与$f(A_L) \Pi g$的系数$L^{-1/2} f(4\pi^2 k^2/L^2) \hat g(k/L)$相同，且
$$ f(A_L) \, \Pi g = \Pi \, f(A) g . $$ {#eq:spub-periodization}
对于热算子和$u = e^{-\pi x^2}$，这说明盒子算出的是$\sum_m u(t, x + mL)$，其精确解为$u(t, x) = (1 + 4\pi t)^{-1/2} e^{-\pi x^2/(1 + 4\pi t)}$，其中$e^{-\pi (1 + 4\pi t) \xi^2}$是$\hat u$乘以@eq:spub-laplacian-calculus的乘子$e^{-4\pi^2 t \xi^2}$。误差在边缘$x = -\frac L2$处最大，因为此处图像叠加上了$u(t, \frac L2) = (1 + 4\pi t)^{-1/2} e^{-\pi L^2 / (4 (1 + 4\pi t))}$。采样又带来第二个误差，来自网格容纳不下的频率$|\xi| \ge \frac{N}{2L}$，量级为$\hat u(\frac{N}{2L}) = e^{-\pi N^2/(4L^2)}$。当$N = 512$且$L \le 40$时，它低于$10^{-55}$。在$t = 1$处，图像误差在$L = 10$时约为$8 \times 10^{-4}$，在$L = 20$时约为$2 \times 10^{-11}$；而对$L = 40$，只剩舍入误差（@fig:spub-computing）。测试检验了在$L = 40$、$N = 512$、$t \le 1$时误差低于$10^{-10}$。

::: figure fig:spub-computing {fig=n12-spub-computing width=0.95}
用@alg:spub-fft-calculus（取$N = 512$个点）计算的$e^{t\Delta} u$对$u = e^{-\pi x^2}$的误差，与精确解比较，纵轴为$\log_{10}$。 (a) $0 \le t \le 1$在边长$L = 10$、$20$、$40$的盒子上的最大误差；图像误差为虚线@eq:spub-periodization。 (b) 边长$L = 10$的盒子上的误差（$t = 1$）：误差来自边缘，因为图像在那里进入。
:::

## 网格上的谱测度

同一个变换给出$A_L$的网格函数的谱测度。取$\hat u_k = h c_k$，即$\hat u(\xi_k)$的一个相差相位的近似，该测度在$4\pi^2 \xi_k^2$处有原子，权重为$|\hat u_k|^2 / L$。由离散变换的帕塞瓦尔等式$\sum_k |c_k|^2 = N \sum_j |u_j|^2$，可知权重之和为$h \sum_j |u_j|^2$，即$\lVert u \rVert^2$的梯形公式。当$L \to \infty$时，和式$\sum_k \varphi(4\pi^2 \xi_k^2) |\hat u(\xi_k)|^2 / L$是$\int \varphi(4\pi^2 \xi^2) |\hat u(\xi)|^2 \, d\xi = \int \varphi \, d\mu_u$以$1/L$为步长的黎曼和。对于$u = e^{-\pi x^2}$，极限的密度为@eq:spub-gaussian-density；对于衰减很快的光滑函数，黎曼和收敛得比$1/L$的任何幂都快。测试检验了$k \le 4$的矩$(2\pi)^{k - 1/2} \Gamma(k + \frac12)$的相对误差在$L = 40$和$N = 512$时不超过$10^{-8}$。

## 区间上的狄利克雷算子

在$(0, a)$上施加狄利克雷边界条件时，特征函数为$\sin(k\pi x/a)$，由@ex:spub-dirichlet-interval及尺度变换得到。在网格$x_j = j a/m$$j = 1, \dots, m-1$上，向量$s_k = (\sin(\pi j k/m))_j$$k = 1, \dots, m-1$正交。将网格函数$u$扩展为长度为$2m$的奇序列。函数$s_k$的奇延拓为$(e^{\pi i j k/m} - e^{-\pi i j k/m})/2i$，其离散变换位于索引$k$和$2m - k$。因此，将索引$k$和$2m - k$处的变换乘以$f((k\pi/a)^2)$，会使$u$的$s_k$分量乘以$f$倍的$\sin(k\pi x/a)$的特征值。

::: algorithm alg:spub-sine-calculus (狄利克雷算子的 f(A))
1. 输入：$[0, \infty)$上函数$f$，长度$a$，$j = 1, \dots, m-1$时的样本$u_j = u(j a/m)$，其中$m$是 2 的幂
2. 令$v_0 = v_m = 0$，并对$1 \le j < m$取$v_j = u_j$、$v_{2m - j} = -u_j$
3. 计算$v$的变换$V_k$，长度为$2m$
4. 将 $V_k$ 乘以 $f((k\pi/a)^2)$ 得到 $k \le m$，乘以 $f(((2m - k)\pi/a)^2)$ 得到 $k > m$
5. 将逆变换的各项$1, \dots, m-1$除以$2m$并返回
:::

```go file=examples/N12/functionalcalculus/functionalcalculus.go region=sine
// odd extension of length 2m: v_0 = v_m = 0, v_j = u_j, v_{2m-j} = -u_j
v := make([]complex128, 2*m)
for j := 1; j < m; j++ {
    v[j] = complex(u[j-1], 0)
    v[2*m-j] = complex(-u[j-1], 0)
}
if err := FFT(v, false); err != nil {
    return nil, err
}
// V_k = -2i sum_j u_j sin(pi j k / m), and V_{2m-k} = -V_k
for k := range v {
    kk := k
    if k > m {
        kk = 2*m - k
    }
    lam := float64(kk) * math.Pi / a
    v[k] *= complex(f(lam*lam), 0)
}
if err := FFT(v, true); err != nil {
    return nil, err
}
```

结果对$\sin(k\pi x/a)$与$k < m$的和是精确的，测试验证了热算子在$(0, \pi)$到$10^{-13}$之间的情况。对于一般的$u$，它计算正弦插值的热流，而超出$k = m$的项在精确解中由$e^{-k^2 t}$衰减。

::: pitfall
盒子有紧预解式，而直线没有：对于$A_L$，$u$的谱测度是原子之和，而$-\frac{d^2}{dx^2}$在直线上没有特征值（@prop:spub-laplacian）。这些原子只在连续函数的积分中逼近$\mu_u$；每个权重在$L \to \infty$时趋于$0$，且对每个$\lambda$都有$\mu_u(\{\lambda\}) = 0$。
:::

::: check chk:spub-computing
1. @alg:spub-fft-calculus对于$u_j = \cos(6\pi x_j/L)$、$N \ge 8$和$f(\lambda) = e^{-t\lambda}$分别返回什么？
2. 为什么频率$(k - N)/L$出现在第3步？如果对每个$k$都使用$k/L$，$u_j = \cos(2\pi x_j/L)$会出什么问题？
:::
