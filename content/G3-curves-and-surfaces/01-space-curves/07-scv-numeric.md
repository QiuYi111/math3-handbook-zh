---
title: 用计算机重建曲线
---

对于大多数函数$\kappa$和$\tau$，弗雷涅方程没有闭式解。不过，@thm:scv-fundamental的证明是构造性的，计算机可以照着做：解出标架满足的线性方程组，同时积分切向量。本节介绍这个方法，并衡量它的两种误差：位置的误差和正交归一性的丧失。

## 方法

把点和标架合成一个状态$\mathbf{x} = (\mathbf{P}, \mathbf{T}, \mathbf{N}, \mathbf{B}) \in \mathbb{R}^{12}$。曲线及其标架满足
$$ \mathbf{P}' = \mathbf{T} , \quad \mathbf{T}' = \kappa\mathbf{N} , \quad \mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B} , \quad \mathbf{B}' = -\tau\mathbf{N} , $$ {#eq:scv-state}
一个线性方程组$\mathbf{x}' = A(s)\mathbf{x}$，可以应用@thm:scv-linear-ode。我们用经典的龙格-库塔方法（N4中的@alg:foe-rk4）求解它，步长为$h$时误差为$h^4$阶。数值计算的一步不能精确保持标架的正交归一性。所以每走一步后，我们用格拉姆-施密特方法（@alg:gram-schmidt）修正标架，并令$\mathbf{B} = \mathbf{T} \times \mathbf{N}$。

::: algorithm alg:scv-rebuild (由曲率和挠率重建曲线)
输入：在$[0, L]$上连续的函数$\kappa > 0$和$\tau$，一点$\mathbf{P}_0$，一个恰当的正交归一标架$\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$，以及步数$n$。

1. 令$h = L/n$，并令$\mathbf{x}_0 = (\mathbf{P}_0, \mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0)$。设$\mathbf{f}(s, \mathbf{x})$为@eq:scv-state的右端。
2. 对于$i = 0, 1, \dots, n - 1$，结合$s = ih$，计算$\mathbf{k}_1 = \mathbf{f}(s, \mathbf{x}_i)$、$\mathbf{k}_2 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_1/2)$、$\mathbf{k}_3 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_2/2)$和$\mathbf{k}_4 = \mathbf{f}(s + h, \mathbf{x}_i + h\mathbf{k}_3)$。设定$\mathbf{y} = \mathbf{x}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$。
3. 修复$\mathbf{y}$的框架：将$\mathbf{T}$替换为$\mathbf{T}/\lVert\mathbf{T}\rVert$，然后将$\mathbf{N}$替换为其垂直于$\mathbf{T}$的部分，再进行归一化，接着将$\mathbf{B}$替换为$\mathbf{T} \times \mathbf{N}$。称结果为$\mathbf{x}_{i+1}$。
4. 返回$\mathbf{x}_0, \dots, \mathbf{x}_n$中的点$\mathbf{P}$。
:::

```go file=examples/G3/frenet/frenet.go region=rk4
// Rebuild solves the Frenet system with the curvature kappa and the torsion tau on [0, L] by n steps of the
// classical Runge-Kutta method, from the state x0 at s = 0. If repair is true, it repairs the frame after each
// step. It returns the n + 1 states at s = 0, h, ..., L.
func Rebuild(kappa, tau func(float64) float64, x0 State, L float64, n int, repair bool) []State {
    h := L / float64(n)
    out := make([]State, n+1)
    out[0] = x0
    x := x0
    for i := 0; i < n; i++ {
        s := float64(i) * h
        k1 := rate(x, kappa(s), tau(s))
        k2 := rate(x.step(k1, h/2), kappa(s+h/2), tau(s+h/2))
        k3 := rate(x.step(k2, h/2), kappa(s+h/2), tau(s+h/2))
        k4 := rate(x.step(k3, h), kappa(s+h), tau(s+h))
        x = State{
            P: x.P.Add(k1.P.Add(k2.P.Scale(2)).Add(k3.P.Scale(2)).Add(k4.P).Scale(h / 6)),
            T: x.T.Add(k1.T.Add(k2.T.Scale(2)).Add(k3.T.Scale(2)).Add(k4.T).Scale(h / 6)),
            N: x.N.Add(k1.N.Add(k2.N.Scale(2)).Add(k3.N.Scale(2)).Add(k4.N).Scale(h / 6)),
            B: x.B.Add(k1.B.Add(k2.B.Scale(2)).Add(k3.B.Scale(2)).Add(k4.B).Scale(h / 6)),
        }
        if repair {
            x = Repair(x)
        }
        out[i+1] = x
    }
    return out
}
```

