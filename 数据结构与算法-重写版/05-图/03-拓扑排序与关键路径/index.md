# 数据结构与算法—拓扑排序与关键路径(课程表、判环与 AOE 工期)

前两篇我们一直在"走图"：把图存进内存，再一个点一个点地遍历。这一篇换个问法：图里的先后关系，能不能提前算出来？

先问个问题：你排过课表吗？JavaSE、HTML、JSP、Servlet、SSM 这些课，谁先谁后？(排错了可是要返工的) 再比如做项目，需求、编码、联调、测试，哪些能并行，整个项目最短几天完工？

很多人对拓扑排序"听说过但没写过"，对关键路径更是只闻其名。通过本文，你一定能把这两件事都捋清楚：**给你一张依赖图，排出合法顺序，算出最短工期**。

### 先修关系，就是一张有向图

排课表这件事，本质是处理"谁必须在谁前面"的约束。

> AOV 网(Activity On Vertex)：顶点表示活动，有向边表示活动之间的先后关系。
>
> 对一个有向无环图(DAG)进行拓扑排序，就是把所有顶点排成一个线性序列，使得任意一条边 u→v 中，u 都排在 v 前面。

简单的说，**拓扑排序就是把"谁必须在谁前面"的约束，拉成一条满足所有约束的线**。

这就像盖楼：地基没打完，主体封顶想都别想；但地基完工之后，砌墙和布水电可以同时干。课程表也一样，每门课是一个顶点，先修关系是一条有向边。先看这张图：

![图1 AOV 课程先修图](images/fig1.png)

例如上图，JSP 的入度是 2，因为 JavaSE 和 HTML 都指向它。**入度就是"还有几门先修课没学完"**，入度为 0 的课，随时可以开学。

所以 AOV 网里，**顶点是活动，边是约束**，入度就是"前置条件还剩几个"。

这里有个前提：图里不能有环。要是 JSP 要求先学 SSM，SSM 又要求先学 JSP，那就成了"先有鸡还是先有蛋"，谁也开不了课。

满足约束的顺序只有一条吗？不一定。JavaSE 和 HTML 谁也不依赖谁，先学哪个都行，所以拓扑序往往有很多条。

### Kahn 算法：入度归零就出队

怎么把顺序排出来？Kahn 算法的思路特别朴素，就三步：

(1) 统计每个顶点的入度；
(2) 把所有**入度为 0** 的顶点放进队列；
(3) 出队一个顶点，把它指向的所有顶点入度减 1，减到 0 的再入队，直到队列为空。

整个过程看这张图：

![图2 Kahn 算法三步推进](images/fig2.png)

对着图走一遍。初始入度是 `[0,0,2,1,2,1,1]`，队列里是 JavaSE 和 HTML。

第一步，JavaSE 出队，输出 JavaSE；它指向 JSP 和 Servlet，两门课入度各减 1：JSP 从 2 变 1，Servlet 从 1 变 0，Servlet 入队。

第二步，HTML 出队，JSP 从 1 变 0，JSP 入队。此时队列是 [Servlet, JSP]。

后面就顺了：Servlet 出队，SSM 入度减 1；JSP 出队，SSM 归零入队；SSM、SpringBoot 依次出队，最后是 SpringCloud。

这段是 `topo` 方法里的核心循环：

```java
Deque<Integer> box = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    if (indegree[i] == 0) {
        box.offerLast(i);   //入度为 0，随时可以开工
    }
}
int[] order = new int[n];
int count = 0;
while (!box.isEmpty()) {
    int u = useStack ? box.pollLast() : box.pollFirst();   //栈从尾取，队列从头取
    order[count++] = u;
    for (int v : next.get(u)) {
        indegree[v]--;
        if (indegree[v] == 0) {
            box.offerLast(v);
        }
    }
}
return Arrays.copyOf(order, count);
```

这里**需要注意**：`count` 不是多余的，它既记录输出了几个，也决定返回数组的长度，后面判环全靠它。

排完之后，队列版和栈版的结果对比如下：

![图3 队列版与栈版的拓扑序](images/fig3.png)

图3 是两种跑法：队列版先入先出，得到 JavaSE、HTML、Servlet、JSP、SSM、SpringBoot、SpringCloud；栈版后入先出，HTML 和 JavaSE 换了个位置，后面完全一样。

**两条都合法，因为箭头方向一个都没破**。所以面试时别背"标准答案"，拓扑序本来就不唯一。

