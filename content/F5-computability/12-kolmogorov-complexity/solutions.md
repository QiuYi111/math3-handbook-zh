---
title: 答案与解法
---

## 自测

::: answer chk:kolm-descriptions
1. $11$在二进制中是$1011$，所以$\mathrm{str}(10) = 011$。$\mathrm{num}(110) = 1110_2 - 1 = 13$。编码是$\hat{s} = 111 \, 0 \, 110$。
2. 在$0 \, 100 \, 1$中，编码$100$给出$s = 0$和$\mathrm{num}(s) = 1$，所以$D$打印$1$一次。在$0 \, 10$中，编码宣布了$s$的一位，程序先结束了，所以$D$没有输出。
3. 一台机器$M$如果在空程序上打印固定的字符串$x$，且$C(x) > 0$，那么就有$C_M(x) = 0 < C(x)$。
:::

::: answer chk:kolm-incompressible
1. 至多$2^{15} - 1 = 32767$个，也就是长度小于$15$的描述的数量。
2. 对每个$n$，都有某个字符串满足$C(x) \ge n$。
3. 带$k = \mathrm{num}(s)$个副本的程序$0 \, \hat{s} \, u$长度为$2 + 2 \lfloor \log_2(k + 1) \rfloor + n/k$。当$k = 2$至少为$6 + n/k$时，它至少为$4 + n/2$；当$k \ge 3$至少为$8 + n/k$时，它至少为$k \ge 7$。对每个$n \le 9$以及$n$的每个因数$k$，这个值至少为$n$。
:::

::: answer chk:kolm-uncomputable
1. 在断言$B$是总函数时：一个未定义的$g(x)$会使搜索永远无法结束。
2. 是的。满足$C(x) < 5$的字符串至多$31$个，所以一张有限表就能算出它。它是有界的，所以没有矛盾。
3. 都不是。它的补集由@prop:kolm-from-above可知是可枚举的，所以如果它本身也是可枚举的，它就是可判定的（@thm:cenum-complement）。如果它是可判定的，那么它将是一个由不可压缩字符串组成的无限可枚举集，这与@exr:kolm-immune矛盾。
:::

::: answer chk:kolm-chaitin
1. 在第一段中：$T$证明的正是$\mathsf{Q}$所证明的。
2. 可能。该定理对$L < L_T$只字未提。
3. 证明表明，$M_T$在$\mathrm{str}(L_T)$上永远运行下去：它找不到任何定理。
:::

::: answer chk:kolm-prefix
1. 是的。和为$\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{8} = 1$。
2. 若$M_e(p) = p$对所有$p$成立，则$U$在$\hat{e} \, 0$和$\hat{e} \, 00$上终止。
3. 第1部分需要$r = a < \Omega_M$。如果$\Omega_M = a$，各阶段可能永远停在$a$以下。
:::

::: answer chk:kolm-uses
1. 于是每个$n$都有一个约$2k \log_2 \log_2 n$位的描述，远短于$\mathrm{str}(n)$。
2. 然后切割落入由$0$组成的区块中，因此拼接后的词是$x \, 0^{2n} \, y^R$；当$y \ne x$时，它不是回文。
3. 不对。$\pi$的数字让`compress/flate`无从应对，但它的$C$很小。
:::

## 练习题

::: solution exr:kolm-zeros
机器$M(p) = 0^{\mathrm{num}(p)}$在$\mathrm{str}(n)$上打印$0^n$，因此$C_M(0^n) = \lfloor \log_2(n + 1) \rfloor$。应用@thm:kolm-invariance。`DescribeD`得到$C_D(0^{16}) = 10$，程序为$0 \, 1110001 \, 00$：八个$00$副本。
:::

::: solution exr:kolm-count-short
有$2^k$个长度为$k$的字符串，所以有$1 + 2 + \dots + 2^{n - 1} = 2^n - 1$个长度小于$n$，有$2^{n + 1} - 1$个长度不超过$n$。
:::

::: solution exr:kolm-go-program
```go file=examples/F5/kolm/pattern/main.go region=program
package main

import (
    "fmt"
    "strings"
)

func main() { fmt.Print(strings.Repeat("01", 4096)) }
```

这份文件有$98$字节，即$784$位，而`compress/flate`给出的是$C_D = 28$和$8 \cdot 14 = 112$位。Go 工具链、机器$D$和解压程序都是机器，因此@thm:kolm-invariance把每个长度变成对$C$的一个上界，只是常数各不相同。
:::

::: solution exr:kolm-reverse
将@prop:kolm-upper的第2部分用于$f(x) = x^R$。由于$(x^R)^R = x$，同样的上界在反方向也成立。
:::

::: solution exr:kolm-double
将@prop:kolm-upper的第2部分应用于$f(x) = xx$。
:::

::: solution exr:kolm-half
对于$n \ge 1$，在@thm:kolm-incompressible中取$c = 1$：至少有$2^n - 2^{n - 1} + 1 = 2^{n - 1} + 1$个字符串满足$C(x) \ge n - 1$。对于$n = 0$，唯一的那一个字符串$\varepsilon$符合条件。
:::

::: solution exr:kolm-not-monotone
设$x$长度为$m$且不可压缩，并设$y = 0^{m + 1}$。则由@exr:kolm-zeros得$C(y) \le \log_2(m + 2) + c$，且当$m$足够大时，它小于$m \le C(x)$。
:::

