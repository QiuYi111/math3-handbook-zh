---
title: 一个丢失的单射和一个丢失的满射
---

## 两个元素，出现两次

从阿贝尔群的短正合序列开始
$$ 0 \to \mathbb{Z} \xrightarrow{\ 6\ } \mathbb{Z} \to \mathbb{Z}/6 \to 0 . $$ {#eq:exto-opening}
应用属于群 $\mathbb{Z}/4$的两个函子。

*张量积。* 它是右正合的，第一个映射变为在$\mathbb{Z}/4$上乘以$6$。这是在$2$上的乘法，所以它的核是$\{0, 2\}$。一个单射丢失了，丢失的部分有两个元素。

*从$\mathbb{Z}/4$出发的同态。* 函子$\operatorname{Hom}(\mathbb{Z}/4, -)$是左正合的。这里$\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) = 0$，而$\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$有两个元素$0$和$g$，满足$g(1) = 3$。所以$g$不能提升到$\mathbb{Z}$。一个满射丢失了，余核有两个元素。

@fig:exto-opening同时展示了这两种情形。它们是相同的两个元素吗？

## 丢失的同态构造出了什么

收集$\mathbb{Z} \times \mathbb{Z}/4$中两个到$\mathbb{Z}/6$的映射取值相同的有序对：
$$ E = \{(y, a) \in \mathbb{Z} \times \mathbb{Z}/4 : y \equiv 3a \bmod 6\} . $$
映射$(y, a) \mapsto a$是满射，其核是$6\mathbb{Z}$。所以$E$是一个扩张$0 \to \mathbb{Z} \to E \to \mathbb{Z}/4 \to 0$。使该扩张分裂的同态$\mathbb{Z}/4 \to E$是$g$到$\mathbb{Z}$的提升，但这样的提升不存在。

群$E$是什么？我们有$y = 3u$，且$u \equiv a \bmod 2$。每个元素可写成$u(3, 1) + (0, a - u)$，而$a - u$是偶数。所以$E$是$\mathbb{Z}$的和，由$(3, 1)$生成，且群$\{0, (0, 2)\}$的阶为$2$。因此$E \cong \mathbb{Z} \oplus \mathbb{Z}/2$，而这不是$\mathbb{Z} \oplus \mathbb{Z}/4$。丢失的满射构造出了一个新群。

## 三个问题

1. $\mathbb{Z} \otimes N \to \mathbb{Z} \otimes N$左边的是什么，$\operatorname{Hom}(M, \mathbb{Z}/6)$右边的是什么？第四章给出了它们的名称：$\otimes$的左导函子和$\operatorname{Hom}$的右导函子。它们分别是 Tor（@sec:exto-tor）和 Ext（@sec:exto-ext）。这两种损失都是在群$\mathbb{Z}/4$上关于$6$的核（@ex:exto-opening）。
2. 两个模一起进入计算，我们可以分解第一个，也可以分解第二个。结果相同吗？
3. $\operatorname{Ext}^1$中的每个元素是否都来自一个扩张？$\operatorname{Ext}^n$中的元素描述了哪些内容？答案见@sec:exto-extensions和@sec:exto-yoneda。

::: check chk:exto-opening
1. 将$\mathbb{Z}/4$替换为$\mathbb{Z}/5$。这两项损失是什么？
2. 将$\mathbb{Z}/4$替换为$\mathbb{Z}/6$。求出这两种损失，并求出单位元$g = 1$（属于$\mathbb{Z}/6$）所对应的群$E$。
:::