### 判环：排不满就是有环

那要是图里本来就有环，Kahn 会怎么样？

它会"卡住"。环上的顶点互相指着，入度永远降不到 0；下游的顶点也跟着遭殃，队列迟早会空，但还有顶点没输出。有环的时候是这样：

![图4 有环图与判环](images/fig4.png)

拿图4 来说，0 和 3 能正常出队，1 和 2 互相等着，最后只输出 2 个，少于顶点数 4。**拓扑序长度 < n，就是有环**。

所以判环不用另写一套 DFS，直接在拓扑排序上数个数就行：

```java
public static boolean hasCycle(int n, int[][] edges) {
    return topoSort(n, edges).length < n;
}
```

力扣 207「课程表」考的就是这个：给你 `numCourses` 和先修关系，问能不能修完。用 Kahn 跑一遍，看输出个数等不等于课程数，几行代码就能 AC。

### AOE 网：工期标在边上

拓扑排序解决了"能不能按顺序干"，但它回答不了"最少要多久"。

这时候换一张网：

> AOE 网(Activity On Edge)：顶点表示事件，有向边表示活动，边上的权值表示活动持续的时间。

**AOE 的顶点不再是活动，而是事件**——某个活动完成的里程碑。比如"地基完工""主体封顶"，这些节点本身不花时间，花时间的是边上的活儿。

打个比方，AOV 像课程表，顶点是课；AOE 像施工进度图，顶点是节点，边才是真正耗时的工序。一张典型的 AOE 网长这样：

![图5 AOE 网](images/fig5.png)

这里**最容易混**的是 AOV 和 AOE：AOV 的顶点是活动，边只表示约束；AOE 的顶点是事件，边才带工期。面试里让你"画个 AOE 网"，画的应该是带权边的图，别把课程卡片摆上去。

图5 里 v0 是**源点**(入度为 0，工程起点)，v5 是**汇点**(出度为 0，工程终点)。边上的蓝字是工期，比如 v2→v3 要 4 天。

AOE 要回答两个问题：**每个事件最早什么时候发生？最晚什么时候发生还不拖期？**

### ve：正向取最大

事件 v 的最早发生时间 `ve[v]`，就是从源点到 v 的所有路径里，**最长**的那条的长度。

为什么是最大？因为 v 要等所有前置活动都完工。就像小组交作业，老师说"人齐了才开讲"，那开讲时间取决于**最慢**的那个同学，早交的只能等着。

公式很简单：`ve[源点] = 0`，`ve[v] = max(ve[u] + w)`，u 是所有指向 v 的顶点。

按拓扑序从左往右算，每个前置都算过了，直接取最大：

![图6 ve 正向计算](images/fig6.png)

例如 v3，两条路：v0→v1→v3 是 3+2=5，v0→v2→v3 是 2+4=6，取大的 6。v5 的 ve 是 9，**汇点的 ve 就是总工期**。

为什么不能只挑一条最快的路算？因为前置活动是"全部完成"的关系，少一天都不行。

### vl：逆向取最小

事件 v 的最晚发生时间 `vl[v]`，是在**不推迟总工期**的前提下，v 最晚能拖到什么时候。

这回要倒着算：从汇点开始，沿拓扑序的逆序往回流。v 的后继有多个时取**最小**，因为 v 晚一秒，任何一个后继都可能被拖下水。

这就像早上约了 9 点见面，你得倒推"最晚几点出门"：路上 30 分钟、买咖啡 10 分钟，那就得 8:20 出门，**每个环节都按最紧的那个算**。

公式(单源单汇)：`vl[汇点] = ve[汇点]`，`vl[u] = min(vl[v] - w)`；**多汇点**时，把所有汇点的 vl 都设成项目总工期，再倒推。

![图7 vl 逆向计算](images/fig7.png)

比如 v2，后继是 v3(要 4 天，vl=6)和 v4(要 3 天，vl=7)：`min(6-4, 7-3)=2`，所以 v2 最晚第 2 天必须开始。

算完发现 `vl[v0]=0`，和 `ve[v0]` 对上了(单源时)，说明没算错(对不上就是哪步写反了)。

代码里有个**容易踩的坑**：`vl` 数组要全部初始化成总工期，不能初始化成 0。因为 `vl[u]` 是取 `min`，从 0 开始取最小永远是 0，算出来的余量全都不对。

### 关键活动：余量为 0

有了 ve 和 vl，每条边(活动)都能算两个时间：

