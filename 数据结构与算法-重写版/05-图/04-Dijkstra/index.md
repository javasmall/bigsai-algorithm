# 数据结构与算法—Dijkstra(单源最短路、贪心证明、优先队列优化)

Dijkstra 的名气，一半来自它真的有用，一半来自它真的难讲清楚。

导航软件给你规划路线，几百个路口、上千条路，一秒就报出"全程 26 分钟"。你要问它怎么算的，十有八九会提到 Dijkstra。可不少人对它的印象，还停在"图论里那个名字很长的算法"——知道个大概，写不出来，更说不清它为什么对。

这不奇怪。BFS 我们熟，一层层往外扩，很直观。可现实里的路不是一步一格：有 2 公里的近道，也有 15 公里的绕城高速。**BFS 只数步数，不管代价**，一碰到带权图就歇菜了。

通过本文，你不仅能手写一个带优先队列的 Dijkstra，还能把"为什么贪心不会错"的反证讲给面试官听。

### 从导航说起：单源最短路

先把问题说清楚。给你一张带权有向图，边上的数字是代价(可以理解成公里数)，再指定一个起点，要求这个起点到其他所有点的最小总代价，这就是**单源最短路径**。

"单源"两个字很关键：一次只算一个起点，算不出任意两点。想算全城任意两点，那得对每个点都跑一遍。

还有个前提得先记住：**边权必须非负**。为什么？后面看个反例就明白了。

拿下面这张图举例，源点是 A：

![图1 带权有向图](images/fig1.png)

上图 6 个顶点、8 条有向边。A 到 F 有好几种走法：A→C→D→E→F 是 6+2+1+3=12，A→B→C→D→E→F 是 2+1+2+1+3=9，A→B→C→E→F 是 2+1+7+3=13。手工试还能试，路口一多，组合就爆炸了。

让 BFS 来不行吗？当然不可以。BFS 第一次碰到 F 就算最短，这招只在每步代价相同时成立，因为队列的层数就等于步数。现在边权有 2、6、7 这些数，层数代表不了代价，**BFS 找到的"步数最少"未必"总长最短"**。

所以我们需要一个**按累计代价排队**的搜索，而不是按层数排队。

### 贪心：先给最近的点盖章

Dijkstra 的核心，是一句很贪心的话：**在还没确定的点里，谁当前的 dist 最小，谁的最短路就定了，直接盖章。**

盖章之后不再改，接着用它去更新邻居。听起来有点冒险——凭什么这么早下结论？

先看煮饺子。锅里的饺子先后浮起来，你拿漏勺，谁先浮就先捞谁；**捞到碗里的，不会再回锅里变生**。Dijkstra 就像这个漏勺：dist 是"离起点的路程"，每轮捞起路程最短的那个，捞起即定稿。要是允许负权，就等于事后有人告诉你"还有条近路"，可章已经盖了，只能全部推翻重来——所以 Dijkstra 不许负权。(贪心算法就是这么现实)

流程就三步：

(1) 源点 dist=0，其余全是无穷大，全部未确定；
(2) 在未确定的点里挑 dist 最小的 u，标记为已确定；
(3) 用 u 更新它的所有邻居 v：如果 `dist[u] + w(u,v)` 更小，就把 dist[v] 改小。

重复 (2)(3)，直到所有点都确定。每轮只确定一个点，n 个点最多 n 轮。

以图1 为例，第一轮只有 A 能选，盖章后更新邻居：

![图2 贪心选择](images/fig2.png)

上图右边的表就是当前的 dist：B=2、C=6，D、E、F 还是无穷。未确定集合里最小的是 B，所以第二轮盖的是 B。

B 还挺得意："我先被盖章，后面的都别急。"(其实它只是离得近，跟边多边少没关系)

### 松弛：绕一下可能更近

盖上 B 的章，就要拿它当中转站，问一圈邻居：从 B 绕，会不会比现在的走法更近？

这一步叫**松弛(relax)**，判断只有一句：

```java
if (dist[v] > dist[u] + w) {    //绕一下更近，就改
    dist[v] = dist[u] + w;
    prev[v] = u;                //记下是从谁过来的
}
```

具体看这张图，u 是刚盖章的 B，dist[B]=2：

![图3 松弛操作](images/fig3.png)

