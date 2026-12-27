---
title: 本章小结
---

- 对 $A \subseteq \{0, 1\}^*$，以下条件等价：多项式规模的电路判定 $A$；有一台机器在多项式时间内，借助仅依赖于 $|x|$ 的多项式长度提示词判定 $A$（@thm:ckts-advice）。这类集合构成类 $\mathrm{P/poly}$。
- 若 $T(n) \geq n + 1$，则 $\mathrm{DTIME}(T)$ 中每个集合都有 $O(T \log T)$ 个门的电路（@thm:ckts-from-machines）。$\mathrm{CVP}$ 是 P-完全的（@thm:ckts-cvp）。
- 如果 $\mathrm{E}$ 中包含一个集合，它对某个 $\varepsilon > 0$ 和所有充分大的 $n$ 都需要超过 $2^{\varepsilon n}$ 个门，那么 $\mathrm{BPP} = \mathrm{P}$（@thm:ckts-impagliazzo-wigderson，已陈述）。
- 对于 $n \geq 6$，超过一半的 $n$ 变量函数需要超过 $2^n / (2n)$ 个门（@thm:ckts-shannon）。对于 $n \geq 1$，每个函数都有一个门数至多为 $13 \cdot 2^n / n$ 的电路（@prop:ckts-upper）。
- $\mathrm{BPP} \subseteq \mathrm{P/poly}$（@thm:ckts-adleman）。若$\mathrm{NP} \subseteq \mathrm{P/poly}$，则$\mathrm{PH} = \Sigma_2^p$（@thm:ckts-karp-lipton）。若$\mathrm{EXP} \subseteq \mathrm{P/poly}$，则$\mathrm{EXP} = \Sigma_2^p$（@thm:ckts-meyer）。
- 对每个 $k \geq 1$，$\Sigma_2^p$ 中都有某个集合，对任意 $c$，都没有门数至多为 $c \, n^k + c$ 的电路（@thm:ckts-kannan）。
- $\mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2$（@thm:ckts-nl-nc）。若一个 P-完全集属于 $\mathrm{NC}$，则 $\mathrm{P} = \mathrm{NC}$（@prop:ckts-p-complete）。
- 不含 $\oplus$ 门和 $\leftrightarrow$ 门、深度为 $D$ 的电路，有一个宽度为 $5$、长度至多为 $4^D$ 的分支程序（@thm:ckts-barrington）。可解群中的置换不能给出这样的证明（@prop:ckts-solvable）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C(x)$ | 电路 $C$ 对词 $x$ 的输出值 | @sec:ckts-classes |
| $u \oplus v$ | 当两个比特中恰好一个为 $1$ 时输出 $1$ 的门 | @sec:ckts-opening |
| $u \leftrightarrow v$ | 当两个比特相等时输出 $1$ 的门 | @sec:ckts-opening |
| $\mathrm{P/poly}$ | 多项式规模电路判定的集合 | @sec:ckts-classes |
| $\mathrm{CVP}$ | 电路$C$与词$x$的配对$C(x) = 1$ | @sec:ckts-machines |
| $G_n$ | 生成器的函数产生长度为 $n$ 的词 | @sec:ckts-machines |
| $N(n, S)$ | $S$个门的输入为$n$个输入时的列表数量 | @sec:ckts-counting |
| $S_n$ | 含$n$个变量的函数的规模最大值 | @sec:ckts-counting |
| $L_k$ | Kannan 为指数$k$构造的集合 | @sec:ckts-kannan |
| $\mathrm{NC}^i$ | 对数空间均匀电路深度为 $O((\log n)^i)$ 的集合 | @sec:ckts-depth |
| $\mathrm{NC}$ | 兰兰所学的各类课程$\mathrm{NC}^i$对于$i \geq 1$ | @sec:ckts-depth |
| $\mathrm{AC}^i$ | 具有对数空间均匀电路的集合，电路深度为 $O((\log n)^i)$，门为 $\wedge$ 和 $\vee$，节点数量任意 | @sec:ckts-depth |
| $M_j$ | 配置对的表格，路径步数最多为 $2^j$ 步 | @sec:ckts-depth |
| $(v_t, g_t, h_t)$ | 分支程序的一条指令：若$v_t = 1$则应用$g_t$，若$v_t = 0$则应用$h_t$ | @sec:ckts-barrington |
| $A_5$ | 五个点的$60$个偶排列构成的群 | @sec:ckts-barrington |
