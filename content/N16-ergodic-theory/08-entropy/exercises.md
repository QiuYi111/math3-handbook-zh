---
title: 练习
---

::: exercise exr:kse-dyadic {level=1}
以比特为单位计算$H(\frac12, \frac14, \frac18, \frac18)$。用“是”“否”问题找出点所在的单元。如果你问得恰当，平均需要多少个问题？
:::

::: exercise exr:kse-permutation {level=1}
设$X$为有限集，$T$是$X$的一个保持概率$\mu$的置换。证明$h_\mu(T) = 0$。
:::

::: exercise exr:kse-die {level=1}
公平骰子对应的移位的熵是多少（分别用纳特和比特表示）？多少次公平硬币抛掷所携带的信息等于$1000$次骰子投掷的信息？
:::

::: exercise exr:kse-largest {level=1}
具有$k$个单元的划分中，哪个的熵最大？若要求有一个单元的测度为$\frac12$，那么具有三个单元的划分中哪个的熵最大？
:::

::: exercise exr:kse-refines {level=2}
设$\xi$和$\eta$为有限划分。由@eq:kse-conditional-sum证明：$H(\xi \mid \eta) = 0$当且仅当$\eta$在零测集意义下细分$\xi$。
:::

::: exercise exr:kse-metric {level=2}
把在零测集上一致的划分视为相同，证明$d(\xi, \eta) = H(\xi \mid \eta) + H(\eta \mid \xi)$是有限划分上的度量。证明$\lvert h_\mu(T, \xi) - h_\mu(T, \eta) \rvert \le d(\xi, \eta)$。
:::

::: exercise exr:kse-small-generator {level=2}
设$\xi$是含有$k$个单元的生成元。证明$h_\mu(T) \le \log k$。证明等号成立当且仅当对每个$n$，$\xi_0^{n-1}$的每个单元的测度都是$k^{-n}$。
:::

::: exercise exr:kse-diagonal {level=2}
设$T(x, y) = (2x, 3y)$作用在$\mathbb{T}^2$上。计算$h_m(T)$。
:::

::: exercise exr:kse-markov-zero {level=2}
找出所有有两个状态、平稳向量为正、熵为$0$的马尔可夫移位。
:::

::: exercise exr:kse-affine {level=3}
设$\mu$和$\nu$是$T$所保持的概率，设$0 < a < 1$，并设$\lambda = a\mu + (1 - a)\nu$。证明$h_\lambda(T) = a \, h_\mu(T) + (1 - a) \, h_\nu(T)$。提示：从两边都比较$H_\lambda(\xi)$与$a H_\mu(\xi) + (1 - a) H_\nu(\xi)$。
:::

::: exercise exr:kse-zero {level=3}
设$H(\xi) < \infty$。证明：$h_\mu(T, \xi) = 0$当且仅当$\xi$的每个单元在零测集意义下属于$\xi_1^\infty$。推论：若$h_\mu(T) = 0$，则每个$B \in \mathcal{B}$都（在零测集意义下）等于某个$T^{-1}C$，$C \in \mathcal{B}$。
:::

::: exercise exr:kse-not-continuous {level=3}
设$\sigma$为$\Sigma_2$上的移位。求测度$\mu_j \in M(\Sigma_2, \sigma)$，使其弱收敛到测度$\mu$，但$h_{\mu_j}(\sigma)$不收敛到$h_\mu(\sigma)$。证明在所有情形下$\limsup_j h_{\mu_j}(\sigma) \le h_\mu(\sigma)$都成立。
:::

::: exercise exr:kse-skew {level=3}
设$T(x, y) = (x + \alpha, y + x)$作用在$\mathbb{T}^2$上。证明$h_m(T) = 0$。提示：数$\xi_0^{n-1}$的单元个数，其中$\xi$是把平面划分成正方形的划分。
:::

::: exercise exr:kse-typical {level=3}
证明@cor:kse-typical。
:::

::: exercise exr:kse-abramov {level=4 source=abramov1959}
在标准空间上，对遍历、可逆的系统以及$\mu(A) > 0$，证明阿布拉莫夫公式@eq:kse-abramov。提示：取$A$的一个划分，使它知道返回时间，并比较$T_A$的词与$T$的词。
:::

::: exercise exr:kse-krieger {level=4 source=krieger1970}
设该系统是遍历的、可逆的，并且没有原子。设$\eta$是一个有限划分，满足$h_\mu(T, \eta) < \log k$，并设$\varepsilon > 0$。构造一个含$k$个单元的划分$\xi$，以及一个$N$，使得$\eta$在给定$T^{-j}\xi$（$\lvert j \rvert \le N$）的并的条件下，条件熵小于$\varepsilon$。由此得出$h_\mu(T, \xi) > h_\mu(T, \eta) - \varepsilon$。提示：使用@thm:prc-rokhlin，用$k$个符号和一个标记对$\eta$的典型词进行编码。
:::

::: exercise exr:kse-text {level=2 compute=true}
用@alg:kse-block-entropy和返回时间法估计英文文本的每字母熵。使用约$30000$个符号的文本，其中包含$26$个字母和空格。为什么两个估计不同？对于$n = 8$，你更信任哪一个？
:::

::: exercise exr:kse-lean {level=2 lean=true}
在 Lean 中用 Mathlib 证明：有$k$个分量的概率向量$p$满足$H(p) \le \log k$。函数$\phi$是`Real.negMulLog`。
:::

## 谈谈它

一个程序把大小为$10^6$字节的文件压缩到$4 \cdot 10^5$字节。一位朋友说：“所以这个文件的熵是每字节$3.2$比特。”一个文件有熵吗？压缩说明了什么，又没有说明什么？
