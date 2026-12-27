---
title: 同余
---

今天是星期二。100 天后是星期几？不用看日历。每过 7 天又是星期二，而$100 = 14 \cdot 7 + 2$，所以 100 天后是星期二往后数 2 天，也就是星期四。只有 100 除以 7 的余数才重要。第六章为这个想法起了名字：模$n$同余，并证明了它是一种等价关系（@ex:rel-congruence）。这一节把它变成计算的工具。

## 同余与余数

::: definition def:congruence (模 n 同余)
设$n \geq 1$。如果$n \mid a - b$，就称两个整数$a$和$b$模$n$**同余**。记作$a \equiv b \pmod{n}$。
:::

所以$100 \equiv 2 \pmod{7}$，因为$100 - 2 = 98 = 7 \cdot 14$。另外$-1 \equiv 6 \pmod{7}$，还有$10 \equiv 1 \pmod{9}$。任意两个整数都模 1 同余。两个数模 2 同余，当且仅当它们都是偶数或都是奇数。下一个命题说明，同余就等于“余数相同”，这正是你在星期几的问题里用过的方式。

::: proposition prop:pc-same-remainder (同余表示余数相同)
设$n \geq 1$。则$a \equiv b \pmod{n}$当且仅当$a \bmod n = b \bmod n$。特别地，每个整数都恰好与$0, 1, \dots, n - 1$中的一个同余，也就是与它的余数同余。
:::

::: proof
写出 $a = qn + r$ 和 $b = q'n + r'$，并用 $0 \leq r, r' < n$（@thm:division-algorithm）。然后 $a - b = (q - q')n + (r - r')$。如果 $r = r'$，则 $n \mid a - b$。反之，如果 $n \mid a - b$，则 $n \mid r - r'$。但 $-n < r - r' < n$，而这个范围内$n$的唯一倍数是 0，所以 $r = r'$。
:::

::: lean prop:pc-same-remainder
:::

::: definition def:residue-class (同余类)
设$n \geq 1$。整数$a$模$n$的**同余类**是集合
$$ [a] = \{ b \in \mathbb{Z} : b \equiv a \pmod{n} \} = \{ \dots, a - 2n, a - n, a, a + n, a + 2n, \dots \} . $$
:::

同余类是模$n$同余的等价类（@def:equivalence-class）。由@prop:pc-same-remainder，它恰好有$n$个：$[0], [1], \dots, [n - 1]$，它们组成集合$\mathbb{Z}_n$，也就是@ex:rel-integers-mod-n。模 7 时，$[2]$号类是$\{\dots, -12, -5, 2, 9, 16, \dots\}$：当第 0 天是星期二时，这些就是所有落在星期四的日子。

## 同余式的运算

在和、积与幂中，都可以把一个数换成与它同余的数。第六章对和与积验证了这一点（@ex:rel-addition-mod-n）。这里再加上幂的情形。

::: proposition prop:pc-congruence-arithmetic (同余的规则)
设 $a \equiv a' \pmod{n}$ 和 $b \equiv b' \pmod{n}$。则

1. $a + b \equiv a' + b' \pmod{n}$;
2. $ab \equiv a'b' \pmod{n}$;
3. 对每个$k \in \mathbb{N}$，都有$a^k \equiv a'^k \pmod{n}$。
:::

::: proof
写 $a - a' = ns$ 和 $b - b' = nt$。

1. $(a + b) - (a' + b') = n(s + t)$.
2. $ab - a'b' = a(b - b') + (a - a')b' = n(at + sb')$.
3. 对$k$作归纳。当$k = 0$时，两边都是 1。若$a^k \equiv a'^k$，就把第 2 条应用到这一同余式和$a \equiv a'$上，得到$a^{k+1} \equiv a'^{k+1}$。
:::

用这些规则，每一步都可以先化简，让数保持很小。

::: example ex:pc-last-digit (末位数字)
$7^{100}$的末位数字是什么？末位数字就是除以 10 的余数。计算 7 的幂模 10：$7^1 \equiv 7$，$7^2 = 49 \equiv 9$，$7^3 \equiv 9 \cdot 7 = 63 \equiv 3$，$7^4 \equiv 3 \cdot 7 = 21 \equiv 1$。所以$7^{100} = (7^4)^{25} \equiv 1^{25} = 1 \pmod{10}$，末位数字是 1。$7^{100}$有 85 位，而我们从头到尾都没有把它写出来。
:::

::: example ex:pc-powers-of-three (3的幂对7取模)
3 的幂模 7 依次是$1, 3, 2, 6, 4, 5$，然后得到$3^6 \equiv 1$，所以它们循环出现。@fig:clock-mod-7把这些幂画在一个有 7 个刻度的钟面上。因为$100 = 16 \cdot 6 + 4$，我们得到$3^{100} = (3^6)^{16} \cdot 3^4 \equiv 3^4 \equiv 4 \pmod{7}$。
:::

::: figure fig:clock-mod-7 {fig=f1-clock-mod-7 width=0.45}
模 7 的整数画在钟面上。箭头依次连接 3 的幂$3^0, 3^1, \dots, 3^5$，也就是 1、3、2、6、4 和 5。再走一步就回到 1，因为$3^6 \equiv 1 \pmod{7}$。每个非零的时刻都在这一圈上。
:::

::: example ex:pc-casting-out-nines (9 的检验方法)
由于$10 \equiv 1 \pmod{9}$，所以对每个$k$也有$10^k \equiv 1 \pmod{9}$。因此，十进制数字为$d_k \dots d_0$（@def:base-representation）的数满足
$$ d_k 10^k + \dots + d_1 10 + d_0 \equiv d_k + \dots + d_1 + d_0 \pmod{9} . $$
一个数模 9 与它的各位数字之和同余。例如$2026 \equiv 2 + 0 + 2 + 6 = 10 \equiv 1 \pmod{9}$，确实有$2026 = 9 \cdot 225 + 1$。特别地，$9 \mid n$当且仅当 9 整除$n$的各位数字之和。
:::

::: pitfall pit:pc-no-division
同余可以相加和相乘，但不能相除。由$2 \cdot 3 \equiv 2 \cdot 0 \pmod{6}$不能约去 2：$3 \not\equiv 0 \pmod{6}$。@sec:fermat-euler说明，可以约去与$n$互质的因数。指数也不能模$n$约简：$2^{10} = 1024 \equiv 2 \pmod{7}$，但$2^{3} = 8 \equiv 1 \pmod{7}$，尽管$10 \equiv 3 \pmod{7}$。模 7 的指数要模 6 约简，@sec:fermat-euler中会解释原因。
:::

::: check chk:pc-congruences
1. 下列哪些成立：$39 \equiv 4 \pmod{7}$，$-3 \equiv 11 \pmod{7}$，$100 \equiv 1 \pmod{11}$？
2. 求$2^{20}$除以7的余数。
3. 求$3^{2026}$的末位数字。
4. 证明对每个整数$n$，$n^2 \equiv 0$或$n^2 \equiv 1 \pmod{4}$。
:::