B→C 的边权是 1，2+1=3，比 C 原来的 6 小，于是 C 改成 3；B→D 的边权是 6，2+6=8，D 从无穷变成 8。图上用红色标出这两条边，因为它们让邻居变短了。

C 的反应很真实："原来绕一下更近，我改路线了。"(它原来走 A 直达要 6 公里，绕 B 只要 3 公里)

**松弛是循环里唯一会修改 dist 的地方**，也是唯一会修改 prev 的地方。不能让邻居变短的边，连看都不用再看。

### 完整走一遍：三个快照

把上面的动作连起来，就是整张图的求解过程。下面三个快照，橙色是已确定，红色是这一轮刚盖章的点：

![图4 已确定集合逐步扩大](images/fig4.png)

第 1 轮，A 盖章，dist 变成 B=2、C=6。第 2 轮，B 盖章，松弛出 C=3、D=8，C 从 6 降到 3。

第 3 轮，C 盖章，D 从 8 降到 5(3+2)，E 得到 10(3+7)。再往下：D 盖章后 E 从 10 降到 6，E 盖章后 F 得到 9，最后 F 盖章，全图结束。

最终 dist 是 **A=0、B=2、C=3、D=5、E=6、F=9**。

注意一个细节：C 在第 2 轮就被改过一次，第 3 轮才盖章。**未确定的点，dist 随时可能被改小**；只有盖了章，才不许再动。

### 为什么盖章不会错

最该被追问的一句来了：你凭什么说，弹出最小 dist 的那个点，它的距离就是最终答案？万一后面有条更短的路呢？

这个证明值得会，反证法：

假设 u 是当前未确定点里 dist 最小的，但它不是最终的。那么存在一条从源点 s 到 u 的真最短路径 P，长度小于 dist[u]。

沿着 P 往前走，s 已确定，u 未确定，所以**一定有一个"第一个未确定的点"x**。设 x 的前一个点是 y，y 已确定。

y 盖章时，我们对边 (y,x) 做过松弛，所以 `dist[x] ≤ dist[y] + w(y,x)`。dist[y] 就是 y 的真实距离(前面盖章的点归纳成立)，右边正好是 P 到 x 的前缀长度。

又因为边权非负，**前缀长度不会超过整条 P 的长度**。于是 dist[x] ≤ P 的长度 < dist[u]。

矛盾来了：x 也是未确定的点，dist 却比 u 还小，u 根本不可能是"未确定里最小的那个"。

所以假设不成立，**弹出的最小 dist 就是最终距离**。一句话记住：**在非负权下，最短路只会越走越长，先到的最短，后到的只会更贵。**

证明里"边权非负"这五个字不是凑数的，它撑起了整个不等式。

### 优先队列：从 O(V²) 到 O((V+E)logV)

上面说"挑最小的"，怎么挑？

最朴素的做法是每轮扫一遍 dist 数组，n 个点扫 n 轮，**O(V²)**，配邻接矩阵空间也是 O(V²)。稠密图里 E 差不多就是 V²，反正都要看，不亏。

可现实的路网是稀疏的：每个路口平均只连三四条路，V 上万，E 也就几万。这时候还每轮扫全部点，就太浪费了。

换成**小顶堆(优先队列)**，把 (dist, 顶点) 丢进去，每次 poll 出来的就是最小的，挑最小从 O(V) 降到 O(logV)。

但堆有个毛病：**它不会因为你改了 dist 就自动更新旧条目**。比如 C 先以 6 入堆，后来改成 3 又入堆一次，堆里就躺着两个 C。

![图5 优先队列中的过期条目](images/fig5.png)

上图左边是堆里剩下的条目，(C,6)、(D,8)、(E,10) 都是改小之前的旧货，灰色虚线框就是"已过期"。等它们被 poll 出来，只有一行代码能救场：

```java
int[] cur = pq.poll();
int d = cur[0], u = cur[1];
if (d > dist[u]) continue;    //堆里的旧货，dist 早就更小了
```

为什么要跳？因为 dist[u] 才是最新值，d 只是入堆那一刻的快照。**d > dist[u]，说明 u 后来被更短的路径更新过，这条记录已经作废**。不跳的话，这条作废记录会被当成新消息，拿偏大的旧距离去松弛邻居，白跑一趟；不过后面还有 `done[u]` 兜底，所以两道判断任留其一即可，两个都留更稳。

