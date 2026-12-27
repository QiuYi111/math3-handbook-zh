---
title: $\\mathbb{R}^n$上的傅里叶变换
---

当周期无限增大时，傅里叶级数会发生什么？将$e^{-|x|}$截断为$[-\frac{L}{2}, \frac{L}{2}]$，并展开成周期为$L$的级数。第$n$项系数乘以$L$位于频率$\frac{n}{L}$处。随着$L$增大，频率逐渐密集，而@fig:ftr-opening显示缩放后的系数趋于一条曲线，即$\frac{2}{1 + 4\pi^2 \xi^2}$。这条曲线是$e^{-|x|}$的傅里叶变换。

::: figure fig:ftr-opening {fig=n8-ftr-opening width=0.95}
周期为$L$的$e^{-|x|}$在$[-\frac{L}{2}, \frac{L}{2}]$上的数值序列$L c_n$，绘制在$\xi = \frac{n}{L}$处，曲线为$\frac{2}{1 + 4\pi^2 \xi^2}$。（a）$L = 4$：十一个点，并给出$L c_0 = 1.7293$。（b）$L = 16$：数据点是前者的四倍密，并给出$L c_0 = 1.9993$，接近曲线的值$2$。
:::

级数变为对所有频率的积分，系数变成定义在$\mathbb{R}^n$上的函数。本章先建立可积函数的理论，再建立施瓦茨空间的理论，其中变换具有相同形式的逆变换。高斯函数在圆周上费耶核所起的作用类似。

## 目标

学完本章后，你可以：

- 计算区间指示函数、$e^{-|x|}$、高斯密度和柯西密度的变换，并在N5、本卷和概率论的约定之间转换；
- 证明可积函数的变换是有界的、一致连续的，并且在无穷远处趋于$0$。
- 运用平移、调制、伸缩、线性变换、卷积和导数的规则，由$f$的光滑性读出$\hat f$的衰减特性；
- 用三种方法证明$e^{-\pi |x|^2}$等于自身的变换；
- 证明傅里叶变换将施瓦茨空间连续地映射到自身；
- 证明乘法公式和傅里叶逆变换公式，并推导出：一个可积函数由其变换唯一确定。
- 利用狄利克雷积分求区间指示函数的变换的逆，并陈述球的变换。

## 预备知识

从第1章和第2章，你需要傅里叶系数及其衰减性质（@def:fser-fourier-coefficient、@prop:fser-decay），圆周上的黎曼-勒贝格引理（@thm:fser-riemann-lebesgue）以及好核（@def:fejr-good-kernel、@thm:fejr-good-kernel）。从N6，你需要富比尼定理（@thm:fub-fubini），$L^1(\mathbb{R}^n)$中的卷积（@def:fub-convolution），$L^p$中的稠密类（@thm:lsp-dense），积分号下求导（@thm:mct-parameter-derivative）以及线性变量替换（@thm:cvar-linear）。从N1、N2和N6，你需要高斯积分（@thm:gaussian-integral、@prop:gaussian-integral-rn、@prop:cvar-gaussian）。从N5，你需要柯西定理以及@sec:res-fourier的傅里叶积分。
