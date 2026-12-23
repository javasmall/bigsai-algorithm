# 数据结构与算法—Floyd(多源最短路、插点法、负环检测)

Floyd 的核心只有四行，可 i、j、k 换个嵌套顺序，答案就可能全错——这门算法的坑，比代码长得多。

前面 Dijkstra 那篇，我们是捧着鲜花找一个女神，一次只算一个起点到其他点的最短路。可现实里经常是另一种需求：导航后台要把所有城市两两之间的距离缓存下来，V 个城市就是一张 V×V 的表，你总不能把 Dijkstra 跑 V 遍吧？

很多人对 Floyd 的印象，就停在"三重循环、考试默写"。真被追问一句"k 为什么必须放最外层"，或者"它凭什么敢碰负权"，十有八九就卡住了(别慌，这篇就是来拆这几个点的)。

通过本文，你不仅能手写四行核心的 Floyd，还能把 k 的顺序、负环检测、路径还原一次搞懂。

### 跑 V 次 Dijkstra，不行吗？

先把问题说清楚：**多源最短路径**，就是一次求出图中任意两点之间的最短距离，最后拿到的是一张 V×V 的距离表。

最直接的想法：Dijkstra 会算单源，那就每个点跑一遍，跑 V 次，表不就填满了？

能算，但很别扭。一是代码臃肿，邻接表、优先队列、dist、prev、done 每次都要重置；二是复杂度不占便宜，一次是 O((V+E)logV)，V 次就是 **O(V·(V+E)logV)**，稠密图 E 接近 V² 时约等于 O(V³logV)，比 Floyd 的 O(V³) 还多一个 log；三是它怕负权，图里只要有一条负边，这套方案直接作废。

那就没有一遍扫完的办法吗？有的，而且核心代码只有四行，这就是 Floyd，也叫**插点法**。

### 插点法：借个中转站

> Floyd 算法又称为插点法，是一种利用动态规划的思想，在给定的加权图中求多源点之间最短路径的算法。

简单的说，它干的事只有一件：**一个一个地把点当作中转站，问所有点对"绕它走会不会更近"**。

这就像买机票。A 到 C 有直飞，要 6 百；A 飞 B 2 百，B 飞 C 1 百，加起来才 3 百。直达不一定最便宜，**中转一次反而更省**。Floyd 就是那个把全国机场挨个当一遍中转站、把航线全部重算一遍的人(而且它不知疲倦)。

写法上，核心就一行：

```java
dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
```

意思是：i 到 j 现在的距离，和"i 先到 k、再从 k 到 j"比一比，谁小留谁。dist 一开始存直连边权，跑完就是最终答案。

拿下面这张 5 个点的图举例，边上的数字是代价：

![图1 带权有向图](images/fig1.png)

A 到 E 怎么走？直连没有；A→C→E 是 6+7=13；A→B→C→D→E 是 2+1+2+1=6。这种"要绕几道"的答案，就是 Floyd 靠一次次插点试出来的。

先看一次最典型的插点。轮到 B 当中转站时，A→C 这条路就有话说了：

![图2 插点法示意](images/fig2.png)

A 直飞 C 要 6；A 先到 B 花 2，B 再到 C 花 1，一共 3。3 比 6 小，于是 dist[A][C] 从 6 改成 3。图上那条红色虚线就是候选路线，**虚线是还在比较，改成红字才是这一轮真的变短了**。

中转点 B 很得意：“从我这绕一下，说不定更近。”(它确实没吹牛，后面 D 还得靠它)

核心就是**一句话：每个点轮流当一次中转站，所有点对都借它试一次，V 个点试完，答案就齐了**。

### 动态规划：dp[k][i][j] 在说什么

四行代码谁都会背，可它凭什么对？这里得把 DP 的样子摆出来。

定义 `dp[k][i][j]`：**只允许用前 k 个点当中转时，i 到 j 的最短距离**。注意是"允许"不是"必须"，不用第 k 个点也行。

于是第 k 个点只有两种命运：

- 不用它：答案还是 `dp[k-1][i][j]`；
- 用它：i 先到 k，再从 k 到 j，两段都只能在前 k-1 个点里中转，也就是 `dp[k-1][i][k] + dp[k-1][k][j]`。

取小者，状态转移方程就是：

```
dp[k][i][j] = min(dp[k-1][i][j], dp[k-1][i][k] + dp[k-1][k][j])
```

不允许任何中转时(可以记作 `dp[-1]`)，就是边权本身：直连有边就是权值，没边就是无穷。代码里 `k` 从 0 开始，第 0 轮表示"允许 0 号点中转"。

三维数组一开，空间 O(V³)，太浪费。而第 k 层只依赖第 k-1 层，**把 k 这一维滚动掉**，直接在二维表上原地改就行。

