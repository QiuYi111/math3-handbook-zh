---
title: 动量映射
---

空间的旋转有三个独立的轴，因此给出三个不变量。一个维数为$d$的李群$G$给出$d$个不变量。它们是一个取值于维数为$d$的向量空间的映射的分量（@marsdenratiu1999, 第11和第12章；@arnold1989, 附录5）。

## 定义

让$G$从左侧光滑地作用于$Q$。对于李代数$\mathfrak{g}$中的$\xi$，令$\xi_Q$为无穷小生成元。
$$ \xi_Q(p) = \frac{d}{ds}\Big|_{s=0} \exp(s\xi) \cdot p , $$ {#eq:symn-xi-q}
G4 将它写作 $V_\xi$（@eq:lgp-generator）。它是 $\xi$ 在映射 $g \mapsto g \cdot p$ 于 $e$ 处的导数下的像，因此它关于 $\xi$ 是线性的。如果每个映射 $p \mapsto g \cdot p$ 都是 $(Q, L)$ 的对称，我们就说 $G$ 保持 $L$。

::: definition def:symn-momentum-map (动量映射)
该作用的**动量映射**是映到$\mathfrak{g}$的对偶空间的映射$J \colon TQ \to \mathfrak{g}^*$，满足
$$ \langle J(p, v), \xi\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), \xi_Q(p)\Bigr\rangle , \qquad \xi \in \mathfrak{g} . $$ {#eq:symn-momentum-map}
:::

::: lean def:symn-momentum-map
:::

对于每一个$\xi$，数$\langle J, \xi\rangle$是@def:symn-noether-integral的函数$I_{\xi_Q}$。该定义不要求$G$保持$L$。下一个定理则要求如此。

::: theorem thm:symn-momentum-map (动量映射沿运动保持不变)
让 $G$ 作用于 $Q$ 且保持 $L$。则 $J$ 沿 $(Q, L)$ 的每一条运动保持不变。若 $L$ 与 $t$ 无关，且 $W$ 在 $TQ$ 上可逆，则 $J$ 在 $\mathfrak{g}^*$ 的一组基下的每个分量都是一个第一积分。
:::

::: proof
固定$\xi \in \mathfrak{g}$。由@thm:lgp-exponential可知，$s \mapsto \exp(s\xi)$是$G$的单参数子群。因此，$h_s(p) = \exp(s\xi) \cdot p$是一个以$\xi_Q$为生成元的单参数对称群。由@thm:symn-noether可知，$\langle J, \xi\rangle$沿每条运动保持不变。这对$\mathfrak{g}$的一组基中的所有$\xi$都成立，而这些数值决定了$J$。
:::

::: lean thm:symn-momentum-map
:::

::: example ex:symn-so2 (平面的旋转)
让 $G = SO(2)$ 在 $Q = \mathbb{R}^2$ 上通过旋转作用，且让 $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\lvert\mathbf{x}\rvert)$ 与 $U(\lvert\mathbf{x}\rvert)$ 光滑。李代数的维数为 $1$。其元素 $\xi$ 是以速率 $\xi$ 的旋转，因此 $\exp(s\xi)$ 是以角度 $s\xi$ 的旋转。
$$ \xi_Q(\mathbf{x}) = \xi\,(-x_2, x_1) . $$
利用$\partial L/\partial\mathbf{v} = m\mathbf{v}$，动量映射是
$$ \langle J(\mathbf{x}, \mathbf{v}), \xi\rangle = \xi\,m(x_1v_2 - x_2v_1) . $$ {#eq:symn-so2}
所以，当我们把$\mathfrak{g}^*$与$\mathbb{R}$等同起来时，$J$就是角动量。在原点处，每个$\xi_Q$都是$0$，并且那里$J = 0$。极角在原点没有定义，但$J$在整个$TQ$上都有定义。
:::

## J 如何在群作用下变化

如果你转动一个运动，它的角动量也随之转动。对一般的群，这个说法需要$G$对自身李代数的作用。对$g \in G$，令$\mathrm{Ad}_g \colon \mathfrak{g} \to \mathfrak{g}$为$h \mapsto ghg^{-1}$在$e$处的导数。对矩阵群，有$\mathrm{Ad}_g\xi = g\xi g^{-1}$。该群按$(g \cdot \mu)(\xi) = \mu(\mathrm{Ad}_{g^{-1}}\xi)$从左侧作用于$\mathfrak{g}^*$。需要取逆元才能得到左作用。

::: proposition prop:symn-equivariance (动量映射遵循该作用)
让$G$作用于$Q$并保持$L$。令$g \cdot (p, v)$为$p \mapsto g \cdot p$的切提升。那么
$$ \langle J(g \cdot (p, v)), \xi\rangle = \langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle , \qquad g \in G , \ \xi \in \mathfrak{g} . $$ {#eq:symn-equivariance}
:::

::: lean prop:symn-equivariance
:::

简单地说：先用$g$作用于状态，再取$J$；或者先取$J$，再用$g$作用于$\mathfrak{g}^*$。结果相同。你会在@exr:symn-equivariance中证明这一点。对交换群，$\mathrm{Ad}_g$是恒等映射，$J$完全不变。在@ex:symn-so2中就是这种情况。

::: proposition prop:symn-so3 (旋转的动量映射是角动量)
设$Q$是$(\mathbb{R}^3)^N$中的一个开集，且由$R \cdot (\mathbf{x}_1, \dots, \mathbf{x}_N) = (R\mathbf{x}_1, \dots, R\mathbf{x}_N)$、$R \in SO(3)$保持。设$L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$。将$\mathfrak{so}(3)$与$\mathbb{R}^3$通过$\mathbf{w} \mapsto \hat{\mathbf{w}}$对应，将其对偶空间与$\mathbb{R}^3$通过点积对应。然后
$$ J(\mathbf{x}, \mathbf{v}) = \mathbf{M} = \sum_i m_i\,\mathbf{x}_i \times \mathbf{v}_i , \qquad \mathbf{M}(R\mathbf{x}, R\mathbf{v}) = R\,\mathbf{M}(\mathbf{x}, \mathbf{v}) . $$ {#eq:symn-so3}
若 $U(R\mathbf{x}) = U(\mathbf{x})$ 对所有 $R$ 成立，则 $\mathbf{M}$ 沿每一条运动路径为常数。
:::

::: proof
由@prop:lgp-so3-cross可知，映射$\mathbf{w} \mapsto \hat{\mathbf{w}}$是$\mathbb{R}^3$到$\mathfrak{so}(3)$的同构，其中$\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$。因此，$\xi = \hat{\mathbf{w}}$的生成元是$\xi_Q(\mathbf{x}) = (\mathbf{w} \times \mathbf{x}_i)_i$。余矢量$\partial L/\partial v$是$(m_i\mathbf{v}_i)_i$。如同@ex:symn-shift-rotation，有
$$ \langle J, \hat{\mathbf{w}}\rangle = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \mathbf{M} . $$
这是第一个公式。第二个公式成立，因为对$R \in SO(3)$有$(R\mathbf{a}) \times (R\mathbf{b}) = R(\mathbf{a} \times \mathbf{b})$。如果$U$不变，则$SO(3)$保持$L$，而@thm:symn-momentum-map给出最后的结论。
:::

::: lean prop:symn-so3
:::

第二个公式与@eq:symn-equivariance一致。对于矩阵，$R^{-1}\hat{\mathbf{w}}R$是$R^{-1}\mathbf{w}$的反对称矩阵，并且$\mathbf{M} \cdot R^{-1}\mathbf{w} = R\mathbf{M} \cdot \mathbf{w}$。该命题还解释了为什么角动量只有在维数为$3$时才是向量。在$\mathbb{R}^n$中，它是$\mathfrak{so}(n)$的对偶空间中的一个元素，维数为$n(n-1)/2$。

## 十个积分

现在考虑整个伽利略群。它的维数为$10$（@eq:nwtn-galilean）：三个平移、三个旋转、一个时间平移和三个匀速运动。

::: proposition prop:symn-ten-integrals (十个$N$点的积分)
设$Q \subseteq (\mathbb{R}^3)^N$为无碰撞的位置集合。设$U \colon Q \to \mathbb{R}$为光滑的，且作用力为$\mathbf{F}_i = -\partial U/\partial\mathbf{x}_i$。

1. 如果定律是伽利略不变的（@prop:nwtn-galilean-invariance），那么 $U(R\mathbf{x}_1 + \mathbf{b}, \dots, R\mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$ 对所有 $R \in SO(3)$ 和 $\mathbf{b} \in \mathbb{R}^3$ 成立。
2. 若$U$具有这一性质，则$\mathbf{P}$和$\mathbf{M}$的分量以及能量$E = T + U$在每一条运动轨迹上均为常数。它们是定义在$TQ$上的七个函数。
3. $\mathbf{K} = m\mathbf{X} - t\mathbf{P}$的三个分量在每一条运动路径上也保持不变，其中$m = \sum_i m_i$和$\mathbf{X}$是质心。它们依赖于$t$和$\mathbf{K} = m\mathbf{X}(0)$。
:::

::: lean prop:symn-ten-integrals
:::

你会在@exr:symn-ten-integrals中证明这一点。@prop:symn-boost将说明，速度提升给出$\mathbf{K}$。这一假设要求存在势能。对于没有势能的力，我们仍有部分结论。如果力成对出现并满足$\mathbf{F}_{ji} = -\mathbf{F}_{ij}$，那么$\mathbf{P}$和$\mathbf{K}$保持不变（@prop:nwtn-momentum）。如果每个$\mathbf{F}_{ij}$还沿着两点连线，那么$\mathbf{M}$保持不变，因为一对力的力矩之和为$(\mathbf{x}_i - \mathbf{x}_j) \times \mathbf{F}_{ij} = \mathbf{0}$。能量需要更多条件：两点间的摩擦力沿连线方向时，$\mathbf{P}$、$\mathbf{K}$和$\mathbf{M}$保持不变，但$E$会减小。

::: algorithm alg:symn-integrals (十个$N$点的积分)
1. 质量 $m_i > 0$、不同的位置 $\mathbf{x}_i$、速度 $\mathbf{v}_i$、时间 $t$，以及每对之间的势能 $u_{ij}(r)$，在 $r > 0$中定义
2. 设定$\mathbf{P} = \mathbf{M} = \mathbf{K} = \mathbf{0}$和$E = 0$
3. 对于$i = 1, \dots, N$：
4. $\quad$令$\mathbf{q} = m_i\mathbf{v}_i$
5. $\quad$ 把 $\mathbf{q}$ 加到 $\mathbf{P}$，把 $\mathbf{x}_i \times \mathbf{q}$ 加到 $\mathbf{M}$，把 $m_i\mathbf{x}_i$ 加到 $\mathbf{K}$，把 $\frac12\mathbf{q} \cdot \mathbf{v}_i$ 加到 $E$
6. 对每个 $j < i$，把 $u_{ij}(\lvert\mathbf{x}_i - \mathbf{x}_j\rvert)$ 加到 $E$，得到 $\quad$
7. 返回 $\mathbf{P}$、$\mathbf{M}$、$\mathbf{K} - t\mathbf{P}$ 和 $E$
:::

Go 包 `examples/C8/noether` 中有这个算法。在代码中，`l` 代表 $\mathbf{M}$，`k` 代表 $\mathbf{K}$，`u` 代表相互作用势。

```go file=examples/C8/noether/noether.go region=integrals
for i := range m {
    q := v[i].Scale(m[i])
    p = p.Add(q)
    l = l.Add(x[i].Cross(q))
    k = k.Add(x[i].Scale(m[i]))
    e += q.Dot(v[i]) / 2
    for j := 0; j < i; j++ {
        e += u(i, j, x[i].Add(x[j].Scale(-1)).Norm())
    }
}
return p, l, k.Add(p.Scale(-t)), e
```

::: example ex:symn-three-bodies (三个天体的十个积分)
三个物体相互之间以$u_{ij} = -m_im_j/r$相互吸引。在$t = 0$时，令

| 物体 | $m_i$ | $\mathbf{x}_i$ | $\mathbf{v}_i$ |
| --- | --- | --- | --- |
| 1 | $3$ | $(0, 0, 0)$ | $(0, 0, 0)$ |
| 2 | $2$ | $(2, 1, 0)$ | $(-1, 1, 0)$ |
| 3 | $1$ | $(-1, 2, 1)$ | $(-1, 0, 1)$ |

于是 $\mathbf{P} = (-2, 2, 0) + (-1, 0, 1) = (-3, 2, 1)$，$\mathbf{M} = (0, 0, 6) + (2, 0, 2) = (2, 0, 8)$。再算 $\mathbf{K} = (4, 2, 0) + (-1, 2, 1) = (3, 4, 1)$。能量为
$$ E = 3 - \frac{6}{\sqrt5} - \frac{3}{\sqrt6} - \frac{2}{\sqrt{11}} = -1.51105 . $$
质心沿直线$\mathbf{X}(t) = \frac16(3, 4, 1) + \frac t6(-3, 2, 1)$运动。@fig:symn-three-body展示了计算到$t = 5$时的运动过程，采用龙格-库塔法。总动量在四舍五入范围内保持不变。
:::

::: figure fig:symn-three-body {fig=c8-symn-three-body width=0.85}
@ex:symn-three-bodies在$0 \le t \le 5$期间沿$z$轴看到的三个天体。它们的轨道相互环绕。质心（虚线）沿一条直线运动，其上的刻度对应相等的时间。
:::

动量是精确的，而能量不是。龙格-库塔方法的每一步都会累加速度和力，而力的总和为$\mathbf{0}$。因此该方法保持了所有的线性积分。角动量和能量是非线性的，该方法在它们上会产生误差，这些误差体现在@exr:symn-three-bodies中。

::: check chk:symn-momentum-map
1. 群 $\mathbb{R}^2$ 通过平移作用于平面。求 $L = \frac12m\lvert\mathbf{v}\rvert^2$ 的动量映射。
2. 设某状态为$\mathbf{M} = (0, 0, 2)$。将该状态绕$x$轴旋转$90$度，其中包含$\mathbf{e}_2 \mapsto \mathbf{e}_3$。求出新的$\mathbf{M}$。
3. 三个物体在原点固定的太阳引力场中运动，并相互吸引。下列十个量中哪些仍为常数？
:::
