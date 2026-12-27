---
title: 本章小结
---

- 对称密码是一个三元组$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$（@def:secd-cipher），且只有密钥是保密的（@def:secd-kerckhoffs）。字母计数可以攻破有$26!$个密钥的替换密码，而重合指数可以找出维吉尼亚密文的周期（@alg:secd-coincidence）。
- 完美保密性是指消息与密文相互独立，或者说任意两条消息的密文具有同一分布（@prop:secd-perfect-forms）。
- 有限群上的一次性密码本具有完美保密性（@thm:secd-one-time-pad）。每个完美保密的密码的密钥数都至少与消息数一样多（@thm:secd-shannon）。
- 安全博弈规定对手可以做什么、能看到什么以及何时获胜（@def:secd-game）。一次猜测的优势是两个世界之差的一半（@prop:secd-two-forms）。
- 两种分布的最优区分器以总变差距离作为其优势（@prop:secd-tv-optimal），而任何映射都不会增大它（@prop:secd-tv-map）。
- 在含$k$步的混合论证中，某一步至少具有$1/k$的优势，而随机选取的一步恰好具有这个平均优势（@thm:secd-hybrid）。
- 高效是指在$\lambda$中的多项式时间内完成，而可忽略是指最终低于每个$\lambda^{-c}$（@def:secd-efficient，@def:secd-negligible）。求和需要一个公共的界（@prop:secd-negligible-rules）。
- 归约把对手变成一个求解另一个问题的算法，并带有代价和损失（@def:secd-reduction）。单消息安全性可推出损失为 2 的语义安全性（@thm:secd-semantic）。
- 两个在$F$之外一致的博弈至多相差$\Pr[F]$（@lem:secd-difference）。
- 对$\log(1/\delta)/(2\varepsilon^2)$次运行取多数，可使猜测正确，例外概率至多为$\delta$（@thm:secd-amplify）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ | 一个密码，包含其生成密钥、加密和解密的算法 | @sec:secd-opening |
| $x \leftarrow S$ | 从有限集合$S$中均匀作出的随机选择 | @sec:secd-opening |
| $m \oplus k$ | 两个等长字的异或，即逐位模 2 相加 | @sec:secd-perfect |
| $\Pr[A]$ | 安全博弈中某个事件的概率 | @sec:secd-games |
| $\mathsf{G}$ | 一个安全博弈 | @sec:secd-reductions |
| $\mathcal{A}$，$\mathcal{C}$ | 安全博弈中的对手和挑战者 | @sec:secd-games |
| $\mathrm{Adv}(\mathcal{A})$ | 对手或区分器的优势 | @sec:secd-games |
| $\Delta(X, Y)$ | 两种分布的总变差距离 | @sec:secd-distinguish |
| $H_i$ | 混合论证中的混合体$H_0, \ldots, H_k$ | @sec:secd-distinguish |
| $\lambda$，$1^\lambda$ | 安全参数，以及每个算法都会得到的由$\lambda$个 1 组成的字 | @sec:secd-efficient |
| $\mathcal{B}$ | 一个归约，即运行另一个对手的对手 | @sec:secd-reductions |