原地改，dist[i][k] 和 dist[k][j] 会不会被本轮改脏？其实不会。dist[i][k] 是"i 到 k、允许前 k 个点中转"，可拿 k 自己当中转对 i→k 没有半点帮助，绕一圈回到 k 只会更长，所以这一轮它压根不会变；dist[k][j] 同理。**用到的两个值来自上一轮，改的却是本轮该改的格子**，二维就够。

图里要是有负环，这话就不成立了，绕一圈真能更短，这个坑后面再说。

把 k 从 A 推到 C，三张快照如下，黄底红字是本轮被改小的格子：

![图3 k 逐步推进的三个矩阵](images/fig3.png)

k=A 时，只有 E 能借 A 中转，E→B 从 ∞ 变 5、E→C 从 ∞ 变 9；k=B 时，A 借 B 把 A→C 从 6 压到 3、A→D 拿到 8，E 也把 E→C 压到 6；k=C 时，A→D 压到 5、A→E 拿到 10，B 也把 B→D 压到 3、B→E 拿到 8。

看仔细点：**每一轮只改一部分格子，其余不动**。等 k 推到 E，B、C、D 三行才亮起来。少跑一个 k，就少一批"绕它走"的答案。

### 最大的坑：k 必须在最外层

三重循环，i、j、k 三个变量，写成哪层都一样吗？

当然不可以。这是 Floyd 最要命的坑：**k 必须压在最外层**。

原因就藏在刚才的 DP 里：k 是"阶段"。第 k 轮结束时，dist 里装的才是"允许前 k 个点中转"的答案。k 在外层，阶段才推得下去；k 要是塞进最里层，就成了边更新边乱用，阶段全乱套。

光说费劲，直接看反例。4 个点，0→1 直连 5，另外还有 0→2(1)、2→3(1)、3→1(1)，真正的答案是 0→2→3→1，只要 3：

![图4 错误顺序的反例](images/fig4.png)

用错误顺序跑，dist[0][1] 还是 5。为什么？i=0 时想借 2 号点，需要 dist[2][1]，可第 2 行要等 i=2 才更新，这会儿还是 ∞；等你把第 2 行算好，j=1 那一格早就翻篇了。

正确顺序下，k=2 这一轮先把 dist[0][3] 定成 2(0→2→3)；k=3 再借 3 号点，算出 dist[2][1]=2 和 dist[0][1]=2+1=3。**k 在外层，是每个中转站开一次门，全图排队进去；k 在里层，是门还没开你就想从里面穿过去**。

记住一句：`for k` 打头，`for i`、`for j` 谁里谁外都行，结果一样。

### 负权可以，负环不行

Dijkstra 见了负权就翻车，Floyd 不怕。Dijkstra 靠"弹出即定稿"，一条负边就能把定稿的点推翻；Floyd 压根不定稿，**它只是把每个 k 老老实实试一遍，试到不能更小为止**，负边无非让某次"绕一下"真的更便宜。

但有一件事 Floyd 也扛不住：**负环**。

负环就是一圈走下来总权值为负的环。绕一圈少 2，绕十圈少 20，绕一万圈少两万，**最短路根本没有下界，答案不存在**。这就像商场门口那个"每转一圈返你 2 块"的旋转门，你能一直转到它破产。

怎么查？特别省事：跑完 Floyd，**盯对角线**。

![图5 负环检测](images/fig5.png)

dist[i][i] 本来应该是 0，自己到自己嘛。它要是变成负数，说明存在一条从 i 出发、绕一圈回到 i、总长为负的路，**这就是负环**。上图三个点 A→B(1)、B→C(-2)、C→A(-1)，绕一圈 -2，跑完对角线是 -2、-2、-4。

具体是 -2 还是 -4 不重要，和写法、顺序都有关系，**判据只看符号：小于 0 就有负环**。

这份检测比 Bellman-Ford 还省事：BF 只能查"从源点可达"的负环，Floyd 把所有点对都算完了，**哪个角落的负环都躲不掉**，代价就是 O(V³) 的时间。

### 路径还原：next 记的是中转点

dist 只告诉你多远，不告诉你咋走。Floyd 的路径还原和 Dijkstra 不太一样：Dijkstra 记前驱，Floyd 记**中转点**。

开一张 next 表，初始 `next[i][j] = j`，表示"直连，没有中转"；每当 dist[i][j] 被 k 改小，就记 `next[i][j] = k`，意思是"这条路中间至少经过 k"。走不到的点对记 -1。

还原 i→j 时顺着 next 拆：next[i][j] = k，就把问题拆成 i→k 和 k→j 两段，递归下去，直到 next 指向终点。

```java
private static void collect(int[][] next, int i, int j, List<Integer> path) {
    int k = next[i][j];
    if (k == j) {                 //直连，没有中转
        if (i != j) {
            path.add(j);
        }
        return;
    }
    collect(next, i, k, path);    //前半段 i -> k
    collect(next, k, j, path);    //后半段 k -> j
}
```

