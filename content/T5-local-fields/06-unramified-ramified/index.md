---
title: 无分歧扩张与完全分岔扩张
---

$\mathbb{Q}_2$有多少个二次扩张？平方类可以回答这个问题：共有八个平方类（@ex:lcdv-square-classes-two），除$1$所在的类外，其余都给出一个域。@fig:lunr-opening展示了这七个域。其中一个与其他不同。

::: figure fig:lunr-opening {fig=t5-lunr-opening width=0.95}
$\mathbb{Q}_2$的七个二次扩张$\mathbb{Q}_2(\sqrt d)$。对于$d = 5$，剩余域从$\mathbb{F}_2$扩大到$\mathbb{F}_4$，此时$e = 1$、$f = 2$。对于其余六个$d$，出现一个新的层次$\frac12$，此时$e = 2$、$f = 1$。每个域下方的数是该域整数环的一个生成元的最小多项式，其判别式的赋值。
:::

扩张可以向两个方向发展：在剩余域中，或在值群中。本章研究这两种纯粹的情形。若只有剩余域扩大，该扩张就相当于剩余域的扩张，没有其他需要了解的内容。若只有值群扩大，该扩张由某个艾森斯坦多项式的根生成。

每个局部域的有限扩张都由这两个步骤构成。因此可以列出所有小次数的扩张。最后我们用它们进行计算。

## 目标

学完本章后，你可以：

- 用单位根描述局部域的所有非分歧扩张，并描述 Frobenius 自同构的作用；
- 把有限扩张分成无分歧的一步和完全分岔的一步。
- 用艾森斯坦多项式求统一化元和整数环；
- 用一个统一化元的根写出驯分歧扩张，并计算它的伽罗瓦群；
- 说明特征为$0$的局部域为什么每个次数只有有限多个扩张，并列举小次数时的这些扩张；
- 求$e$、$f$以及$\mathbb{Q}_p$上单位根域的整数环。

## 预备知识

你需要第3章的Hensel引理的各形式（@thm:lhen-factorization、@prop:lhen-newton、@prop:lhen-powers）以及单位根（@prop:lhen-roots-of-unity）。你需要第4章的单位滤过（@prop:lcdv-filtration）和平方类（@cor:lcdv-square-classes）。你需要第5章的公式$n = ef$及其基（@thm:lext-ef）、牛顿多边形（@thm:lext-newton-polygon）和近似多项式（@prop:lext-near-polynomials）。还需要A5的有限域和伽罗瓦理论。

本章中，$K$是一个带离散赋值$v_K$的完备域，赋值环为$\mathcal{O}_K$，统一化元为$\pi$，剩余域为$k$。我们固定一个代数闭包$\bar K$，带上@cor:lext-conjugates的绝对值。除非另有说明，$K$的所有代数扩张都是$\bar K$的子域。我们用$v$表示把$v_K$延拓到$\bar K$的赋值。因此$v(\pi) = 1$，有限扩张$L$的统一化元$\Pi$满足$v(\Pi) = \frac1e$。$L$的剩余域是$\ell$。
