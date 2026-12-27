---
title: 补充阅读
---

## 历史

林德曼于1882年证明了$\pi$是超越数，并在同一篇论文[@lindemann1882]中陈述了一般定理。魏尔斯特拉斯于1885年发表了一个完整而更简单的证明[@weierstrass1885b]。每个指数对应一个积分的证明见巴克的书[@baker1975b，第1章]，该书于1990年出了新版@baker1990。尼文的书[@niven1956，第9章]为代数知识较少的读者提供了详细证明。

西格尔于1929年引入了$E$-函数[@siegel1929]。他能处理贝塞尔函数，但他的方法需要一个难以检验的条件。希德洛夫斯基在20世纪50年代消除了这一困难，他的书给出了完整理论[@shidlovskii1989]。

Schanuel猜想因朗的书[@lang1966]而广为人知。萨瑟兰的网页[@sutherland2026schanuel]记录了2026年12月形式证明做了哪些检查，以及这些检查没有涵盖什么。

## 它去了哪里

第五章用一种新的辅助函数证明了$2^{\sqrt2}$和$e^\pi$是超越数。第六章讨论对数的线性形式，并给出下界，而不再只说“不为零”。T22证明西格尔–希德洛夫斯基定理。

在Mathlib [@mathlib2026]中，证明的分析部分位于文件`NumberTheory/Transcendental/Lindemann/AnalyticalPart.lean`中。其中的主要陈述是`LindemannWeierstrass.exp_polynomial_approx`。形式和构成的环是`AddMonoidAlgebra`。2026年12月24日的版本也包含完整定理，即`linearIndependent_exp`和`algebraicIndependent_exp`。本书采用的版本没有这些。

## 其他书籍

[@baker1975b]简短而精确。[@niven1956]是学习该定理最容易的教材。[@shidlovskii1989]是$E$-函数的参考书。比若的书[@bugeaud2004]给出了超越性测度，把“不为零”加强为下界。
