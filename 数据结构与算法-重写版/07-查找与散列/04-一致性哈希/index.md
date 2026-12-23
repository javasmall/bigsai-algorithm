# 数据结构与算法—一致性哈希(虚拟节点与数据倾斜)

假如你手里有三台缓存机器，一个 key 该放哪台？最顺手的答案是 `hash(key) % N`，三台机器就分三份，均匀又省事。

平时岁月静好，可只要加一台机器，这套分法就会当场翻车(而且是全盘翻车)。面试里也常拿它开场，问的就是"扩容时怎么少搬点数据"。

这篇把一致性哈希从环讲到虚拟节点：手写完能跑，也能把"为什么只迁移 1/(N+1)"算明白。

### 取模分片，加一台机器就全乱

先看它为什么翻车。假设有 3 台缓存机器，`hash(key) % 3` 决定归属：余 0 去 A，余 1 去 B，余 2 去 C。现在加第 4 台，除数从 3 变成 4，**每个 key 的余数几乎都要重算**。

不是"几乎"，是可以算出来的：设扩容前有 N 台、扩到 N+1 台，一个 key 想留在原地，必须 `hash % N == hash % (N+1)`，这个概率只有 **1/(N+1)**，所以约 **N/(N+1) 的 key 要搬家**；本例 3 台加到 4 台，约 3/4 要搬。反过来缩容：缩容前有 N 台、减到 N-1 台(本例 N=4)，留下的概率约 1/N，迁移约 **(N-1)/N**，同样是七成多。

拿 12 个 key 走一遍，k0 到 k11 的哈希值就取 0 到 11：

![图1 取模分片扩容，大量 key 重新映射](images/fig1.png)

上图里只有 k0、k1、k2 原地不动，其余 9 个全换了机器，**迁移比例 75%**。这还只是 12 个 key，线上几千万个 key 一起搬家，带宽、CPU 全都得跟着抖。

更难受的是命中率。刚搬过去的机器还是空的，大量请求直接穿透到数据库——**一次扩容，换来一次大面积缓存失效**，这买卖怎么算都亏。

### 把哈希值首尾接成一个环

加机器就一定要全体重排吗？能不能只让一小部分 key 动一动？

能。思路是把"除以 N"这件事彻底扔掉：**机器不编号了，key 也不算余数了，大家都站到一个环上**。

哈希函数的输出是 0 到 2^32-1，把这两个头尾接起来，就是一个**一致性哈希环**。机器先上环：对机器名做哈希，落到环上某个位置；key 后上环：对 key 做哈希，也落到某个位置。然后 key 顺时针走，**遇到的第一个机器就是它的归属**。

![图2 一致性哈希环，4 个节点把环切成 4 段](images/fig2.png)

你可以把环想成一张圆桌，4 个服务员(A、B、C、D)站在桌边，客人(key)坐下后，归**顺时针第一个服务员**管。这个比喻能一直用下去：服务员请假，他管的客人交给顺时针下一个；新来一个服务员，也只从某个位置开始接一段客人，其他人的客人该谁管还谁管。

当然，真实圆桌上客人不会自己换位置，环上的归属是每次用哈希现算的(算一次 O(logN)，后面细说)。

### key 到底怎么找节点

规则就三步：

(1) 对 key 做哈希，得到一个 0 到 2^32-1 的位置；
(2) 从这个位置**顺时针**往前走，遇到的第一个节点就是归属；
(3) 如果一直走到 2^32-1 还没遇到，就**绕回 0** 继续找，环没有终点。

![图3 key 顺时针找第一个节点](images/fig3.png)

例如上图，k1 落在 A 和 B 之间，顺时针先碰到 B，归 B；k2 落在 B 和 C 之间，顺时针先碰到 C，归 C。就这么直白，没有余数，也没有取模。

代码里连"顺时针走"都不用自己写，`TreeMap` 就是现成的有序环：`ceilingEntry(hash)` 找**大于等于该哈希值的第一个位置**，找不到就取 `firstEntry()` 绕回开头。

```java
public String getNode(String key) {
    if (ring.isEmpty()) {
        return null;
    }
    Map.Entry<Long, String> entry = ring.ceilingEntry(hash(key));  //顺时针第一个不小于 key 的位置
    if (entry == null) {
        entry = ring.firstEntry();  //越过 2^32 的圈口，回到环的开头
    }
    return entry.getValue();
}
```

一次查找就是一次二分，复杂度 **O(logM)**，M 是环上的点数，现在等于节点数，后面会变成节点数 × 虚拟节点数。

### 加一台机器，只动一小段

现在再看扩容，就完全是另一幅画面了。新节点 D 落在 C 和 A 之间，它只接管 **C 到 D 这一小段**；D 到 A 那一段仍然归 A，B 和 C 的地盘一点没动。

![图4 新增节点只接管相邻区间](images/fig4.png)

新节点 D 探个头说："我只接管邻居的一段，其他别动！"确实如此。**迁移量从"几乎全部"降到"约 1/(N+1)"**：3 台加 1 台，理论上约 25% 的 key 换机器，另外 75% 纹丝不动。

