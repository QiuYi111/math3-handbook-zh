---
title: 椭圆曲线密码学与 Lenstra 因子分解算法
---

> 本节为节选，部分内容未收录。

取$\mathbb{F}_{101}$上$y^2 = x^3 + x + 1$中的点$G = (8, 4)$，并将它与自身反复相加。倍数$2G = (91, 1)$、$3G = (89, 33)$、$4G = (21, 30)$在网格中跳跃，看不出规律（@fig:eccr-opening）。七次群运算把$G$变为$66G = (32, 28)$。从$(32, 28)$回到数 66 似乎需要搜索。

::: figure fig:eccr-opening {fig=t4-eccr-opening width=0.95}
$\mathbb{F}_{101}$上$y^2 = x^3 + x + 1$的 104 个仿射点，按顺序连接$G = (8, 4)$的前十个倍数$G, 2G, \dots, 10G$并编号。点$G$的阶为 105，因此它的倍数遍历该群的全部 105 个点，其中也包括$O$。
:::

这种正向快、反向慢之间的差距，是椭圆曲线密码学的基础。两个人可以在公开场合就一个秘密点达成一致，一个人可以签署一条消息，让所有人都能验证。群 $E(\mathbb{F}_p)$ 用 256 位的密钥做到这一点，而 RSA 需要 3072 位。



## 目标

学完本章后，你能够：

- 陈述曲线上的离散对数问题，并手工在小域上的曲线中执行 Diffie-Hellman 交换；
- 用加倍-相加法或 Montgomery 梯子，以大约$2 \log_2 n$次群运算计算$nP$；并在雅可比坐标中计算，不用求逆；


- 检验由椭圆曲线构成的素性证书；
- 用 ECDSA 签名和验证，并从两个使用同一随机数的签名中恢复秘密密钥。

## 预备知识

第 2 章需要群法则（@def:glaw-group、@thm:glaw-group-law）及其公式（@prop:glaw-formulas），以及@prop:glaw-f5-cyclic的群$E(\mathbb{F}_5)$。第 6 章需要 Hasse 界（@thm:ecff-hasse）、$E(\mathbb{F}_p)$的结构（@thm:ecff-structure）以及用大步-小步法求点的阶（@alg:ecff-order）。T1 需要反复平方（@alg:zn-power-mod、@prop:zn-power-cost）、Diffie-Hellman 交换、大步-小步法（@alg:ord-bsgs）、Pollard 的$p - 1$和 rho 方法（@prop:prt-pollard-p-1、@prop:prt-rho-birthday）以及 Pocklington 检验（@thm:prt-pocklington）。F1 需要 RSA（@prop:pc-rsa-correct）。
