---
title: 脉轮法（chakravala）
---

婆什迦罗二世比欧洲早五个世纪解出了$x^2 - 61y^2 = 1$，而且没有用连分数。他的**脉轮法**，也叫循环法，在每一步都把当前的数对与一个精心挑选的小数对复合。

## 计算步骤

假设 $a^2 - d b^2 = k$与$\gcd(a, b) = 1$。对于任意整数 $m$，三元组 $(m, 1, m^2 - d)$也是其方程的解，且复合（@prop:pell-composition）给出
$$
(am + db)^2 - d(a + bm)^2 = k(m^2 - d) .
$$
若$k$整除$a + bm$，则各项都可被$k^2$整除。婆什迦罗选取这样的$m > 0$，使$|m^2 - d|$尽可能小[@oconnor2002pe]。

::: proposition prop:pell-chakravala (查克拉瓦拉步骤)
设 $a^2 - d b^2 = k \neq 0$与 $\gcd(a, b) = 1$，设 $m$为整数且满足 $k \mid a + bm$。则
$$
a' = \frac{am + db}{|k|}, \qquad b' = \frac{a + bm}{|k|}, \qquad k' = \frac{m^2 - d}{k}
$$
是整数，且满足$a'^2 - d b'^2 = k'$和$\gcd(a', b') = 1$。
:::

::: proof
整除$b$和$k = a^2 - db^2$的素数也整除$a$，所以$\gcd(b, k) = 1$。由于$a \equiv -bm$和$a^2 \equiv d b^2 \pmod k$，我们得到$b^2 (m^2 - d) \equiv 0 \pmod k$，所以$k \mid m^2 - d$是整数且$k'$是整数。接下来$am + db = m(a + bm) - b(m^2 - d)$能被$k$整除，所以$a'$是整数。将复合恒等式除以$k^2$得到$a'^2 - d b'^2 = k'$。最后$a b' - b a' = (a^2 - d b^2)/|k| = \pm 1$，所以$\gcd(a', b') = 1$。
:::

条件$k \mid a + bm$在模$|k|$意义下确定了$m$：因为$\gcd(b, k) = 1$，它表示$m \equiv -a b^{-1} \pmod{|k|}$。在该类中，使$|m^2 - d|$最小的$m$要么是$\sqrt d$以下最大的那个，要么是其上最小的那个。该方法从最接近$\sqrt d$的整数$a$出发，满足$b = 1$，并重复该步骤，直到$k = 1$。

