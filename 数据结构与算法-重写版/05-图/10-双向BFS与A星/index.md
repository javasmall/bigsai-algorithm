# 数据结构与算法—双向 BFS 与 A*(迷宫最短路、启发式搜索)

同一张迷宫：单向 BFS 扩展 43 个格子，双向 BFS 24 个，A* 17 个。差出来的不是常数，是思路。

迷宫最短路，很多人的第一反应就是 BFS：从起点一圈一圈往外扩，第一次碰到终点就收工。小图里很好用，可格子一多，这圈"涟漪"就收不住了，每往外扩一层，待处理的点翻着倍长，时间和内存一起爆炸。

通过本文，一定能轻轻松松搞定双向 BFS 和 A*，还能说清它们各自省在哪、什么时候该用谁。

### 单向 BFS：一圈圈扩散，扩散出一片海

先看本文要用的迷宫，7 行 9 列，0 能走、1 是墙，红点是起点 (0,0)，蓝点是终点 (6,8)：

![图1 单向 BFS 的搜索范围](images/fig1.png)

BFS 从起点出发，就像往水里扔了颗石子，一圈一圈荡开。图上数字相同的格子就是同一层，浅橙是已经处理的，浅黄是刚排队、还没处理的。

看上去挺规整，代价却藏在"圈数"里。假设每个点平均有 b 个岔路，要走 d 步，第一层 b 个、第二层 b² 个……第 d 层就是 **b^d** 个。这个迷宫小，BFS 处理到终点时已经扩展了 43 个格子；边长再翻一倍，数字就不是翻倍，而是指数级往上窜(所以很多搜索题不是写错，是根本搜不完)。

### 双向 BFS：两个搜索队，中间碰头

那能不能让终点也"动"起来？

可以。既然从起点找终点要铺开一大片，那**让起点和终点同时出发，各搜一半，中间碰头**，两片小水花加起来，比一大片省得多。

![图2 双向 BFS 两边各搜一半](images/fig2.png)

左边这队从起点往右扩，右边那队从终点往左扩，两片橙色区域碰上的地方就是"会师点"。两队心里都在嘀咕："你在那边找我，我在这边找你，中间碰头。"(像不像两个人隔着一条街互相找，总比一个人从头走到尾快)

实现上就三件事：

(1) 开**两个队列、两张距离表**，`distA` 记起点这边的步数，`distB` 记终点这边的步数，-1 表示没访问过；
(2) 每轮挑**当前队列更小**的一侧，把它的**一整层**扩完；
(3) 扩的时候如果邻居已经在对面的表里，就说明撞上了，记下 `d + 1 + distOther[邻居]` 这个候选值。

为什么不能只用一个 visited？因为会师时要算两边的距离之和，光记"来过"不够，还得记"走了几步"。

为什么每次扩更小的一侧？因为两边待扩展的队列大小常常差很多，谁小扩谁，能让两片区域"长得一样快"，不至于一边把全图都翻完了，另一边才挪了两步。

这里有个容易写错的点：**扩的是一整层，不是最新加进来的那一个**。所以进循环前要先把 `size = queue.size()` 存下来，循环只跑 size 次；边扩边加、边加边扩，距离就乱了。

### 撞上了，为什么还不返回？

既然都碰头了，直接返回不就完了？

先别急。两边不是手拉手同步走的，我们是"谁小扩谁"，有一侧可能已经探得很深。**第一次碰上的点，未必是最短的那个会师点**。

所以正确姿势是：碰到一次先记下候选值 best，继续扩；等两边队头的层数加起来不小于 best，才真正收工。这时候再往下走只会更长，best 就是答案。

![图3 相遇判定：同一个点出现在两张距离表里](images/fig3.png)

拿这个迷宫跑一遍：两队最终在 (5,5) 会师，`distA[5][5] = 12`，`distB[5][5] = 4`，12 + 4 = 16，正好是最短步数。判定代码就两行：

```java
if (distOther[nx][ny] != -1) {   //邻居在对面表里，撞上了
    meet = Math.min(meet, d + 1 + distOther[nx][ny]);
}
```

注意看的是**邻居**在不在对面表里，而不是当前点：当前点是从己方走过来的，邻居才是"跨过去"的那一步，所以候选值是 `d + 1` 再加上对面的距离。

### 复杂度：不是加法，是指数减半

讲到这里，必须纠正一个流传很广的说法。

