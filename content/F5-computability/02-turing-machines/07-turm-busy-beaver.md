---
title: 忙碌的海狸
---

每台有$n$个状态、两个符号的图灵机都能写出来，且这样的机器只有有限多台。它们在空白带上有的停机，有的不停机。在停机的机器中，有的运行得最长，有的留下最多的$1$。拉多问过这两个最大值分别是多少，它们增长得比任何可计算函数都快[@rado1962]。本节定义这两个函数，并通过搜索算出$n \le 3$时的值。

## $n$的两个函数

Radó 的机器共有$A, B, C, \dots$、$n$个状态，另有一个停机状态$H$，带符号集为$\{ \sqcup, 1 \}$。表中的$2n$行，每行对应一个状态和一个符号，都要写一个符号、向左或向右移动，并转到$n + 1$个状态中的一个。进入$H$的那一步也计入，它像其他行一样写符号并移动。所以这张表是完备的，机器一进入$H$就停机。每行有$2 \cdot 2 \cdot (n + 1)$种选法，因此共有
$$ \bigl(4(n + 1)\bigr)^{2n} $$ {#eq:turm-beaver-count}
具有$n$个状态的机器：$64$用于$n = 1$，$20\,736$用于$n = 2$，$16\,777\,216$用于$n = 3$。

::: definition def:turm-busy-beaver (繁忙海狸函数)
设$n \ge 1$。考虑上面那些有$n$个状态、在空白带上从$A$开始运行并会停机的机器。其中，$\Sigma(n)$是停机时磁带上留下的$1$的最大个数，$S(n)$是停机前步数的最大值。函数$n \mapsto \Sigma(n)$称为 **繁忙海狸函数**（busy beaver function）。这里的字母$\Sigma$是$n$的函数，不是机器@def:turm-machine的输入字母表$\Sigma$。
:::

::: lean def:turm-busy-beaver
:::

两者对每个$n$都有定义：第一行转到$H$的机器只走$1$步就停机，而且机器只有有限多台，所以每个最大值都是在一个有限非空集合上取的。一台留下$\Sigma(n)$个 1 的机器，每个 1 都是单独用一步写下的，所以$\Sigma(n) \le S(n)$。只有一个状态时，机器$A, \sqcup \mapsto 1, \mathrm{R}, H$得到$\Sigma(1) = S(1) = 1$；只有一个状态、且第一行不转到$H$的机器会永远回到$A$，因为它遇到的始终只有空白。

## 搜索

要找出$\Sigma(n)$和$S(n)$，需运行每一台机器。问题是那些不会停止的机器：搜索无法无限期地等待它们。因此，每台机器最多运行$N$步。

::: algorithm alg:turm-busy-beaver (用$n$个状态的机器进行搜索)
1. 输入：$n \ge 1$ 和一个关于步骤数量的上界 $N$
2. $\sigma \leftarrow 0$, $s \leftarrow 0$
3. 对$\bigl(4(n + 1)\bigr)^{2n}$张表逐张做：从$A$开始，在空白带上运行机器，最多$N$步。如果它在$t$步后进入$H$，且带上有$k$个 1，就设置$\sigma \leftarrow \max(\sigma, k)$和$s \leftarrow \max(s, t)$
4. 返回$\sigma$和$s$，并各带一台机器
:::

输出是下界：$\sigma \le \Sigma(n)$和$s \le S(n)$。只有当每台在$N$步后仍未停机的机器都永不停机时，它才恰好等于真值，而搜索并不检查这一点。Go 函数`Search`实现了@alg:turm-busy-beaver。它的内层循环把磁带存成一个有$2N + 3$个单元格的数组，并在写入时统计$1$的个数：

```go file=examples/F5/tm/beaver.go region=beaver
// run runs the machine on the blank tape for at most limit steps, and returns
// the steps, the ones on the tape at the end, and whether it halted.
func (b BB) run(limit int, tape []uint8) (steps, ones int, halted bool) {
    clear(tape)
    pos, q := len(tape)/2, 0
    for steps < limit {
        i := 2*q + int(tape[pos])
        ones += int(b.W[i]) - int(tape[pos])
        tape[pos] = b.W[i]
        pos += int(b.M[i])
        q = int(b.N2[i])
        steps++
        if q == b.N {
            return steps, ones, true
        }
    }
    return steps, ones, false
}
```

取$N = 50$，搜索在会停机的$9784$台机器中找出$\Sigma(2) \ge 4$和$S(2) \ge 6$，在$7\,571\,840$台机器中找出$\Sigma(3) \ge 6$和$S(3) \ge 21$，只需几秒钟。@fig:turm-busy-beaver运行了三状态中的两台冠军机器。

::: figure fig:turm-busy-beaver {fig=f5-turm-busy-beaver width=1.0}
三状态冠军机器的时空图，时间向下。填实的单元格是$1$，加框的单元格是磁头所在处。左图：运行时间最长的机器，走$21$步，所以$S(3) = 21$；它留下$4$个 1。右图：留下$6$个 1 的机器，所以$\Sigma(3) = 6$，走了$14$步。表格在图的右边。
:::

要证明这些界就是实际值，必须证明每台运行超过$50$步的机器都永远运行下去。Lin 对$n = 3$完成了这一证明，他编写程序，把剩余机器按运行模式排序，并手工检查了剩下的少数几台[@lin1965]。Brady 对$n = 4$完成了这一证明[@brady1983]。已知的值是

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|
| $\Sigma(n)$ | $1$ | $4$ | $6$ | $13$ | $4098$ |
| $S(n)$ | $1$ | $6$ | $21$ | $107$ | $47\,176\,870$ |

2024年，bbchallenge 合作项目确定了$\Sigma(5)$和$S(5)$的值，并证明其余的五状态机器都不会停机，该证明在 Coq 中经过了检验[@bbchallenge2026]。运行时间最长的机器由 Marxen 和 Buntrock 于 1989 年发现，它留下$4098$个 1。对于$n = 6$，有些机器的步数是$2$的幂塔，塔高得无法用十进制写出，也没有人知道$\Sigma(6)$或$S(6)$。

## 为何没有程序能计算$\Sigma$

搜索对每个$n$都有效，为什么不能对每个$n$都运行一遍？因为事先不知道任何上界$N$。对每个$N$，都存在$n$，使得某台有$n$个状态的机器运行超过$N$步才停机；而搜索无法区分一台很晚才停机的机器和一台永不停机的机器。第 6 章证明这无法补救。$\Sigma(n)$比任何可计算函数增长得都快，所以$\Sigma$不可计算，$S$也不可计算。如果它可计算，程序就能对每台有$n$个状态的机器运行$S(n)$步，判断哪些会停机，而这是第 6 章的停机问题所不允许的。上表已经显示了这种增长：从$107$到$47\,176\,870$，$n$只增加一步。

::: check chk:turm-busy-beaver
1. 按@eq:turm-beaver-count计算$2$个状态的机器有多少台。为什么有$\Sigma(n) \le S(n)$？
2. 在空白带上运行机器$A, \sqcup \mapsto 1, \mathrm{R}, B$；$A, 1 \mapsto 1, \mathrm{L}, B$；$B, \sqcup \mapsto 1, \mathrm{L}, A$；$B, 1 \mapsto 1, \mathrm{R}, H$。它需要多少步？留下多少个$1$？
3. 证明$\Sigma(n + 1) \ge \Sigma(n) + 1$：从一台有$n$个状态、留下$\Sigma(n)$个 1 的机器出发，构造一台有$n + 1$个状态、多留下一个 1 的机器。
:::
