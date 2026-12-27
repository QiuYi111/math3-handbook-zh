---
title: 对角线引理
---

康托尔的对角线论证（@thm:cantor-diagonal）列出序列$f(0), f(1), \dots$，并沿对角线读表，得到$f(k)_k$。同样的思路把公式代替序列，就得到谈论自身哥德尔数的句子。把带一个自由变量的公式$\chi(x)$按编号列出，再把每个公式作用于所有数的数字符号。对角线上的项是把编号为$m$的公式作用于数字符号$\bar{m}$，这正是函数$\mathrm{diag}$所做的。@fig:inc-diagonal展示了这两张表。

::: figure fig:inc-diagonal {fig=f2-inc-diagonal width=0.95}
两条对角线。左图：康托尔论证的表格，第$k$行是序列$f(k)$，对角线上的项$f(k)_k$已标出。右图：公式的表格，第$m$行是编号为$m$的公式$\chi_m(x)$，第$n$列是句子$\chi_m(\bar{n})$，对角线上的项$\chi_m(\bar{m})$已标出。函数$\mathrm{diag}$把$\chi_m$的编号映到$\chi_m(\bar{m})$的编号。
:::

康托尔改变每个对角线上的项，找出一个缺失的行。对角线引理则把公式$\psi$作用于对角线，找出这样一行：该行对角线上的项所说的，正是$\psi$对它所说的。

::: theorem thm:inc-diagonal (对角线引理)
对$\mathcal{L}_A$中每个带一个自由变量$y$的公式$\psi(y)$，都有一个句子$\sigma$，使得
$$ \mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner}) . $$
:::

证明使用@sec:inc-representable中的公式$\mathrm{Diag}(x, y)$，它在$\mathsf{Q}$中表示$\mathrm{diag}$。这是证明中唯一用到@prop:inc-representability的地方。

::: proof
如有必要，修改$\psi$的约束变量名，使$x$不在$\psi$中出现。设
$$ \chi(x) = \exists y \, \bigl( \mathrm{Diag}(x, y) \wedge \psi(y) \bigr) , $$
令$m = \ulcorner \chi \urcorner$，并令$\sigma = \chi(\bar{m})$。于是$\sigma$是句子$\exists y \, (\mathrm{Diag}(\bar{m}, y) \wedge \psi(y))$，且由$\mathrm{diag}$的定义，
$$ \mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner = \ulcorner \sigma \urcorner . $$
因为$\mathrm{Diag}$表示$\mathrm{diag}$，
$$ \mathsf{Q} \vdash \forall y \, \bigl( \mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \sigma \urcorner} \bigr) . $$
在$\mathsf{Q}$中论证。假设$\sigma$，取$y$使$\mathrm{Diag}(\bar{m}, y)$且$\psi(y)$。于是$y = \overline{\ulcorner \sigma \urcorner}$，由等式规则得$\psi(\overline{\ulcorner \sigma \urcorner})$。反过来，假设$\psi(\overline{\ulcorner \sigma \urcorner})$。那么$y = \overline{\ulcorner \sigma \urcorner}$满足$\mathrm{Diag}(\bar{m}, y)$和$\psi(y)$，由${\exists}\mathrm{I}$得$\sigma$。结合${\to}\mathrm{I}$和${\wedge}\mathrm{I}$，这两个推导给出$\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$。
:::

句子$\sigma$称为$\psi$的一个*不动点*。它不含自身哥德尔数的数字符号，也不可能含：含有数字符号$\bar{n}$的字符串有$n$个以上的符号，所以它的哥德尔数大于$n$。相反，它含有$\chi$的编号$m$，以及一个说明$\mathrm{Diag}$，说明怎样由$m$算出$\ulcorner \sigma \urcorner$。这个结果就是**对角线引理**。它对每个包含$\mathsf{Q}$的理论都成立，并且在$\mathfrak{N}$中成立：$\mathfrak{N} \models \sigma$当且仅当$\mathfrak{N} \models \psi[\ulcorner \sigma \urcorner]$。

包含更多自由变量的公式也有对角线引理，证明相同：对每个$\psi(y, z_1, \dots, z_j)$，都存在$\chi(z_1, \dots, z_j)$使$\mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j)$。我们只需要带一个变量的版本。

程序也能做同样的事。程序可以打印出自己的文本：它保存一个带空位的模板，把模板本身作为引文填入空位，然后把填好的模板打印出来。模板起$\chi$的作用，把引文填入空位起$\mathrm{diag}$的作用。

::: check chk:inc-diagonal
1. 将对角引理应用于$\psi(y) = (y = y)$。固定点说明了什么？它在$\mathfrak{N}$中成立吗？
2. 证明中使用了${\exists}\mathrm{I}$一次。它将$y$替换为哪个项？
3. 证明在哪里用到了这一点：$\mathsf{Q}$证明了$\mathrm{diag}$的值，而不只是$\mathrm{Diag}$在$\mathfrak{N}$中定义了它的图像？
:::
