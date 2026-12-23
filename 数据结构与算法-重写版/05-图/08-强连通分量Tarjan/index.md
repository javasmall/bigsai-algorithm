# 数据结构与算法—强连通分量Tarjan(一次DFS，把互相可达的点圈成一伙)

Tarjan 这名字听着就不好惹，其实整套流程就只有一趟 DFS。

有向图里有个很气人的现象：你关注了某位大佬，大佬不一定回关你(扎心了)。A 能走到 B，不代表 B 能走回 A，"可达"这件事在有向图里是**单向**的。

可很多问题偏偏要问：哪些点是**互相可达**的？把它们圈成一伙，图一下子就清爽了。通过本文，你一定能搞懂 Tarjan 怎么用一次 DFS 完成这件事，还能顺手写出缩点代码。

### 有向图的"互相可达"，到底怎么算？

先看例子，7 个点，边是 1→2、2→3、3→1、3→4、4→5、5→6、6→4、2→5、7→4：

![图1 有向图与两个 SCC](images/fig1.png)

图中 {1,2,3} 是一个圈：1 能到 2，2 能到 3，3 又能回到 1，**任意两点互相可达**。{4,5,6} 也一样。7 只有一条出去的边，谁也回不来，只能自己一伙。

> 强连通：有向图中，若 u 能到 v，v 也能到 u，则称 u、v 强连通。
>
> 强连通分量(SCC)：极大的强连通子图，再加入任何一个点都会破坏强连通。

简单的说，SCC 就像**一群互相都能走到的人，抱成的一个团**。注意"极大"两个字：{1,2} 也互相可达，但它还能拉上 3，所以真正的 SCC 是 {1,2,3}。

把每个 SCC 压成一个点，会得到什么？答案是**一张 DAG**。因为一旦缩完点还有环，环上的几个 SCC 就能互相到达，它们本来就该合并成一个，矛盾。这个性质后面讲缩点时还要用。

### 暴力：每个点都 DFS 一遍？

最朴素的想法：对每个点 u 做一次 DFS，看它能到哪些点，再看那些点能不能回到 u，能互相到达的就归为一类。

能跑，但代价难看：每个点都要遍历全图，复杂度 O(V(V+E))。V 是十万、E 是几十万的时候，这个数字能把评测机跑到冒烟(更别说手写了)。

那有没有办法**只走一遍**，就把所有团一次认出来？

有，这就是 Tarjan。它只做一次 DFS，边走边记两个数，最后用栈把一个个团领出来。

### Tarjan 的两个小本本：dfn 和 low

Tarjan 给每个点记两个时间戳：

- `dfn[u]`：DFS **第一次**访问 u 的序号，从 1 开始往上加，0 表示还没访问；
- `low[u]`：从 u 的子树出发，**能回溯到的最小 dfn**。

`dfn` 很好懂，就是进门先领号。`low` 稍微绕一点，你可以把它想象成"这根藤能攀到的最靠上的点"。攀得越高，`low` 越小。

除了这两个数组，还要开一个**栈**和 `inStack[]`：访问到的点先压栈，**栈里放的都是还没确定圈子的点**；一旦某个圈子定案，就把它们从栈里弹出去。

![图2 dfn/low 时间戳标注](images/fig2.png)

对着图2 看最终结果：1、2、3 的 low 都是 1，因为它们绕一圈能回到 1；4、5、6 的 low 都是 4；7 谁也不靠，low 就是自己 7。

**dfn 是"我什么时候来的"，low 是"我最远能攀到谁"**，Tarjan 的全部秘密都在这两个数里。

### 跟着 DFS 走一遍，栈里都放了谁

从 1 出发，邻接表顺序按建图顺序来。整个过程分三步看：

(1) 1→2→3，一路都是没访问过的点，dfn 发到 3，栈里是 [1,2,3]；
(2) 3 还有一条边到 4，继续扎进去；4→5，栈变成 [1,2,3,4,5]；
(3) 5→6，栈到 [1,2,3,4,5,6]。此时 6 看见一条边指向 4。