- 最早开始 `e = ve[u]`：前置事件一发生就能开工；
- 最晚开始 `l = vl[v] - w`：再晚就拖累后继事件。

两者之差 `l - e` 叫**时间余量**，也就是这个活动能"摸鱼"多久。

**余量为 0 的活动，就是关键活动**；关键活动串起来，就是关键路径。

| 活动 | 工期 | e | l | 余量 |
|---|---|---|---|---|
| v0→v1 | 3 | 0 | 1 | 1 |
| v0→v2 | 2 | 0 | 0 | **0** |
| v1→v3 | 2 | 3 | 4 | 1 |
| v2→v3 | 4 | 2 | 2 | **0** |
| v2→v4 | 3 | 2 | 4 | 2 |
| v3→v5 | 3 | 6 | 6 | **0** |
| v4→v5 | 2 | 5 | 7 | 2 |

算完之后的关键路径如图8：

![图8 关键路径与总工期](images/fig8.png)

关键路径就是从源点到汇点**最长**的那条路径，最长的那条决定了总工期；短路径上的活动都有余量，晚点开工也不碍事。

图8 里红色加粗的 v0→v2→v3→v5 就是关键路径，总工期 2+4+3=9。关键活动 v3→v5 自己都发话了："我一天都不能拖，拖了整个项目延期！"

关键路径只有一条吗？不一定。如果两条路径一样长，它们都是关键路径。但不管几条，**想压缩工期，只能压关键活动**；压非关键活动，它的余量还没用完，总工期纹丝不动。

### 完整代码与真实输出

把拓扑排序、判环、关键路径串进一个类，完整代码如下：

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Deque;
import java.util.List;

/**
 * @author bigsai
 */
public class TopoCritical {

    /** 拓扑排序：队列版，排不满 n 个说明有环，返回的是能排出来的部分 */
    public static int[] topoSort(int n, int[][] edges) {
        return topo(n, edges, false);
    }

    /** 栈版：同样的入度逻辑，只是取节点的顺序反过来 */
    public static int[] topoSortByStack(int n, int[][] edges) {
        return topo(n, edges, true);
    }

    private static int[] topo(int n, int[][] edges, boolean useStack) {
        List<List<Integer>> next = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            next.add(new ArrayList<>());
        }
        int[] indegree = new int[n];
        for (int[] e : edges) {
            next.get(e[0]).add(e[1]);
            indegree[e[1]]++;   //被指向的节点入度加一
        }

