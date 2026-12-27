---
title: 因数树
---

把84分成两个因数：$84 = 4 \times 21$。这两个因数都不是质数，再分别分解：$4 = 2 \times 2$和$21 = 3 \times 7$。现在每个因数都是质数，$84 = 2 \times 2 \times 3 \times 7$。把这些分解画出来，像一棵倒过来的树，84在顶端，质数在枝端。

::: definition def:prm-factor-tree (因数树) {lean="none: a school diagram; the Lean layer uses the list of prime factors, Nat.primeFactorsList"}
一个大于1的整数的**因数树**是一种图示，它将该数拆分为两个大于1的因数。每个不是质数的因数都以同样的方式继续拆分，直到每条分支的末端都是质数。
:::

::: definition def:prm-factorization (质因数分解) {lean="none: the school form of Nat.primeFactorsList, with the primes in order and repeated primes as powers"}
一个大于1的整数的**质因数分解**是将这个数写成若干个质数的乘积。我们按从小到大的顺序写出质数，并将重复出现的质数写成幂的形式：$2 \times 2 \times 2 = 2^3$。
:::

把$2^3$读作“2的3次方”或“2的立方”。它表示$2 \times 2 \times 2 = 8$。同样，$3^2 = 3 \times 3 = 9$是“3的平方”。第10章会更多地讲幂。用幂表示，@fig:prm-opening中的两棵树都得到
$$360 = 2 \times 2 \times 2 \times 3 \times 3 \times 5 = 2^3 \times 3^2 \times 5.$$
质数的质因数分解就是它本身：97 的质因数分解是 97。

::: proposition prop:prm-tree-ends (每棵因数树都会结束)
每一个大于1的整数都是若干个质数的乘积。每一个数的因数树最终都会终止，其分支末端都是质数。
:::

::: proof
把一个数$m$分成$a \times b$，其中$a$和$b$都大于1，那么两个因数都小于$m$。例如，$b$至少是2，所以$a$最多是$m$的一半。所以沿着每条枝往下，数会越来越小。大于1的整数不能一直变小，所以每条枝都会停止。一条枝只在无法再分的数处停止，这个数就是质数。所有枝端的乘积等于顶端的数，因为每次拆分都保持乘积不变。
:::

## 除以最小的质数

画树不是唯一的方法。你也可以每次用能整除这个数的最小质数去除它，一直除到商是1。@fig:prm-ladder演示了360的做法。左边的质数就是质因数分解，已经按顺序排好。

::: figure fig:prm-ladder {fig=s10-prm-ladder width=0.35}
每次用最小的质数去除：$360 \div 2 = 180$，$180 \div 2 = 90$，$90 \div 2 = 45$，$45 \div 3 = 15$，$15 \div 3 = 5$，$5 \div 5 = 1$。所以$360 = 2^3 \times 3^2 \times 5$。
:::

::: example ex:prm-factorization (质因数分解)
1. $60 = 2 \times 30 = 2 \times 2 \times 15 = 2^2 \times 3 \times 5$.
2. $84 = 2^2 \times 3 \times 7$.
3. $500 = 5 \times 100 = 5 \times 4 \times 25 = 2^2 \times 5^3$.
4. $64 = 2^6$.
5. $97 = 97$，因为97是质数。
:::

::: example ex:prm-factorization-non (一个反例)
小金写下了$360 = 4 \times 9 \times 10$。这个乘积等于360。但4、9和10都不是质数，所以这不是质因数分解。每个因数都要继续分解，直到只剩下质数：$4 = 2^2$，$9 = 3^2$，$10 = 2 \times 5$。
:::

## 任意数字的一种方法

::: example ex:prm-method-factor (756 的质因数分解)
求 756 的质因数分解。

第1步：能除以2就除以2：$756 \div 2 = 378$，$378 \div 2 = 189$。189是奇数。

第2步：能除以3就除以3：$189 \div 3 = 63$，$63 \div 3 = 21$，$21 \div 3 = 7$。

第3步：7是质数。停止。

第4步：把质数收集起来：两个2、三个3和一个7。所以$756 = 2^2 \times 3^3 \times 7$。

第5步：乘回去检验：$4 \times 27 = 108$，$108 \times 7 = 756$。
:::

::: pitfall pit:prm-stop-early (不要在合数处停止)
一棵终止于9、15或51的因数树还没有完成。检查每一条分支的末端，确认它们是否为质数。然后将这些质数相乘，验证其乘积是否等于树顶的数。
:::

::: check chk:prm-factor-trees
1. 画出72的因数树，并用乘方的形式写出72的质因数分解。
2. 求210和243的质因数分解。
3. 已知这个数的质因数分解是$2^3 \times 5^2$，求这个数。
4. 本的90的因数树最后是2、5和9，哪里错了？改正它。
:::
