---
title: 函数外延性
---

恒等类型的函数外延性是如下命题：
$$ \Pi f\,g{:}(\Pi x{:}A.\,B\,x).\,(\Pi x{:}A.\,\mathrm{Id}(f\,x, g\,x)) \to \mathrm{Id}(f, g). $$
其逆命题是一个定理：由$p : \mathrm{Id}(f, g)$，项$\mathrm{ap}_{\lambda h.\,h\,x}(p)$的类型是@prop:idty-ap，对每个$x$它都是从$f\,x$到$g\,x$的路径。

这个命题本身无法用第11.2节的规则证明。霍夫曼在其学位论文[@hofmann1997]中研究了这一缺口，以及如何向内涵类型论加入外延原理。一种论证利用规范性：在无公理的理论中，每个恒等类型的闭项都归约到某个$\mathrm{refl}$。取$f = \lambda n.\,n + 0$和$g = \lambda n.\,0 + n$，其定义域为$\mathbb{N}$，其中加法对第二个参数递归。对$n$归纳，得到$\Pi n.\,\mathrm{Id}(f\,n, g\,n)$的闭证明。如果函数外延性是一个闭项，它就会给出$\mathrm{Id}(f, g)$的闭项，从而得到$\mathrm{refl}_f : \mathrm{Id}(f, g)$和$f \equiv g$。但$f$归约到$\lambda n.\,n$，而$\lambda n.\,0 + n$是另一个正规形式。

Lean 不把函数外延性当作公理。它从 F4 的商类型证明了定理`funext`，如@prop:sfq-funext-from-quot所示，Lean 4.36.0 的报告如下：

```text
#print axioms funext
'funext' depends on axioms: [Quot.sound]
```

这一证明并不来自`Eq`的规则：它把函数移到商中，在那里`Quot.sound`使逐点相等的函数相等。所以公理`Quot.sound`为 Lean 补上了规则所缺少的相等性的外延部分。

第8章在一处用到了这个原理。@def:indt-w-type的 W 型在每个节点有一个分支函数，两棵逐点分支都相等的树，只有借助函数外延性才相等。因此，把 ℕ 编码为 W 型只有在有函数外延性时才是等价（@prop:indt-nat-w），@thm:indt-w-initial的唯一性部分也是如此。第11.6节指出，单值公理蕴含函数外延性（@thm:idty-ua-funext）。
