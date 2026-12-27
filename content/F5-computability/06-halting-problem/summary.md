---
title: 本章小结
---

- 可计算函数$f$的索引是满足$\varphi^{(k)}_e = f$的数$e$，而$W_e$是$\varphi_e$的定义域（@def:halt-index，@fig:halt-numbering）。填充引理给出一个原始递归函数$\operatorname{pad}$，满足$\varphi_{\operatorname{pad}(e)} = \varphi_e$和$\operatorname{pad}(e) > e$，因此每个可计算函数都有无穷多个索引（@prop:halt-padding）。
- 通用函数$\Phi_k(e, x) \simeq \varphi^{(k)}_e(x)$是可计算的（@def:halt-universal，@thm:halt-universal）。解释器把寄存器保存在$G = 2^{R_0} 3^{R_1} 5^{R_2} \cdots$中，运行中的每一步都进行一轮（@alg:halt-universal，@fig:halt-universal，@fig:halt-universal-trace）。
- s-m-n 定理：原始递归函数$s^m_n$固定一个程序的前$m$个输入，$\varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y)$（@thm:halt-smn，@alg:halt-smn，@fig:halt-smn）。
- 由对角线论证，停机集$K = \{ e : \varphi_e(e) \downarrow \}$不可判定；由本卷的第一个归约，$K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}$也不可判定（@def:halt-halting-set，@thm:halt-halting，@prop:halt-pairs，@fig:halt-opening，@fig:halt-diagonal）。
- 没有全可计算函数能给出$K$上运行时间的上界（@prop:halt-time-bound）。忙海狸函数$\Sigma$最终会超过每个全可计算函数（@thm:halt-busy-beaver，@fig:halt-busy-beaver）。有些偏可计算函数没有全可计算的扩展（@thm:halt-no-extension）。
- 兰兰轮流运行所有计算，因此一个程序会列出$W_e$和$K$，尽管没有任何程序能判定$K$（@alg:halt-dovetail，@prop:halt-dovetail，@fig:halt-dovetail）。
- 编译器和证明助手接受一些程序，拒绝其余程序，或将其余程序留作未决；考拉兹问题是一个未解决的停机问题（@fig:halt-collatz）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W_e$ | 函数$\varphi_e$的定义域，即函数$P_e$能停止运行的所有输入集合 | @sec:halt-indices |
| $\operatorname{pad}(e)$ | $P_e$的个数后接一个$\mathrm{halt}$，是同一函数的指数 | @sec:halt-indices |
| $\Phi_k(e, x)$ | $k$个变量的普遍函数，$\varphi^{(k)}_e(x)$ | @sec:halt-universal |
| $\Phi(e, x)$ | 一元的普遍函数，$\Phi_1(e, x)$ | @sec:halt-universal |
| $s^m_n(e, a)$ | $P_e$的个数，其前$m$个输入固定为$a$ | @sec:halt-smn |
| $K$ | 停机集，即具有$e$的数字$\varphi_e(e)$所定义的集合 | @sec:halt-halting |
| $K_0$ | 停机集对数对，定义为$\pi(e, x)$与$\varphi_e(x)$的数值 | @sec:halt-halting |
