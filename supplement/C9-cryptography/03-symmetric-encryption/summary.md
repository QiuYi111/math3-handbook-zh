---
title: 小结
---

> 本节为节选，部分内容未收录。

- 流密码加上一个由短密钥计算出的填充$G(k)$。如果$G$是安全的伪随机生成器（@prop:symc-stream-secure），那么它对一条消息是安全的。同一填充下的第二条消息会带来$m \oplus m'$（@eq:symc-two-time），所以每条消息都需要一个新的随机数。ChaCha20 用加法、异或和循环移位来混合其状态（@alg:symc-chacha20）。
- 在选择明文博弈中，敌手可以请求密文（@def:symc-cpa）。不使用随机选择的加密在其中会失败（@prop:symc-deterministic）。一对与$q$对一样有效，最多相差因子$q$（@prop:symc-many）。
- 在随机输入上求值的伪随机函数可提供 CPA 安全性，损失为$q(q-1)/2^{n+1}$（@thm:symc-prf-encryption）。有一种攻击的损失接近这个值（@ex:symc-collision）。
- AES 的密钥长为 128 位，共有十轮，每轮分四步（@alg:symc-aes）。它的 S 盒使每个差分扩散开，盒中没有大于 4 的表项（@prop:symc-sbox）。它的矩阵的分支数为 5（@prop:symc-mixcolumns）。
- 对每个分组分别加密时，相同的明文分组会得到相同的密文分组（@ex:symc-ecb）。计数器模式和 CBC 模式的 CPA 安全性损失量级为$\sigma^2/2^n$（@thm:symc-ctr，@thm:symc-cbc）。所以 64 位的分组太短了（@ex:symc-sizes）。
- 在选择密文攻击中，敌手还可以请求解密（@def:symc-cca）。任何只加填充的密码都无法通过（@prop:symc-malleable）。关于填充的回答只要有 1 位，就能在约 2056 次查询后解密一个 CBC 分组（@alg:symc-padding-oracle）。



- 一个列与它在 MixColumns 下的像构成一个码字；该码字属于长度为 8 的 MDS 码。其最小距离为 5，这就是分支数（@prop:symc-branch-code）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $x \lll s$ | 将 32 位的字循环移位$s$位 | @sec:symc-opening |
| $F_k$ | 一个带密钥的函数，这里是用密钥$k$的伪随机函数 | @sec:symc-cpa |
| $n$, $\kappa$ | 分组密码的分组长和密钥长 | @sec:symc-aes |
| $E_k$ | 分组密码$E$在密钥$k$下的分组置换 | @sec:symc-aes |
| $M$ | AES 中 MixColumns 的矩阵 | @sec:symc-aes |
| $S$ | 一个 S 盒 | @sec:symc-aes |
| $\operatorname{wt}(u)$ | $u$中非零项的个数 | @sec:symc-aes |
| $c_1 \,\|\, c_2$ | 前后相接的两个字 | @sec:symc-modes |
| $\nu$ | 计数器模式中 nonce 的长度 | @sec:symc-modes |
| $\sigma$ | 全部消息的分组总数 | @sec:symc-modes |


