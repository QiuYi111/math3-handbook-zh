---
title: P4中的高斯过程
---

## 分形布朗运动的上确界 {#sec:gcp-p4-link link=P4}

P4表明，每一个协方差函数都属于某个高斯过程（@thm:gpr-existence），并且它还研究了这类过程的路径。本章的比较定理只需要用到典范度量。

具有Hurst指数$H$的分数布朗运动满足$d(s, t) = \lvert s - t \rvert^H$（@prop:gpr-fbm）。对于$s, t \in [0, 1]$，当$H$增大时，这个数减小。因此由@thm:gcp-sudakov-fernique可知，$[0, 1]$上的上确界的均值随$H$的增大而减小。对于$H = \frac12$，该过程是布朗运动。由反射原理可知，其上确界与$\lvert g_1 \rvert$同分布（@cor:ctm-maximum），均值为$\sqrt{2/\pi} = 0.798$。过程$t \mapsto t g_1$满足$d(s, t) = \lvert s - t \rvert$，其上确界的均值为$1/\sqrt{2\pi} = 0.399$。这对每一个$H < 1$都成立，构成一个下界。