有些题解会说："直接搜是 n1×n2 次，分成两段相乘就变成 n1+n2 次。"这句话把乘法和加法说反了。n1×n2 是路径的组合数：前半段 n1 条、后半段 n2 条，拼起来仍然是 n1×n2 条，不会变成 n1+n2。双向 BFS 省的从来不是路径条数，而是搜索时碰过的节点数，这笔账得用分支因子 b 和深度 d 来算。

那是不是把搜索砍成两半，复杂度就除以二了？账没这么好算。

真正的收益在**指数**上。单向搜到深度 d，节点数是 b^d；双向各搜 d/2 层，每边 b^(d/2)，合起来约 **2·b^(d/2)**。指数从 d 砍成 d/2，节点数相当于**开了一次平方**。

![图4 b^d 与 2·b^(d/2) 的差距](images/fig4.png)

拿 b=3 算一笔账：d=18 时，单向是 3^18 ≈ 3.87 亿个节点；双向是 2×3^9 ≈ 3.9 万个。差了将近一万倍。所以双向 BFS 省的不只是时间，两张距离表也只装两片"半图"，**空间同样从 b^d 降到 2·b^(d/2)**。

### A*：给搜索装一个指南针

双向 BFS 快，但它对"终点在哪个方向"其实一无所知，只知道终点这个状态。如果地图上的点有坐标，我们明明知道终点在右边，为什么还要往左搜？

A* 就是把这个直觉写进公式：**f(n) = g(n) + h(n)**。它就像一个揣着指南针的猎人，边走边抬头看方向，不闷头乱撞。

- g(n)：从起点走到 n 的**已花代价**，已经发生的，实打实；
- h(n)：从 n 到终点的**估计代价**，还没发生，靠猜；
- f(n)：经过 n 的整条路大概多长，**用来排队**。

在只能上下左右走的网格里，h 常用**曼哈顿距离**：`|x1-x2| + |y1-y2|`；如果允许斜着走，换成欧氏距离更合适。它算的是"至少还要走这么多步"，不会高估。

![图5 A* 的 g、h、f](images/fig5.png)

图里每个扩展过的格子都标了 `f` 和 `g+h`，比如 (6,4) 是 10+4=14，(6,0) 是 6+8=14。f 越小，越像"通往终点的捷径"，优先队列就先弹它。

h 随便写个距离不行吗？当然不可以。**h 不能高估真实剩余步数**，否则一条实际更短的路会被估得很贵，可能被提前放弃。说人话：h 只许乐观、不许吹牛。本文代码每个格子只定一次案(闭表)，还要求 h 满足"走一步最多降 1"，这叫一致性；四方向网格的曼哈顿距离正好满足，所以本例安全。换成会高估的 h，答案就可能错。

那 h=0 呢？f 就退化成 g，A* 变成按已走代价排队的 Dijkstra；如果每步代价还都一样，再退化成 BFS。**BFS、Dijkstra、A\* 其实是一条线上的三个刻度**，区别只在排队时看不看 h。

### 优先队列里，谁 f 小谁先走

道理好懂，跑起来是什么样？还是这个迷宫，A* 的扩展顺序如下：

![图6 A* 按 f 从小到大扩展](images/fig6.png)

前 11 个格子的 f 都是 14，A* 沿着左边走廊一路往下，再拐到 (6,4)。此时队列里最小的 f 变成 16，来自 (5,4)：往上绕一格，g 从 10 变 11，h 从 4 变 5，f 就跳到了 16。队列里还有 (5,3) 和 (5,2) 也是 f=16，g 分别是 10 和 9，按"同 f 比 g"的规矩都排在 (5,4) 后面。后面 6 个格子 f 都是 16，一路排到终点。

发现没有，(6,4) 的 f=14 比真实答案 16 还小。因为曼哈顿距离看不见墙，它以为往右再走 4 步就到了。**h 只是下界，不是预言家**；A* 之所以仍然正确，是因为它从不放弃 f 更小的可能性，直到终点被弹出。

这一次 A* 扩展了 17 个节点，恰好都在最终路径上；同一个迷宫，单向 BFS 扩展 43 个，双向 BFS 扩展 24 个。**f 把搜索从"铺一片"压成了"走一条"**。

### 双向 BFS 还是 A*？

两者都是"少搜一点"的思路，但吃的信息不一样。

- **双向 BFS**：只要知道**终点是谁**，不需要坐标、不需要估价。适合无权图、状态空间搜索，比如迷宫步数、八数码、单词接龙；带权图得换双向 Dijkstra，不能直接套 BFS。缺点是要存两套 visited，目标是一类状态时也不好处理。
- **A\***：需要一份**能估距的 h**。适合网格、地图导航、游戏寻路这类有几何信息的场景，带权也能用(把 g 换成累计代价)。缺点是好 h 不好找：太保守退化成 Dijkstra，不合法直接错。
- 工程里还常把两者叠起来：**双向 A\***，两头都用 h 往中间赶，地图导航就这么干。

