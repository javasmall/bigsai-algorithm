# 数据结构与算法—最小生成树(Prim、Kruskal、Boruvka 一篇捋清)

最短路问的是"怎么走得近"，最小生成树问的是"怎么连得省"，看着像亲戚，其实是两套算法。

先抛个场景：六座城市要修路互通，候选路线和造价摆在桌上，预算就那么点，怎么修最省？公路、电网、光缆、自来水管，背后都是同一道题。

不少人对 Prim 和 Kruskal 的印象，停在"两个名字很怪的贪心算法"：代码能背个大概，可要问"凭什么这么贪不会错"，就卡住了。更麻烦的是，网上大量文章一句"这两种算法时间复杂度一致"就带过去了——堆版 Prim 是 O(ElogV)，Kruskal 是 O(ElogE)，矩阵版 Prim 是 O(V²)，**不能一概而论**。

通过本文，你不仅能手写这两个算法，还能把切分定理、三者的复杂度差异，以及常被漏掉的 Boruvka 一起捋顺，面试被追问也不慌。

### 六座城市，一笔修路账

先看账。六座城市代号 A-F，候选路和造价如下(单位：亿元)：

![图1 六座城市的修路造价](images/fig1.png)

上图 6 个点、8 条边：A-C 1 亿、C-F 4 亿、F-D 2 亿、C-B 5 亿、B-E 3 亿，另外 A-D、C-D 各 5 亿，E-F 6 亿。

每两座城都修，15 条路纯属烧钱；只修 4 条，6 座城又连不成一片。**连通 n 个点，最少要 n-1 条边**，这里是 5 条。

那是不是把最便宜的 5 条挑出来就行？不不不。1、2、3、4 之后，第五便宜的 5 有三条(A-D、C-D、C-B)；挑 A-D 或 C-D，B、E 就成孤岛，只有 C-B 连得通。

这题有两个约束同时压着：**边要少，n-1 条**，还不能成环，总造价还得最低。

### 什么是最小生成树

> 连通图的生成树，是包含图中全部 n 个顶点的一个极小连通子图，它恰好有 n-1 条边；权值之和最小的那棵，叫最小生成树(Minimum Spanning Tree，MST)。

"生成"说的是**一个点都不能落下**，"树"说的是**连通且无环**。两个词合起来，正好就是上面那两条约束。

拿图1 来说，A-C(1)、C-F(4)、F-D(2)、C-B(5)、B-E(3) 这 5 条边把 6 座城全连上，没有环，总造价 1+4+2+5+3 = **15 亿元**。

5 条边能凑出的最小和正好是 1+2+3+4+5 = 15，这棵树不可能更便宜了。

这里先记住一句：**MST 不是"最便宜的 n-1 条边"，而是"不成环的边里最便宜的那一批"**。差之毫厘，谬以千里。

至于怎么找，江湖上有两派性格完全不同的选手：Prim 就像**滚雪球**，从一座城出发，越滚越大；Kruskal 就像**赶集捡便宜**，把路按价钱排一排，从最便宜的开始拿。还有一位低调的 Boruvka，让每个块自己去找最近的邻居。

风格差这么远，凭什么都能找到最优解？靠的是同一条定理。

### 切分定理：贪心的底气

> 把顶点任意分成两堆 S 和 V-S，这叫一个**切分**。横跨这个切分的所有边里，权值最小的那条，一定属于某棵最小生成树。

先别急着信，看图。虚线把 6 座城切成 {A, C, D} 和 {B, E, F} 两堆：

![图2 切分定理](images/fig2.png)

横跨这条切分的边只有三条：C-B 5、C-F 4、D-F 2。最小的是 **D-F 2**，定理说它一定在 MST 里。回头看我们的答案，D-F 确实在。

凭什么这么肯定？用**反证 + 交换**，两步就够：

(1) 假设某棵 MST 叫 T，它偏偏不含 e(D-F)。把 e 硬加进 T，树里就多出一个环——树上任意两点本来就有唯一通路，再加一条边必成环。

(2) 这个环从切分左边走到右边，再走回左边，**必然有另一条边 f 也横跨这个切分**。把 f 删掉，环破了，图重新变成一棵生成树 T'。

