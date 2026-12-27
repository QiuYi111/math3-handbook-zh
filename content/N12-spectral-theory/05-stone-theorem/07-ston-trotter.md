---
title: Trotter乘积公式
---

哈密顿量$H = -\Delta + V$是两个算子的和，其群结构明确：$e^{-it(-\Delta)}$是傅里叶乘子，$e^{-itV}$是乘以一个函数的算子。和的群是短时间乘积的极限。

::: theorem thm:ston-trotter (Trotter乘积公式)
设$A$和$B$为自伴算子，且假设$C = A + B$在$D(A) \cap D(B)$上为自伴算子。则对任意$x \in \mathcal{H}$及实数$t$，
$$ e^{itC} x = \lim_{n \to \infty} \big( e^{itA/n} e^{itB/n} \big)^n x . $$ {#eq:ston-trotter}
:::

这是**自伴算子的特罗特乘积公式**。

::: proof
设 $S(s) = e^{isA} e^{isB}$ 和 $V(s) = e^{isC}$ 为幺正算子。*步骤 1.* 对于 $x \in D(C) = D(A) \cap D(B)$，
$$ \frac{S(s) x - x}{s} = e^{isA} \frac{e^{isB} x - x}{s} + \frac{e^{isA} x - x}{s} \to i B x + i A x = i C x $$
如$s \to 0$，由@prop:ston-exp的第2部分，因为$\lVert e^{isA} z_s - z \rVert \le \lVert z_s - z \rVert + \lVert e^{isA} z - z \rVert$。也$(V(s) x - x)/s \to i C x$，所以$\phi_s x = (S(s) - V(s)) x / s \to 0$对$x \in D(C)$成立。

*步骤2：裂项法。* 对于 $\tau = t/n$，
$$ S(\tau)^n - V(\tau)^n = \sum_{k = 0}^{n - 1} S(\tau)^k \big( S(\tau) - V(\tau) \big) V(\tau)^{n - 1 - k} , $$
且 $V(\tau)^n = V(t)$。由于 $S(\tau)$是酉矩阵，
$$ \lVert (S(\tau)^n - V(t)) x \rVert \le n \max_{0 \le k < n} \lVert (S(\tau) - V(\tau)) V(k\tau) x \rVert \le |t| \sup_{|r| \le |t|} \lVert \phi_\tau V(r) x \rVert . $$

*第三步：一致性。* 由于$C$是闭合的，$D(C)$配备图范数$\lVert x \rVert_C = \lVert x \rVert + \lVert C x \rVert$构成一个巴拿赫空间，且每个$\phi_s$是从该空间到$\mathcal{H}$的有界算子，其范数至多为$2/|s|$。由第一步可知，$\phi_{t/n} x \to 0$对每一个$x \in D(C)$成立，因此根据巴拿赫-斯坦豪斯定理（@thm:omap-banach-steinhaus），$\phi_{t/n}$从$D(C)$到$\mathcal{H}$的范数被某个$M$所控制。令$x \in D(C)$。映射$r \mapsto V(r) x$以图范数连续地映入$D(C)$，因为$C V(r) x = V(r) C x$由@prop:ston-exp的第3部分可知，所以集合$Q = \{ V(r) x : |r| \le |t| \}$在$D(C)$中是紧集。用有限多个以$q_1, \dots, q_m$为中心、半径为$\varepsilon$的图范数球覆盖$Q$，得到$\sup_{q \in Q} \lVert \phi_{t/n} q \rVert \le M \varepsilon + \max_j \lVert \phi_{t/n} q_j \rVert$，且最大值趋于$0$。因此第二步中的上界趋于$0$，且@eq:ston-trotter对$x \in D(C)$成立。

*第4步.* 运算子$S(t/n)^n - V(t)$的范数至多为$2$，且在稠密集$D(C)$上强趋于$0$。一个$3\varepsilon$的论证可将此结果推广到每一个$x$。
:::

误差来自对易项。对于有界$A$和$B$，幂级数给出
$$ e^{i\tau A} e^{i\tau B} - e^{i\tau (A + B)} = -\frac{\tau^2}{2} [A, B] + O(\tau^3) , \qquad [A, B] = A B - B A , $$ {#eq:ston-lie-error}
所以，这种李分裂的$n$步总误差最多约为$\frac{t^2}{2n} \lVert [A, B] \rVert$。斯特朗分裂$e^{i\tau A/2} e^{i\tau B} e^{i\tau A/2}$与$e^{i\tau(A + B)}$在$O(\tau^3)$阶上一致，因此其总误差为$O(1/n^2)$（@exr:ston-strang-order）。@fig:ston-trotter展示了两种误差率。

::: figure fig:ston-trotter {fig=n12-ston-trotter width=0.95}
(a) Pauli 矩阵 $A = \sigma_x$、$B = \sigma_z$ 在 $t = 1$ 处的 Lie 分裂和 Strang 分裂的误差，以对数坐标表示，$0.70/n$ 和 $0.27/n^2$（虚线）。(b) $n$ 处误差与 $2n$ 处误差的比值，趋近于 $2$ 和 $4$。
:::

关于$A + B$的假设在$B$有界时成立，因为此时由@prop:sadj-sum-product的第3部分可得$(A + B)^* = A^* + B = A + B$，并且根据第7章的Kato-Rellich定理，当$B$相对于$A$较小时也成立。Kato证明了关于半群的一个版本：对于$A, B \ge 0$，其具有稠定形式和$A \dotplus B$（第6章），有$(e^{-tA/n} e^{-tB/n})^n \to e^{-t(A \dotplus B)}$在强意义下成立。结合$A = -\Delta$与$B = V$，可导出P shelf中的Feynman-Kac公式。

::: check chk:ston-trotter
1. 设$A$和$B$为对角$2 \times 2$矩阵。验证$(e^{itA/n} e^{itB/n})^n = e^{it(A + B)}$对每一个$n$成立。
2. 证明当@eq:ston-lie-error有界且$A$、$B$有界时，将三个指数项展开至阶数为$\tau^2$的项。
:::