这个程序用一条已知答案的曲线进行测试。对于$\kappa = 1/2$和$\tau = 1/2$，@cor:scv-helix-unique给出半径为$1$、螺距为$2\pi$的螺旋线。程序在$s \in [0, 20]$上用$200$和$400$步重建这条曲线。随着步数增加，最终误差减小的倍率在$14$到$18$之间，接近$2^4 = 16$，与阶数$h^4$的预测相符。

## 框架的漂移

如果没有第3步，框架会慢慢失去正交性。用$D(s) = \max_{i,j} \lvert (FF^{\mathsf T} - I)_{ij} \rvert$衡量框架的[漂移]{.idx}。当$\kappa$和$\tau$为常数时，我们可以预测漂移。由@eq:scv-frenet-matrix得到的矩阵$K$的特征值为$0$和$\pm i\omega$，其中$\omega = \sqrt{\kappa^2 + \tau^2}$。一个龙格-库塔步将特征值为$i\omega$的特征向量乘以
$$ R(iy) = 1 + iy - \frac{y^2}{2} - \frac{iy^3}{6} + \frac{y^4}{24} , \qquad \lvert R(iy) \rvert^2 = 1 - \frac{y^6}{72} + \frac{y^8}{576} , $$ {#eq:scv-rk4-damping}
随着$y = h\omega$。因此每一步将框架缩小约$1 - (h\omega)^6/144$倍，经过$L/h$步后，漂移量约为$L h^5 \omega^6/72$。漂移量与长度成正比，将$h$减半会使漂移量约除以$32$。

@fig:scv-rebuild用$\kappa = 2 + \cos s$和$\tau = \sin s$的曲线检验这一点。这里$\omega$在$1$到$3$之间。在$s \in [0, 200]$上，当$h = 0.4$时最终漂移为$0.98$，$h = 0.2$时为$0.14$，$h = 0.1$时为$4.7 \times 10^{-3}$，$h = 0.05$时为$1.5 \times 10^{-4}$。最后两个比值约为$30$，与预测相符。经过修复后，漂移保持在舍入误差的水平，约为$2 \times 10^{-16}$。

::: figure fig:scv-rebuild {fig=g3-scv-rebuild width=1.0}
左图：在$0 \le s \le 8\pi$上由$\kappa = 2 + \cos s$和$\tau = \sin s$给出的曲线，用$4000$步并经修复后重建。圆点标出$s = 2\pi k$。右图：未修复时框架在步长$h = 0.4$、$0.2$和$0.1$下的漂移，采用对数刻度。
:::

图中函数$\kappa$和$\tau$的周期为$2\pi$。由@cor:scv-periodic可知，曲线每一周期的部分是前一部分在某个恰当刚体运动$M$下的像。曲线不闭合：经过一个周期后到达$(1.41, 0.90, 0.91)$，而不是原点。标出的点是某个螺旋运动的轨道$\mathbf{0}, M(\mathbf{0}), M^2(\mathbf{0}), \dots$，因此它们位于一条圆柱螺旋线上。

修复后的框架保持正交性，但位置误差仍像$h^4$一样增长。修复消除了某类误差，却并未使方法更精确。其他方法通过构造方式保持框架的正交性。例如，它们通过旋转矩阵$\exp(hK)$（@def:matrix-exponential）来逐步更新框架，这些旋转矩阵是正交的且行列式为$1$，因为$K$是斜对称矩阵（@exr:scv-exp-skew）。

::: check chk:scv-numeric
1. 为何第3步的修复计算$\mathbf{B}$为$\mathbf{T} \times \mathbf{N}$，而不是对计算出的$\mathbf{B}$进行归一化？
2. 由@eq:scv-rk4-damping，当$\kappa = 1$和$\tau = 0$时，以步长$h = 0.01$走$10^6$步后，漂移大约有多大？
:::
