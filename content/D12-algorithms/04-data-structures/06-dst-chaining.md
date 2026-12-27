---
title: 用链地址法处理冲突的哈希
---

如果键是$0, \dots, u - 1$，其中$u$较小，那么一个有$u$个槽的数组就是字典，每种操作只需$O(1)$步。键为$k$的键值对放在槽$k$中。姓名或64位数字这样的键来自一个集合$U$，它太大了，用这种办法不行。哈希把键映射到一张小表，并处理落在同一个槽里的键。

## 哈希表

设键来自$U = \{0, \dots, u - 1\}$，表有$m$个槽，编号为$0, \dots, m - 1$。**哈希函数**是一个函数$h \colon U \to \{0, \dots, m - 1\}$，键为$k$的键值对存放在槽$h(k)$。**哈希表**是一个有$m$个槽的数组，连同它的哈希函数。两个键$x \ne y$如果满足$h(x) = h(y)$，就形成一个[冲突]{.idx}。使用链地址法时，槽$s$里存放一个列表，即$s$的链，其中是所有哈希值为$s$的键值对。

::: algorithm alg:dst-chain-table (用链地址法处理冲突的哈希表)
输入：由链组成的表$T[0..m-1]$，哈希函数$h$，以及已存放的键值对数量$n$。

1. 查找（$k$）：在链$T[h(k)]$中搜索键为$k$的键值对；返回它的值，或“不存在”
2. 插入（$k, v$）：如果链$T[h(k)]$中已有键为$k$的键值对，就把它的值设为$v$，然后结束
3. $\quad$若$n + 1 > m$：建一个有$2m$个槽的新表，选一个新的$h$，再把每个键值对移到新的链中
4. $\quad$把$(k, v)$加到链$T[h(k)]$中，并把$n$加1
5. 删除（$k$）：如果有键为$k$的键值对，就把它从链$T[h(k)]$中移除
:::

表的**装填因子**是$\alpha = n/m$，即链的平均长度。第3行保证$\alpha \le 1$。它像@thm:amz-dynamic-array的动态数组那样把表的大小翻倍，所以每次插入的移动操作按摊还算$O(1)$步。@fig:dst-chaining展示了一个有8个槽、10个键的表，此时$\alpha = 1.25$，且没有翻倍。

::: figure fig:dst-chaining {fig=d12-dst-chaining width=0.7}
一个包含$m = 8$个槽并采用链地址法的哈希表。键值 37、52、18、91、64、23、75、40、11、86 按此顺序插入，使用$h(x) = ((3x + 5) \bmod 101) \bmod 8$。第1个槽为空，最长的链位于第4个槽，包含3个键。查找键75需比较3个键，查找一个不存在且哈希到第4个槽的键也需比较3个键。
:::

查找的成本是一条链的长度。对固定的哈希函数，这可能很差。因为$u > m$，必有某个槽是$h$在至少$\lceil u/m \rceil$个键上的值。如果表中的$n$个键全在其中，每次查找都要扫描长度为$n$的链。固定的$h$只对不刻意针对它的键表现好，而程序无法选择自己的键。

## 全域哈希族

解决办法是在建表时随机选择$h$，这样对大多数选择来说，没有哪一组键是坏的。

::: definition def:dst-universal-family (全域哈希族)
哈希函数族$\mathcal H$，其中每个函数为$U \to \{0, \dots, m - 1\}$，若对$U$中所有键$x \ne y$，$h \in \mathcal H$中至多有$|\mathcal H|/m$个函数满足$h(x) = h(y)$，则该函数族是通用的。所以对从$\mathcal H$中随机抽取的$h$，
$$
\Pr[h(x) = h(y)] \le \frac1m \quad \text{for all } x \ne y .
$$
**全域哈希**从全域哈希族中随机选取哈希函数。
:::

::: lean def:dst-universal-family
:::

如果$h(x)$在槽上均匀分布，且不同键的结果相互独立，那么碰撞概率恰好是$1/m$。这个假设叫[简单均匀哈希]{.idx}。它是对哈希函数的一种建模，而不是一种方法：为$U$中所有键都存独立的随机值，表会太大。全域哈希族能小规模地描述$h$，并给出同样的碰撞上界。

::: theorem thm:dst-chaining (链地址法的期望代价)
设一个有链地址法的表在$m$个槽中存放$n$个键，且$\alpha = n/m$；设$h$从全域哈希族中随机选取。对于不在表中的键$k$，链$T[h(k)]$的期望长度至多为$\alpha$。对于在表中的键$k$，$k$所在的链期望最多含$1 + \alpha$个键。所以@alg:dst-chain-table的每种操作，对任意一组键，期望代价都是$O(1 + \alpha)$步。
:::

