---
title: 计算方法
---

第11.4节的两个操作给出了一个快速算法；第11.6节的补全只需要箭头表。

::: algorithm alg:spcc-normal-form (标准形式)
输入：图$\Gamma$，字母的一个顺序，以及一个词$w$。输出：$w$在$A_\Gamma$中的正规形。

1. 从空词$r$开始。对$w$中从左到右的每个字母$x$：从$r$的末尾往回走，越过所有与$x$相连的字母。如果下一个字母是$x^{-1}$，就把它从$r$中删去。否则把$x$接在$r$的末尾。
2. 看$r$中哪些字母与它前面的所有字母都相连。把其中按字母顺序排在最前面的一个移到输出。对$r$剩下的部分重复，直到$r$为空。
:::

*第一步是正确的。* 每一步，词$r$都是约化的。如果$rx$不是约化的，那么由@lem:spcc-cancel，$r = p\,x^{-1}u$，且$x$与$u$的每个字母都相连。这正是搜索找到的情形，于是$rx = p\,u$在$A_\Gamma$中。由于$r \sim p\,u\,x^{-1}$，词$p\,u$是约化的。*第二步是正确的。* 一个字母能靠交换移到最前面，当且仅当它与它前面的所有字母都相连。这样找到的，就是所有与$r$等价的词中最小的首字母。剩下的部分在交换下是确定的，正如@thm:spcc-normal-form的证明中那样。对含$n$个字母的词，第一步至多需要$n^2$次比较；第二步按程序的简单写法，至多需要$n^3$的常数倍。

在程序中，字母用数字表示：$2v$代表顶点$v$，$2v + 1$代表它的逆。所以`x^1`是`x`的逆。

```go file=examples/G17/cubes/raag.go region=reduce
// Reduce cancels each letter against the last letter of the word before it that blocks it.
func (g Graph) Reduce(w []Letter) []Letter {
    var out []Letter
    for _, x := range w {
        i := len(out) - 1
        for i >= 0 && g.Joined(out[i], x) {
            i--
        }
        if i >= 0 && out[i] == x^1 {
            out = slices.Delete(out, i, i+1)
        } else {
            out = append(out, x)
        }
    }
    return out
}
```

对路径$a, b, c, d$和顺序$a, a^{-1}, b, b^{-1}, \dots$，程序给出这些正规形。大写字母表示逆元。

| 词 | 标准形式 | 词 | 标准形式 |
|---|---|---|---|
| $cabACB$ | 空集 | $abcABC$ | $acAC$ |
| $adAD$ | $adAD$ | $dacDbA$ | $dacDAb$ |
| $bacBC$ | $a$ | $cbaBdC$ | $caCd$ |

::: algorithm alg:spcc-complete (一图说明$g \notin H$)
输入：图$\Gamma$，紧复形$X$，用箭头表$\sigma_x$给出的到$S_\Gamma$的局部等距，一个顶点$x_0$，一个词$w$。输出：定义有限覆盖的置换$\tau_v$，以及词的终点$y$。

1. 沿$w$从$x_0$出发。如果$q$处缺少标有字母$z$的箭头，就找出从$q$出发、沿标有与$z$相连的字母的箭头能到达的所有顶点。给每个这样的顶点加一个副本，复制副本之间的箭头，并从每个顶点给它的副本加一条标有字母$z$的箭头。
2. 设$y$是路径的终点。对每个$v \in V$，从每个没有$v$的箭头指向的顶点出发，沿$v$的箭头走。再从最后一个顶点向第一个顶点加一条箭头。
3. 返回箭头和$y$。如果$y \neq x_0$，那么$w$不在$H$中，且$x_0$的稳定子是有限指数的子群，它包含$H$，但不包含$w$。
:::

第一步是@lem:spcc-attach，第二步是@thm:spcc-completion。在下面的程序清单中，`Step[x][p]`是从$p$出发、标有字母$x$的箭头的终点；若没有，则为$-1$。

```go file=examples/G17/cubes/complete.go region=close
// Close adds an arrow from the end of each longest path of arrows with one letter to its start.
func (p *Partial) Close() {
    for v := range p.G {
        x := Letter(2 * v)
        for start := range p.Step[x] {
            if p.Step[x^1][start] >= 0 {
                continue
            }
            end := start
            for p.Step[x][end] >= 0 {
                end = p.Step[x][end]
            }
            p.join(end, x, start)
        }
    }
}
```

如果$X$只有一个顶点，该算法说明：非空的约化词不等于$1$。下表给出片数。

| $\Gamma$ | 单词 | 电子表格 | $\Gamma$ | 单词 | 电子表格 |
|---|---|---|---|---|---|
| 路径 $a, b, c$ | $acb$ | $6$ | 路径 $a, b, c, d$ | $abcd$ | $8$ |
| 路径 $a, b, c, d$ | $adAD$ | $5$ | 三角形 | $abc$ | $8$ |
| 路径 $a, b, c, d$ | $acbd$ | $8$ | 循环 $a, b, c, d, e$ | $acebd$ | $6$ |

对于三角形，词$abc$需要整个立方体。作为测试，程序取了一个四顶点路径和四、五顶点的圈，各试了$750$个含$8$个字母的随机词和$250$个按构造等于$1$的较长词。对每个词，程序先约化它，再补全所得结果的路径。所有情形下，新箭头都是置换，且相连的字母可以交换。该词对起点的作用与它的约化词相同，并且它固定起点，当且仅当约化词为空。最大的覆盖有$25$片。

同一文件夹中的另一个程序找出平方复形的超平面，并检验@def:spcc-special中的四个条件。它确认了@ex:spcc-genus-two中关于曲面的断言，以及关于 Klein 瓶和@fig:spcc-pathologies中四幅图的断言。

::: check chk:spcc-computing
1. 对$c\,a\,b\,a^{-1}c^{-1}b^{-1}$和路径$a, b, c, d$，手算@alg:spcc-normal-form的第一步。每读完一个字母后，$r$是什么？
2. 为什么@alg:spcc-complete的第二步要在一个没有$v$的箭头指向的顶点处加一个圈？
:::
