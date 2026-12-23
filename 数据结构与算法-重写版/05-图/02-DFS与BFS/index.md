# 数据结构与算法—DFS与BFS(一条路走到黑，还是一层层扩散？)

你有没有发现，图的遍历写不出来，卡住你的往往不是递归？

树我们爬过了，前中后序递归写起来行云流水。可一到图，很多人就卡壳：同样是递归，怎么就跑不出来了？(别怀疑，八成是忘了标记 visited)

图的痛点就在**环**。树从根往下走，永远不会绕回来；图里 1 能到 3，3 能到 7，7 又能拐回 1。你不做记号，程序就沿着圈一直转，转到栈溢出给你看。

所以图遍历的第一件大事，不是先写递归，而是先想清楚：**这个点，我来过没有？**

### 先把图装进内存

图有两种常见存法：邻接矩阵和邻接表。矩阵开一个 V×V 的二维数组，查边快，但点一多就是大片空白；邻接表只记真正存在的边，**点很多、边很少时更省地方**。这篇我们用邻接表。

建图很容易，一条无向边要在两边各记一次：

```java
public static List<Integer>[] buildGraph(int n, int[][] edges) {
    List<Integer>[] graph = new ArrayList[n];
    for (int i = 0; i < n; i++) {
        graph[i] = new ArrayList<>();
    }
    for (int[] e : edges) {
        graph[e[0]].add(e[1]);
        graph[e[1]].add(e[0]);   //无向图，两边都要记
    }
    return graph;
}
```

我们拿 7 个点的图做例子，边是 1-2、1-3、1-4、2-5、2-6、3-7、4-7：

![图1 7 个顶点的无向图](images/fig1.png)

注意 1-3-7-4-1 围成了一个圈，这就是树里没有、图里到处都是的东西。**环，是图遍历所有麻烦的源头**。

### 为什么一定要 visited？

树遍历也没见谁标 visited，图为什么非得标？

因为树是"单向向下"的，每个节点只有一个爹，走到叶子自然停。图不一样，1 访问完去 3，3 去 7，7 又能回到 1。没有记号，1 又被当成新点访问一遍，然后 3、7、1……**死循环**。

所以做法很土也很管用：每访问一个点，先盖章 `visited[v] = true`。章一盖，下次再遇到它就直接跳过。这个数组就是图遍历的**通行证**，DFS 和 BFS 都离不开。

盖章的时机也有讲究。DFS 进门就盖；BFS 要**入队就盖**，不能等出队才盖，否则同一个点会被好几个邻居重复塞进队列(后面细说)。

### DFS：一条路走到黑

> 深度优先搜索(DFS，Depth First Search)从起点出发，沿着一条路一直走，直到走不动，再退回上一个岔路口换条路。

简单的说，DFS 就是**能往前就绝不回头，回不了头才退**。它就像一条跑得很快的疯狗，见路就钻，钻到死胡同才夹着尾巴原路返回(话糙理不糙)。

规则只有三条：

(1) 访问当前点，标记 visited；
(2) 按顺序找一个**没访问过的邻居**，一头扎进去；
(3) 邻居全访问过了，就 return，**退回上一层**继续找。

从 1 出发走一遍，访问顺序是 1→2→5→6→3→7→4：

![图2 DFS 访问顺序与回溯](images/fig2.png)

对着图捋一遍：从 1 钻进 2，再钻 5；5 没路了，虚线退回 2；2 还有 6，访问 6；6 也没路，退回 2、再退回 1；换 3，3 去 7，7 去 4；4 的邻居 1 已经访问过，退回 7、3、1，结束。

红线是一路向前的脚印，虚线就是**回溯**。DFS 的"深度"两个字，说的就是它先把一条分支榨干，再考虑别的。

递归写出来短得可爱：

```java
public static void dfsRecursive(List<Integer>[] graph, int v, boolean[] visited, List<Integer> order) {
    visited[v] = true;          //一进门就盖章
    order.add(v);
    for (int next : graph[v]) {
        if (!visited[next]) {
            dfsRecursive(graph, next, visited, order);
        }
    }
}
```

那递归是怎么"记住"该退回哪里？