这行代码还顺手解决了重复入堆：每个点可能入堆多次，但只有距离等于 dist[u] 的那一次会被真正处理。后面的 `done[u]` 就是那枚章，第一次以最新 dist 出堆时盖上，再冒出来的记录一律不理。

堆里为什么有旧条目？就像医院叫号：你后来取了个更早的号，旧号还挂在队里，叫到旧号时护士直接喊"过号"。(总不能让你看两次病吧)

把账算一下：每条边最多触发一次入堆，入堆 O(E) 次，出堆也 O(E) 次，每次 O(logV)，合计 **O((V+E)logV)**；dist、prev、堆加起来空间 O(V+E)。稀疏图 E 远小于 V²，这一版明显更快；稠密图两者差不多，朴素版反而省事。

### prev[]：把路线倒着拼回来

dist 只告诉你"多远"，没告诉你"怎么走"。要路线，就得靠 prev：**prev[v] 记录 v 是被谁松弛的**，也就是最短路上 v 的前一个点。

![图6 prev 数组与路径还原](images/fig6.png)

上图右边是最终的 prev：B 的前驱是 A，C 的前驱是 B，D 的前驱是 C，E 的前驱是 D，F 的前驱是 E。

想还原 A→F，就从 F 出发倒着跳：F→E→D→C→B→A，再把顺序反过来，得到 **A→B→C→D→E→F**。倒着走靠 prev，正着输出靠链表头插。

这段逻辑落到代码上，就这么几行：

```java
public static List<Integer> restorePath(int[] prev, int src, int dst) {
    LinkedList<Integer> path = new LinkedList<>();
    for (int cur = dst; cur != -1; cur = prev[cur]) {
        path.addFirst(cur);              //往前插，出来就是正序
        if (cur == src) {
            return path;
        }
    }
    return new ArrayList<>();            //没走到 src，说明不可达
}
```

这个写法比"一路装进 list 再 reverse"省一次翻转。也要注意不可达：prev 链会一路走到 -1，循环结束时 path 里没有 src，直接返回空列表；少了这个判断，你会得到一条"从半路开始"的假路径。

为什么 prev 只记前驱，不记后继？因为松弛时先知道的是"v 从 u 过来"，而一个点的后继可能有好几个，记不下；前驱在最短路上只有一个，刚好够用。

### 负权、BFS 与选型

最后说两个边界，面试很爱问。

**为什么不能有负权？** 回到煮饺子：饺子捞出来不会变生，是因为后面的只会更晚熟。负权边相当于往锅里加冷水，**已经捞出来的饺子又变生了**。

![图7 Dijkstra vs BFS vs 负权失败](images/fig7.png)

上图右边就是反例：A→B 是 2，A→C 是 5，C→B 是 -4。Dijkstra 先把 B 盖章(2)，再处理 C，发现 5+(-4)=1 < 2，可 `done[B]` 已经是 true，这条更短的路直接被挡在门外，最终 dist[B]=2，真实答案是 1。

**贪心的前提被负权破坏了**：先前确定的点，可能被后来的负边推翻。这种图得换 Bellman-Ford 那类允许反复修正的算法。

**和 BFS 什么关系？** 把每条边的权都改成 1，Dijkstra 弹出的顺序就正好一层一层。这时它退化成 BFS，**BFS 就是边权全为 1 的 Dijkstra**。反过来说，Dijkstra 是带权版本的 BFS，只是队列从先进先出换成了按 dist 排序。

选型也就清楚了：无权或边权全相同，BFS 更轻；边权非负的稀疏图，堆优化 Dijkstra；稠密图，邻接矩阵加朴素版 O(V²)；有负权，别用 Dijkstra。

### 完整代码

图用邻接表存，`graph[u]` 里每个元素是 `{v, w}`；返回值把 dist、prev 和"跳过过期条目的次数"一起带出来，方便验证那行 continue 真的生效了。

