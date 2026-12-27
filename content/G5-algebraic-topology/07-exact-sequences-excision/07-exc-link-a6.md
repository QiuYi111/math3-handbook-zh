---
title: 链接：模与蛇引理
---

A6 通过一个关于单个图的引理，证明了模复合的长正合序列。本节将该证明与第7.2节中的追迹法进行比较。后续章节并不依赖于此内容。

## 蛇引理与长正合序列 {#sec:exc-link-snake link=A6}

A6 的蛇引理（@thm:exsq-snake）取一个由两行三个模构成的精确行之间的映射，并把垂直映射的核与余核接到一个六项正合序列中。新映射$\delta \colon \ker c \to \operatorname{coker} a$与@eq:exc-connecting中的映射$\partial$一样，由相同的四步构造：提升、下推、拉回、取类。

A6 然后推导出复合模的短正合序列的长正合序列 $0 \to A \to B \to C \to 0$（@thm:exsq-long-exact）。在度数 $k$ 处，它对行应用蛇引理。
$$ A_k / \operatorname{im} \partial \to B_k / \operatorname{im} \partial \to C_k / \operatorname{im} \partial \to 0 , \qquad 0 \to Z_{k-1}(A) \to Z_{k-1}(B) \to Z_{k-1}(C) , $$
其中垂直映射由$\partial$诱导。这些映射的核是群$H_k$，余核是群$H_{k-1}$。所以蛇引理的六项构成正合序列的两个块，而$\delta$是连接映射。当$R = \mathbb{Z}$时，这些模是阿贝尔群，这就是@thm:exc-long-exact。两个证明检验的是同一批等式。A6 把追迹放进一个引理里；第7.2节则直接对复形做追迹。

A6 的形式在这里有两个用处。第一，本章只用到链的模结构。系数取在环$R$中的奇异链，即以奇异单形为基的自由$R$-模，其同调是$H_n(X; R)$。长正合序列、切除性质与 Mayer–Vietoris 序列对它们同样成立，证明也相同。当$R = \mathbb{Q}$时，这些就是@eq:exc-mv-ranks的向量空间。第二，蛇引理可以直接给出短五引理，用于两个短正合序列之间的映射。一般的五引理需要化归到这种情形。蛇引理也正是 Mathlib 采用的形式。在 Mathlib 中，蛇引理是`ShortComplex.SnakeInput.snake_lemma`，而长正合序列由它在`HomologicalComplex.HomologySequence`中构造出来。