靠的是**系统调用栈**。每进一层递归就压一个栈帧，里面存着当前点、循环走到哪了。走到 5 的时候，栈里正好三层：

![图3 DFS 递归调用栈](images/fig3.png)

栈底是 `dfs(1)`，正停在"下一个邻居该看 3"的位置；中间是 `dfs(2)`，等着看 6；栈顶是 `dfs(5)`，邻居 2 已访问，没得走，只能 return。5 的栈帧一弹，控制权回到 2，接着看 6。**所谓回溯，就是弹栈**。

递归好写，可图一深就会爆栈。面试官让你"不用递归写个 DFS"，考的就是这手：**自己拿一个栈，模拟系统调用栈**。

```java
public static List<Integer> dfsIterative(List<Integer>[] graph, int start) {
    List<Integer> order = new ArrayList<>();
    boolean[] visited = new boolean[graph.length];
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int v = stack.pop();
        if (visited[v]) {
            continue;           //可能被压了多次，第二次弹出直接跳过
        }
        visited[v] = true;
        order.add(v);
        List<Integer> neighbors = graph[v];
        for (int i = neighbors.size() - 1; i >= 0; i--) {
            int next = neighbors.get(i);
            if (!visited[next]) {
                stack.push(next);   //倒着压，弹出时才是正序
            }
        }
    }
    return order;
}
```

这里**需要注意**两点：栈是后进先出，想让 2 先于 3、4 出栈，就得**倒着把邻居压进去**；标记放在出栈时做，同一个点可能被压好几次，所以弹出后要先看一眼 visited。

### BFS：排队讲秩序，一层层扩散

> 广度优先搜索(BFS，Breadth First Search)从起点出发，先访问所有距离为 1 的点，再访问距离为 2 的点，像水波一样逐层扩散。

DFS 是一条路走到黑，BFS 则好比往水里扔石子，**一圈一圈荡开**。它靠队列实现：起点入队；每次取队头，把它所有没访问过的邻居排队尾；队列空了就结束。

这里必须纠正一个流传很广的说法。有些资料写"朴素的BFS通过控制一个队列，后进先出，进行层序遍历"，**这句话是错的**。BFS 是**先进先出(FIFO)**，后进先出(LIFO)的是 DFS 的栈。一字之差，整个算法的行为就反了(这种硬伤，看到就得划掉)。

还是从 1 出发，看队列怎么推进：

![图4 BFS 队列的三个关键状态](images/fig4.png)

第一步，1 出队，邻居 2、3、4 依次入队；第二步，2 出队，5、6 入队，排在 3、4 后面；第三步，3 出队，7 入队，排在 5、6 后面。**先来的先出去，后来的老老实实排队尾**，这就是层序。

队列里的 BFS 自己都忍不住说："我排队讲秩序，一层层来！"

代码就是一个标准队列循环：

```java
public static List<Integer> bfs(List<Integer>[] graph, int start) {
    List<Integer> order = new ArrayList<>();
    boolean[] visited = new boolean[graph.length];
    Queue<Integer> queue = new ArrayDeque<>();
    queue.add(start);
    visited[start] = true;      //入队就盖章，别等出队
    while (!queue.isEmpty()) {
        int v = queue.poll();   //队头出队
        order.add(v);
        for (int next : graph[v]) {
            if (!visited[next]) {
                visited[next] = true;
                queue.add(next);    //没访问过的邻居排队尾
            }
        }
    }
    return order;
}
```

visited 非要入队就标吗，等出队再标行不行？

设想 1 的邻居是 2 和 3，2、3 都和 4 相连。若出队才标，2 出队时把 4 入队，3 出队时 4 还没被访问，又被入队一次。**同一个点进队两次，输出就重复了**。入队即标记，才能保证每个点只进一次队列。

BFS 最值钱的地方，是它**天然按层走**。把图按层重新摆一下，层号就是无权图的最短步数：

![图5 BFS 分层扩散](images/fig5.png)

第 0 层是起点 1；第 1 层是 2、3、4；第 2 层是 5、6、7。队列保证第 k 层全部处理完，才轮到第 k+1 层，所以**第一次踩到某个点，用的步数一定最少**。这不是巧合，是队列顺序给的保证。