为什么是 1/(N+1)？新节点只从某一个节点手里拿走一段，剩下 N-1 个节点的区间原封不动，它拿走的期望份额正好是整圈的 1/(N+1)。删节点就是反过来：它的地盘整个并给顺时针下一个节点，迁移量约 1/N。

把环的规则写成代码，核心就是三个方法。`addNode` 把机器的虚拟节点一个个挂上环，`removeNode` 把它们摘下来，`getNode` 顺时针找第一个：

```java
public void addNode(String node) {
    List<Long> points = new ArrayList<>();
    for (int i = 0; i < virtualNodes; i++) {
        long pos = hash(node + "#VN" + i);
        ring.put(pos, node);      //虚拟节点就是物理节点在环上的分身
        points.add(pos);
    }
    nodePoints.put(node, points);
}

public void removeNode(String node) {
    List<Long> points = nodePoints.remove(node);
    if (points == null) {
        return;
    }
    for (long pos : points) {
        ring.remove(pos);         //分身撤走，它管的区间自动并给顺时针下一个节点
    }
}
```

完整代码再加一个 `main`，3 个节点各挂 150 个虚拟节点，先分 10000 个 key，再加入 node-D 重新分一次：

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

/**
 * @author bigsai
 */
public class ConsistentHash {

    private final TreeMap<Long, String> ring = new TreeMap<>();          //环上的位置 -> 物理节点
    private final Map<String, List<Long>> nodePoints = new HashMap<>();  //每个节点占了哪些位置，删的时候好收摊
    private final int virtualNodes;                                      //每个物理节点挂多少个虚拟节点

    public ConsistentHash(int virtualNodes) {
        this.virtualNodes = virtualNodes;
    }

    public void addNode(String node) {
        List<Long> points = new ArrayList<>();
        for (int i = 0; i < virtualNodes; i++) {
            long pos = hash(node + "#VN" + i);
            ring.put(pos, node);      //虚拟节点就是物理节点在环上的分身
            points.add(pos);
        }
        nodePoints.put(node, points);
    }

    public void removeNode(String node) {
        List<Long> points = nodePoints.remove(node);
        if (points == null) {
            return;
        }
        for (long pos : points) {
            ring.remove(pos);         //分身撤走，它管的区间自动并给顺时针下一个节点
        }
    }

    public String getNode(String key) {
        if (ring.isEmpty()) {
            return null;
        }
        Map.Entry<Long, String> entry = ring.ceilingEntry(hash(key));  //顺时针第一个不小于 key 的位置
        if (entry == null) {
            entry = ring.firstEntry();  //越过 2^32 的圈口，回到环的开头
        }
        return entry.getValue();
    }

    static long hash(String s) {   //先算 hashCode，再做一轮扰动，把高位低位搅匀
        int h = s.hashCode();
        h ^= h >>> 16;
        h *= 0x85ebca6b;
        h ^= h >>> 13;
        h *= 0xc2b2ae35;
        h ^= h >>> 16;
        return h & 0xffffffffL;
    }

    static Map<String, Integer> count(ConsistentHash ch, String[] keys) {
        Map<String, Integer> load = new TreeMap<>();
        for (String key : keys) {
            load.merge(ch.getNode(key), 1, Integer::sum);
        }
        return load;
    }

    static void printLoad(Map<String, Integer> load) {
        int total = 0;
        for (int v : load.values()) {
            total += v;
        }
        for (Map.Entry<String, Integer> e : load.entrySet()) {
            System.out.printf("  %s: %5d 个 (%.2f%%)%n", e.getKey(), e.getValue(), e.getValue() * 100.0 / total);
        }
    }

