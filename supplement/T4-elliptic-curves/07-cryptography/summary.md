---
title: 小结
---

> 本节为节选，部分内容未收录。

- $E(\mathbb{F}_p)$中的离散对数问题要求求出满足$Q = kG$的$k$（@def:eccr-dlp）。曲线上的 Diffie-Hellman 共享点$abG$（@def:eccr-ecdh）。
- 倍点-加法法计算$nP$时，最多需要$2 \log_2 n$次群运算（@alg:eccr-double-add，@prop:eccr-double-add-cost）。带符号数字表示法（@eq:eccr-naf）使平均每三个数字中有一个非零数字。雅可比坐标可以避免求逆（@eq:eccr-jacobian-double）。蒙哥马利阶梯对每个数字做一次加法和一次倍点（@alg:eccr-ladder，@prop:eccr-ladder-correct）。


- 令$\gcd(N, 6) = 1$，令$4a^3 + 27b^2$与$N$互素，并令$q > (N^{1/4} + 1)^2$为一个素数。如果$P' = (m/q)P$是仿射点且$qP' = O$，并且每个逆元都存在，那么$N$是素数（@thm:eccr-ecpp）。这样的一串步骤构成一份素性证书。
- ECDSA 用$r = x(kG)$和$s = k^{-1}(h + rd)$进行签名（@def:eccr-ecdsa，@prop:eccr-ecdsa-correct）。重复使用的随机数会泄露密钥（@prop:eccr-nonce-reuse）。P-256 和 Curve25519 是目前在使用的曲线。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $L_x[\alpha, c]$ | 亚指数函数$\exp\bigl((c + o(1)) (\ln x)^\alpha (\ln \ln x)^{1 - \alpha}\bigr)$ | @sec:eccr-ecm |