```java
import java.util.*;

/**
 * @author bigsai
 */
public class Dijkstra {
    private static final int INF = Integer.MAX_VALUE / 2;   //无穷大取一半，防止相加溢出

    public static class Result {
        public int[] dist;     //源点到各点的最短距离
        public int[] prev;     //最短路上的前驱，-1 表示没有
        public int skipped;    //跳过的过期堆条目数
    }

    public static Result dijkstra(int n, List<int[]>[] graph, int src) {
        int[] dist = new int[n];
        int[] prev = new int[n];
        boolean[] done = new boolean[n];   //盖过章的点，不再动
        Arrays.fill(dist, INF);
        Arrays.fill(prev, -1);
        dist[src] = 0;

        Result result = new Result();
        result.dist = dist;
        result.prev = prev;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);   //小顶堆
        pq.offer(new int[]{0, src});
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int d = cur[0], u = cur[1];
            if (d > dist[u]) {          //堆里的旧货，dist 已经更小
                result.skipped++;
                continue;
            }
            if (done[u]) {              //已经盖过章
                continue;
            }
            done[u] = true;
            for (int[] edge : graph[u]) {
                int v = edge[0], w = edge[1];
                if (done[v]) {          //盖过章的点不再改
                    continue;
                }
                if (dist[v] > d + w) {  //绕一下更近，就改
                    dist[v] = d + w;
                    prev[v] = u;        //记下前驱
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }
        return result;
    }

    public static List<Integer> restorePath(int[] prev, int src, int dst) {
        LinkedList<Integer> path = new LinkedList<>();
        for (int cur = dst; cur != -1; cur = prev[cur]) {
            path.addFirst(cur);              //往前插，出来就是正序
            if (cur == src) {
                return path;
            }
        }
        return new ArrayList<>();            //没走到 src，说明不可达
    }

    public static void main(String[] args) {
        int n = 6;
        String[] name = {"A", "B", "C", "D", "E", "F"};
        List<int[]>[] graph = new List[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }
        int[][] edges = {
                {0, 1, 2},   //A->B 2
                {0, 2, 6},   //A->C 6
                {1, 2, 1},   //B->C 1
                {1, 3, 6},   //B->D 6
                {2, 3, 2},   //C->D 2
                {2, 4, 7},   //C->E 7
                {3, 4, 1},   //D->E 1
                {4, 5, 3}    //E->F 3
        };
        for (int[] e : edges) {
            graph[e[0]].add(new int[]{e[1], e[2]});   //有向图，只加一个方向
        }

        Result r = dijkstra(n, graph, 0);
        System.out.println("源点 A 到各点的最短距离：");
        for (int i = 0; i < n; i++) {
            System.out.println("A -> " + name[i] + " : " + r.dist[i]);
        }
        System.out.println();
        for (int target : new int[]{4, 5}) {
            List<Integer> path = restorePath(r.prev, 0, target);
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < path.size(); i++) {
                if (i > 0) {
                    sb.append(" -> ");
                }
                sb.append(name[path.get(i)]);
            }
            System.out.println("A 到 " + name[target] + " 的路径：" + sb + "，总长 " + r.dist[target]);
        }
        System.out.println("跳过过期堆条目：" + r.skipped + " 次");
    }
}
```

把图和数据塞进 main 跑一遍：

> 源点 A 到各点的最短距离：
> A -> A : 0
> A -> B : 2
> A -> C : 3
> A -> D : 5
> A -> E : 6
> A -> F : 9
>
> A 到 E 的路径：A -> B -> C -> D -> E，总长 6
> A 到 F 的路径：A -> B -> C -> D -> E -> F，总长 9
> 跳过过期堆条目：3 次

输出对得上：A 到 F 是 9，路径 A→B→C→D→E→F；过期条目跳了 3 次，正好是 C(6)、D(8)、E(10) 那三条旧记录。**没有 continue，这三条会多走一遍松弛，但 `done` 还能挡住**；先挡旧货、再盖章更省，两个判断任留其一即可。

### 结语

到这里，Dijkstra 就讲完了。我们捋了单源最短路的定义、贪心的盖章策略、松弛的写法、反证的正确性证明，还有优先队列的 O((V+E)logV) 和 prev 的路径还原。

想把它变成自己的东西，建议拿文章里那张 6 点 8 边的图，把 dist 表每一轮的变化手抄一遍。抄到 F 定稿那一步，你会突然明白"弹出即定稿"到底靠的是什么。
