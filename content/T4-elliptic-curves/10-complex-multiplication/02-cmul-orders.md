---
title: 虚二次序
---

对CM曲线，@eq:cmul-end-lattice把$\operatorname{End}(E)$放进域$\mathbb{Q}(\tau)$中。出现的环比A4第3章（@def:idom-quadratic-ring）中的二次整数环$\mathbb{Z}[\sqrt d]$大，而这些环已被@rem:idom-other-rings视为对$d \equiv 1 \pmod 4$来说太小。

设$d > 0$是无平方因子整数，$K = \mathbb{Q}(\sqrt{-d}) \subseteq \mathbb{C}$是*虚二次域*。每个$\alpha \in K$都可写成$r + s\sqrt{-d}$，其中$r, s \in \mathbb{Q}$。其共轭$\bar\alpha = r - s\sqrt{-d}$就是复共轭。迹和范数为
$$ \operatorname{Tr} \alpha = \alpha + \bar\alpha = 2r , \qquad N(\alpha) = \alpha\bar\alpha = r^2 + ds^2 = |\alpha|^2 , $$
且$\alpha$是$x^2 - \operatorname{Tr}(\alpha)x + N(\alpha)$的一个根。范数是乘性的。

::: definition def:cmul-order (顺序)
设$K$是虚二次域。虚二次域$K$中的**序**$\mathcal{O}$是$K$的一个含1子环，且是秩为2的自由$\mathbb{Z}$-模。
:::

@thm:isog-endomorphism-classification中“顺序”在二维域中的含义。例子是$\mathbb{Q}(i)$中的$\mathbb{Z}[i]$和$\mathbb{Z}[2i]$，以及$\mathbb{Q}(\sqrt{-3})$中的$\mathbb{Z}[\omega]$和$\mathbb{Z}[\sqrt{-3}]$。

::: lemma lem:cmul-integral (序中的元素)
序$\mathcal{O}$的每个元素$\alpha$都满足$\operatorname{Tr} \alpha \in \mathbb{Z}$和$N(\alpha) \in \mathbb{Z}$。此外，$\mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$，并且存在某个$\beta \in \mathcal{O}$，使得$\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$。
:::

::: proof
设$e_1, e_2$是$\mathcal{O}$的一组$\mathbb{Z}$基，以整数$m_{kl}$写出$\alpha e_1 = m_{11}e_1 + m_{21}e_2$和$\alpha e_2 = m_{12}e_1 + m_{22}e_2$。矩阵$M^T - \alpha I$消去非零向量$(e_1, e_2)$，所以$\det(M - \alpha I) = 0$。因此$\alpha$是$x^2 - (m_{11} + m_{22})x + \det M$的根，其系数为整数。若$\alpha \notin \mathbb{Q}$，这是$\alpha$的极小多项式$x^2 - \operatorname{Tr}(\alpha)x + N(\alpha)$。若$\alpha \in \mathbb{Q}$，它是某个首一整系数多项式的有理根，所以$\alpha \in \mathbb{Z}$，且$2\alpha$和$\alpha^2$都是整数。这也给出$\mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$。

写$1 = ae_1 + be_2$。$a$与$b$的任一公因数$g$给出$1/g \in \mathcal{O} \cap \mathbb{Q} = \mathbb{Z}$，所以$\gcd(a, b) = 1$。选取整数$c, e$，使$ae - bc = 1$。以$(a, b)$和$(c, e)$为行的矩阵的行列式为 1，所以$1$和$\beta = ce_1 + ee_2$构成$\mathcal{O}$的一组基。
:::

