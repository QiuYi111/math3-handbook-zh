---
title: 顺序与对偶
---

Morse函数的鞍点可能低于局部极小值。因此在柄的列表中，1-柄可能排在0-柄之前。本节将列表按顺序排列，从顶部开始读，并去掉不需要的指标为$0$和$n$的柄。

## 按指标给柄排序

设$h$先附着到$W$上，然后$h'$附着到$W \cup h$上。若$h'$的附着区域不接触$h$，则$h'$直接附着到$W$上，顺序无关。若柄$h'$跨过$h$，就必须先把它移离$h$。障碍是$h$的带球面。

::: theorem thm:hndl-rearrangement (重新排序) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$W$为紧致的$n$维流形，且$\partial W = V \sqcup V'$。

1. 设$W \cup h$由$W$沿$V'$附着一个$\lambda$-柄得到，$W \cup h \cup h'$由$W \cup h$在上边界附着一个$\mu$-柄得到，且$\mu \leq \lambda$。则$h'$的附着映射在$W \cup h$的上边界上同痕于这样一个映射：其像位于$V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$中，其中$\varphi$是$h$的附着映射。因此$W \cup h \cup h'$微分同胚于$W$的所得，其中两个柄同时附着。
2. $W$相对于$V$有一个柄分解，其中指标不递减，且同一指标的所有柄同时附着。从给定的分解可以构造这样的分解，且每个指标的柄数相同。
3. 存在Morse函数$f \colon W \to [-\frac12, n + \frac12]$，满足$f^{-1}(-\frac12) = V$和$f^{-1}(n + \frac12) = V'$，且在每个指标为$\lambda$的临界点$p$处有$f(p) = \lambda$。
:::