这个拆法天然就是正序：先拼前半段，再拼后半段，不用倒着找再翻转(比 Dijkstra 那套省一步)。

### 完整代码

图、Floyd、路径还原、负环检测，外加一个"错误顺序"的对照组，都在下面这个类里：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * Floyd 多源最短路：插点法 + 负环检测 + 路径还原
 *
 * @author bigsai
 */
public class Floyd {
    private static final int INF = Integer.MAX_VALUE / 2;   //取一半，两个 INF 相加也不会溢出

    public static class Result {
        public int[][] dist;   //dist[i][j]：i 到 j 的最短距离
        public int[][] next;   //next[i][j]：最短路上经过的中转点；等于 j 表示直连，-1 表示走不到
    }

    /**
     * @param n      顶点数，顶点编号 0 ~ n-1
     * @param weight 邻接矩阵，weight[i][j] 是 i->j 的边权，不通就是 INF
     */
    public static Result floyd(int n, int[][] weight) {
        int[][] dist = new int[n][n];
        int[][] next = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                dist[i][j] = weight[i][j];
                next[i][j] = (weight[i][j] < INF) ? j : -1;   //直连：中转点记成终点自己
            }
        }

        for (int k = 0; k < n; k++) {              //中转站，必须最外层
            for (int i = 0; i < n; i++) {
                if (dist[i][k] == INF) {
                    continue;                      //i 到不了 k，借不了这个中转站
                }
                for (int j = 0; j < n; j++) {
                    if (dist[k][j] == INF) {
                        continue;
                    }
                    int through = dist[i][k] + dist[k][j];
                    if (through < dist[i][j]) {    //绕 k 更近，改
                        dist[i][j] = through;
                        next[i][j] = k;            //记下这次的中转点
                    }
                }
            }
        }
        Result result = new Result();
        result.dist = dist;
        result.next = next;
        return result;
    }

    public static List<Integer> restorePath(int[][] next, int i, int j) {
        List<Integer> path = new ArrayList<>();
        if (next[i][j] == -1) {
            return path;                           //走不到，返回空表
        }
        path.add(i);
        collect(next, i, j, path);
        return path;
    }

    private static void collect(int[][] next, int i, int j, List<Integer> path) {
        int k = next[i][j];
        if (k == j) {                              //直连，没有中转
            if (i != j) {
                path.add(j);
            }
            return;
        }
        collect(next, i, k, path);                 //前半段 i -> k
        collect(next, k, j, path);                 //后半段 k -> j
    }

    public static boolean hasNegativeCycle(int[][] dist) {
        for (int i = 0; i < dist.length; i++) {
            if (dist[i][i] < 0) {
                return true;                       //自己到自己都能绕成负的，负环实锤
            }
        }
        return false;
    }

    /** 故意把 k 放到最里层，只用来和正确顺序对比，别抄 */
    public static int[][] floydWrongOrder(int n, int[][] weight) {
        int[][] dist = new int[n][n];
        for (int i = 0; i < n; i++) {
            dist[i] = weight[i].clone();
        }
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {      //k 在最里层：错
                    if (dist[i][k] == INF || dist[k][j] == INF) {
                        continue;
                    }
                    dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
                }
            }
        }
        return dist;
    }

    private static String fmt(int d) {
        return d >= INF ? "∞" : String.valueOf(d);
    }

    private static String toNames(List<Integer> path, String[] name) {
        if (path.isEmpty()) {
            return "(不可达)";
        }
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < path.size(); i++) {
            if (i > 0) {
                sb.append("->");
            }
            sb.append(name[path.get(i)]);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        String[] name = {"A", "B", "C", "D", "E"};
        int n = name.length;
        int[][] weight = new int[n][n];
        for (int[] row : weight) {
            Arrays.fill(row, INF);
        }
        for (int i = 0; i < n; i++) {
            weight[i][i] = 0;
        }
        int[][] edges = {
                {0, 1, 2}, {0, 2, 6}, {1, 2, 1}, {1, 3, 6},
                {2, 3, 2}, {2, 4, 7}, {3, 4, 1}, {4, 0, 3}
        };
        for (int[] e : edges) {
            weight[e[0]][e[1]] = e[2];             //有向图，只填一个方向
        }

        Result r = floyd(n, weight);
        System.out.println("所有点对的最短距离：");
        System.out.printf("%6s", "");
        for (String s : name) {
            System.out.printf("%6s", s);
        }
        System.out.println();
        for (int i = 0; i < n; i++) {
            System.out.printf("%6s", name[i]);
            for (int j = 0; j < n; j++) {
                System.out.printf("%6s", fmt(r.dist[i][j]));
            }
            System.out.println();
        }

        System.out.println();
        System.out.println("A 到 E：" + toNames(restorePath(r.next, 0, 4), name) + "，总长 " + r.dist[0][4]);
        System.out.println("E 到 C：" + toNames(restorePath(r.next, 4, 2), name) + "，总长 " + r.dist[4][2]);
        System.out.println("存在负环：" + hasNegativeCycle(r.dist));

        // 反例：k 放在最里层
        int[][] w2 = new int[4][4];
        for (int[] row : w2) {
            Arrays.fill(row, INF);
        }
        for (int i = 0; i < 4; i++) {
            w2[i][i] = 0;
        }
        w2[0][1] = 5;    //0->1 直连 5
        w2[0][2] = 1;    //绕 0->2->3->1 只要 3
        w2[2][3] = 1;
        w2[3][1] = 1;
        int[][] right = floyd(4, w2).dist;
        int[][] wrong = floydWrongOrder(4, w2);
        System.out.println();
        System.out.println("反例：0->1 直连 5，绕 0->2->3->1 只要 3");
        System.out.println("k 在最外层(正确)：dist[0][1] = " + right[0][1]);
        System.out.println("k 在最里层(错误)：dist[0][1] = " + wrong[0][1]);

        // 负环：A->B 1, B->C -2, C->A -1，绕一圈 -2
        String[] bad = {"A", "B", "C"};
        int[][] w3 = new int[3][3];
        for (int[] row : w3) {
            Arrays.fill(row, INF);
        }
        for (int i = 0; i < 3; i++) {
            w3[i][i] = 0;
        }
        w3[0][1] = 1;
        w3[1][2] = -2;
        w3[2][0] = -1;
        Result badResult = floyd(3, w3);
        StringBuilder diag = new StringBuilder();
        for (int i = 0; i < 3; i++) {
            diag.append(bad[i]).append("->").append(bad[i]).append(" = ").append(badResult.dist[i][i]).append("  ");
        }
        System.out.println();
        System.out.println("负环图的对角线：" + diag.toString().trim());
        System.out.println(hasNegativeCycle(badResult.dist) ? "存在负环" : "没有负环");
    }
}
```

main 里跑一遍，输出如下：

```text
所有点对的最短距离：
           A     B     C     D     E
     A     0     2     3     5     6
     B     7     0     1     3     4
     C     6     8     0     2     3
     D     4     6     7     0     1
     E     3     5     6     8     0