整个过程中栈的变化，具体看这张图：

![图3 DFS 路径与栈状态](images/fig3.png)

前两步走的都是**树边**：v 没访问过，递归进去，回来时用 `low[v]` 更新 `low[u]`。第三步的 6→4 不一样，4 是 6 的祖先，这条边叫**回边**。**别忘了 3 还有一条 3→1 的回边**，它在 3→4 之前就把 `low[3]` 拉到了 1；之后 6→4 是第二条回边，把 `{4,5,6}` 钉在 4 上。

回边是 Tarjan 的胜负手：它让 6 发现自己能绕回 4，于是 `low[6]` 从 6 降到 4。**有回边，才有环；有环，且这些点互相可达，才凑成一个多结点的 SCC**(单个结点本身也算 SCC，但它不需要环)。

### 回边：low 被拉低的瞬间

回边的更新规则只有一行：

```java
low[u] = Math.min(low[u], dfn[v]);   //v 在栈中，是祖先
```

这里**需要注意**：用的是 `dfn[v]`，不是 `low[v]`。回边直接连到祖先 v，u 能攀上的就是 v 的进门号；等树边返回时，才用孩子的 `low[v]`。先看这两条回边怎么动手：

![图4 回边如何降低 low](images/fig4.png)

对着图4 算一遍。3→1 是回边，`low[3] = min(3, dfn[1]=1) = 1`；6→4 也是回边，`low[6] = min(6, dfn[4]=4) = 4`。

接着递归返回：5 通过树边拿到 `low[6]=4`，所以 `low[5]=4`；4 再拿 `low[5]=4`，`low[4]` 还是 4。**low 沿着树边一层层往上传，回边则直接一脚踩到祖先身上**。

为什么 3 的 low 是 1，而不是 2？因为 3 能直接回到 1，1 的 dfn 就是 1，**能攀多高就记多高**。

### dfn==low：弹栈分伙

当 u 的所有边都处理完，如果 `dfn[u] == low[u]`，说明 u 的子树里**没有任何一条边能绕到 u 的上面**，u 就是自己这个圈子的"头"。

这时候从栈顶开始弹，一直弹到 u 为止，弹出来的就是一个 SCC。具体看这张图：

![图5 dfn==low 弹栈形成一个 SCC](images/fig5.png)

看图5。6 处理完时 `dfn[6]=6`、`low[6]=4`，不相等，说明 6 还能回到 4，先别弹。等回到 4，`dfn[4]=low[4]=4`，触发弹栈：6、5、4 依次出栈，凑成 {4,5,6}。

栈里剩下的 [1,2,3] 继续等。回到 1 时 `dfn[1]=low[1]=1`，再弹 3、2、1，得到 {1,2,3}。最后外层循环走到 7，单独弹出 {7}。

被弹出的 SCC 互相都到得了，正好凑成一伙。

这里**需要理解**为什么弹到 u 就停：栈里 u 上面的点，都是 u 的后代；它们没能耐攀到 u 的上面，只能跟着 u 混。再往下的点，是更早的圈子，跟 u 没关系。

### 横叉边：出栈的人，别再认亲

还有一种边很容易写错：当前点指向一个**访问过、但已经出栈**的点。这种边叫**横叉边**。具体看这张图：

![图6 横叉边指向已出栈节点](images/fig6.png)

图6 里，7 指向 4。可 4 早就跟着 {4,5,6} 出栈了，它的圈子已经定案。此时**必须忽略这条边**，`low[7]` 保持 7，7 才能正常弹出来。图里的 2→5 也是同一回事。

要是手滑写成"只要访问过就更新"，`low[7]` 会被拉到 `dfn[4]=4`。结果 `dfn[7]=7` 永远不等于 `low[7]=4`，7 就卡在栈里出不来了(一个点还好，点多了就是一堆 SCC 失踪)。

所以判断条件一定是 **`else if (inStack[v])`**，不是 `else if (dfn[v] != 0)`。已出栈等于圈子已定案，跟当前点不可能再同圈。

