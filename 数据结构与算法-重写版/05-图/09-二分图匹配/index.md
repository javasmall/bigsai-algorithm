# 数据结构与算法—二分图匹配(匈牙利算法、增广路、König 定理)

二分图匹配的全部难点，就藏在"让位"两个字里。

假如你手里有 n 个人、n 个任务，每个人会做哪几个任务都写在小本本上。你想让尽量多的人有活干，可随便一分就撞车：甲会做的乙也会，丙只会一个还被占了。**最多能安排下几个人？** 这就是二分图匹配要回答的问题。

很多人听过"匈牙利算法"，却说不清它凭什么能求出最大值。通过本文，你一定能搞懂二分图怎么判定、增广路怎么让人让位、复杂度为什么是 O(V·E)，面试再被问也能稳稳答上来。

### 二分图：边只许跨两边

先把舞台搭好。

> 二分图：如果能把一个图的顶点分成两个互不相交的集合 L 和 R，使得每条边的两个端点都分别落在 L 和 R 里，这个图就是二分图。

简单的说，**顶点分两拨，边只许跨河，同一拨内部不许连线**。你可以把左岸想成"人"，右岸想成"任务"，一座桥代表"这个人能胜任这个任务"；左岸两人之间、右岸两个任务之间，都没有桥(同侧不连边，这是硬规矩)。

![图1 二分图：左 4 人、右 4 任务](images/fig1.png)

上图里 A、B、C、D 是 4 个人，1、2、3、4 是 4 个任务。A 会 1 和 2，B 会 1 和 3，C 只会 2，D 会 3 和 4。**边只跨两边，这就是一张标准的二分图**。

为什么非要强调"二分"？因为很多分配问题一旦能画成这样，就能用多项式时间的匹配算法，而不是把所有分法枚举一遍。可拿到一张图，怎么知道它能不能分成两拨？

### 染色判定：相邻必须异色

办法很朴素：**给每个顶点染两种颜色之一，要求每条边的两端颜色不同**。能染成功就是二分图，染到一半撞色就不是。

这就像给两岸居民发马甲，左岸统一浅青、右岸统一浅粉，桥两头必须一青一粉。从任意一个点出发，先染青色，它的邻居全染粉色，邻居的邻居再染青色，一圈圈推下去，这就是 BFS 的节奏；换成 DFS 也能染，只是扩散顺序不同。

![图2 染色判二分图：成功与撞色](images/fig2.png)

左图从 1 号点出发：1 染青，2、3 染粉，4 染青，5 染粉，6 染青，一路顺风顺水。右图是个三角形，1 染青后 2、3 都得染粉，可 2 和 3 之间还有一条边——**两个粉点连在一起，撞色了**。所以含奇环的图一定不是二分图：三个点只有两种颜色，必有一对同色，抽屉原理。

图要是不连通呢？很简单，外层再套一个循环，**每个还没染色的点都当一次起点**，各染各的，互不干扰。

判定代码就十几行：

```java
public static boolean isBipartite(int n, List<Integer>[] graph) {
    int[] color = new int[n];
    Arrays.fill(color, -1);                 //-1 表示还没染色
    for (int start = 0; start < n; start++) {
        if (color[start] != -1) {
            continue;                       //这个连通块染过了
        }
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(start);
        color[start] = 0;
        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : graph[u]) {
                if (color[v] == -1) {
                    color[v] = color[u] ^ 1; //相邻异色：0 变 1，1 变 0
                    queue.offer(v);
                } else if (color[v] == color[u]) {
                    return false;            //邻居同色，不是二分图
                }
            }
        }
    }
    return true;
}
```

### 匹配：一人一个，别抢

会判定之后，回到分任务。

> 匹配：图里的一组边，任意两条边都不共用端点。最大匹配就是边数最多的匹配；如果一个匹配把所有顶点都盖住了，就叫完美匹配。

通俗点说，匹配好比**占座**：一个人只能坐一个位子，一个位子也只能坐一个人。最大匹配就是"最多能坐下多少人"，完美匹配就是"一个不落，全员有座"。

从左往右挨个分，看到空位就占，不就行了？听着挺顺，可它保证不了最多。

举个最小的反例：甲只会任务 1，乙会任务 1 和 2。要是让乙先挑，他顺手占了 1，甲就彻底没活干，只能安排 1 个人；正确的分法是**乙去 2，把 1 让给甲**，两个人都能上岗。**贪心只顾眼前，匹配要看全局**，这就是匈牙利算法要解决的问题。

### 匈牙利算法：占不到，就请人让一让

匈牙利算法的流程，一句话就能说清：**对每个左点，先让它占一个右边的位置；占不到，就请已经占着的人让一让，让他再去找别人**。这个"让位链"就是增广路。

先看两个关键数组：

- `match[v]`：右点 v 目前被哪个左点占着，没人占就是 -1；
- `visited[v]`：本轮寻找中右点 v 是否已经访问过，防止绕圈。

对每个左点 u，都开一轮新的 `visited`，然后跑一次 DFS：