当然，这套"第一次到达即最短"只对**无权图**成立。边上一旦带了权值，先到的不一定总代价最小，得把普通队列换成优先队列，那就是 Dijkstra 的活了。

只要求步数，把 visited 换成距离数组就行：

```java
public static int[] bfsDistance(List<Integer>[] graph, int start) {
    int[] dist = new int[graph.length];
    Arrays.fill(dist, -1);      //-1 表示还没走到
    Queue<Integer> queue = new ArrayDeque<>();
    queue.add(start);
    dist[start] = 0;
    while (!queue.isEmpty()) {
        int v = queue.poll();
        for (int next : graph[v]) {
            if (dist[next] == -1) {
                dist[next] = dist[v] + 1;   //往外扩一层，步数加一
                queue.add(next);
            }
        }
    }
    return dist;
}
```

### 复杂度：邻接表 O(V+E)，矩阵 O(V²)

DFS 和 BFS 的复杂度一模一样，区别只在存图方式。

**邻接表**：BFS 每个点最多入队一次，DFS 递归每个点访问一次；每条边被看两次(无向图两边各存一份)，所以是 **O(V+E)**。100 万个点、100 万条边，也就是百万级别，跑起来很快。

**邻接矩阵**：每个点都要把长度为 V 的一整行扫一遍，看看谁跟它相连，总共 **O(V²)**。点少边多时它简单直接；点一多，V² 就膨胀得厉害。

空间上，visited 和 BFS 队列都是 O(V)；递归 DFS 的调用栈最坏 O(V)。**显式栈版本要特别注意**：上面的写法在出栈时才标记 visited，同一个点可能被压多次，栈里最坏能堆到 O(E) 项；改成入栈即标记才能压到 O(V)。图很深时，递归 DFS 会爆栈，换成 BFS 或入栈即标记的显式栈更稳。

### 连通分量：每个没访问过的点，都开一局

上面的图是连通的，一次 DFS 就能覆盖全部。可现实里的图经常是"几坨"：朋友圈有好几个圈子，地图上有好几座孤岛。

只从 1 出发，其他坨根本不会被访问到。办法很朴素：**外层 for 扫一遍所有点，遇到没访问过的，就发起一次新的 DFS，分量数加一**。

![图6 三次遍历覆盖三个连通分量](images/fig6.png)

8 个点分成三坨：第一次从 1 出发访问 1、2、3；第二次从 4 出发访问 4、5、6；第三次从 7 出发访问 7、8。**一次遍历啃下一整块，有几块就发起几次**，这就是连通分量计数。

```java
public static int countComponents(List<Integer>[] graph) {
    boolean[] visited = new boolean[graph.length];
    int count = 0;
    for (int i = 0; i < graph.length; i++) {
        if (!visited[i]) {
            count++;
            dfsRecursive(graph, i, visited, new ArrayList<>());
        }
    }
    return count;
}
```

把里面的 DFS 换成 BFS 也完全成立。求连通块、判断图连不连、朋友圈数圈子，都是这一个套路。

### 小试牛刀：岛屿数量

网格图是最常见的"图"，每个格子是一个点，上下左右相邻就连一条边。力扣 200 题"岛屿数量"就是数连通分量：**'1' 是陆地，'0' 是水，四连通算一座岛**。

> 1 1 0 0 0
> 1 1 0 0 0
> 0 0 1 0 0
> 0 0 0 1 1

扫到第一块陆地的左上角，就发起一次 DFS，把整座岛"沉"成水；继续扫，扫到新陆地就再开一局。岛的数量就是发起 DFS 的次数。

```java
public static int numIslands(char[][] grid) {
    if (grid == null || grid.length == 0) {
        return 0;
    }
    int count = 0;
    for (int r = 0; r < grid.length; r++) {
        for (int c = 0; c < grid[0].length; c++) {
            if (grid[r][c] == '1') {
                count++;
                sink(grid, r, c);   //把这座岛整个沉掉
            }
        }
    }
    return count;
}

private static void sink(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') {
        return;                 //越界或者是水，掉头
    }
    grid[r][c] = '0';           //标记访问：陆地变水
    sink(grid, r - 1, c);
    sink(grid, r + 1, c);
    sink(grid, r, c - 1);
    sink(grid, r, c + 1);
}
```

