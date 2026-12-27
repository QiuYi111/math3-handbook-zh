---
title: 本章小结
---

- 范畴的同构是一个函子$F$，连同函子$G$，使得$G \circ F = 1$和$F \circ G = 1$（@def:eqv-isomorphism）。这等价于一个在对象上是双射且满忠实（fully faithful）的函子（@prop:eqv-iso-bijective）。范畴$\mathsf{Ab}$和$\mathsf{Mod}_{\mathbb{Z}}$同构（@prop:eqv-ab-zmod），而$\mathrm{Mat}_K$和$\mathsf{FinVect}_K$不同构（@prop:eqv-mat-not-iso）。
- 范畴等价要求用自然同构$\eta \colon 1 \Rightarrow G \circ F$和$\varepsilon \colon F \circ G \Rightarrow 1$代替方程（@def:eqv-equivalence）。具有$n$个元素的集合构成的群胚等价于$\mathsf{B}S_n$（@ex:eqv-bijections）、$\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$（@thm:eqv-mat-vect），而预序等价于它的类构成的偏序集（@ex:eqv-preorder）。范畴等价是自反的、对称的、传递的（@prop:eqv-inverse，@prop:eqv-compose）。
- 一个函子是某个等价的一部分，当且仅当它是满忠实的，并且目标范畴中的每个对象都与某个像对象同构（@thm:eqv-criterion）。其逆函子可以通过选择构造出来，且在自然同构意义下唯一。
- 骨架范畴中没有两个不同的同构对象；一个范畴的骨架是一个骨架满子范畴，它与每个同构类都相交（@def:eqv-skeleton）。每个范畴都等价于一个骨架，且同一范畴的两个骨架同构（@thm:eqv-skeleton）。
- 对偶等价是一个等价$\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$（@def:eqv-dual）。对偶空间给出$\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$（@thm:eqv-dual-vect），幂集与逆像给出$\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$（@thm:eqv-boolean），而特征群使有限阿贝尔群与自身对偶（@prop:eqv-finite-abelian）。
- 等价保持并反映同构、单态射、满态射，以及初始对象和终止对象（@prop:eqv-preserves）。它不保持对象的个数。好的范畴论概念是等价所保持的概念。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{C} \cong \mathcal{D}$ | 两个类别 $\mathcal{C}$ 和 $\mathcal{D}$ 是同构的 | @sec:eqv-isomorphism |
| $\mathcal{C} \simeq \mathcal{D}$ | 两个类别 $\mathcal{C}$ 和 $\mathcal{D}$ 等价 | @sec:eqv-equivalence |
| $\mathsf{FinVect}_K$ | 有限维向量空间关于一个域的范畴 $K$ 和线性映射 | @sec:eqv-opening |
| $\mathsf{FinBool}$ | 有限布尔代数及其同态的范畴 | @sec:eqv-duality |