::: proof
设$k_1, \dots, k_n$为表中的键，设$I_j$为事件$h(k_j) = h(k)$的指示变量。若$k$不在表中，则对每个$j$有$k_j \ne k$，因此$\mathbb{E}[I_j] \le 1/m$成立。链的长度为$\sum_j I_j$，由期望的线性性质可知其期望值至多为$n/m = \alpha$。若$k = k_i$成立，则$I_i = 1$，其余$n - 1$项的期望值至多为$1/m$，因此总期望值至多为$1 + (n - 1)/m < 1 + \alpha$。每次操作计算$h(k)$并扫描一条链。
:::

::: lean thm:dst-chaining
:::

期望是对$h$的选择取的；键在抽取$h$之前就已固定。没有“坏”的输入，但每张表都可能不走运。在简单均匀哈希下，@thm:dst-chaining中的界用同样的证明也成立。Carter 和 Wegman [@carter1979] 给出了下面的哈希族。

::: theorem thm:dst-universal (一个全域哈希族)
设 $p$ 为质数，$U = \{0, \dots, p - 1\}$，且 $2 \le m < p$。对于 $a \in \{1, \dots, p - 1\}$ 和 $b \in \{0, \dots, p - 1\}$，设
$$
h_{a,b}(x) = ((ax + b) \bmod p) \bmod m .
$$
这$p(p - 1)$个函数$h_{a,b}$组成的族是全域哈希族。
:::

::: proof
固定$x \ne y$在$U$中，令$r = (ax + b) \bmod p$和$s = (ay + b) \bmod p$。则$r - s \equiv a(x - y) \pmod p$，且$p$既不整除$a$也不整除$x - y$。由于$p$是质数，它不整除它们的乘积，所以$r \ne s$。映射$(a, b) \mapsto (r, s)$是从$p(p - 1)$个键值对$(a, b)$到满足$r \ne s$的键值对$(r, s)$（共$p(p - 1)$个）的双射。其逆映射为$a = (r - s)(x - y)^{-1} \bmod p$和$b = (r - ax) \bmod p$，用到了$x - y$模质数$p$的逆元。因此，对随机的$(a, b)$，键值对$(r, s)$在满足$r \ne s$的键值对中均匀分布。

碰撞发生当且仅当$r \equiv s \pmod m$。对固定的$r$，在$\{0, \dots, p - 1\}$中满足$s \equiv r \pmod m$的值$s \ne r$最多有$\lceil p/m \rceil - 1 \le (p + m - 1)/m - 1 = (p - 1)/m$个。每个$r$对应$p - 1$个值$s$，且这些值等可能，因此碰撞的概率至多为$((p - 1)/m)/(p - 1) = 1/m$。
:::

::: lean thm:dst-universal
:::

Go 类型`Universal`使用质数$P = 2^{61} - 1$，因此键是小于$2^{61}$的整数。它用`math/bits`计算 128 位乘积$ax$，并用移位和几次减法将其对$P$取模，因为$2^{61} \equiv 1 \pmod P$。表每次容量加倍时，都会生成一对新的$(a, b)$。测试运行 300000 次随机操作，与 Go 的 map 对比；第二个测试统计$p = 13$和$m = 4$下全部$p(p - 1)$个函数，来验证@thm:dst-universal中的界。

```go file=examples/D12/dict/hash.go region=chain-table
// find returns the slot of k and the place of k in its chain, or -1.
func (t *ChainTable) find(k uint64) (int, int) {
    s := t.h.Hash(k)
    for i, e := range t.slots[s] {
        t.Probes++
        if e.key == k {
            return s, i
        }
    }
    return s, -1
}

// Search returns the value of k, and false if k is not in the table.
func (t *ChainTable) Search(k uint64) (int, bool) {
    s, i := t.find(k)
    if i < 0 {
        return 0, false
    }
    return t.slots[s][i].val, true
}

// Insert sets the value of k to v.
func (t *ChainTable) Insert(k uint64, v int) {
    s, i := t.find(k)
    if i >= 0 {
        t.slots[s][i].val = v
        return
    }
    if t.n+1 > len(t.slots) { // the load factor would pass 1
        t.grow()
        s = t.h.Hash(k)
    }
    t.slots[s] = append(t.slots[s], entry{k, v})
    t.n++
}
```

::: pitfall pit:dst-fixed-hash (一个固定的哈希函数遇上规整的键)
取$h(x) = x \bmod m$，其中$m = 1024$，这是常见选择，因为它取$x$的低 10 位。按 1024 字节对齐的块，其内存地址是 1024 的倍数，它们全部哈希到槽 0。于是每次查找都要扫描整个表。质数$m$能缓解这种模式，但对其他模式无济于事。从全域哈希族中随机选取的$h$，对任何一组键都能保证@thm:dst-chaining中的界。
:::

::: check chk:dst-chaining
1. 在@fig:dst-chaining中，键 50 进入哪个槽？查找 50 时，插入前要比较多少个键？
2. @thm:dst-universal的证明在哪里用到了$p$是质数这个条件？
3. 一个用链地址法存储的哈希表有$m = 1000$个槽，存放$n = 3000$个键，哈希函数$h$来自一个全域哈希族。求查找一个不存在的键和一个存在的键时，平均比较键的次数的界。
:::