这里直接用原网格标记，省掉一个 visited 数组，**访问过的陆地变成 '0'，天然不会被重复数**。网格有 V 个格子、每个格子最多 4 条边，复杂度还是 O(V)=O(行×列)。

**需要注意**：全是陆地的大网格，递归深度能到 V，Java 可能栈溢出。线上处理大图时，把 `sink` 改成 BFS 队列版本更保险。

### DFS 还是 BFS？

两个都能遍历全图，复杂度也一样，那到底选谁？看你要什么：

![图7 DFS 与 BFS 选型对比](images/fig7.png)

**要所有路径、要回溯、要枚举组合，用 DFS**。它一条路走到底，天然适合"选了再撤销"的套路：全排列、八皇后、迷宫找所有走法，都是 DFS 的主场。

**要最短步数、要一层层处理，用 BFS**。无权图最短路、层序遍历、单词接龙最少变换次数，BFS 第一次到达就是最优。用 DFS 找最短路，得把所有路都走一遍再比长短，白白多干很多活。

面试里还有个常见追问：图很深怎么办？递归 DFS 会爆栈，答"改显式栈，或者直接 BFS"就行。**工具没有高低，关键看问题要什么**。

### 完整代码与真实输出

把建图、两种 DFS、BFS、最短步数、连通分量、岛屿数量串成一个类，代码在下面：

