---
title: 解答
---

> 本节为节选，部分内容未收录。

## 自我检验

::: answer chk:symc-opening

2. 四个零字一直保持为零。第 3 行在每一列中放入一个不为 0 的常数。
3. 同一秒内的两条消息得到相同的 nonce，因此也得到相同的填充值。把时钟调回时也会这样。
:::

::: answer chk:symc-cpa
1. 第一天之后，$r$就固定不动，并且$\mathrm{Enc}$不再做随机选择。因此，只有一个查询的敌手就拥有优势$\frac12$。
2. 加密不会隐藏长度。如果只有两种长度，对每一种密文长度随消息长度增长的密码，敌手都能获胜。
3. 它是$q(q-1)/2^{129} < 2^{80 - 129} = 2^{-49}$。
:::

::: answer chk:symc-aes
1. $\texttt{01}$的逆是$\texttt{01}$，所以只有$b_0 = 1$。这个比特出现在$s_0, s_1, s_2, s_3, s_4$中，由此得到$\texttt{1f}$。然后$S(\texttt{01}) = \texttt{1f} \oplus \texttt{63} = \texttt{7c}$。

3. 使用 MixColumns 时，密文会是$c' = Mx \oplus K_{10}$。由于$M^{-1}$是公开的，敌手可以计算$M^{-1} c' = x \oplus M^{-1} K_{10}$。这就是不使用 MixColumns、并采用另一个末轮轮密钥的密码。因此，末轮中的这个矩阵不会给敌手带来任何代价。
:::

::: answer chk:symc-modes
1. 分组$m_2 = E_k^{-1}(c_2) \oplus c_1$变成噪声，$m_3 = E_k^{-1}(c_3) \oplus c_2$有一个错误的比特。其余都正确。
2. 公式$m_i = E_k^{-1}(c_i) \oplus c_{i-1}$只需要密文的各个分组，而这些分组都是已知的。对于加密，必须先计算$c_{i-1}$，再计算$c_i$。
3. 它是$q(q-1)/2^{97} < 2^{64 - 97} = 2^{-33}$。
:::



















::: answer chk:symc-link-d5
1. 它是 2，因为$u$和$Mu = u$的重量相同，且最小重量为 1。
2. 它是$(\texttt{01}, 0, 0, 0, \texttt{02}, \texttt{01}, \texttt{01}, \texttt{03})$，重量为 5。
3. 不是。设$u$的唯一非零字节位于这个元素所在的列。那么它的像至多有 3 个非零字节，所有分量之和至多为 4。
:::

## 习题







::: solution exr:symc-field
1. 每个乘积都由前一个乘积循环移位一位得到；当有比特移出时，补上$\texttt{1b}$。与$\texttt{02}, \texttt{04}, \texttt{08}, \texttt{10}, \texttt{20}, \texttt{40}, \texttt{80}$相乘的结果是$\texttt{ae}, \texttt{47}, \texttt{8e}, \texttt{07}, \texttt{0e}, \texttt{1c}, \texttt{38}$。由于$\texttt{83} = \texttt{80} \oplus \texttt{02} \oplus \texttt{01}$，结果是$\texttt{38} \oplus \texttt{ae} \oplus \texttt{57} = \texttt{c1}$。
2. 对于$\texttt{53}$，这个列表是$\texttt{a6}, \texttt{57}, \texttt{ae}, \texttt{47}, \texttt{8e}, \texttt{07}, \texttt{0e}$。由于$\texttt{ca} = \texttt{80} \oplus \texttt{40} \oplus \texttt{08} \oplus \texttt{02}$，乘积是$\texttt{0e} \oplus \texttt{07} \oplus \texttt{ae} \oplus \texttt{a6} = \texttt{01}$。
:::

::: solution exr:symc-ctr-inverse
1. $\mathrm{Dec}$返回分组$c_i \oplus E_k(N \,\|\, \langle i - 1 \rangle)$。由@eq:symc-ctr，这就是$m_i$，因为填充被加了两次。接收方计算出与发送方相同的填充，而这些填充只用到$E_k$。
2. $1000 = 62 \cdot 16 + 8$。因此他需要输入$N \,\|\, \langle 62 \rangle$的输出，并取其中从 0 开始计数的第 8 个字节。
3. 是。证明用针对伪随机函数的区分器$\mathrm{Adv}(\mathcal{D})$，一步从博弈 0 到博弈 2。用于支付从置换到函数这一步的第二项消失了。
:::




















































::: solution exr:symc-many
设$h_i$是$\mathcal{A}$在$H_i$中回答 1 的概率。带$q$对的博弈对$b = 0$是$H_0$，对$b = 1$是$H_q$。所以由@prop:secd-two-forms得$\mathrm{Adv}(\mathcal{A}) = \frac12 \lvert h_q - h_0 \rvert$。

$\mathcal{B}$抽取$i \leftarrow \{1, \ldots, q\}$并运行$\mathcal{A}$。当$\mathcal{A}$发送第$j$对时，$\mathcal{B}$做如下操作。