关键在权值：e 是横跨切分的最小边，所以 w(e) ≤ w(f)。于是 w(T') = w(T) - w(f) + w(e) ≤ w(T)。可 T 已经最小了，权值不可能再小，只能取等号——**T' 也是一棵 MST，而且它含 e**。

定理证完。注意最后那个等号：如果 w(e) = w(f)，换完权值不变，说明 e 属于"某棵"MST，不一定属于"你手里这一棵"。等权边一多，MST 本来就不唯一。

这条定理是整篇的地基：**Prim 的"树内 vs 树外"是一个切分，Kruskal 的"两个连通块"也是一个切分**。两位选手看着不像，其实都在同一条定理底下选边。

### Prim：滚雪球，一次粘一个

Prim 的思路很朴素：先随便找座城当雪球，然后每次从"一头在雪球里、一头在雪球外"的路里，挑最便宜的那条，把外面那座城粘进来。

(1) 选一个起点，标记为已入树；
(2) 在所有"一端已入树、一端未入树"的边里，挑权值最小的；
(3) 把这条边和另一端的新城一起纳入，重复 (2)，直到 n 个点全部入树。

以 A 为起点，三个阶段是这样：

![图3 Prim 生长过程](images/fig3.png)

阶段一，树里只有 A，能出去的边是 A-C 1、A-D 5，选 **A-C 1**。阶段二，边界变成 A-D 5、C-B 5、C-D 5、C-F 4，选 **C-F 4**；F 一入树，又冒出一条 F-D 2，比 4 还小，紧接着选它。阶段三，选 C-B 5、B-E 3，6 个点凑齐，总价 15。

看清楚这条顺序：**1、4、2、5、3，根本不是升序**。

贪心怎么还带回头捡便宜的？其实很容易解释——**候选池是随新点入树才扩大的**。F 没入树之前，F-D 这条边根本不在池子里，2 再小也轮不到它。

把候选池摊开看，就更清楚了：

![图4 Prim 的候选边](images/fig4.png)

此时树里是 {A, C, F}，蓝色虚线是 5 条候选边：A-D 5、C-B 5、C-D 5、F-D 2、F-E 6。红圈里的 F-D 2 最小，它探出头喊了一句："我最便宜，先选我！"于是就选它了(候选池里论资排辈，只认价钱)。

注意灰扑扑的 B-E 3：比 5 便宜，却连候选都不是，因为**两端都在树外**。Prim 贪的是边界最小，不是全局最小。

Prim 只维护两个数组：`dist[v]` 表示 v 到树的**最小边权**，`parent[v]` 记住这条边是从树里哪个点伸过来的。核心循环就这几行：

```java
for (int v = 0; v < n; v++) {
    if (!inTree[v] && graph[u][v] < dist[v]) {
        dist[v] = graph[u][v];   //只比较单条边权，不做累加
        parent[v] = u;
    }
}
```

复杂度分两版：邻接矩阵 + 每轮扫一遍 `dist`，是 **O(V²)**；邻接表 + 小顶堆，是 **O(ElogV)**。堆里最多 O(E) 条记录，logE 和 logV 只差常数倍，所以也有文章写成 O(ElogE)，量级上是一回事。

**这里有个特别容易混的坑：Prim 和 Dijkstra 长得几乎一样，但 dist 的含义完全不同。**

Dijkstra 的 `dist[v]` 是"源点到 v 的路径和"，更新时写 `dist[u] + w`；Prim 的 `dist[v]` 是"v 到树的某一条边的权值"，更新时只写 `w`。举个例子：A-B 100、A-C 1、C-B 2。Prim 里 B 到树的距离是 2(直接连 C)，Dijkstra 里 A 到 B 的距离是 3(走 A-C-B)。

一句话记住：**Prim 关心"离树多远"，Dijkstra 关心"离起点多远"**。前者选的是边，后者选的是路径，差一行代码，差一个世界。

### Kruskal：把边排个队，从便宜的捡起

Kruskal 更直接：所有边按权值排队，从最便宜的开始拿；拿起来先看两端的城通没通，**没通就修，通了就扔**。

(1) 所有边按权值升序排序；
(2) 依次取出最小的边 (u, v)；
(3) 用并查集查 u、v 是否在同一连通块：不在就合并、选中这条边；在就跳过，选了必成环。并查集三句话：每个点记父节点，顺父指针找根；根相同就是同一块；选边时根不同就合并，根同就跳过；
(4) 边处理完就结束，此时选中的恰好是 n-1 条，就是 MST。

对着图走一遍，8 条边排好队后是这样：

![图5 Kruskal 逐条选边](images/fig5.png)

前四条 1、2、3、4 都顺利入选，连通块变成 {A, C, D, F} 和 {B, E}。轮到第 5 条 A-D 5 时，A 和 D 早就通过 A-C-F-D 连上了，**这条边一修就是一个环**，打叉扔掉。第 6 条 C-B 5 把两个块接上，5 条边凑齐，后面 C-D 5、E-F 6 也全部打叉。

并查集在这里只干两件事：**find 查根，union 合并**。两个点根相同，说明已经在一个块里；根不同，就把小树挂到大树底下。整个过程就是连通块不断合并：

![图6 Kruskal 与并查集](images/fig6.png)

初始 6 个孤块，选完 1、2、3 变成 3 个块，选完第 4 条变成 2 个块，最后 C-B 一接，只剩 1 个块(块数归 1，世界和平)。

这块的代码也很短：

```java
for (int[] e : sorted) {
    if (union(parent, size, e[0], e[1])) {   //根不同才合并，根相同说明会成环
        result.edges.add(new Edge(e[0], e[1], e[2]));
        result.total += e[2];
    }
}
```

排个序就从小的捡，凭什么保证最优？还是切分定理。取当前边 e 的 u 端所在连通块 S，所有比 e 更小的横跨边，排序里都排在 e 前面，早就处理过了；它们横跨 S，两端当时必然不在同一个块，所以**只要存在，就一定会被选中**。既然一条都没被选中，说明 e 就是横跨 S 的最小边——定理一罩，e 必属于某棵 MST。

复杂度很好算：排序 O(ElogE) 是大头，并查集那部分近似 O(E)，合起来 **O(ElogE)**。E 接近 V² 的稠密图，这个 logE 要多乘一个 V²；E 只有 V 量级的稀疏图，它几乎就是 O(VlogV)，非常划算。

### Boruvka：每个块各找各的最近邻居

Boruvka 年纪最大，思路却最适合今天的多核和分布式。

(1) 一开始每个点自成一个连通块；
(2) 每一轮，**每个块各自挑一条连到块外的最小边**；
(3) 把这些边一起加进来合并，块数至少减半；
(4) 只剩一个块时结束。

以图1 为例，第一轮 6 个孤块各自挑：A 挑 A-C 1，C 也挑 A-C 1；D 和 F 互挑 D-F 2；B 和 E 互挑 B-E 3。三对互相看对眼，直接合并成 3 个块。

![图7 Boruvka 每轮各块选最小出边](images/fig7.png)

第二轮，{A, C} 挑 C-F 4，{D, F} 也挑 C-F 4，两块合并；{B, E} 挑 C-B 5，接上大部队。两轮结束，选中的边正好是 1、2、3、4、5，总造价 15。

为什么最多 logV 轮？每个块都会和另一个块合并——它挑的边另一端就在别的块里——所以每轮块数至少减半。每轮扫一遍所有边是 O(E)，总共 **O(ElogV)**。

香处在于**每一轮里所有块的选择互不依赖**，可以扔给不同机器同时算。分布式里每个节点只知道自己那几条边，只报一条最小出边，通信量很小——这正是 Boruvka 在大规模图计算里仍然活跃的原因。

坑也有一个：两个块可能互选同一条边，同一轮各报一次；合并时判一下根，重复的自然被挡掉。

### 三者对比：复杂度到底谁高？

现在回到开头那句话。"Prim 和 Kruskal 时间复杂度一致"——这句话不对，因为 Prim 根本不是一个复杂度，而是两个：

![图8 三者复杂度与适用场景](images/fig8.png)

- **Kruskal**：O(ElogE)，瓶颈在排序；
- **Prim(邻接矩阵)**：O(V²)，每轮扫一遍所有点；
- **Prim(邻接表 + 堆)**：O(ElogV)；
- **Boruvka**：O(ElogV)，轮数 logV，每轮 O(E)。

严格按大O算，logE 和 logV 只差常数倍，Kruskal 和堆版 Prim 本来就同阶——"一致"的说法就是从这里来的。但这句话只对了一半：Prim 还有矩阵版 O(V²)，跟另外两个差着量级；就算同阶，常数和瓶颈也完全不同。稠密图上，Kruskal 要 V²logV，矩阵 Prim 只要 V²，差一个 logV；稀疏图上，矩阵 Prim 的 V² 又远大于 Kruskal 的 ElogE。

数字最直观：V = 10 万、E = 100 万，Kruskal 大约 2×10⁷ 次比较，矩阵 Prim 是 10¹⁰ 次，**差 500 倍**。不过这个对比只算时间、不算内存：V=10 万时矩阵本身就要 10¹⁰ 格(约 40GB)，根本开不出来。**矩阵 Prim 只适合 V 几千以内；10 万点请用堆版 Prim 或 Kruskal。**

选型也就清楚了：

- **稠密图**用 Prim 的矩阵版，O(V²) 反而最省事，连堆都不用；
- **稀疏图**用 Kruskal，排序一下，并查集一路合并，代码短、常数小；
- **要并行、要分布式**，用 Boruvka，每轮各块独立开工。

一句话总结三家的性格：**Prim 是滚雪球，Kruskal 是捡便宜，Boruvka 是集体相亲**。

### 完整代码

图用邻接矩阵存，无边填 `INF`；Kruskal 另外要一份边表，main 里用同一份数据把两者都建好，保证面对的是同一张图。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

/**
 * @author bigsai
 */
public class MinSpanningTree {
    private static final int INF = Integer.MAX_VALUE / 2;   //无穷大取一半，相加不会溢出

    public static class Edge {
        public int u;
        public int v;
        public int w;

        public Edge(int u, int v, int w) {
            this.u = u;
            this.v = v;
            this.w = w;
        }

        @Override
        public String toString() {
            return name(u) + "-" + name(v) + "(" + w + ")";
        }
    }

    public static class MstResult {
        public int total;                              //最小生成树的总权值
        public int skipped;                            //Kruskal 扔掉的成环边数
        public List<Edge> edges = new ArrayList<>();   //选中的边
        public List<Integer> order = new ArrayList<>();//顶点入树顺序，Prim 专用
    }

    private static String name(int v) {
        return String.valueOf((char) ('A' + v));
    }

    /** 邻接矩阵版 Prim：graph[u][v] 是边权，没有边填 INF */
    public static MstResult prim(int n, int[][] graph) {
        MstResult result = new MstResult();
        boolean[] inTree = new boolean[n];   //已经长进树里的点
        int[] dist = new int[n];             //每个点到树的最小边权
        int[] parent = new int[n];           //这条最小边是从树里哪个点伸过来的
        Arrays.fill(dist, INF);
        Arrays.fill(parent, -1);

        dist[0] = 0;                         //从 0 号点出发，起点到树的距离为 0
        for (int round = 0; round < n; round++) {
            int u = -1;
            for (int v = 0; v < n; v++) {    //扫一遍，挑离树最近的点
                if (!inTree[v] && (u == -1 || dist[v] < dist[u])) {
                    u = v;
                }
            }
            if (u == -1 || dist[u] == INF) { //图不连通，剩下的点够不着
                break;
            }
            inTree[u] = true;
            result.order.add(u);
            if (parent[u] != -1) {           //起点的 parent 是 -1，不产生边
                result.edges.add(new Edge(parent[u], u, dist[u]));
                result.total += dist[u];
            }
            for (int v = 0; v < n; v++) {    //新点入树，刷新它到树的距离
                if (!inTree[v] && graph[u][v] < dist[v]) {
                    dist[v] = graph[u][v];   //只比较单条边权，不做累加
                    parent[v] = u;
                }
            }
        }
        return result;
    }

    /** 边集版 Kruskal：edges 每行是 {u, v, w} */
    public static MstResult kruskal(int n, int[][] edges) {
        MstResult result = new MstResult();
        int[][] sorted = edges.clone();      //拷贝一份再排，不动调用者的数组
        Arrays.sort(sorted, (a, b) -> {
            if (a[2] != b[2]) {
                return a[2] - b[2];          //先按权值升序
            }
            if (a[0] != b[0]) {
                return a[0] - b[0];          //权相同按端点排，输出才稳定
            }
            return a[1] - b[1];
        });

        int[] parent = new int[n];
        int[] size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;                   //一开始各立山头
            size[i] = 1;
        }

        for (int[] e : sorted) {
            if (union(parent, size, e[0], e[1])) {   //根不同才合并，根相同说明会成环
                result.edges.add(new Edge(e[0], e[1], e[2]));
                result.total += e[2];
            } else {
                result.skipped++;                //两端早连通了，这条边会成环
            }
        }
        return result;
    }

    private static int find(int[] parent, int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];   //路径压缩：顺手把爷爷提上来
            x = parent[x];
        }
        return x;
    }

    private static boolean union(int[] parent, int[] size, int a, int b) {
        int ra = find(parent, a);
        int rb = find(parent, b);
        if (ra == rb) {
            return false;                    //已经连通，这条边不能要
        }
        if (size[ra] < size[rb]) {           //小树挂到大树下，树高长得慢
            int temp = ra;
            ra = rb;
            rb = temp;
        }
        parent[rb] = ra;
        size[ra] += size[rb];
        return true;
    }

    private static String names(List<Integer> order) {
        StringBuilder sb = new StringBuilder();
        for (int v : order) {
            sb.append(name(v)).append(' ');
        }
        return sb.toString().trim();
    }

    private static boolean sameEdges(MstResult a, MstResult b) {
        if (a.edges.size() != b.edges.size()) {
            return false;
        }
        Set<String> set = new HashSet<>();
        for (Edge e : a.edges) {
            set.add(Math.min(e.u, e.v) + "-" + Math.max(e.u, e.v));
        }
        for (Edge e : b.edges) {
            if (!set.remove(Math.min(e.u, e.v) + "-" + Math.max(e.u, e.v))) {
                return false;
            }
        }
        return set.isEmpty();
    }

    public static void main(String[] args) {
        int n = 6;
        String[] city = {"A", "B", "C", "D", "E", "F"};
        int[][] graph = new int[n][n];
        for (int[] row : graph) {
            Arrays.fill(row, INF);           //先全填无穷，再逐条加路
        }
        int[][] edges = {
                {0, 2, 1},   //A-C 1
                {1, 2, 5},   //B-C 5
                {0, 3, 5},   //A-D 5
                {2, 3, 5},   //C-D 5
                {2, 5, 4},   //C-F 4
                {3, 5, 2},   //D-F 2
                {4, 5, 6},   //E-F 6
                {1, 4, 3}    //B-E 3
        };
        for (int[] e : edges) {
            graph[e[0]][e[1]] = e[2];
            graph[e[1]][e[0]] = e[2];        //无向图，两个方向都记一笔
        }

        System.out.println("城市：" + String.join(" ", city));
        System.out.println("候选公路 " + edges.length + " 条，要连通 " + n + " 座城，得修 " + (n - 1) + " 条");
        System.out.println();

        MstResult p = prim(n, graph);
        System.out.println("Prim 入树顺序：" + names(p.order));
        System.out.println("Prim 选边：" + p.edges);
        System.out.println("Prim 总造价：" + p.total + " 亿元");
        System.out.println();

        MstResult k = kruskal(n, edges);
        System.out.println("Kruskal 选边：" + k.edges);
        System.out.println("Kruskal 跳过成环边：" + k.skipped + " 条");
        System.out.println("Kruskal 总造价：" + k.total + " 亿元");
        System.out.println();

        System.out.println("总造价相同：" + (p.total == k.total));
        System.out.println("选中的边集相同：" + sameEdges(p, k));
    }
}
```

main 里跑一遍，两边对个账：

> 城市：A B C D E F
> 候选公路 8 条，要连通 6 座城，得修 5 条
>
> Prim 入树顺序：A C F D B E
> Prim 选边：[A-C(1), C-F(4), F-D(2), C-B(5), B-E(3)]
> Prim 总造价：15 亿元
>
> Kruskal 选边：[A-C(1), D-F(2), B-E(3), C-F(4), B-C(5)]
> Kruskal 跳过成环边：3 条
> Kruskal 总造价：15 亿元
>
> 总造价相同：true
> 选中的边集相同：true

输出对得上：两个算法总造价都是 15 亿元，选中的边集完全相同，只是挑边顺序不一样(Prim 是 1、4、2、5、3，Kruskal 是 1、2、3、4、5)。**同一棵 MST，两条完全不同的路。**

这张图的 MST 恰好唯一：15 已经是最小和，而三个 5 里只有 B-C 能让 6 个点连成一片。等权边更多的图里，MST 就可能不止一棵。

### 结语

到这里，最小生成树就讲完了。我们算了六座城的修路账，把 MST 的三个条件摆清楚，用反证 + 交换证了切分定理，再看着 Prim 滚雪球、Kruskal 捡便宜、Boruvka 集体相亲，最后把三者复杂度和选型掰扯明白。

不过真实路网里，造价会改、路会新增，一棵树建好还得维护。边权一动，MST 要不要推倒重来？这个问题，等你真去维护一张真实路网的时候，自然会撞上。
