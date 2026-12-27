---
title: 练习
---

::: exercise exr:qfld-list {level=1}
找出所有满足$\lvert d \rvert \leq 20$的基本判别式$d$，并写出每个判别式对应的域。
:::

::: exercise exr:qfld-split-23 {level=1}
素数$2$、$3$、$5$、$7$在$\mathbb{Q}(\sqrt{-23})$中如何分裂？对每个分裂的素数，给出它上方一个素理想的形状。
:::

::: exercise exr:qfld-reduce {level=1}
把形式$7x^2 + 11xy + 5y^2$约化。找出整数$x, y$，使该形式取值为$1$。
:::

::: exercise exr:qfld-39 {level=1}
求判别式 $-39$ 的类数及群的结构。
:::

::: exercise exr:qfld-norm-nine {level=2}
求$x^2 - 10y^2 = 9$的所有整数解，使它们对应$\mathbb{Z}[\sqrt{10}]$中范数为$9$的理想。
:::

::: exercise exr:qfld-six {level=2}
设$p$是不整除$24$的素数。证明 $p = x^2 + 6y^2$ 有解当且仅当$p \equiv 1$或$7 \pmod{24}$。哪些素数能写成$2x^2 + 3y^2$？
:::

::: exercise exr:qfld-sqrt-three {level=2}
证明$\mathbb{Q}(\sqrt 3)$是范欧几里得域。
:::

::: exercise exr:qfld-cycles-60 {level=2}
求判别式为$60$的所有约化形式及其循环。$h^+(60)$和$h(60)$分别是多少？共有多少个属？
:::

::: exercise exr:qfld-narrow {level=2}
证明 @prop:qfld-narrow。
:::

::: exercise exr:qfld-lucky {level=2}
用@thm:qfld-reduced证明$h(-43) = h(-67) = h(-163) = 1$。@thm:qfld-rabinowitsch在$q = 11$、$17$和$41$的情形下说明了什么？
:::

::: exercise exr:qfld-composition {level=3}
证明 @prop:qfld-composition。提示：将基元素的四个乘积写成 $r + s\frac{\sqrt d}{2}$，并使用 @prop:idfn-quadratic-ideals。
:::

::: exercise exr:qfld-order-two {level=3}
设$d < 0$为基本判别式。证明如下的等价条件：约化形式$[a, b, c]$的类的阶至多为$2$，当且仅当$b = 0$、$a = b$或$a = c$成立。
:::

::: exercise exr:qfld-negative-unit {level=3}
设$p \equiv 1 \pmod 4$为素数。证明$\mathbb{Q}(\sqrt p)$的基本单位范数为$-1$，且$h(p) = h^+(p)$。提示：
:::

::: exercise exr:qfld-principal-genus {level=3}
证明：素数$p$是判别式为$-56$的主属中某个形式所表示的值，当且仅当$p = 2$、$p = 7$或$p \equiv 1, 9, 15, 23, 25, 39 \pmod{56}$成立。
:::

::: exercise exr:qfld-5460 {level=3}
设$d = -5460 = -4 \cdot 3 \cdot 5 \cdot 7 \cdot 13$。证明每个理想类的阶至多为$2$，且$h(d) = 16$。由此得出每个属只有一个类。提示：使用@prop:idfn-class-bound，并考虑素数$p \leq 42$。
:::

::: exercise exr:qfld-real-euclidean {level=4 source=chatlanddavenport1950}
范欧几里得实二次域是满足以下条件的域$\mathbb{Q}(\sqrt m)$
$$ m = 2, 3, 5, 6, 7, 11, 13, 17, 19, 21, 29, 33, 37, 41, 57, 73 . $$ {#eq:qfld-euclidean-list}
这个证明由许多作者共同完成。查特兰和达文波特处理了判别式的最后一段范围[@chatlanddavenport1950]。1952年，巴恩斯和斯温顿-戴尔把$m = 97$从列表中删除，莱默迈耶在其历史文章中有叙述[@lemmermeyer1995]。这里我们证明其中一部分。

1. 设$m \equiv 3 \pmod 4$为无平方因子数，设$t$为奇整数，且满足$5m < t^2 < 6m$。证明$\mathbb{Q}(\sqrt m)$不是范欧几里得域。提示：取$\xi = \frac tm\sqrt m$，并对$8$取模。
2. 设$m \equiv 2 \pmod 4$为无平方因子数，设$t$为奇整数，且满足$2m < t^2 < 3m$。证明$\mathbb{Q}(\sqrt m)$不是范欧几里得域。
3. 由此得出：范欧几里得域$\mathbb{Q}(\sqrt m)$若满足$m > 0$和$m \equiv 2, 3 \pmod 4$，则$m \in \{2, 3, 6, 7, 11, 14, 19, 26, 35, 47, 59\}$必定成立。
:::

::: exercise exr:qfld-table {level=2 compute=true}
编写程序，计算满足$-10000 < d < 0$的所有基本判别式的类数。共有多少个判别式？类数$1$、$2$、$3$各出现多少次？哪个$d$的类数最大？
:::

::: exercise exr:qfld-lean {level=2 lean=true}
证明$\mathbb{Z}[\sqrt{-5}]$的单位只有$1$和$-1$。在 Mathlib 中，这个环是`ℤ√(-5)`，`Zsqrtd.norm_eq_one_iff'`把单位与范数联系起来。

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.Tactic.Linarith

example (x : ℤ√(-5)) : IsUnit x ↔ x = 1 ∨ x = -1 := by
  sorry
```
:::