        Deque<Integer> box = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) {
                box.offerLast(i);   //入度为 0，随时可以开工
            }
        }

        int[] order = new int[n];
        int count = 0;
        while (!box.isEmpty()) {
            int u = useStack ? box.pollLast() : box.pollFirst();   //栈从尾取，队列从头取
            order[count++] = u;
            for (int v : next.get(u)) {
                indegree[v]--;
                if (indegree[v] == 0) {
                    box.offerLast(v);
                }
            }
        }
        return Arrays.copyOf(order, count);   //排不满 n 个，剩下的就是环里的
    }

    /** 有环返回 true；直接看拓扑序长度够不够 n */
    public static boolean hasCycle(int n, int[][] edges) {
        return topoSort(n, edges).length < n;
    }

    /** 关键路径：返回 ve、vl、关键活动和总工期 */
    public static CriticalResult criticalPath(int n, int[][] edges) {
        List<List<int[]>> next = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            next.add(new ArrayList<>());
        }
        int[] indegree = new int[n];
        for (int[] e : edges) {
            next.get(e[0]).add(new int[]{e[1], e[2]});
            indegree[e[1]]++;
        }

        int[] ve = new int[n];
        int[] order = new int[n];
        int count = 0;
        Deque<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) {
                queue.offer(i);
            }
        }
        while (!queue.isEmpty()) {
            int u = queue.poll();
            order[count++] = u;
            for (int[] e : next.get(u)) {
                int v = e[0], w = e[1];
                ve[v] = Math.max(ve[v], ve[u] + w);   //正向取最大：等所有前置都完工
                if (--indegree[v] == 0) {
                    queue.offer(v);
                }
            }
        }
        if (count < n) {
            return null;   //有环，工期无从谈起
        }

        int total = 0;
        for (int t : ve) {
            total = Math.max(total, t);   //汇点可能不止一个，取最晚完工的
        }
        int[] vl = new int[n];
        Arrays.fill(vl, total);
        for (int i = n - 1; i >= 0; i--) {
            int u = order[i];
            for (int[] e : next.get(u)) {
                int v = e[0], w = e[1];
                vl[u] = Math.min(vl[u], vl[v] - w);   //逆向取最小：不能拖累任何后继
            }
        }

        List<int[]> critical = new ArrayList<>();
        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            int early = ve[u];          //活动最早开始
            int late = vl[v] - w;       //活动最晚开始
            if (early == late) {
                critical.add(e);        //余量为 0，关键活动
            }
        }
        return new CriticalResult(critical, total, ve, vl);
    }

    public static class CriticalResult {
        public final List<int[]> activities;
        public final int total;
        public final int[] ve;
        public final int[] vl;

        CriticalResult(List<int[]> activities, int total, int[] ve, int[] vl) {
            this.activities = activities;
            this.total = total;
            this.ve = ve;
            this.vl = vl;
        }
    }

    public static void main(String[] args) {
        String[] course = {"JavaSE", "HTML", "JSP", "Servlet", "SSM", "SpringBoot", "SpringCloud"};
        //0 JavaSE, 1 HTML, 2 JSP, 3 Servlet, 4 SSM, 5 SpringBoot, 6 SpringCloud
        int[][] courseEdges = {
                {0, 2}, {0, 3}, {1, 2}, {2, 4}, {3, 4}, {4, 5}, {5, 6}
        };
        System.out.println("课程图拓扑序(队列): " + names(topoSort(7, courseEdges), course));
        System.out.println("课程图拓扑序(栈):   " + names(topoSortByStack(7, courseEdges), course));

        int[][] cycleEdges = {{0, 1}, {1, 2}, {2, 1}, {0, 3}};
        System.out.println("有环图 hasCycle: " + hasCycle(4, cycleEdges));
        System.out.println("有环图能否修完: " + !hasCycle(4, cycleEdges));

        //AOE：事件 0~5，边 {起点, 终点, 工期}
        int[][] aoeEdges = {
                {0, 1, 3}, {0, 2, 2}, {1, 3, 2}, {2, 3, 4}, {2, 4, 3}, {3, 5, 3}, {4, 5, 2}
        };
        CriticalResult r = criticalPath(6, aoeEdges);
        System.out.println("ve: " + Arrays.toString(r.ve));
        System.out.println("vl: " + Arrays.toString(r.vl));
        StringBuilder path = new StringBuilder();
        for (int[] e : r.activities) {
            path.append(e[0]).append("->").append(e[1]).append(" ");
        }
        System.out.println("关键活动: " + path.toString().trim());
        System.out.println("总工期: " + r.total);
    }

    private static String names(int[] idx, String[] names) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < idx.length; i++) {
            sb.append(i == 0 ? "" : " -> ").append(names[idx[i]]);
        }
        return sb.toString();
    }
}
```

跑一遍 main，输出是：

> 课程图拓扑序(队列): JavaSE -> HTML -> Servlet -> JSP -> SSM -> SpringBoot -> SpringCloud
> 课程图拓扑序(栈):   HTML -> JavaSE -> Servlet -> JSP -> SSM -> SpringBoot -> SpringCloud
> 有环图 hasCycle: true
> 有环图能否修完: false
> ve: [0, 3, 2, 6, 5, 9]
> vl: [0, 4, 2, 6, 7, 9]
> 关键活动: 0->2 2->3 3->5
> 总工期: 9

输出对得上：课程图排出了 7 门课，栈版只是前两门换了位置；有环图的 hasCycle 返回 true，能否修完返回 false；AOE 的 ve 是 `[0, 3, 2, 6, 5, 9]`，vl 是 `[0, 4, 2, 6, 7, 9]`，关键活动 0->2、2->3、3->5，总工期 9。

### 结语

到这里，拓扑排序和关键路径就讲完了。我们捋了 AOV 的入度、Kahn 的三步、队列和栈的两种合法顺序，用"排不满 n 个"判环；又换了 AOE 网，正向求 ve、逆向求 vl，用余量为 0 揪出关键活动，最后串成关键路径。

复杂度一句话：拓扑排序每个顶点、每条边各处理一次，**O(V+E)**；关键路径在拓扑排序的基础上正反各扫一遍，还是 **O(V+E)**。空间上存邻接表和几个数组，**O(V+E)**。

真到了项目里，问题还会再拐个弯：工期要压，压哪几天最便宜？那就得把赶工费也算进边权，属于另一道题了，这里先不展开，等你碰上再回头看。
