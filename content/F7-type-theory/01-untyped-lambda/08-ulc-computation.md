---
title: 链接：计算
---

本节对应F5；F5第五章把λ演算用作计算模型。本节说明：能计算一切的演算不能充当逻辑，因此下一章引入类型。后续章节不依赖本节。

## 计算 {#sec:ulc-link-f5 link=F5}

数字可以编码成项。用$f^n x$表示$f(f(\cdots(f x)\cdots))$，其中$f$有$n$个，使得$f^0 x = x$。数字$n$的丘奇数是项$\overline{n} = \lambda f.\lambda x.f^n x$，它把函数应用$n$次。因此，$\overline{0} = \lambda f.\lambda x.x$、$\overline{1} = \lambda f.\lambda x.f x$和$\overline{2} = \lambda f.\lambda x.f(f x)$。于是算术就是一组项。后继$\lambda n.\lambda f.\lambda x.f(n f x)$比$n$多应用$f$一次；@sec:ulc-strategies的表中第19行表明，它在三步内把$\overline{1}$变为$\overline{2}$。项$\overline{m}\,\overline{n}$把函数“应用$f$$n$次”应用$m$次，因此计算$\overline{n^m}$。第9行是$\overline{2}\,\overline{2}$的情形：正常顺序得到$\lambda x.\lambda x'.x(x(x(x x')))$，它就是把$\overline{4}$中的绑定变量换成了别的名字。

一个程序也需要循环，而λ演算通过自应用获得循环。令 $W = \lambda x.f(x x)$。则 $Y f \to_\beta W W \to_\beta f(W W)$，且 $f(Y f) \to_\beta f(W W)$，所以
$$ Y f =_\beta f(Y f). $$
所以，对每个项$f$，$Y f$都是$f$的不动点。有了$Y$，函数就能调用自身，就像递归定义那样。当$f$是变量时，项$Y f$没有规范形（表第16行）：在正常顺序下，第一步之后每一步都会多出一个$f$的副本。

自然数上的部分函数是λ可定义的，如果存在某个项$F$，它做两件事。它把每个$\overline{n}$送到$n$处函数值对应的数词（如果函数在该处有定义），送到没有规范形的项（如果函数在该处没有定义）。丘奇提出，λ可定义的函数恰好是能由算法计算的函数[@church1936a]；图灵证明，它们恰好是他的机器能计算的函数[@turing1937]。F5第五章证明，λ可定义的函数恰好是它第一章的可计算函数。

这对本章有两个后果。第一，有些可计算函数是部分函数，所以有些项没有规范形，正如$\Omega$在@prop:ulc-omega中所表明的。第二，没有算法能判定一个项是否有规范形[@church1936a]，所以对无类型项来说，没有简单的条件能区分出会终止的项。

这对逻辑是致命的。丘奇把他1932年的演算当作逻辑的基础，其中的公式就是项[@church1932]。像$Y f$这样的不动点让公式能谈论自身；克莱尼和罗瑟证明了，丘奇和柯里的逻辑系统都是不一致的[@kleenerosser1935]。幸存下来的是演算中不涉及逻辑的部分，也就是本章的主题；按@prop:ulc-unique-normal-form第3部分的含义，它是一致的。

办法是给每个项一个类型，并且仅当$N$的类型与$M$的类型匹配时才允许$M N$。于是$x x$没有类型，因为$x$需要同时具有类型$A$和类型$A \to B$。下一章定义简单类型λ演算，并证明每个有类型的项都是强规范化的。Lean 就是这样给项赋类型的，它拒绝项$\lambda x.x x$：

```lean
#check fun x => x x
```

```text
D.lean:1:16: error: Function expected at
  x
but this term has type
  ?m.1

Note: Expected a function because this term is being applied to the argument
  x
fun x => ?m.3 : (x : ?m.1) → ?m.4 x
```

Lean 给$x$一个未知类型`?m.1`，发现`x`被应用到一个参数上，但它的类型不是函数类型，于是报错并停止。