- 对于$j < i$，它向挑战者请求$m_1^j$的加密，并把结果传过去。
- 对于$j = i$，它把这一对作为自己的一对发送，并把挑战传过去。
- 对于$j > i$，它请求$m_0^j$的加密，并把结果传过去。

最后，它返回$\mathcal{A}$的回答。如果$\mathcal{A}$在第$i$对之前就停止，那么$\mathcal{B}$发送一对相同的消息，并忽略挑战。在这种情况下，对$\mathcal{A}$而言$H_{i-1}$和$H_i$相同。所以$\mathcal{B}$发送一对，以及至多$q - 1$条消息。

固定$i$。如果挑战者的比特是 0，那么$\mathcal{A}$看到的是博弈$H_{i-1}$；如果比特是 1，看到的是博弈$H_i$。由于$i$是均匀的，$\mathcal{B}$在其两个世界中回答 1 的概率之差为
$$ \frac1q \sum_{i=1}^{q} (h_i - h_{i-1}) = \frac{h_q - h_0}{q} . $$
其绝对值的一半是$\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{A})/q$。

如果$\mathcal{A}$是高效的，那么$q$至多是多项式，且$\mathcal{B}$是高效的。所以$\mathrm{Adv}(\mathcal{A}) = q\, \mathrm{Adv}(\mathcal{B})$是可忽略的。
:::











::: solution exr:symc-mixcolumns
1. 设$\operatorname{wt}(u) = j \ge 1$，并假设$\operatorname{wt}(Au) \le r - j$。那么$Au$至少有$j$个元素等于 0。选出$A$中满足这一条件的$j$行，以及$u$不为 0 的$j$列。这个方子矩阵把$u$的非零部分映为 0，所以它不可逆，矛盾。因此$\operatorname{wt}(Au) \ge r + 1 - j$。

2. 设$P$在模 4 为$(i, i + 1)$的位置上的元素为 1。那么$P^4 = I$和$M = \texttt{02}\, I + \texttt{03}\, P + P^2 + P^3$。在特征 2 中，平方是逐项进行的，并且$\texttt{02}^2 = \texttt{04}$，$\texttt{03}^2 = \texttt{05}$。所以
$$ M^2 = \texttt{04}\, I + \texttt{05}\, P^2 + P^4 + P^6 = \texttt{05}\, I + \texttt{04}\, P^2, \qquad M^4 = \texttt{11}\, I + \texttt{10}\, P^4 = I . $$
因此$(\det M)^4 = 1$。在特征 2 中这是$(\det M - 1)^4 = 0$，所以$\det M = 1$。还有$M^{-1} = M^3$。

3. 元素$\texttt{01}, \texttt{02}, \texttt{03}$不是 0，并且$\det M = 1$。这确定了 16 个子矩阵和 1 个。

不计次序，也不计在此无关紧要的符号，3 阶行列式就是$\det M \cdot M^{-1} = M^3$的元素。我们把$M^2$乘以$M$。$I, P, P^2, P^3$的系数是
$$ \texttt{05} \cdot \texttt{02} + \texttt{04} = \texttt{0e}, \quad \texttt{05} \cdot \texttt{03} + \texttt{04} = \texttt{0b}, \quad \texttt{05} + \texttt{04} \cdot \texttt{02} = \texttt{0d}, \quad \texttt{05} + \texttt{04} \cdot \texttt{03} = \texttt{09} . $$
没有一个是 0。这又处理了 16 个。

对于 2 阶的情形，行和列同时循环移位使$M$保持不变。所以只需考虑第一行与第二行，以及第一行与第三行。其他所有行对都由这两对经移位得到。对于列 12、13、14、23、24、34，行列式是
$$ \begin{aligned} \text{rows 1 and 2:} \quad & \texttt{07}, \texttt{07}, \texttt{03}, \texttt{07}, \texttt{01}, \texttt{02}, \\ \text{rows 1 and 3:} \quad & \texttt{01}, \texttt{05}, \texttt{07}, \texttt{07}, \texttt{04}, \texttt{01} . \end{aligned} $$
例如，第一个是$\texttt{02} \cdot \texttt{02} + \texttt{03} \cdot \texttt{01} = \texttt{07}$。没有一个是 0，这处理了最后 36 个。

4. 由第 1 部分和第 3 部分，分支数至少为 5。字节为$\texttt{01}, 0, 0, 0$的列映为$\texttt{02}, \texttt{01}, \texttt{01}, \texttt{03}$，所以分支数等于 5。对于差为$u \ne 0$、重量为$j$的两列，其像之差为$Mu$，其重量至少为$5 - j$。
:::









































::: solution exr:symc-lean
```lean
example {n : ℕ} (m pad : Fin n → Bool) :
    (fun i => xor (xor (m i) (pad i)) (pad i)) = m := by
  funext i
  rw [Bool.xor_assoc, Bool.xor_self, Bool.xor_false]
```
如果两个函数在每个位置$i$上都一致，它们就相等。在那里，结论是$(a \oplus p) \oplus p = a \oplus (p \oplus p) = a \oplus 0 = a$。填充可以是任意字，所以同样的证明也适用于一次性密码本、流密码和计数器模式。
:::