```java
import java.util.*;

/**
 * @author bigsai
 */
public class GraphTraversal {

    /** 邻接表建图：n 个顶点，edges 每行是一条无向边(顶点编号从 0 开始) */
    public static List<Integer>[] buildGraph(int n, int[][] edges) {
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }
        for (int[] e : edges) {
            graph[e[0]].add(e[1]);
            graph[e[1]].add(e[0]);   //无向图，两边都要记
        }
        return graph;
    }

    /** DFS 递归版：一条路走到黑，走不动就 return 回退 */
    public static void dfsRecursive(List<Integer>[] graph, int v, boolean[] visited, List<Integer> order) {
        visited[v] = true;          //一进门就盖章
        order.add(v);
        for (int next : graph[v]) {
            if (!visited[next]) {
                dfsRecursive(graph, next, visited, order);
            }
        }
    }

    /** DFS 显式栈版：用栈模拟系统调用栈 */
    public static List<Integer> dfsIterative(List<Integer>[] graph, int start) {
        List<Integer> order = new ArrayList<>();
        boolean[] visited = new boolean[graph.length];
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int v = stack.pop();
            if (visited[v]) {
                continue;           //可能被压了多次，第二次弹出直接跳过
            }
            visited[v] = true;
            order.add(v);
            List<Integer> neighbors = graph[v];
            for (int i = neighbors.size() - 1; i >= 0; i--) {
                int next = neighbors.get(i);
                if (!visited[next]) {
                    stack.push(next);   //倒着压，弹出时才是正序
                }
            }
        }
        return order;
    }

    /** BFS：队列先进先出，一层一层扩散 */
    public static List<Integer> bfs(List<Integer>[] graph, int start) {
        List<Integer> order = new ArrayList<>();
        boolean[] visited = new boolean[graph.length];
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(start);
        visited[start] = true;      //入队就盖章，别等出队
        while (!queue.isEmpty()) {
            int v = queue.poll();   //队头出队
            order.add(v);
            for (int next : graph[v]) {
                if (!visited[next]) {
                    visited[next] = true;
                    queue.add(next);    //没访问过的邻居排队尾
                }
            }
        }
        return order;
    }

    /** 无权图最短步数：BFS 的层号就是距离 */
    public static int[] bfsDistance(List<Integer>[] graph, int start) {
        int[] dist = new int[graph.length];
        Arrays.fill(dist, -1);      //-1 表示还没走到
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(start);
        dist[start] = 0;
        while (!queue.isEmpty()) {
            int v = queue.poll();
            for (int next : graph[v]) {
                if (dist[next] == -1) {
                    dist[next] = dist[v] + 1;   //往外扩一层，步数加一
                    queue.add(next);
                }
            }
        }
        return dist;
    }

    /** 连通分量：每个没访问过的点，都发起一次新的遍历 */
    public static int countComponents(List<Integer>[] graph) {
        boolean[] visited = new boolean[graph.length];
        int count = 0;
        for (int i = 0; i < graph.length; i++) {
            if (!visited[i]) {
                count++;
                dfsRecursive(graph, i, visited, new ArrayList<>());
            }
        }
        return count;
    }

    /** 岛屿数量：网格图上的 DFS，把走过的陆地沉成水 */
    public static int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) {
            return 0;
        }
        int count = 0;
        for (int r = 0; r < grid.length; r++) {
            for (int c = 0; c < grid[0].length; c++) {
                if (grid[r][c] == '1') {
                    count++;
                    sink(grid, r, c);   //把这座岛整个沉掉
                }
            }
        }
        return count;
    }

    private static void sink(char[][] grid, int r, int c) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') {
            return;                 //越界或者是水，掉头
        }
        grid[r][c] = '0';           //标记访问：陆地变水
        sink(grid, r - 1, c);
        sink(grid, r + 1, c);
        sink(grid, r, c - 1);
        sink(grid, r, c + 1);
    }

    private static List<Integer> labels(List<Integer> zeroBased) {
        List<Integer> res = new ArrayList<>();
        for (int v : zeroBased) {
            res.add(v + 1);         //代码从 0 开始，输出按图上的 1~7 显示
        }
        return res;
    }

    public static void main(String[] args) {
        //图1：7 个点，含一个环 1-3-7-4-1
        int[][] edges = {{0, 1}, {0, 2}, {0, 3}, {1, 4}, {1, 5}, {2, 6}, {3, 6}};
        List<Integer>[] graph = buildGraph(7, edges);
        System.out.println("顶点1的邻居: " + labels(graph[0]));

        boolean[] visited = new boolean[7];
        List<Integer> dfsOrder = new ArrayList<>();
        dfsRecursive(graph, 0, visited, dfsOrder);
        System.out.println("DFS递归:   " + labels(dfsOrder));
        System.out.println("DFS显式栈: " + labels(dfsIterative(graph, 0)));
        System.out.println("BFS:       " + labels(bfs(graph, 0)));

        int[] dist = bfsDistance(graph, 0);
        System.out.println("BFS层号(从1出发): " + Arrays.toString(dist));

        //图2：8 个点、3 个连通分量
        int[][] edges2 = {{0, 1}, {1, 2}, {3, 4}, {4, 5}, {6, 7}};
        List<Integer>[] graph2 = buildGraph(8, edges2);
        System.out.println("连通分量数: " + countComponents(graph2));

        char[][] grid = {
                {'1', '1', '0', '0', '0'},
                {'1', '1', '0', '0', '0'},
                {'0', '0', '1', '0', '0'},
                {'0', '0', '0', '1', '1'}
        };
        System.out.println("岛屿数量: " + numIslands(grid));
    }
}
```

main 跑完，输出是这样的：

> 顶点1的邻居: [2, 3, 4]
> DFS递归:   [1, 2, 5, 6, 3, 7, 4]
> DFS显式栈: [1, 2, 5, 6, 3, 7, 4]
> BFS:       [1, 2, 3, 4, 5, 6, 7]
> BFS层号(从1出发): [0, 1, 1, 1, 2, 2, 2]
> 连通分量数: 3
> 岛屿数量: 3

输出和图上完全对得上：DFS 一头扎到 5、6 才回头，BFS 严格按 1、2、3、4、5、6、7 的层序走；层号数组里 5、6、7 都是 2 步，因为从 1 出发要经过中间一层。三个分量、三座岛，数得明明白白。

### 结语

到这里，DFS 和 BFS 就讲完了。我们捋了图为什么必须标 visited、DFS 的递归与显式栈、BFS 的队列与分层、O(V+E) 和 O(V²) 的差别，还有连通分量和岛屿数量这两个高频应用。

**DFS 靠栈一条路走到黑，BFS 靠队列一层层扩散**，这句可以带出考场。可要是每条边都带上了代价，最早到达的那条路还一定最短吗？这个问题先留在这儿，等图有了权，我们再算。
