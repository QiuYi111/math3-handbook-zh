---
title: 开放定址
---

链地址法需要为每个槽维护一个链表，并为每个键值对一个指针。开放定址法把键值对直接存在槽里。当键对应的槽已满时，它按固定顺序尝试其他槽，直到找到空槽为止。

## 探测序列

碰撞来得很早。如果$n$个键随机地哈希到$m$个槽中，那么没有两个键碰撞的概率至多为$\exp(-n(n-1)/(2m))$，这由生日问题（@prop:birthday）给出。当$m = 10^6$时，只要$n \ge 1178$，这个概率就小于$\frac12$，而此时表只填充了约 0.1%。所以每个哈希表都必须处理碰撞，哪怕它几乎是空的。

在**开放定址法**中，每个键$k$都有一个探测序列$h(k, 0), h(k, 1), \dots, h(k, m - 1)$，它是所有槽位的一个排列。插入时把$k$放进其探测序列中的第一个空槽；查找时沿同一序列探测，直到找到$k$或遇到空槽。两种常见的是：

- [线性探测]{.idx}：$h(k, i) = (h(k) + i) \bmod m$；
- [双重哈希]{.idx}：$h(k, i) = (h_1(k) + i \, h_2(k)) \bmod m$，其中$h_2(k)$与$m$互质，例如$m$是质数且$1 \le h_2(k) < m$。

删除键时不能把槽直接置空。否则，之后查找一个探测序列经过该槽的键时，会在这里停下并报告键不存在。所以删除时给该槽设置“已删除”标记。查找时会跳过这个标记，插入时可以重新使用这个槽。

::: algorithm alg:dst-linear-probing (线性探测哈希表)
输入：表$T[0..m-1]$，其各槽为空、已满或已删除；以及哈希函数$h$。

1. Search($k$)：从$s = h(k), h(k) + 1, \dots$模$m$开始，最多检查$m$个槽：
2. $\quad$若$T[s]$为空，返回“不存在”；若$T[s]$已满且存的是键$k$，返回其值
3. Insert($k, v$)：查找$k$；若找到，把它的值改为$v$并停止
4. $\quad$否则，把$(k, v)$放入查找中第一个遇到且标记为已删除或为空的槽。
5. Delete($k$)：查找$k$；若找到，把它的槽标记为已删除
:::

Go 类型`ProbeTable`统计已使用的槽数，包括已满和已删除的。如果插入后已用槽超过一半，它就建一个至少含$4(n + 1)$个槽的新表，换用新的哈希函数，并丢弃所有标记。@thm:amz-dynamic-array的倍增论证仍然成立，所以每次插入的分摊重建代价为$O(1)$步。

```go file=examples/D12/dict/probe.go region=linear-probing
// find returns the slot of k, or -1 and the first slot on the probe
// path of k that a new key can take.
func (t *ProbeTable) find(k uint64) (int, int) {
    m := len(t.keys)
    free := -1
    for i, s := 0, t.h.Hash(k); i < m; i, s = i+1, (s+1)%m {
        t.Probes++
        switch t.state[s] {
        case empty:
            if free < 0 {
                free = s
            }
            return -1, free
        case deleted:
            if free < 0 {
                free = s
            }
        case full:
            if t.keys[s] == k {
                return s, free
            }
        }
    }
    return -1, free
}

// Insert sets the value of k to v.
func (t *ProbeTable) Insert(k uint64, v int) {
    s, free := t.find(k)
    if s >= 0 {
        t.vals[s] = v
        return
    }
    if t.state[free] == empty {
        if 2*(t.used+1) > len(t.keys) { // more than half would be used
            t.rebuild()
            _, free = t.find(k)
        }
        t.used++
    }
    t.keys[free], t.vals[free], t.state[free] = k, v, full
    t.n++
}

// Delete removes k and leaves a marker in its slot.
func (t *ProbeTable) Delete(k uint64) bool {
    s, _ := t.find(k)
    if s < 0 {
        return false
    }
    t.state[s] = deleted
    t.n--
    return true
}
```

## 探测次数的期望

