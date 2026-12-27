---
title: 能量
---

波$f$在圆上的能量为$\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta$，即$|f|^2$的平均值。取 N7 的内积$\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta$，@def:fser-fourier-coefficient的系数是$\hat f(n) = \langle e_n, f \rangle$。对于三角多项式$P = \sum_{|n| \le N} c_n e_n$，正交关系@eq:fser-orthogonality给出
$$ \lVert P \rVert_2^2 = \sum_{|n| \le N} |c_n|^2 . $$
和的能量等于各谐波的能量$|c_n|^2$之和，就像平面上正交向量的情况一样。N7 证明了这对每个$f \in L^2(\mathbb{T})$都成立：
$$ \lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2 . $$ {#eq:ltwo-parseval}
这是三角函数系的帕塞瓦尔恒等式（@thm:hilb-parseval），该函数系由@thm:hilb-trig-complete完备。其完备性的证明运用了石魏尔斯特拉斯定理，通过@cor:sw-trigonometric。

::: example ex:ltwo-triangle (三角波的能量)
三角波$f(\theta) = |\theta|$具有$\lVert f \rVert_2^2 = \frac{\pi^2}{3} \approx 3.2899$（@chk:fser-circle）。其系数为$\hat f(0) = \frac{\pi}{2}$、$\hat f(n) = -\frac{2}{\pi n^2}$，对应奇数$n$，其余$n$为$0$（@ex:fser-three-waves）。平均项携带$\frac{\pi^2}{4} \approx 2.4674$的能量，而配对项$n = \pm 1$携带$\frac{8}{\pi^2} \approx 0.8106$。所有其他谐波共同携带$0.0119$。将这些份额应用于@eq:ltwo-parseval，得到$\sum_{k \text{ odd}} k^{-4} = \frac{\pi^4}{96}$，这是第3部分@exr:fser-odd-fourth的要求。
:::

三角波的斜率再次给出$1/k^2$。三角波连续且分段$C^1$，其导数是平方波，能量为$1$。为$f'$的系数套用@prop:fser-derivative，得到$i n \hat f(n)$，因此@eq:ltwo-parseval对$f'$给出
$$ 1 = \sum_{n \in \mathbb{Z}} n^2 |\hat f(n)|^2 = \frac{8}{\pi^2} \sum_{k \text{ odd}, \, k > 0} \frac{1}{k^2} . $$ {#eq:ltwo-slope}
奇数倒数平方和为 $\frac{\pi^2}{8} \approx 1.2337$。@cor:fser-odd-squares通过级数在 $0$处收敛得到了这个值。偶数项 $\frac{1}{(2m)^2}$构成 $\zeta(2) = \sum_{n \ge 1} \frac{1}{n^2}$的四分之一。因此 $\frac34 \zeta(2) = \frac{\pi^2}{8}$，以及 $\zeta(2) = \frac{\pi^2}{6}$，这是N7从锯齿函数（@prop:hilb-basel）得到的值。

## 样品中的能量

取$M$个样本$f(\theta_j)$，其中$\theta_j = 2\pi j / M$，由梯形法则，能量接近$|f(\theta_j)|^2$的平均值。系数$c_n$是@eq:fser-trapezoid的离散傅里叶变换除以$M$。该变换是$\sqrt{M}$倍的酉映射（@prop:cip-dft-unitary），所以$|f(\theta_j)|^2$的平均值恰好等于$\sum_{n=0}^{M-1} |c_n|^2$。这就是$M$个点上的帕塞瓦尔恒等式。

::: algorithm alg:ltwo-energy (样品中的能量)
1. 输入：定义在$\mathbb{T}$上的函数$f$，样本数$M$
2. $e \leftarrow \frac{1}{M} \sum_{j=0}^{M-1} |f(\theta_j)|^2$，其中 $\theta_j = 2\pi j / M$
3. $c_0, \dots, c_{M-1} \leftarrow$样本的系数@eq:fser-trapezoid
4. 返回 $e$ 和 $\sum_{n=0}^{M-1} |c_n|^2$，它们相等
:::

```go file=examples/N8/parseval/parseval.go region=energy
e := 0.0
for j := 0; j < M; j++ {
    v := f(2 * math.Pi * float64(j) / float64(M))
    e += v * v
}
return e / float64(M)
```

对于三角波和$M = 1025$，两个数值一致到$10^{-9}$，且都在$\frac{\pi^2}{3}$的$10^{-4}$以内。

本章内容安排如下。第 3.2 节用费耶尔定理再次证明完备性。第 3.3 节说明每个平方可和序列都是系数序列。第 3.4 节和第 3.5 节从系数读出光滑性与绝对收敛。第 3.6 节定义测度的系数，第 3.7 节计算$\zeta(2k)$。

::: check chk:ltwo-examples
1. $e_3 + 2 e_{-1}$的能量是多少？
2. 在@ex:ltwo-triangle中，为什么配对$n = \pm 1$携带$\frac{8}{\pi^2}$而不是$\frac{4}{\pi^2}$？
3. 方波的系数为 $\frac{2}{\pi i n}$（对于奇数 $n$）。为什么不能将 @eq:ltwo-slope 应用于它，用其导数代替 $f'$？
:::
