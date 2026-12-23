# 数据结构与算法—Bellman-Ford与SPFA(负权边、负环、队列优化)

Dijkstra 和 Bellman-Ford 的分水岭，就是一个负号：一个见了负边就翻车，一个专治这种局面。

前面 Dijkstra 那篇，我们把"每次抓最近的点"这套玩法捋得很顺。可它有个前提：边权不能为负。现实里负权偏偏很常见，平台补贴、满减折扣、汇率差，走一段路"倒赚"一点，都是负边。这么聪明的 Dijkstra，碰到一条负边就真没辙了？

真没辙。通过本文，你一定能搞懂它为什么翻车、Bellman-Ford 怎么笨鸟先飞、负环怎么抓，以及 SPFA 什么时候能快、什么时候会被卡。

### Dijkstra 为什么一遇负权就翻车

Dijkstra 的信仰是：**每次弹出距离最小的点，它的最短路就定稿了**。无负权时这没毛病，因为后面的路只会越走越远。负边一来，"越走越远"这个前提就碎了。**已定稿的点，可能被后来的一条负边改小，这就是矛盾**。

看这张图，s 到 a 是 3，s 到 b 是 2，a 到 b 是 -2，b 到 c 是 2：

![图1 负权边让 Dijkstra 失效](images/fig1.png)

Dijkstra 先抓 b，d=2，当场定稿；再抓 a，d=3。等 a 出队，发现 a->b 能把 b 从 2 改成 1，可 b 已经定稿，改不动了，c 也跟着停在 4。真实最短路是 s->a->b->c，b=1、c=3。

一条负边，带崩一串：等大家都拍板了，它才冒出来说"其实还有更便宜的走法"。

负权边在旁边冷笑："我一出现，你们之前的结论全得重算。" Dijkstra 不是代码写错了，是**"弹出即定稿"依赖"边权非负"这个假设**；假设一抽走，它就不成立了。

那我不定稿、允许反复改呢？那就不是 O((V+E)logV) 的那个 Dijkstra 了，遇到负环还会原地打转。

### Bellman-Ford：笨办法，但笨得可靠

既然"聪明"的 Dijkstra 怕负权，那就换一个"笨"的：**Bellman-Ford**。

它的规则土得掉渣：每一轮把所有边扫一遍；对每条边 u->v，如果 `dist[u] + w < dist[v]`，就把 `dist[v]` 改小。这个动作叫**松弛**。

简单的说，松弛就是"借个道"：从 u 绕到 v 比原来的路更便宜，就改走 u 这条。它就像一位不嫌累的快递员，每一轮把全城路线重跑一遍，谁家的门牌能更短就改一笔。

> Bellman-Ford 对所有边做 V-1 轮松弛；第 k 轮结束时，所有边数不超过 k 的最短路都已确定。

换句话说，第 1 轮至少保证边数不超过 1 的最短路，第 2 轮保证不超过 2 条边，一轮轮往外扩。

我们拿这张 4 个点的图走一遍，边按 2->3、1->3、1->2、0->1、0->2 的顺序扫：

![图2 Bellman-Ford 三轮推进](images/fig2.png)

第 1 轮：0->1 松成 4，0->2 松成 6，1 和 2 变橙。

第 2 轮：2->3 用 6+2 松成 8，1->2 用 4-3 松成 1。

第 3 轮：2->3 用 1+2 松成 3；到这儿 d=[0,4,1,3]，再扫也改不动了。

每多一轮，边数上限就加 1；V-1 轮下来，所有层都覆盖。核心循环就这几行：

```java
for (int round = 1; round < n; round++) {       //最多 n-1 轮
    boolean updated = false;
    for (int[] e : edges) {
        int u = e[0], v = e[1], w = e[2];
        if (dist[u] != INF && dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            updated = true;
        }
    }
    if (!updated) break;                        //没人变短，提前收工
}
```

### 为什么偏偏是 V-1 轮？

凭什么偏偏是 V-1 轮，不是 V 轮、V+1 轮？

先看这张图，为什么 V-1 轮就够：

![图3 为什么 V-1 轮足够](images/fig3.png)

一条最短路最多 V-1 条边。V 个点，不重复走点，最多串起 V-1 条边；一旦超过 V-1 条，按抽屉原理，必然有点被走两次，中间就绕了个圈。没有负环时，绕圈不会让路更短，剪掉圈不会变长，所以最短路一定可以不绕圈。你可以把每轮想象成往水里扔石子，波纹一圈圈往外扩；V-1 轮就是波纹最多扩散 V-1 层。

**第 k 轮结束，所有边数不超过 k 的最短路都已经算对**；最短路最多 V-1 条边，所以 V-1 轮封顶。