这个分析用一个模型，正如链地址法用的是简单均匀哈希。在[均匀哈希]{.idx}下，每个键的探测序列都是所有槽的一个均匀随机排列，并且与其他键的探测序列相互独立。在@fig:dst-probes的模拟中，双重哈希符合这个模型，线性探测则不符合。

::: theorem thm:dst-open-addressing (开放定址法的期望探测次数) {lean="none: the statement uses uniform hashing on the probe sequences, which this library has not stated yet"}
在均匀哈希下，设有$m$个槽的表存放$n$个键，且$\alpha = n/m < 1$，没有标记。查找表中不存在的键，期望最多探测$1/(1 - \alpha)$次；插入新键也是如此。
:::

::: proof
设$X$为探测次数。搜索恰好进行第$i$次探测，当且仅当前$i - 1$次探测都落在满槽上。第一次探测在$m$个槽中均匀选取，落在满槽上的概率为$n/m$。在此条件下，第二次探测在其余$m - 1$个槽中均匀选取，其中有$n - 1$个满槽，依此类推。所以
$$
\Pr[X \ge i] = \frac{n}{m} \cdot \frac{n-1}{m-1} \cdots \frac{n-i+2}{m-i+2} \le \alpha^{i-1} ,
$$
因为对$0 \le j < n$有$(n - j)/(m - j) \le n/m$，所以$\mathbb{E}[X] = \sum_{i \ge 1} \Pr[X \ge i] \le \sum_{i \ge 1} \alpha^{i-1} = 1/(1 - \alpha)$。插入新键时，探测次数与一次不成功的查找相同。
:::

在$\alpha = \frac12$处界为 2 次探测，在$\alpha = 0.9$处为 10 次。查找表中已有的键时，探测过程与其插入时相同，而插入发生在负载更低的时候。Knuth 证明其期望探测次数约为$\frac1\alpha \ln \frac{1}{1 - \alpha}$[@knuth1998，第 6.4 节]。线性探测会形成聚集：每当一个键哈希到一个空槽或紧接在一段满槽之后，这段满槽就加长 1，而更长的满槽段会截住更多键。Knuth 的分析给出，不成功查找约需$\frac12 (1 + 1/(1 - \alpha)^2)$次探测，成功查找约需$\frac12 (1 + 1/(1 - \alpha))$次探测[@knuth1998，第 6.4 节]。@fig:dst-probes比较了三种方法。负载在一半或更低时，线性探测仍很常用，因为它探测的是内存中相邻的槽，这种读取很快。

::: figure fig:dst-probes {fig=d12-dst-probes width=0.85}
不成功查找的期望探测次数随负载因子$\alpha$的变化。虚线$1 + \alpha$是链地址法，计入槽本身和链上的键。细曲线$1/(1 - \alpha)$是均匀哈希，粗曲线$\frac12 (1 + 1/(1 - \alpha)^2)$是线性探测。数据点是在 4093 个槽的表中的模拟结果，使用随机哈希值，分别对应线性探测和双重哈希。
:::

@thm:dst-open-addressing假设均匀哈希，这比全域哈希族的假设更强。Go 的表使用@thm:dst-universal中的哈希族，其测试只与 Go 的 map 对比操作是否正确，而不检查探测次数。

::: pitfall pit:dst-markers (标记会填满表)
已删除的槽不算空。经过多次插入和删除后，表里可能只剩少量键，却已没有空槽，这时每次不成功的查找都要探测全部$m$个槽。影响探测次数的是已用槽（已满或已删除）所占的比例，而不是$n/m$。带标记的表必须统计这些标记，并在它们积攒起来时重建，正如`ProbeTable`所做的那样。
:::

::: check chk:dst-open-addressing
1. 把 5、16、27、6 依次插入一个有$m = 11$个槽、使用$h(k) = k \bmod 11$和线性探测的表中。每个键放在哪里？每次插入要探测多少次？
2. 从这个表中删除 16，然后查找 27。如果把 16 所在的槽置空，为什么查找会失败？
3. 在均匀哈希下，若一次不成功的查找期望最多探测 4 次，表的负载最高可以到多少？
:::
