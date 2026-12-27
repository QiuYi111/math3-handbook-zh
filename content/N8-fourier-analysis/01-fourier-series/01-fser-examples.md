---
title: 波
---

1807年，约瑟夫·傅里叶向巴黎科学院提交了一篇关于热传导的论文。其主要观点是，区间上的任意函数可以表示为正弦和余弦的和。他1822年的著作进一步发展了这一观点 [@fourier1822]。

## 环中的热传导

取一个金属细环，设在时刻 $t$，角度 $\theta$ 处的温度为 $u(\theta, t)$。采用合适的单位，热量沿环的流动满足方程
$$ \frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial \theta^2} , $$ {#eq:fser-heat}
且$u$关于$\theta$的周期为$2\pi$。对每个整数$n$，函数$e^{-n^2 t} e^{i n \theta}$是一个解，任意有限和也是解。
$$ u(\theta, t) = \sum_{|n| \le N} c_n e^{-n^2 t} e^{i n \theta} . $$
在时刻$0$，这个和是三角多项式$\sum c_n e^{i n \theta}$。如果初始温度是这样的和，每个波都以各自的速率$e^{-n^2 t}$衰减。

傅里叶的问题是：哪些初始温度可以表示成这种形式（有无穷多项）的和。十八世纪研究振动弦时也提出了同样的问题，弦的运动是波$\sin(n x) \cos(n t)$的和。

## 三角多项式的系数

写$e_n(\theta) = e^{i n \theta}$为$n \in \mathbb{Z}$。对于整数$m$和$n$，
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta = \begin{cases} 1 & m = n, \\ 0 & m \ne n, \end{cases} $$ {#eq:fser-orthogonality}
因为当$m \ne n$时，函数$e^{i (m - n) \theta}$的原函数是$e^{i (m - n) \theta} / (i (m - n))$，周期为$2\pi$。所以如果$P = \sum_{|m| \le N} c_m e_m$，两边乘以$e^{-i n \theta}$再积分：
$$ c_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} P(\theta) e^{-i n \theta} \, d\theta . $$
右边的积分对每一个可积函数$f$都有意义，不仅限于三角多项式。它定义了$f$的系数，傅里叶的断言变为：$f$是具有这些系数的级数$\sum c_n e^{i n \theta}$的和。

## 三波

方波、三角波和锯齿波是周期为$2\pi$、在$(-\pi, \pi)$上分别等于$\operatorname{sign} \theta$、$|\theta|$和$\theta$的函数。第1.3节计算了它们的系数，结果得到如下级数：
$$ \operatorname{sign} \theta \sim \frac{4}{\pi} \sum_{k \text{ odd}} \frac{\sin k \theta}{k} , \qquad |\theta| \sim \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ odd}} \frac{\cos k \theta}{k^2} , \qquad \theta \sim 2 \sum_{n = 1}^{\infty} \frac{(-1)^{n+1} \sin n \theta}{n} . $$ {#eq:fser-three-waves}
符号$\sim$仅表示右边是函数的级数。求和符号$k$遍历所有正奇数。

@fig:fser-opening显示了第一个和第三个级数的部分和，@fig:fser-triangle在第1.7节中显示了第二个级数的部分和。

::: check chk:fser-examples
1. 求$P(\theta) = 3 + 2 \cos \theta - \sin 2\theta$的系数$c_n$。
2. 锯齿波的级数在$\theta = \pi$处的和是什么？为什么不是$\pi$？
3. 证明：解@eq:fser-heat的有限和，其平均值$\frac{1}{2\pi} \int_{-\pi}^{\pi} u(\theta, t) \, d\theta$不随$t$改变。
:::