A 到 E：A->B->C->D->E，总长 6
E 到 C：E->A->B->C，总长 6
存在负环：false

反例：0->1 直连 5，绕 0->2->3->1 只要 3
k 在最外层(正确)：dist[0][1] = 3
k 在最里层(错误)：dist[0][1] = 5

负环图的对角线：A->A = -2  B->B = -2  C->C = -4
存在负环
```

输出对得上：A 到 E 是 6，路径 A→B→C→D→E；E 到 C 也是 6，路径 E→A→B→C，正好绕了一个大圈。这就是多源的好处，每一对都有自己的答案。

反例那两行更扎眼：同一张图、同一套边，只把 k 挪了个位置，一个 3 一个 5。**循环顺序不是风格问题，是对错问题**。

### Floyd 和 Dijkstra 怎么选

![图6 Floyd 与 Dijkstra 对比](images/fig6.png)

一句话总结：**Floyd 是一次把全班关系摸清，Dijkstra 是只认一个起点往外扩**。

- 要所有点对、图不大、还有负权：上 Floyd，四行核心，写完就能跑；
- 只要单源、图很大很稀疏：上 Dijkstra，O((V+E)logV) 比 O(V³) 便宜太多；
- 要判负环、图又小：Floyd 顺手看对角线，不用额外再加一轮。

V=100 时 V³ 才一百万，闭着眼跑；V=1000 时就是十亿次，Floyd 基本顶不住了。**所以 Floyd 的舞台是小图、稠密图、全源**。

内存也别忽略：dist 加 next 是两张 V² 的表，V=1000 时各有一百万个数，开之前先掂量掂量。

面试里被问"Floyd 能不能处理负权"，答"能，但不能有负环"；再追问"怎么判"，答"跑完看对角线，dist[i][i] < 0 就是负环"。这两句答出来，基本就稳了。

### 结语

到这里，Floyd 就讲完了。我们捋了为什么要多源、插点法怎么借中转站、dp[k][i][j] 怎么滚成二维、k 为什么必须压最外层、负环怎么看对角线、next 怎么拆路径，最后还和 Dijkstra 比了比选型。

相信下次再看到那张 V×V 的距离表，你能淡定地说一句：不就是每个点轮流当一次中转站嘛！

代码短，道理不短，尤其是 k 的顺序那一段，我尽量掰开写了。要是还有哪里绕，欢迎在评论区拍砖，我改。
