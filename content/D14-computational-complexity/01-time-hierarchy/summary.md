---
title: 本章小结
---

- $\mathrm{DTIME}(T)$ 包含那些由具有只读输入带和任意数量工作带的机器在时间 $O(T(n))$ 内判定的集合。当 $T(n) \geq n + 1$ 时，有 $\mathrm{TIME}(T) \subseteq \mathrm{DTIME}(T) \subseteq \mathrm{TIME}(T^2)$（@prop:tihi-one-tape）。
- 设 $T(n) \geq n + 1$，且 $\varepsilon > 0$。运行时间为 $T$ 的机器可以用一台最多执行 $(1 + \varepsilon) n + \varepsilon \, T(n) + c$ 步的机器代替（@thm:tihi-speedup）。
- 时间可构造的界限可以用作时钟（@lem:tihi-clock）。$\mathrm{P}$ 有一个带时钟的机器表（@prop:tihi-clocked-list）。
- 如果 $T$ 是时间可构造的，那么一台有两工作带的盲机器能在时间 $O(T \log T)$ 内判定 $\mathrm{DTIME}(T)$ 中的每个集合（@thm:tihi-hennie-stearns）。通用机器模拟 $M_\alpha$ 的 $t$ 步，需要 $c \, |\alpha| + c_u (1 + t \log t)$ 步（@cor:tihi-universal）。
- 若 $f(n) \geq n + 1$，且若 $g$ 是时间可构造的，且若 $f(n) \log f(n) = o(g(n))$，则 $\mathrm{DTIME}(f) \subsetneq \mathrm{DTIME}(g)$（@thm:tihi-time-hierarchy）。所以 $\mathrm{P} \subsetneq \mathrm{EXP}$（@cor:tihi-p-exp）。
- 集合 $K_{\mathrm{EXP}}$ 是 EXP-完全的，且不属于 $\mathrm{P}$（@prop:tihi-exp-complete）。
- 若$f$和$g$是时间可构造的，若$f$是非递减的，且若$f(n + 1) = o(g(n))$，则$\mathrm{NTIME}(f) \subsetneq \mathrm{NTIME}(g)$（@thm:tihi-ntime-hierarchy）。所以$\mathrm{NP} \subsetneq \mathrm{NEXP}$（@cor:tihi-np-nexp）。
- 对于每个满足 $r(m) \geq m$ 的可计算 $r$，存在一个可计算的 $t$，满足 $t(n) \geq n + 1$，且其后有一个间隙（@thm:tihi-gap）。对于每台机器以及除了有限多个之外的所有 $x$，若它在 $x$ 上的运行在 $r(t(|x|))$ 步内停机，则一定在 $t(|x|)$ 步内停机。所以，如果没有 $g$ 是时间可构造的这一条件，时间层次定理就不成立。
- 若 $\mathrm{P} = \mathrm{NP}$，则 $\mathrm{EXP} = \mathrm{NEXP}$。若 $\mathrm{DTIME}(n^2) = \mathrm{NTIME}(n^2)$，则对每个满足 $T(n) \geq n^2$ 的时间可构造的 $T$，有 $\mathrm{DTIME}(T) = \mathrm{NTIME}(T)$（@prop:tihi-padding）。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{DTIME}(T)$ | 一台有若干条磁带的机器在时间 $O(T(n))$ 内判定的集合 | @sec:tihi-machines |
| $M_\alpha$, $M_i$ | 编码为$\alpha$的机器，以及编码为第$i$个词的机器 | @sec:tihi-machines |
| $\langle x, y \rangle$ | 两个词组成的对，记作一个词 | @sec:tihi-machines |
| $\operatorname{bin}(m)$, $\ell(m)$ | $m$的二进制表示，及其位数 | @sec:tihi-clocks |
| $P_j$, $p_j$ | $\mathrm{P}$ 的列表中的第 $j$ 台带时钟的机器，及其时间界限 | @sec:tihi-clocks |
| $\nu(t)$ | 最大的 $\nu$ 使得 $2^\nu$ 能整除 $t$ | @sec:tihi-universal |
| $e_i$ | 区域$i$的过剩量 | @sec:tihi-universal |
| $\mathrm{E}$, $\mathrm{EXP}$ | 在时间 $2^{O(n)}$ 内判定的集合，以及在时间 $2^{p(n)}$ 内判定的集合，其中 $p$ 是多项式 | @sec:tihi-hierarchy |
| $K_{\mathrm{EXP}}$ | 以二进制表示时间的有界停机问题 | @sec:tihi-hierarchy |
| $\mathrm{NTIME}(T)$ | 在时间$O(T(n))$内被非确定性机器决定的集合 | @sec:tihi-ntime |
| $\mathrm{NE}$, $\mathrm{NEXP}$ | 非确定性机器在时间 $2^{O(n)}$ 内判定的集合，以及在时间 $2^{p(n)}$ 内判定的集合，其中 $p$ 是多项式 | @sec:tihi-ntime |