::: algorithm alg:pell-chakravala (查克拉瓦拉法)
1. 给定$d > 0$，不是平方数
2. 设$a$为最接近$\sqrt d$、$b = 1$和$k = a^2 - d$的整数。
3. 当 $k \neq 1$
4. | 用 $m \equiv -a b^{-1} \pmod{|k|}$ 和 $|m^2 - d|$ 求 $m > 0$，使其最小
5. | 将$(a, b, k)$替换为$((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k)$
6. 返回 $(a, b)$
:::

## 两个例子

对于$d = 67$从$a = 8$开始：$64 - 67 = -3$。表格列出了每组三元组及其导致该三元组的$m$。

| 步骤 | $m$ | $a$ | $b$ | $k$ |
| --- | --- | --- | --- | --- |
| 0 | | 8 | 1 | $-3$ |
| 1 | 7 | 41 | 5 | 6 |
| 2 | 5 | 90 | 11 | $-7$ |
| 3 | 9 | 221 | 27 | $-2$ |
| 4 | 9 | 1899 | 232 | $-7$ |
| 5 | 5 | 3577 | 437 | 6 |
| 6 | 7 | 9053 | 1106 | $-3$ |
| 7 | 8 | 48842 | 5967 | 1 |

第一步，$3 \mid 8 + m$得到$m \equiv 1 \pmod 3$，而$m = 7$使$|m^2 - 67| = 18$最小。然后是$a' = (56 + 67)/3 = 41$、$b' = (8 + 7)/3 = 5$和$k' = -18/(-3) = 6$。最后一行是基本解$48842^2 - 67 \cdot 5967^2 = 1$。

婆什迦罗提前停手了。在第3步得到$k = -2$后，婆罗摩笈多的法则一步即可完成：将$(221, 27)$与自身复合，得到范数$4$，再除以2，就得到范数为1的解（@exr:pell-brahmagupta-two）。对于$d = 61$，该方法经过$k = 3, -4, -5, 5, 4, -3, -1, -3, 4, 5, -5, -4, 3, 1$，共需13步才得到$(1766319049, 226153980)$。

## 与连分数的关系

对于$d = 61$，查克拉瓦拉法的每一对$(a, b)$都是$\sqrt{61}$的一个渐近分数：最初几个是$8/1$、$39/5$、$164/21$、$453/58$、$1523/195$、$5639/722$、$29718/3805$。有些渐近分数被跳过，比如$7/1$、$125/16$和$1070/137$。因此查克拉瓦拉法沿着渐近分数以更大的步长前进。@fig:pell-chakravala比较了$d \leq 200$时两种方法的步数。

::: figure fig:pell-chakravala {fig=t1-pell-chakravala width=0.75}
对于每个非平方数$d \leq 200$，图中比较了基本解之前的渐近分数个数与查克拉瓦拉法的步数。没有点位于虚线对角线上方，因此查克拉瓦拉法的步数从不更多；对于$d = 61$，它是13步对22个渐近分数。
:::

兰兰的Go函数`Chakravala`跟随@alg:pell-chakravala使用大整数。它保存所有三元组，以便测试可以检查它们。

```go file=examples/T1/pell/pell.go region=chakravala
// Chakravala runs Bhaskara's cyclic method for d > 0 not a square. It starts
// from the integer a nearest to the square root of d, with b = 1 and
// k = a^2 - d. Each step picks m > 0 with k | a + bm and |m^2 - d| least,
// and replaces (a, b, k) by ((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k).
// It stops at k = 1 and returns all the triples.
func Chakravala(d int64) []Step {
    r, _ := contfrac.Sqrt(d)
    a := r
    if (r+1)*(r+1)-d < d-r*r {
        a = r + 1
    }
    steps := []Step{{big.NewInt(a), big.NewInt(1), a*a - d}}
    D := big.NewInt(d)
    for steps[len(steps)-1].K != 1 {
        s := steps[len(steps)-1]
        k := s.K
        ak := abs(k)
        K := big.NewInt(ak)
        // m = -a b^(-1) mod |k|; b and k are coprime
        res := big.NewInt(0)
        if ak > 1 {
            inv := new(big.Int).ModInverse(new(big.Int).Mod(s.B, K), K)
            res.Mul(inv, s.A).Neg(res).Mod(res, K)
        }
        rm := res.Int64()
        m := r - ((r-rm)%ak+ak)%ak // largest m <= r in the class of rm
        if m <= 0 || abs(m*m-d) > abs((m+ak)*(m+ak)-d) {
            m += ak
        }
        M := big.NewInt(m)
        na := new(big.Int).Mul(s.A, M)
        na.Add(na, new(big.Int).Mul(D, s.B)).Quo(na, K)
        nb := new(big.Int).Mul(s.B, M)
        nb.Add(nb, s.A).Quo(nb, K)
        steps = append(steps, Step{na, nb, (m*m - d) / k})
    }
    return steps
}
```

测试会对所有$d \leq 2000$检查：该方法会停止，能到达基本解，每个三元组都满足$a^2 - d b^2 = k$，并且每一对$(a, b)$都是$\sqrt d$的渐近分数。我们这里不证明该方法总会结束。婆什迦罗凭经验知道这一点，而测试对$d \leq 2000$验证了它。

::: check chk:pell-chakravala
1. 对$d = 13$执行查克拉瓦拉法，从$a = 4$开始。需要多少步？
2. 在步骤2中检查$d = 67$时，确认$m = 5$是正确的选择。
3. 为何$k$和$b$必须互素，这一步才能成立？
:::