注意：不是"每轮只能推一层"，边序好的时候一轮能推好几层，V-1 是最坏情况的上限。这也是为什么代码里加个 `updated` 标记，一轮没人变短就提前收工。

### 负环：第 V 轮还在动，就是出事了

V-1 轮之后还没完，就要查负环。

什么是负环？一圈走下来，边权之和小于 0。比如 1->2 是 -3，2->3 是 1，3->1 是 -2，绕一圈 -4。每绕一圈，距离就少 4，根本没有最小值，最短路不存在。负环就像一个"越走越便宜"的圈套，绕一次赚一次，算法当然停不下来。

检测办法很朴素：**再做第 V 轮，如果还能松弛，说明有负环**。如果没有负环，V-1 轮已经把所有最短路定死，第 V 轮不可能再改小任何距离。

还是用一张图看第 4 轮发生了什么：

![图4 第 V 轮仍能松弛](images/fig4.png)

图里 3 轮结束后 d=[0,2,-1,0]，看着不动了；第 4 轮 3->1 松成 -2，1->2 再松成 -5，还在动，负环实锤。这一轮 2->3 排在 1->2 前面，用的是旧的 d2，所以没动；下一轮它还会接着降。

注意：只检测**从源点可达**的负环。源点根本走不到的负环，不影响源点的最短路，可以不管。

负环检测不是玩具。汇率套利就能建模成负环：把汇率取负对数当边权，绕一圈为负，就说明能空手套白狼。

### SPFA：给 Bellman-Ford 装个队列

BF 每轮把所有边扫一遍，很多边扫了也白扫。能不能只扫"刚刚变短"的点？

能，这就是 **SPFA(Shortest Path Faster Algorithm)**，队列优化的 Bellman-Ford。思路一句话：**只有被松弛过的点，才有资格去松弛别人**。

用一个队列存"距离刚变小的点"；每次取出队头 u，扫它的出边；如果 v 被改小，且 v 不在队列里，就把 v 入队。队列只存点号，距离记在 `dist` 里，所以同一个点可以带着新距离继续待在队里。只有距离刚变小的点，才有资格进队列。

队列怎么变，看这张图：

![图5 SPFA 队列](images/fig5.png)

图里从 0 出发：

① 出队 0，1 松成 4、2 松成 6，队列 [1,2]；

② 出队 1，2 再松成 1(已在队里，不重复加)，3 松成 9，队列 [2,3]；

③ 出队 2，3 松成 3(也在队里，只更新距离)，队列 [3]；3 出队后队列空，收工。

每个点只在变短且不在队里时入队，很多边根本轮不到扫。稀疏图上跑得飞快，这也是竞赛里大家爱用它的原因。入队次数还能顺手判负环：一个点进队达到 V 次，说明它被负环带着转圈了。

但 SPFA 不是没有代价。它最坏是 **O(VE)**：一个点可能反复入队，每次都要扫它的出边。出题人构造菊花图、网格图，就能把它卡回 BF 的水平，常数还未必更小。竞赛圈有句玩笑话"SPFA 已死"，说的就是这种被针对性数据支配的恐惧。

取舍很简单：

- 数据随机、图稀疏、时间紧：SPFA 很香；
- 要稳、要判负环、图不大：老老实实 BF；
- 有负权又想要 Dijkstra 的稳定：可以学 Johnson 重赋权，给每条边加势能把负权转成非负。

SLF、LLL 这类小优化能让 SPFA 平均更快，但改不了最坏复杂度。工程上更常见的是：有负权就上 BF，或者 Johnson 重赋权后再跑 Dijkstra；SPFA 只当稀疏图里的快刀，别把它当成稳定承诺。

### 三者怎么选

对比表我直接画成一张图：

![图6 三者对比与选型](images/fig6.png)

- **Dijkstra**：权值只能非负；堆优化 O((V+E)logV)；不能判负环；地图导航这类无负权场景是王者。
- **Bellman-Ford**：权值可负；O(VE)；能判负环；图小、要稳妥、要判负环时上它。
- **SPFA**：权值可负；平均快，最坏 O(VE)；入队 ≥ V 次能判负环；稀疏图、随机数据好用，但要有被卡的心理准备。

一句人设：Dijkstra"没负权我最强"，BF"笨但绝不漏"，SPFA"快但可能被卡"。图稠密时 BF 的 O(VE) 会很难看；图稀疏、数据随机时，SPFA 往往接近 O(E)。

面试官很爱问这三个的差别，记住三句话就能答到点上：Dijkstra 不能负权，是因为"弹出即定稿"的假设被打破；BF 要 V-1 轮，是因为最短路最多 V-1 条边；SPFA 最坏 O(VE)，可能被特殊数据卡。

### 完整代码