### 完整代码与真实输出

核心就是一次 DFS，完整代码在下面：

```java
import java.util.*;

/**
 * @author bigsai
 */
public class TarjanSCC {

    private int timer;                  //时间戳发号器
    private int[] dfn;                  //第一次访问的序号
    private int[] low;                  //能回溯到的最小序号
    private boolean[] inStack;          //是否还在栈中
    private Deque<Integer> stack;       //还没确定圈子的点
    private List<List<Integer>> sccs;   //所有强连通分量

    public List<List<Integer>> tarjan(int n, List<Integer>[] graph) {
        timer = 0;
        dfn = new int[n];
        low = new int[n];
        inStack = new boolean[n];
        stack = new ArrayDeque<>();
        sccs = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (dfn[i] == 0) {
                dfs(i, graph);          //图可能不连通，每个没访问的点都要开一局
            }
        }
        return sccs;
    }

    private void dfs(int u, List<Integer>[] graph) {
        dfn[u] = low[u] = ++timer;      //第一次见面，先给自己发个号
        stack.push(u);                  //进暂定区，等圈子确认
        inStack[u] = true;

        for (int v : graph[u]) {
            if (dfn[v] == 0) {          //树边：v 还没访问过
                dfs(v, graph);
                low[u] = Math.min(low[u], low[v]);   //孩子能攀上的，我也能
            } else if (inStack[v]) {    //回边：v 还在栈里，是祖先
                low[u] = Math.min(low[u], dfn[v]);   //注意用 dfn[v]，不是 low[v]
            }
            // else：v 已出栈，属于别的圈子，直接忽略
        }

        if (dfn[u] == low[u]) {         //u 是自己这个圈子的头
            List<Integer> scc = new ArrayList<>();
            while (true) {
                int v = stack.pop();    //从栈顶一个个领人
                inStack[v] = false;
                scc.add(v);
                if (v == u) {
                    break;
                }
            }
            Collections.sort(scc);      //排个序，输出好看
            sccs.add(scc);
        }
    }

    private static List<Integer> plusOne(List<Integer> zeroBased) {
        List<Integer> res = new ArrayList<>();
        for (int v : zeroBased) {
            res.add(v + 1);             //代码从 0 开始，输出按图上的 1~7
        }
        return res;
    }

    private static int[] componentId(List<List<Integer>> sccs, int n) {
        int[] id = new int[n];
        for (int i = 0; i < sccs.size(); i++) {
            for (int v : sccs.get(i)) {
                id[v] = i;
            }
        }
        return id;
    }

    private static boolean isDag(List<Set<Integer>> dag, int[] indegree) {
        Queue<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < indegree.length; i++) {
            if (indegree[i] == 0) {
                queue.offer(i);
            }
        }
        int count = 0;
        while (!queue.isEmpty()) {
            int u = queue.poll();
            count++;
            for (int v : dag.get(u)) {
                if (--indegree[v] == 0) {
                    queue.offer(v);
                }
            }
        }
        return count == dag.size();     //排得完就是 DAG
    }

    public static void main(String[] args) {
        int n = 7;
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }
        //两个环 {1,2,3}、{4,5,6}，外加单干的 7；2->5 与 7->4 是横叉边
        int[][] edges = {{0, 1}, {1, 2}, {2, 0}, {2, 3}, {3, 4}, {4, 5}, {5, 3}, {1, 4}, {6, 3}};
        for (int[] e : edges) {
            graph[e[0]].add(e[1]);
        }

        TarjanSCC solver = new TarjanSCC();
        List<List<Integer>> sccs = solver.tarjan(n, graph);
        System.out.println("SCC 个数: " + sccs.size());
        for (int i = 0; i < sccs.size(); i++) {
            System.out.println("SCC" + (i + 1) + ": " + plusOne(sccs.get(i)));
        }

        int[] id = componentId(sccs, n);
        int m = sccs.size();
        List<Set<Integer>> dag = new ArrayList<>();
        for (int i = 0; i < m; i++) {
            dag.add(new HashSet<>());
        }
        int[] indegree = new int[m];
        for (int u = 0; u < n; u++) {
            for (int v : graph[u]) {
                int a = id[u];
                int b = id[v];
                if (a != b && dag.get(a).add(b)) {   //同一个圈子内部的边不要
                    indegree[b]++;
                }
            }
        }
        System.out.println("缩点后的边:");
        for (int a = 0; a < m; a++) {
            for (int b : dag.get(a)) {
                System.out.println("  " + plusOne(sccs.get(a)) + " -> " + plusOne(sccs.get(b)));
            }
        }
        System.out.println("缩点后无环: " + isDag(dag, indegree));
    }
}
```