    public static void main(String[] args) {
        int vnodes = 150;
        ConsistentHash ch = new ConsistentHash(vnodes);
        ch.addNode("node-A");
        ch.addNode("node-B");
        ch.addNode("node-C");

        String[] keys = new String[10000];
        String[] before = new String[keys.length];
        for (int i = 0; i < keys.length; i++) {
            keys[i] = "user:key:" + i;
            before[i] = ch.getNode(keys[i]);
        }
        System.out.println("3 个节点 x " + vnodes + " 个虚拟节点，10000 个 key 的负载：");
        printLoad(count(ch, keys));

        ch.addNode("node-D");
        int moved = 0;
        for (int i = 0; i < keys.length; i++) {
            if (!ch.getNode(keys[i]).equals(before[i])) {
                moved++;
            }
        }
        System.out.println();
        System.out.println("加入 node-D 后：");
        printLoad(count(ch, keys));
        System.out.printf("一致性哈希迁移：%d / %d = %.2f%%%n", moved, keys.length, moved * 100.0 / keys.length);

        int modMoved = 0;
        for (String key : keys) {
            long h = hash(key);
            if (h % 3 != h % 4) {
                modMoved++;
            }
        }
        System.out.printf("同样这批 key 改用取模分片：迁移 %d / %d = %.2f%%%n", modMoved, keys.length, modMoved * 100.0 / keys.length);

        System.out.println();
        System.out.println("对照组：4 个节点，每个只挂 1 个虚拟节点");
        ConsistentHash skew = new ConsistentHash(1);
        skew.addNode("node-A");
        skew.addNode("node-B");
        skew.addNode("node-C");
        skew.addNode("node-D");
        printLoad(count(skew, keys));
    }
}
```

跑一组看看：

> 3 个节点 x 150 个虚拟节点，10000 个 key 的负载：
>   node-A:  3109 个 (31.09%)
>   node-B:  3325 个 (33.25%)
>   node-C:  3566 个 (35.66%)
>
> 加入 node-D 后：
>   node-A:  2305 个 (23.05%)
>   node-B:  2546 个 (25.46%)
>   node-C:  2574 个 (25.74%)
>   node-D:  2575 个 (25.75%)
> 一致性哈希迁移：2575 / 10000 = 25.75%
> 同样这批 key 改用取模分片：迁移 7454 / 10000 = 74.54%

看到没，加了一台机器，**只有 25.75% 的 key 换了东家**，剩下七成多原地不动；同样这批 key 要是用取模，得搬 74.54%。这就是一致性哈希最值钱的地方。

### 节点少的时候，环会歪

先别急着高兴。环上的位置是哈希出来的，**节点想站哪儿就站哪儿，不管间距**。4 个节点要是挤在同一侧，某一个节点就得管大半个环。

![图5 数据倾斜：节点扎堆，一个节点管一大段](images/fig5.png)

上图是一种极端情况：4 个节点挤在 45 度的范围里，A 一个人管了 315 度，**约 87.5% 的 key 全压给它**，另外三个节点分剩下的 12.5%。代码里跑一组，倾斜没那么夸张，但一样难看，每个节点只挂 1 个虚拟节点：

> 对照组：4 个节点，每个只挂 1 个虚拟节点
>   node-A:  4928 个 (49.28%)
>   node-B:    18 个 (0.18%)
>   node-C:  4354 个 (43.54%)
>   node-D:   700 个 (7.00%)

node-B 只分到 18 个 key(别小看这个 0.18%，线上就是它闲着、别人冒烟)。这不是节点性能差，纯粹是**站位运气差**。

你可能会问：那我多买几台机器，节点多了不就均匀了？加机器只是多几个落点，站得匀不匀还是看运气，机器本身还要花钱(预算第一个不答应)。更划算的办法，是让现有节点"多站几个位置"。

### 虚拟节点：一个节点开几百个分身

办法很朴素：**一个物理节点，在环上映射成几百个虚拟节点**。代码里就是给机器名加个后缀，`node-A#VN0`、`node-A#VN1`……每个后缀哈希出一个位置，全都算 A 的地盘。

![图6 虚拟节点：一个物理节点映射成多个环上位置](images/fig6.png)

key 还是顺时针找第一个点，只不过找到的是"分身"，最后归给分身背后的物理节点。分身一多，大段区间会被别的节点的分身切碎，**负载自然就匀了**。就像一家店在城里开了几百个取餐点，顾客就近取，不用全挤到总店。

还是上面 3 个节点，这次每个挂 150 个虚拟节点，回头看第一段输出：**31.09%、33.25%、35.66%**，而对照组是 **49.28%、0.18%、43.54%、7.00%**。最大偏差从几百倍压到几个百分点，虚拟节点这招算是把倾斜摁住了。

代价是环上的点从 N 个变成 N × 150 个，查找还是 O(log(N×150))，量级没变，只是常数大了一点。虚拟节点数也不是越多越好：太少压不住倾斜，太多会让环变大、增删变慢，工程里常见几百个，够用就行。

### 复杂度与应用

一次 `getNode` 就是 `TreeMap.ceilingEntry`，**O(logM)**，M = 节点数 × 虚拟节点数。增删一个节点要动 V 个虚拟节点，每个 O(logM)，合计 **O(V logM)**；V 是固定常数，量级仍是 **O(logM)**。真正搬的数据只有它接管的那一段，新增时约 **1/(N+1)**，删除时约 **1/N**。

所以它特别适合"节点会经常增减"的场景：

- **分布式缓存**：Memcached、Redis 分片，加机器只搬一小段；
- **负载均衡**：按客户端 IP 做哈希，同一台机器尽量落到同一个后端；
- **分库分表 / RPC 路由**：数据量和机器数都在变，谁也不想每次扩容都全量迁移。

Redis Cluster 用的是 16384 个哈希槽，不是严格的环，但**思路一脉相承**：把"取模的 N"固定下来，扩缩容只动槽的归属，不动 key 的算法。

面试里被问"一致性哈希怎么解决扩容问题"，答两点就够了：**key 和节点同环，顺时针找节点，扩容只影响相邻区间**；再补一句**虚拟节点解决数据倾斜**，基本就稳了。

### 结语

到这里，一致性哈希就讲完了。取模分片为什么一扩容就搬走七成多、key 和节点怎么上环、顺时针规则怎么把迁移量压到 1/(N+1)、虚拟节点又怎么把数据倾斜摁下去，都过了一遍。

留个问题：如果某台机器配置是别人的两倍，你打算怎么让它多分点活？虚拟节点的数量能不能直接当权重用？想清楚这个，Redis Cluster 的 16384 个槽为什么够用，也就顺带明白了。