所以$\beta \notin \mathbb{Q}$满足$\beta^2 = t\beta - n$，其中$t = \operatorname{Tr}\beta$和$n = N(\beta)$都是整数。$\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$的 *判别式* 是
$$ \operatorname{disc}(\mathcal{O}) = (\beta - \bar\beta)^2 = t^2 - 4n . $$ {#eq:cmul-disc}
其他任一生成元都是$\pm\beta + m$，其中$m \in \mathbb{Z}$，它至多改变$\beta - \bar\beta$的符号。判别式是负整数，因为$\beta - \bar\beta = 2i\operatorname{Im}\beta$，并且它$\equiv t^2 \equiv 0$或$1 \pmod 4$。

反之，设$D < 0$为一个整数，满足$D \equiv 0$或$1 \pmod 4$，并定义
$$ \mathcal{O}_D = \mathbb{Z} + \mathbb{Z}\beta_D , \qquad \beta_D = \frac{D + \sqrt{D}}{2} . $$ {#eq:cmul-order-d}
然后 $\beta_D$ 的迹是 $D$，范数是 $(D^2 - D)/4 = D(D - 1)/4$，由于 $D \equiv 0, 1 \pmod 4$，这是一个整数。因此 $\beta_D^2 = D\beta_D - D(D - 1)/4$ 属于 $\mathcal{O}_D$，且 $\mathcal{O}_D$ 是一个环。它的判别式是 $D^2 - D(D - 1) = D$。

::: theorem thm:cmul-orders (虚二次域的群结构)
设$d > 0$为无平方因子数且$K = \mathbb{Q}(\sqrt{-d})$。

1. 集合$\mathcal{O}_K$＝$\alpha \in K$中满足$\operatorname{Tr}\alpha \in \mathbb{Z}$且$N(\alpha) \in \mathbb{Z}$的元素构成一个序，即$K$的*整数环*。当$-d \equiv 2, 3 \pmod 4$时，它是$\mathbb{Z}[\sqrt{-d}]$，判别式为$d_K = -4d$；当$-d \equiv 1 \pmod 4$时，它是$\mathbb{Z}[(1 + \sqrt{-d})/2]$，判别式为$d_K = -d$。
2. $K$中的每个序都形如$\mathcal{O} = \mathbb{Z} + f\mathcal{O}_K$，其中整数$f \geq 1$唯一，并且$\operatorname{disc}(\mathcal{O}) = f^2 d_K$。
3. 对每个满足$D \equiv 0, 1 \pmod 4$的整数$D < 0$，环$\mathcal{O}_D$是$\mathbb{C}$中判别式为$D$的唯一序。
:::

整数$f$称为$\mathcal{O}$的 *导子*。我们来证明第 2 和第 3 部分。第 1 部分是@exr:cmul-orders-proof。

::: proof
2. 设$\mathcal{O}$是$K$中的序。由@lem:cmul-integral，$\mathcal{O} \subseteq \mathcal{O}_K$，且$\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$。由第1部分，$\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}w$，其中$w = \sqrt{-d}$或$w = (1 + \sqrt{-d})/2$，且$(w - \bar w)^2 = d_K$。写$\beta = m + fw$，其中$m$和$f$是整数。则$f \neq 0$，因为$\beta \notin \mathbb{Q}$。把$\beta$换成$\pm\beta - m$后，可取$\beta = fw$且$f \geq 1$。所以$\mathcal{O} = \mathbb{Z} + \mathbb{Z}fw = \mathbb{Z} + f\mathcal{O}_K$，且$\operatorname{disc}(\mathcal{O}) = f^2(w - \bar w)^2 = f^2 d_K$。这也确定了$f$。

3. 设$\mathcal{O} = \mathbb{Z} + \mathbb{Z}\beta$为一个判别式为$D = t^2 - 4n$的序。则$t \equiv D \pmod 2$成立，且$\beta' = \beta + (D - t)/2$也生成$\mathcal{O}$，其迹为$D$，且具有相同的判别式。其最小多项式$x^2 - Dx + n'$满足$D^2 - 4n' = D$，因此$\beta' = (D \pm \sqrt{D})/2$。由于$(D - \sqrt{D})/2 = D - \beta_D$，两种符号都给出$\mathcal{O} = \mathcal{O}_D$。
:::

所以这些序按判别式列出，当$D = f^2 d_K$时，$\mathcal{O}_D$的导子为$f$。其中几个例子：

| 序 | $D$ | $f$ | $d_K$ |
| --- | --- | --- | --- |
| $\mathbb{Z}[\omega]$ | $-3$ | 1 | $-3$ |
| $\mathbb{Z}[i]$ | $-4$ | 1 | $-4$ |
| $\mathbb{Z}[(1 + \sqrt{-7})/2]$ | $-7$ | 1 | $-7$ |
| $\mathbb{Z}[\sqrt{-2}]$ | $-8$ | 1 | $-8$ |
| $\mathbb{Z}[\sqrt{-3}]$ | $-12$ | 2 | $-3$ |
| $\mathbb{Z}[2i]$ | $-16$ | 2 | $-4$ |
| $\mathbb{Z}[\sqrt{-7}]$ | $-28$ | 2 | $-7$ |

例如$\beta_{-3} = (-3 + \sqrt{-3})/2 = \omega - 1$，所以$\mathcal{O}_{-3} = \mathbb{Z}[\omega]$。另外$\beta_{-4} = -2 + i$，所以$\mathcal{O}_{-4} = \mathbb{Z}[i]$。$\mathcal{O}_D$的一个基本平行四边形的面积是$\operatorname{Im}\beta_D = \sqrt{|D|}/2$（@fig:cmul-orders）。所以$\mathbb{Z} + f\mathcal{O}_K$在$\mathcal{O}_K$中的指数是$f$。

::: figure fig:cmul-orders {fig=t4-cmul-orders width=0.95}
三个序作为$\mathbb{C}$中的格，显示在窗口$|\operatorname{Re} z| \le 2$、$|\operatorname{Im} z| \le 2.7$中：$\mathbb{Z}[i]$（左，25个点）、$\mathbb{Z}[2i]$（中，15个点）和$\mathbb{Z}[(1 + \sqrt{-7})/2]$（右，23个点）。每个子图中，阴影平行四边形由1和第二个生成元张成。它们的面积分别为1、2和$\sqrt7/2 \approx 1.32$，正是$D = -4$、$-16$和$-7$的$\sqrt{|D|}/2$。
:::

序中的元素$\alpha$是单位当且仅当$N(\alpha) = 1$，因为范数是乘法的，且取值于$\mathbb{Z}_{\geq 0}$。因此，$\mathbb{Z}[i]$的单位是$\pm1$和$\pm i$，$\mathbb{Z}[\omega]$的单位是$\pm1$、$\pm\omega$和$\pm\omega^2$。

## 格作为理想

::: proposition prop:cmul-lattice-ideal (CM曲线的格是理想)
设$\tau \in \mathbb{H}$满足$a\tau^2 + b\tau + c = 0$，其中$a \geq 1$、$b$和$c$是整数。则$\mathcal{O} = R(\Lambda_\tau)$是$K = \mathbb{Q}(\tau)$中的一个序，且$a\Lambda_\tau$是$\mathcal{O}$的一个非零理想。因此，具有复乘的曲线的格与它的自同态环的一个理想是位似的。
:::

::: proof
集合$R(\Lambda_\tau)$是$\mathbb{C}$的一个子环。它包含于$\Lambda_\tau \subseteq K$，因为$\alpha = \alpha \cdot 1 \in \Lambda_\tau$。所以它是秩为2的自由群的一个子群。由@lem:cmul-quadratic-tau知它包含$1$和$a\tau$，因此其秩为2，是一个序。接着，$a\Lambda_\tau = \mathbb{Z}a + \mathbb{Z}a\tau$包含于$\mathcal{O}$。它对$\mathcal{O}$的乘法封闭，因为$R(a\Lambda_\tau) = R(\Lambda_\tau)$。所以它是一个理想。最后一个结论由@eq:cmul-end-lattice得出。
:::

反过来，$\mathcal{O}$的非零理想$I$是一个格，满足$R(I) \supseteq \mathcal{O}$。这个包含可以是严格的，如$I = 2\mathbb{Z}[i]$在$\mathbb{Z}[2i]$中所示。

::: check chk:cmul-orders
1. 求$\mathbb{Z}[3i]$的判别式和导子。
2. $(1 + \sqrt{-5})/2$是否属于$\mathbb{Q}(\sqrt{-5})$的序？
3. 证明：在$\mathbb{C}$上，$y^2 = x^3 - x$满足$\operatorname{End}(E) = \mathbb{Z}[i]$。
:::