跑一遍，输出：

> SCC 个数: 3
> SCC1: [4, 5, 6]
> SCC2: [1, 2, 3]
> SCC3: [7]
> 缩点后的边:
>   [1, 2, 3] -> [4, 5, 6]
>   [7] -> [4, 5, 6]
> 缩点后无环: true

输出和图上对得上：{4,5,6} 先出栈，{1,2,3} 后出栈，{7} 最后单独成团。代码里的 `isDag` 用 Kahn 把缩点图排了一遍，排得完就是无环。**每个 SCC 内部的点互相可达，SCC 之间只剩单向边**。

### 缩点：把圈子压成一个点

把每个 SCC 看成一个超级点，SCC 之间的边保留，就得到**缩点图**。缩完长这样：

![图7 缩点后得到 DAG](images/fig7.png)

图7 里三个圈子压成了三个点：{1,2,3} 指向 {4,5,6}，{7} 也指向 {4,5,6}，没有一条边能绕回来，是一张标准的 DAG。图里把 3→4、2→5 都画了出来，缩点后它们都归为 A→B 这一条边(代码里用 Set 去重)。

为什么一定是 DAG？前面提过：如果缩点后还有环，环上的 SCC 互相可达，按定义它们本来就该是同一个 SCC，**说明根本没缩干净**。

缩点之后，很多有向图问题就能套 DAG 的解法：拓扑排序、最长路、计数、依赖分析，统统能用。

### 复杂度：O(V+E)

每个点只进栈一次、出栈一次；每条边在 DFS 里只看一次。所以总时间是 **O(V+E)**，空间是 O(V+E)(存图)加 O(V)(dfn、low、栈)。

对比一下暴力的 O(V(V+E))：十万个点、几十万条边，Tarjan 是一趟的事，暴力是十万趟。**这就是"一次 DFS"四个字的分量**。

### 能拿它干什么？

- **缩点**：把复杂的有向图压成 DAG，再跑拓扑、最长路，这是 Tarjan 最常用的姿势。
- **受欢迎的牛**：缩点后找**出度为 0** 的 SCC。如果只有一个，这个圈子里的牛都被所有牛欢迎；如果有两个，谁也当不了全民偶像，答案是 0。
- **2-SAT 引子**：把"选 x 就必须选 y"建成蕴含边，若 x 和 ¬x 落在同一个 SCC，这个 2-SAT 就无解。
- **环检测**：有向图有环，当且仅当存在大小大于 1 的 SCC(或者自环)。缩点后是 DAG，环已经被一网打尽。

面试里报出 **O(V+E)** 和"dfn==low 弹栈"这两句，基本就能证明你真写过，而不是背过。

### 结语

到这里，Tarjan 求强连通分量就讲完了。我们捋了强连通和 SCC 的定义、缩点后为什么是 DAG、dfn 与 low 的分工、栈和 inStack 的作用、回边怎么拉低 low、dfn==low 怎么弹栈，还有横叉边为什么必须忽略。

下次再遇到"互相可达""缩点""2-SAT"，别慌，先把这两个数摆出来：**dfn 记来路，low 记退路，dfn==low 就是一圈人的出口**。

Tarjan 还能顺手求出割点和桥，那是同一条支线上的活，这里先按住不讲；等你把 dfn、low 用熟了，回头看它会轻很多。
