---
title: 小结
---

> 本节为节选，部分内容未收录。

- 一个$k$位整数的模乘积大约需要$k^2$次数位运算，而一次求幂大约需要$k^3$（@prop:prt-power-cost）。试除大约需要$10^{k/2}$次除法，所以检验改用求幂。
- 满足$a^{n-1} \equiv 1 \pmod n$的合数$n$是以$a$为底的伪素数（@def:prt-pseudoprime）。Carmichael 数对每个单位都通过（@def:prt-carmichael）。Korselt 判别法指出，Carmichael 数就是无平方因子的$n$，并且对每个素因子$p \mid n$都有$p - 1 \mid n - 1$（@thm:prt-korselt）。最小的是 561。
- Solovay-Strassen 检验检查$a^{(n-1)/2} \equiv \left(\frac{a}{n}\right)$，而对合数$n$，至多一半的单位说谎（@prop:prt-solovay）。
- Miller-Rabin 检验写出$n - 1 = 2^s d$，并检查链$a^d, a^{2d}, \dots$中是否有除$\pm 1$以外的 1 的平方根（@def:prt-strong-pseudoprime、@alg:prt-miller-rabin）。奇合数$n$至多有$(n - 1)/4$个强说谎者（@thm:prt-miller-rabin；这里证明到二分之一，见@lem:prt-half）。十二个固定的底数就能对$n < 3.18 \times 10^{23}$判定素性。
- 卢卡斯检验由阶为$n - 1$的一个单位@thm:prt-lucas判定$n$是素数，而波克林顿检验只需$n - 1$的一个已分解部分$F \geq \sqrt n$（@thm:prt-pocklington）。佩潘检验判定费马数是否为素数（@prop:prt-pepin），卢卡斯–莱默检验判定梅森数是否为素数（@thm:prt-lucas-lehmer）。

- RSA 密钥来自随机素数和米勒–拉宾检验。用中国剩余定理进行解密约快四倍（@prop:prt-rsa-crt）。相近的素数、光滑的$p - 1$、共用的素数以及很短的消息都能攻破 RSA，大型量子计算机也能。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $F_n$ | 费马数$2^{2^n} + 1$ | @sec:prt-proofs |
| $M_p$ | 梅森数$2^p - 1$ | @sec:prt-proofs |