两个算法加两组测试数据，装在一个类里：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedList;
import java.util.List;
import java.util.Queue;

/**
 * Bellman-Ford 与 SPFA：负权图最短路
 *
 * @author bigsai
 */
public class BellmanFordSPFA {
    private static final int INF = Integer.MAX_VALUE / 2;   //留点余量，防止加法溢出

    /**
     * Bellman-Ford：返回 src 到各点的最短距离；存在从 src 可达的负环时返回 null
     */
    public static int[] bellmanFord(int n, int[][] edges, int src) {
        int[] dist = new int[n];
        Arrays.fill(dist, INF);
        dist[src] = 0;

        for (int round = 1; round < n; round++) {       //最多松弛 n-1 轮
            boolean updated = false;
            for (int[] e : edges) {
                int u = e[0], v = e[1], w = e[2];
                if (dist[u] == INF) {
                    continue;                            //u 还没够着，先别管这条边
                }
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    updated = true;
                }
            }
            if (!updated) {
                break;                                   //这一轮没人变短，提前收工
            }
        }

        boolean hasNegativeCycle = false;
        for (int[] e : edges) {                          //第 n 轮还能松，就是负环
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != INF && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;                   //这一轮已经不算数了，只为确认
                hasNegativeCycle = true;
            }
        }
        return hasNegativeCycle ? null : dist;
    }

    /**
     * SPFA：队列优化的 Bellman-Ford；存在负环时返回 null
     */
    public static int[] spfa(int n, List<int[]>[] graph, int src) {
        int[] dist = new int[n];
        Arrays.fill(dist, INF);
        dist[src] = 0;

        boolean[] inQueue = new boolean[n];
        int[] enterCount = new int[n];                   //入队次数，用来判负环
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(src);
        inQueue[src] = true;
        enterCount[src] = 1;

        while (!queue.isEmpty()) {
            int u = queue.poll();
            inQueue[u] = false;
            for (int[] e : graph[u]) {
                int v = e[0], w = e[1];
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    if (!inQueue[v]) {                   //已经在队里就不重复排
                        queue.offer(v);
                        inQueue[v] = true;
                        enterCount[v]++;
                        if (enterCount[v] >= n) {
                            return null;                 //进队 n 次，绕出负环了
                        }
                    }
                }
            }
        }
        return dist;
    }

    @SuppressWarnings("unchecked")
    public static void main(String[] args) {
        //图1：有负权，但没有负环
        int n1 = 4;
        int[][] edges1 = {
                {2, 3, 2}, {1, 3, 5}, {1, 2, -3}, {0, 1, 4}, {0, 2, 6}
        };
        List<int[]>[] graph1 = new List[n1];
        for (int i = 0; i < n1; i++) {
            graph1[i] = new ArrayList<>();
        }
        for (int[] e : edges1) {
            graph1[e[0]].add(new int[]{e[1], e[2]});
        }

        int[] d1 = bellmanFord(n1, edges1, 0);
        int[] d2 = spfa(n1, graph1, 0);
        System.out.println("图1 Bellman-Ford: " + Arrays.toString(d1));
        System.out.println("图1 SPFA: " + Arrays.toString(d2));
        System.out.println("两种算法结果一致: " + Arrays.equals(d1, d2));

        //图2：1->2->3->1 构成负环，绕一圈少 4
        int[][] edges2 = {
                {3, 1, -2}, {2, 3, 1}, {1, 2, -3}, {0, 1, 2}
        };
        int[] bad = bellmanFord(4, edges2, 0);
        System.out.println("图2 含负环：" + (bad == null ? "检测到负环" : "未检测到负环"));
    }
}
```

跑起来对一对：

> 图1 Bellman-Ford: [0, 4, 1, 3]
> 图1 SPFA: [0, 4, 1, 3]
> 两种算法结果一致: true
> 图2 含负环：检测到负环

图1 里 SPFA 的 [0,4,1,3] 和 BF 完全一致，说明没写歪；图2 被 BF 抓出负环。

### 结语

到这里，Bellman-Ford 和 SPFA 就讲完了。我们从 Dijkstra 的负权翻车讲起，搞懂了松弛是借道、BF 为什么扫 V-1 轮、负环怎么用第 V 轮抓、SPFA 怎么用队列只叫醒刚变短的点，也知道了它的 O(VE) 最坏复杂度。BF 的笨，是把所有边一遍遍扫；SPFA 的快，是只算刚变短的那部分。

无负权上 Dijkstra，有负权上 BF，想快就 SPFA，但要留好后手——这套东西写起来不长，坑却密：队列里重复入队、负环少判一轮、inQueue 忘了清，随便踩一个都能对着 WA 发呆。我先把能想到的都标出来了，剩下的等你亲手撞一次，印象更深。