```java
private static boolean dfs(int u, List<Integer>[] adj, int[] match, boolean[] visited) {
    for (int v : adj[u]) {                  //u 能做的每个任务
        if (visited[v]) {
            continue;                       //本轮来过了，别再绕
        }
        visited[v] = true;
        if (match[v] == -1 || dfs(match[v], adj, match, visited)) {
            match[v] = u;                   //空位直接占；或者占的人让出来了
            return true;
        }
    }
    return false;                           //所有任务都试过，实在没位置
}
```

看例子。A 先来，直接占任务 1。B 也想要 1，发现被 A 占着，就请 A 让；A 回头一看任务 2 还空着，搬过去，B 顺利拿到 1。**让位不是把位置让没了，而是把每个人往前挪一格，最后腾出一个空位**。

真正精彩的是 C。C 只会任务 2，可 2 已经被 A 占了。这时候的匹配和增广路长这样：

![图3 当前匹配(红边)与增广路(虚线)](images/fig3.png)

红色粗边是已经配好的 A-2、B-1。C 沿着虚线走：C 要 2，2 归 A；A 退一步要 1，1 归 B；B 再退一步要 3，3 是空的。整条路是 **C→2→A→1→B→3**，除了起点 C 和终点 3，中间的点都是有借有还。

把这条路上的边翻转：原来匹配的断开，原来没匹配的接上，得到下图：

![图4 增广路翻转：让位与重新匹配](images/fig4.png)

翻转前 A-2、B-1，C 没活干；翻转后 C-2、A-1、B-3，**三个人全安排上了，匹配数从 2 变成 3**。B 一边换位一边说："行，我换一个，你上。"(这觉悟，团队里可太需要了)

为什么翻转一定合法？增广路从**未匹配的左点**出发，到**未匹配的右点**结束，路上的边一未匹配、一匹配交替出现。翻转后，路中间的每个点仍然只连一条匹配边，只有两个端点从"单着"变成"配上"，所以匹配数刚好 +1。**找增广路，就是给匹配数找 +1 的机会**。

### 绕不出去的冲突：visited 踩刹车

轮到 D 了。D 会 3 和 4，他先盯上 3，可 3 被 B 占着。于是一路问下去：

![图5 无法增广的冲突路径与 visited](images/fig5.png)

D 要 3，B 让；B 想回 1，A 让；A 想回 2，C 让；可 C 只会 2，2 这轮已经来过了，无路可走。消息一层层传回来：C 让不了，A 让不了，B 让不了，**D 沿着任务 3 这条线增广失败**。

注意图里任务 3、1、2 都标了"已访问"。要是没有 `visited`，A 让位时又会去问 B，B 又去问 A，两个人能互相踢皮球踢到天荒地老。**visited 就是刹车：本轮走过的右点不再走，绕圈的对话直接掐断**。

这里**需要注意**：`visited` 标记的是**右点**，而且每换一个左点都要**重新开一个**。它记录的是"这一轮找增广路时谁被问过了"，上一轮的问话记录不能带到下一轮，不然新来的人连门都进不去。

D 从 3 退回后，改试任务 4，4 空着，直接上岗。最终 A-1、B-3、C-2、D-4，**4 个人 4 个任务全部匹配，这就是完美匹配**。要是任务 4 也没人会，按这个顺序 D 就只能落选，最大匹配停在 3——最大匹配不一定是完美匹配。

### König 定理：最大匹配 = 最小点覆盖

再送一个常考的结论。

> 点覆盖：选一组顶点，使图中每条边至少有一个端点被选中。二分图中，**最大匹配的边数 = 最小点覆盖的点数**。

为什么点覆盖不会比匹配小？每条匹配边互不共用端点，一个点最多盖住一条匹配边，所以点覆盖至少得挑 |匹配| 个点。另一半"构造出同样多的点"要用**交替路**：从每个未匹配的左点出发，沿非匹配边、匹配边交替走，把能走到的点记成 Z 集，再取 (左部不在 Z 的点) ∪ (右部在 Z 的点)，就是最小点覆盖。这里点到为止(面试说出"相等"和"每条匹配边至少挑一个端点"，已经够用了)。

### 复杂度：O(V·E)

每个左点最多找一次增广路；一次 DFS 里，每条边最多被扫常数次，代价 O(E)。一共 V 个左点，乘起来就是 **O(V·E)**，空间 O(V+E)。

量级直觉：1000 个人、10000 条"会做"的边，大约一千万次操作，跑起来没压力；要是稠密图 E 接近 V²，那就退化成 O(V³) 了。

### 应用：分任务只是开胃菜

![图6 最大匹配结果与应用场景](images/fig6.png)

- **任务分配**：就是开头那 4 个人 4 个任务，谁空着谁上，尽量别浪费人力；
- **课程排课**：左边课程、右边时间段或教室，能排就连边，最大匹配就是最多能排下多少门；
- **相亲配对**：左边男生、右边女生，双方都愿意才连边，最大匹配就是最多能凑成多少对(算法只负责数量，不负责感情)。

看出共同点了吗？**只要资源能分成两拨、关系只跨两拨，就能套二分图匹配**。