::: proof
*第1部分。* 设$N$为$W \cup h$的上边界，是一个$n - 1$维流形。它包含$h$的带球面$B = 0 \times S^{n-\lambda-1}$和$h'$的附着球面$S$，并且
$$ \dim S + \dim B = (\mu - 1) + (n - \lambda - 1) = (n - 1) + (\mu - \lambda) - 1 < \dim N . $$ {#eq:hndl-dimension-count}
@fig:hndl-order展示了这三个步骤。

*远离带球面。* 设$j \colon S^{\mu-1} \to N$为附着球面的嵌入。由@cor:trnv-open-dense，$j$附近存在与$B$横截的映射；由@eq:hndl-dimension-count，这样的映射会避开$B$。若它足够接近$j$，则它同痕于$j$，且同痕过程保持嵌入。因为由@thm:trnv-stability，$j$附近的所有映射都是嵌入。向$N$的收缩映射给出从$j$到新映射之间线段上的映射族，且这些映射都接近$j$。由@thm:tubn-isotopy-extension，同痕可延拓到$N$上。因此$h'$的附着映射$\psi$同痕于一个满足$\psi_1(S^{\mu-1} \times 0) \cap B = \emptyset$的$\psi_1$。

*使其变细。* 对小的$r > 0$，映射$\psi_1(u, ry)$的像不与$B$的管状邻域$\{ |x| \leq r \} \times S^{n-\lambda-1}$相交。它与$\psi_1$同痕。

*把它推离柄。* 在$D^\lambda \times S^{n-\lambda-1}$的$N$部分上，径向场$x \, \partial/\partial x$指向远离$B$的方向。把它延拓为$N$上的一个场，使它的支撑集靠近这一部分。在该场生成的流的作用下，集合$\{ |x| \leq r \} \times S^{n-\lambda-1}$不断向外扩张，经过一段时间$T$后，这个集合的像包含$D^\lambda \times S^{n-\lambda-1}$的一个邻域。该流是微分同胚，所以在时刻$T$之后，$\psi_1(\cdot, r \cdot)$的像位于这个邻域之外。这是$V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$中的一个附着映射，由@prop:hndl-isotopy可知，它给出同一个流形。

*第2部分。* 取任意一个分解（@cor:hndl-existence）。如果索引为$\mu$的柄紧接在索引为$\lambda > \mu$的柄之后，根据第1部分，我们可以把这两个柄交换次序。排在后面的柄保持各自的附着映射，只与一个微分同胚复合。经过有限次交换后，索引不再减小。如果$h$换成若干个索引为$\lambda$、附着区域两两不相交的柄$h_1, \dots, h_k$，第1部分及其证明仍然成立。扰动后的球面不经过任何腰带球面$B_1, \dots, B_k$，而径向场把它同时推离所有这些柄。因此对$\mu = \lambda$，把$\lambda$-柄依次附加到同一个流形上时，可以按柄的个数归纳，并保持附着区域两两不相交。

*第3部分。* 应用@prop:hndl-function，把所有$\lambda$-柄一步加入。同一个领圈上放多个柄，证明是一样的。经过一次函数的单调递增微分同胚变换后，就得到值$\lambda$。
:::

::: figure fig:hndl-order {fig=g9-hndl-order width=1.0}
一条带$h'$的一端与一条带$h$粘在一起。(a)$h'$的这一端落在$h$的边缘上，位于腰带球面的某一侧，而腰带球面由两个点组成。(b)这一端沿边缘滑动，远离腰带球面。(c)两条带都粘到圆盘上，粘的顺序无关紧要。
:::

像第3部分中那样的函数称为*自索引*。用$W_{(\lambda)}$表示$V$的一个领圈与所有索引不超过$\lambda$的柄的并集，用$N_\lambda$表示$W_{(\lambda)}$的上边界。所以$W_{(-1)}$是领圈，并且$W_{(n)} = W$。对于$\mu = \lambda + 1$，@eq:hndl-dimension-count中的维数之和恰好等于$\dim N$。于是两个球面一般相交于一些点，这些点携带着信息。@sec:hndl-complex就是数这些点。

## 倒过来

::: proposition prop:hndl-dual (对偶分解) {lean="none: Mathlib has no Morse functions"}
相对$V$的$W$的柄分解，如果有$c_\lambda$个索引为$\lambda$的柄，就给出相对$V'$的一个分解，其中$c_\lambda$个柄的索引为$n - \lambda$，顺序相反。对偶柄$h^*$的核是$h$的余核，$h^*$的附着球面是$h$的腰带球面，$h^*$的腰带球面是$h$的附着球面。
:::

::: proof
从@prop:hndl-function中取$f$和$\xi$。那么$m + 1 - f$是一个莫尔斯函数，具有类梯度场$-\xi$和下边界$V'$。$f$的一个索引为$\lambda$的临界点，在新函数中的索引为$n - \lambda$，而它对应的下降圆盘与上升圆盘互换。对小的$a > 0$，$W$中位于$m + 1 - f$的水平$a$以下的部分是$V'$的一个领圈（@thm:mrse-regular-interval），并且这个水平集不与$\partial W$相交。所以结论就是@thm:hndl-morse，依次用于每个临界水平，从水平$a$开始。
:::

## 多余的小球

::: proposition prop:hndl-one-zero-handle (我们需要多少个球) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$W$是一个紧致的$n$维流形，满足$\partial W = V \sqcup V'$，$n \geq 1$。那么$W$有一个相对$V$、按索引排序的柄分解，其中

- 0-柄的个数等于$W$中不与$V$相交的连通分支的个数，并且
- $n$-柄的个数等于$W$中不与$V'$相交的连通分支的个数。

所以，一个连通的闭流形有只含一个0-柄和一个$n$-柄的分解。如果$W$连通且$V \neq \emptyset \neq V'$，则它有不含0-柄、$n$-柄的分解。
:::

::: proof
*0-柄。* 取一个有序分解。集合$W_{(0)}$由$V \times [0, 1]$和球$B_1, \dots, B_k$组成。对$\lambda \geq 2$，一个$\lambda$-柄的附着区域连通且非空。所以这些柄不改变连通分支的集合，$W$的连通分支与$W_{(1)}$的连通分支一一对应。假设$W_{(1)}$的某个连通分支包含一个球$B_i$，并且$W_{(0)}$还有另一个连通分支。那么必有某个1-柄$h$把该分支中的一个球$B_i$与$W_{(0)}$的另一个分支连起来，否则$W_{(1)}$就会分开。所有1-柄是同时附着的，所以我们可以先附着$h$。由@ex:hndl-ball-pair可知，存在一个在$V$上为恒等的微分同胚，把$W_{(0)} \cup h$映成去掉$B_i$后的$W_{(0)}$：我们只沿上边界粘上那个例子的外领圈。其余柄仍用相同的映射附着，只与这个微分同胚复合。这样就少了一个0-柄和一个1-柄。经过有限步后，$W_{(1)}$的每个连通分支要么包含$V \times [0, 1]$的一部分而不含球，要么包含一个球而不含$V \times [0, 1]$。

*$n$-柄。* 对于$n \geq 2$，将分解翻转成@prop:hndl-dual。它的0-柄是第一个的$n$-柄。同样的操作消去一对对偶的0-柄和对偶的1-柄，即$n$-柄和$(n-1)$-柄。0-柄的数量不会增加。再将其翻转回来。

*维数$1$。* $W$的连通分支是区间和圆周（@prop:pou-one-manifolds）。没有端点在$V$中的区间是一个0-柄。有一个端点在$V$中的区间是一个领圈。两个端点都在$V$中的区间是一个领圈加一个1-柄。圆周是一个0-柄加一个1-柄。个数正是所断言的。
:::

用一般流形代替球作@ex:hndl-ball-pair的运算有专门的名称。若$W_1$和$W_2$是边界连通、本身也连通的$n$维流形，把$\partial W_1$与$\partial W_2$连接起来的 1-柄给出*边界连通和*$W_1 \natural W_2$。对于定向流形，1-柄的附着方式使结果仍然定向。由@thm:tubn-disc，对$\partial W_1$和$\partial W_2$而言它不依赖于附着位置，并且对$n \geq 3$有$\partial(W_1 \natural W_2) = \partial W_1 \# \partial W_2$。该例题说明$W \natural D^n \cong W$。

::: example ex:hndl-solid (一个带有$g$根管的球)
设$W$是一个紧致的连通3维流形，分解为一个0-柄和$g$个索引为$1$的柄，并且$W$是可定向的。那么$W$由$g$决定。附着区域是$S^2$中$2g$个两两不相交的圆盘。设$\varphi$和$\varphi'$是定向流形的两套这样的附着映射。由@thm:tubn-disc，我们把$\varphi$的第一个圆盘移到$\varphi'$的第一个圆盘上。去掉一个闭圆盘后，曲面仍连通，因为在一个坐标卡里，这个圆盘经过微分同胚就是一个小圆盘（@cor:tubn-disc-complement）。所以可以在第一个圆盘之外移动第二个圆盘，而不动第一个圆盘，依此类推。圆盘定理对定向也有一个条件。由@lem:hndl-side的第5部分，每个1-柄的两只脚中，一只保持定向，另一只反转定向。若在两只脚处都把$D^2$作反射，结果不变。所以可以假设对$\varphi$和$\varphi'$，每个柄的第一只脚都保持定向。这样条件就满足了。因此$W$是*柄体*$V_g$，即$\mathbb{R}^3$中有界的区域，它的边界是标准的、无结的亏格为$g$的曲面，而$\partial V_g$就是这个曲面。当$g = 1$时，它是实心环面$D^2 \times S^1$。
:::

::: check chk:hndl-order
1. @thm:hndl-rearrangement第1部分的证明在$\mu = \lambda + 1$时会失效在哪里？
2. 把$\mathbb{R}P^2$含三个柄的分解翻转过来。你会得到什么？
3. 从$V$到$V'$的一个配边有一个0-柄和一个1-柄。如果$W$连通而$V$非空，它可能是什么？
4. 一个闭合且连通的三维流形能否有恰好一个0柄和一个1柄的柄分解，且没有其他柄？
:::