::: solution exr:kolm-prefix-code
读者解码$\widehat{\ell}$，在能找到的结束位置停下，然后读$\ell$位。若$d(n)$是$d(n')$的前缀，则由于码是前缀自由的，这两个码的长度相同，所以$\ell = \ell'$，且$\mathrm{str}(n) = \mathrm{str}(n')$。该长度为$2 \lfloor \log_2(\ell + 1) \rfloor + 1 + \ell$，其中$\ell \le \log_2(n + 1)$。
:::

::: solution exr:kolm-pair
让$M$读取$\widehat{m}$，然后读$m$位作为$p$，把其余部分作为$q$。它打印出$U(p) \, U(q)$。若$p$和$q$分别是$x$和$y$的最短描述，则该程序的长度为$C(x) + C(y) + 2 \lfloor \log_2(C(x) + 1) \rfloor + 1$。应用@thm:kolm-invariance。
:::

::: solution exr:kolm-k-upper
让$M$读取$\widehat{\ell}$，再读$\ell$位作为$u$，打印$u$；对其他字符串不输出。由@exr:kolm-prefix-code可知，其定义域是前缀自由的。且$K_M(x) = |x| + 2 \lfloor \log_2(|x| + 1) \rfloor + 1$。应用$K$在@sec:kolm-prefix中的不变性。
:::

::: solution exr:kolm-immune
假设$A$是无限的可数枚举的不可压缩字符串集。令$B$在输入$p$上置$L = \mathrm{num}(p)$，枚举$A$，并打印第一个满足$|x| > L$的成员$x$。则$B$是全函数，且$L < |x| \le C(x) \le \log_2(L + 1) + c_B$，这对大的$L$不成立。由@prop:kolm-from-above，集合$\{ x : C(x) < |x| \}$是可数枚举的；由@thm:kolm-incompressible，它的补集是无限的。
:::

::: solution exr:kolm-partial
假设$g$在其定义域上无界。令$B$在输入$p$上置$L = \mathrm{num}(p)$，通过交错运行（@alg:halt-dovetail）在所有字符串上运行$g$，并打印第一个满足$g(x) > L$的$x$。则$B$是全函数，而@thm:kolm-uncomputable的证明会得到矛盾。
:::

::: solution exr:kolm-kraft-converse
设$c_i = \sum_{j < i} 2^{-\ell_j}$，并设$p_i$为$c_i$的前$\ell_i$个二进制位。如@prop:grd-kraft中那样，一个$p_i$都不是另一个的前缀。$\ell_i$无界无界，因为该和是有限的。于是，$M$在输入$p$上计算$p_0, p_1, \dots$，直到$\ell_i > |p|$；若$p = p_i$，就打印$\mathrm{str}(i)$，否则永远运行下去。
:::

::: solution exr:kolm-omega-degree
$K \le_T A$：取@sec:kolm-prefix的$g$，$e \in K$当且仅当$V$在$\widehat{g(e)}$上停机，而@thm:kolm-omega-halting的第3部分根据$\Omega$的前$|\widehat{g(e)}|$位判定这一点。$A \le_T K$：由于$\Omega$是无理数，且$\Omega_{V, s}$递增趋于$\Omega$，当$s$足够大时，$\Omega_{V, s}$的前$i$位与$\Omega$相同。所以$A$是极限可计算的，并由@thm:ahier-limit和@prop:ahier-empty-jump得$A \le_T \emptyset' \equiv_T K$。
:::

::: solution exr:kolm-kolmogorov1965
组合学：有限集合 $A$ 中的每个元素携带 $\log_2 |A|$ 位。概率论：随机变量的香农熵。算法学：对对象的最短程序长度，采用最优方法。柯尔莫哥洛夫更倾向于第三种，因为它仅测量一个对象，且无需概率分布。
:::

::: solution exr:kolm-chaitin1974
查坦用列出其定理的程序的大小来衡量一个形式系统。规模为$n$的系统只在$L < n + c$时证明“$C(x) > L$”，其中$c$与系统无关。在正文中，$L_T$超过$c_T = |\hat{e}|$，二者相差约为$\log_2 c_T$，其中$e$是$M_T$的一个索引。
:::

::: solution exr:kolm-compute
1. 模式对应的配对是$(C_D, 8 \cdot \text{flate})$，$\pi$的配对与翻转方案是$(14, 72)$、$(65, 120)$、$(65, 112)$（$n = 64$），$(28, 112)$、$(8193, 8272)$、$(8193, 8272)$同理（$n = 8192$）。$D$每次都赢：它的字面量只多花一位，而`compress/flate`会增加头部信息。
2. 每个计数都小于它的上界。`Count(n, 0)`在$n \le 9$时为零，由@chk:kolm-incompressible可知。
3. $\Omega_{H, s}$首次达到$3/4$是在$s = 3$时，首次达到$7/8$是在$s = 7$时。
:::

::: solution exr:kolm-lean
```lean
example (n : ℕ) : ∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n := by
  rw [Nat.geomSum_eq (le_refl 2) n]
  have h : 1 ≤ 2 ^ n := Nat.one_le_two_pow
  omega
```

`Nat.geomSum_eq`把和式化为$(2^n - 1)/(2 - 1)$，`omega`则以$1 \le 2^n$收尾。这就是@sec:kolm-incompressible开头的计数：长度小于$n$的程序比长度为$n$的字符串要少。
:::