### 完整代码

判定、匈牙利和 4×4 的测试，全都放进一个类里：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedList;
import java.util.List;
import java.util.Queue;

/**
 * 二分图判定 + 匈牙利算法求最大匹配
 *
 * @author bigsai
 */
public class BipartiteMatching {

    /**
     * 染色判定二分图：相邻顶点必须异色
     */
    public static boolean isBipartite(int n, List<Integer>[] graph) {
        int[] color = new int[n];
        Arrays.fill(color, -1);                 //-1 表示还没染色
        for (int start = 0; start < n; start++) {
            if (color[start] != -1) {
                continue;                       //这个连通块染过了
            }
            Queue<Integer> queue = new LinkedList<>();
            queue.offer(start);
            color[start] = 0;
            while (!queue.isEmpty()) {
                int u = queue.poll();
                for (int v : graph[u]) {
                    if (color[v] == -1) {
                        color[v] = color[u] ^ 1;
                        queue.offer(v);
                    } else if (color[v] == color[u]) {
                        return false;            //邻居同色，不是二分图
                    }
                }
            }
        }
        return true;
    }

    /**
     * 匈牙利算法：返回最大匹配数
     */
    public static int hungarian(int n, int m, List<Integer>[] adj) {
        int[] match = buildMatch(n, m, adj);
        int count = 0;
        for (int v = 0; v < m; v++) {
            if (match[v] != -1) {
                count++;
            }
        }
        return count;
    }

    /**
     * 返回 match 数组：match[v] = 占着右点 v 的左点，-1 表示空着
     */
    public static int[] buildMatch(int n, int m, List<Integer>[] adj) {
        int[] match = new int[m];
        Arrays.fill(match, -1);
        for (int u = 0; u < n; u++) {
            boolean[] visited = new boolean[m]; //每轮重新开，只记本轮
            dfs(u, adj, match, visited);
        }
        return match;
    }

    private static boolean dfs(int u, List<Integer>[] adj, int[] match, boolean[] visited) {
        for (int v : adj[u]) {
            if (visited[v]) {
                continue;                       //本轮来过了，别再绕
            }
            visited[v] = true;
            if (match[v] == -1 || dfs(match[v], adj, match, visited)) {
                match[v] = u;
                return true;
            }
        }
        return false;
    }

    @SuppressWarnings("unchecked")
    public static void main(String[] args) {
        //4 个人 A-D，4 个任务 0-3；边表示"这个人会做这个任务"
        int n = 4, m = 4;
        List<Integer>[] adj = new List[n];
        for (int i = 0; i < n; i++) {
            adj[i] = new ArrayList<>();
        }
        adj[0].add(0); adj[0].add(1);           //A 会任务 1、2
        adj[1].add(0); adj[1].add(2);           //B 会任务 1、3
        adj[2].add(1);                          //C 只会任务 2
        adj[3].add(2); adj[3].add(3);           //D 会任务 3、4

        //判定：把 8 个点、所有边当成无向图
        int total = n + m;
        List<Integer>[] graph = new List[total];
        for (int i = 0; i < total; i++) {
            graph[i] = new ArrayList<>();
        }
        for (int u = 0; u < n; u++) {
            for (int v : adj[u]) {
                int r = n + v;
                graph[u].add(r);
                graph[r].add(u);
            }
        }
        System.out.println("4x4 例子是二分图: " + isBipartite(total, graph));

        //反例：三角形 0-1-2-0，不是二分图
        List<Integer>[] triangle = new List[3];
        for (int i = 0; i < 3; i++) {
            triangle[i] = new ArrayList<>();
        }
        triangle[0].add(1); triangle[1].add(0);
        triangle[1].add(2); triangle[2].add(1);
        triangle[2].add(0); triangle[0].add(2);
        System.out.println("三角形是二分图: " + isBipartite(3, triangle));

        int[] match = buildMatch(n, m, adj);
        System.out.println("最大匹配数: " + hungarian(n, m, adj));
        System.out.println("配对结果:");
        for (int v = 0; v < m; v++) {
            if (match[v] != -1) {
                System.out.println("  人 " + (char) ('A' + match[v]) + " -> 任务 " + (v + 1));
            }
        }
    }
}
```

main 跑完，输出：

> 4x4 例子是二分图: true
> 三角形是二分图: false
> 最大匹配数: 4
> 配对结果:
>   人 A -> 任务 1
>   人 C -> 任务 2
>   人 B -> 任务 3
>   人 D -> 任务 4

输出和图上一致：C 抢了 2，A 退到 1，B 退到 3，D 在 3 上碰壁后改拿 4，最后 4 对全部配上。

### 结语

到这里，二分图匹配就讲完了。我们从"分任务"出发，学会了用染色判定二分图、用 `match` 和 `visited` 找增广路、用让位链把匹配数一点点加上去，也知道了复杂度是 O(V·E)，还顺手收了 König 定理。

写匹配的代码不长，难的是把"为什么让一步反而更多人上岗"讲圆。这篇我尽量讲圆了，没圆到的地方，欢迎你指出来。
