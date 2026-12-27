---
title: 练习
---

> 本节为节选，部分内容未收录。










::: exercise exr:symc-field {level=1}
手工在 AES 的域$\mathbb{F}_{256}$中计算。

1. 计算$\texttt{57} \cdot \texttt{02}$、$\texttt{57} \cdot \texttt{04}$，一直到$\texttt{57} \cdot \texttt{80}$，然后证明$\texttt{57} \cdot \texttt{83} = \texttt{c1}$。
2. 用同样的方法检验$\texttt{ca}$是$\texttt{53}$的逆。
:::

::: exercise exr:symc-ctr-inverse {level=1}
1. 写出计数器模式的$\mathrm{Dec}(k, N \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell)$，并验证它能还原消息。为什么接收方永远不需要$E_k^{-1}$？
2. 本只想得到一条长消息的第 1000 个字节，其中第一个字节编号为 0。对于$\nu = 96$和$t = 32$，他需要 AES 的哪个输入，输出中又是哪个字节？
3. 如果$E_k$是一个不是置换的伪随机函数，计数器模式还安全吗？@eq:symc-ctr-bound的哪一项会改变？
:::
















































::: exercise exr:symc-many {level=3}
证明@prop:symc-many。对于$0 \le i \le q$，设$H_i$是一个游戏：前$i$对用$\mathrm{Enc}(k, m_1^j)$来回答，其余各对用$\mathrm{Enc}(k, m_0^j)$来回答。说明如果$\mathcal{A}$发送的对数少于$q$，$\mathcal{B}$会怎么做。
:::









::: exercise exr:symc-mixcolumns {level=3}
1. 设$A$是域上的$r$阶矩阵，且$A$的每个方子阵都可逆。证明对每个$u \ne 0$，$\operatorname{wt}(u) + \operatorname{wt}(Au) \ge r + 1$成立。
2. @eq:symc-mix的矩阵$M$是循环移位矩阵$P$的多项式。计算$M^2$和$M^4$，并推出$\det M = 1$和$M^{-1} = M^3$。
3. $M$的一个方子阵的阶为 1、2、3 或 4。证明这 69 个行列式都不为 0。对阶为 3 的情形使用第 2 部分，对阶为 2 的情形使用循环移位。
4. 完成@prop:symc-mixcolumns的证明。
:::































::: exercise exr:symc-lean {level=2 lean=true}
把一个填充值加两次就还原出消息，所以对每个加填充值的密码，$\mathrm{Dec}(k, \mathrm{Enc}(k, m)) = m$都成立。在 Lean 中，一个$n$位的字是从`Fin n`到`Bool`的函数，而`xor`是两个比特的和。用`Bool.xor_assoc`和`Bool.xor_self`证明这一论断。

```lean
example {n : ℕ} (m pad : Fin n → Bool) :
    (fun i => xor (xor (m i) (pad i)) (pad i)) = m := by
  sorry
```
:::