![图7 双向 BFS 与 A* 的选型](images/fig7.png)

一句话记：**没有启发信息，就两头夹击；有靠谱的启发信息，就给它一个指南针。**

### 完整代码

代码把三种搜索放进一个类，共用同一张迷宫；`expanded` 记录最近一次搜索扩展了多少个节点，方便对比。

```java
import java.util.*;

/**
 * @author bigsai
 */
public class MazeSearch {
    private static final int INF = Integer.MAX_VALUE / 2;
    private static final int[][] DIRS = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

    private int expanded;   //最近一次搜索扩展了多少个节点

    public int getExpanded() {
        return expanded;
    }

    /** 单向 BFS，只用来做对照 */
    public int bfs(int[][] grid, int[] start, int[] end) {
        expanded = 0;
        int n = grid.length, m = grid[0].length;
        int[][] dist = new int[n][m];
        for (int[] row : dist) {
            Arrays.fill(row, -1);
        }
        Queue<int[]> queue = new ArrayDeque<>();
        dist[start[0]][start[1]] = 0;
        queue.offer(start);
        while (!queue.isEmpty()) {
            int[] cur = queue.poll();
            expanded++;
            int d = dist[cur[0]][cur[1]];
            if (cur[0] == end[0] && cur[1] == end[1]) {
                return d;
            }
            for (int[] dir : DIRS) {
                int nx = cur[0] + dir[0], ny = cur[1] + dir[1];
                if (nx < 0 || nx >= n || ny < 0 || ny >= m) {
                    continue;
                }
                if (grid[nx][ny] == 1 || dist[nx][ny] != -1) {
                    continue;
                }
                dist[nx][ny] = d + 1;
                queue.offer(new int[]{nx, ny});
            }
        }
        return -1;
    }

    /** 双向 BFS：起点、终点各一个队列，每次扩展更小的一侧 */
    public int bidirectionalBfs(int[][] grid, int[] start, int[] end) {
        expanded = 0;
        if (start[0] == end[0] && start[1] == end[1]) {
            return 0;
        }
        int n = grid.length, m = grid[0].length;
        int[][] distA = new int[n][m];   //起点这边的距离表
        int[][] distB = new int[n][m];   //终点那边的距离表
        for (int[] row : distA) {
            Arrays.fill(row, -1);
        }
        for (int[] row : distB) {
            Arrays.fill(row, -1);
        }
        Queue<int[]> qa = new ArrayDeque<>();
        Queue<int[]> qb = new ArrayDeque<>();
        distA[start[0]][start[1]] = 0;
        distB[end[0]][end[1]] = 0;
        qa.offer(start);
        qb.offer(end);
        int best = INF;
        while (!qa.isEmpty() && !qb.isEmpty()) {
            int headA = distA[qa.peek()[0]][qa.peek()[1]];
            int headB = distB[qb.peek()[0]][qb.peek()[1]];
            if (best != INF && headA + headB >= best) {
                break;   //再往下走只会更长，可以收工了
            }
            if (qa.size() <= qb.size()) {
                best = Math.min(best, expandLevel(qa, grid, distA, distB));
            } else {
                best = Math.min(best, expandLevel(qb, grid, distB, distA));
            }
        }
        return best == INF ? -1 : best;
    }

    /** 把一侧整整一层的点扩完，返回这一层碰出来的候选最短路 */
    private int expandLevel(Queue<int[]> queue, int[][] grid, int[][] distThis, int[][] distOther) {
        int n = grid.length, m = grid[0].length;
        int size = queue.size();   //只处理当前这一层，别把新加进来的也捎上
        int meet = INF;
        for (int i = 0; i < size; i++) {
            int[] cur = queue.poll();
            expanded++;
            int d = distThis[cur[0]][cur[1]];
            for (int[] dir : DIRS) {
                int nx = cur[0] + dir[0], ny = cur[1] + dir[1];
                if (nx < 0 || nx >= n || ny < 0 || ny >= m) {
                    continue;
                }
                if (grid[nx][ny] == 1 || distThis[nx][ny] != -1) {
                    continue;
                }
                distThis[nx][ny] = d + 1;
                queue.offer(new int[]{nx, ny});
                if (distOther[nx][ny] != -1) {   //撞上对面的人了
                    meet = Math.min(meet, d + 1 + distOther[nx][ny]);
                }
            }
        }
        return meet;
    }

    /** A*：f = g + h，h 用曼哈顿距离 */
    public int aStar(int[][] grid, int[] start, int[] end) {
        expanded = 0;
        int n = grid.length, m = grid[0].length;
        int[][] g = new int[n][m];
        for (int[] row : g) {
            Arrays.fill(row, INF);
        }
        boolean[][] closed = new boolean[n][m];
        //按 f 从小到大排；f 相同就先走 g 大的(离终点更近)
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) ->
                a[0] != b[0] ? a[0] - b[0] : b[1] - a[1]);
        g[start[0]][start[1]] = 0;
        pq.offer(new int[]{heuristic(start[0], start[1], end), 0, start[0], start[1]});
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int d = cur[1], x = cur[2], y = cur[3];
            if (closed[x][y] || d > g[x][y]) {
                continue;   //堆里的旧条目，跳过
            }
            closed[x][y] = true;
            expanded++;
            if (x == end[0] && y == end[1]) {
                return d;
            }
            for (int[] dir : DIRS) {
                int nx = x + dir[0], ny = y + dir[1];
                if (nx < 0 || nx >= n || ny < 0 || ny >= m) {
                    continue;
                }
                if (grid[nx][ny] == 1 || closed[nx][ny]) {
                    continue;
                }
                int nd = d + 1;
                if (nd < g[nx][ny]) {
                    g[nx][ny] = nd;
                    pq.offer(new int[]{nd + heuristic(nx, ny, end), nd, nx, ny});
                }
            }
        }
        return -1;
    }

    /** 曼哈顿距离：横竖走多少步，永远不高估 */
    private int heuristic(int x, int y, int[] end) {
        return Math.abs(x - end[0]) + Math.abs(y - end[1]);
    }

    public static void main(String[] args) {
        int[][] grid = {
                {0, 1, 1, 0, 0, 0, 0, 1, 0},
                {0, 1, 0, 0, 0, 0, 0, 1, 1},
                {0, 1, 0, 1, 0, 0, 0, 0, 1},
                {0, 1, 0, 0, 0, 0, 0, 0, 1},
                {0, 1, 0, 0, 0, 0, 0, 0, 0},
                {0, 1, 0, 0, 0, 0, 0, 0, 0},
                {0, 0, 0, 0, 0, 1, 1, 0, 0}
        };
        int[] start = {0, 0};
        int[] end = {6, 8};
        MazeSearch solver = new MazeSearch();

        int d1 = solver.bfs(grid, start, end);
        int e1 = solver.getExpanded();
        int d2 = solver.bidirectionalBfs(grid, start, end);
        int e2 = solver.getExpanded();
        int d3 = solver.aStar(grid, start, end);
        int e3 = solver.getExpanded();

        System.out.println("迷宫 " + grid.length + " 行 × " + grid[0].length + " 列，起点 (0,0)，终点 (6,8)");
        System.out.println("单向 BFS ：步数 " + d1 + "，扩展 " + e1 + " 个节点");
        System.out.println("双向 BFS ：步数 " + d2 + "，扩展 " + e2 + " 个节点");
        System.out.println("A*      ：步数 " + d3 + "，扩展 " + e3 + " 个节点");
        System.out.println("三种算法步数一致：" + (d1 == d2 && d2 == d3));
    }
}
```

main 里三种搜索都跑一遍：

> 迷宫 7 行 × 9 列，起点 (0,0)，终点 (6,8)
> 单向 BFS ：步数 16，扩展 43 个节点
> 双向 BFS ：步数 16，扩展 24 个节点
> A*      ：步数 16，扩展 17 个节点
> 三种算法步数一致：true

三行步数都是 16，说明两种优化都没有改变答案；扩展次数 43 → 24 → 17，双向 BFS 靠"两头夹"省掉近一半，A* 靠 h 把搜索压成一条线。

### 结语

到这里，双向 BFS 和 A* 就讲完了。我们捋了单向 BFS 的指数爆炸、双向 BFS 的两个队列与相遇判定、b^d 到 2·b^(d/2) 的指数减半，还有 A* 的 f=g+h、可采纳性和优先队列的扩展顺序。

面试里遇到这类题，先问自己一句"图有权吗、有坐标吗"：无权状态空间就上双向 BFS，有靠谱距离就上 A*，两个都要就双向 A*。

代码加起来不算长，坑却分三种：双向的相遇判定、A* 的闭表、启发式会不会高估。我尽量一个个标了出来，要是有漏网的，欢迎补充。
