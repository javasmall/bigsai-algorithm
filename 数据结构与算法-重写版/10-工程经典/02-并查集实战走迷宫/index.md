# 数据结构与算法—并查集实战：拆墙生成一座迷宫

并查集在树那一章露过脸，大家拿它数朋友圈、判连通；这一篇让它干点体力活——去拆墙，造一座能走的迷宫。

迷宫和朋友圈其实是一回事：**每个格子一开始都是孤岛，拆掉一面墙，就是把两个格子并成一个集合**。等所有格子都进了同一个集合，迷宫自然就通了。

我们从零生成一座迷宫，再把它画到网页上；看完你会发现，这个只会数圈子的结构，用起来比想象中宽。

### 迷宫不是"砌"出来的，是"拆"出来的

先看一座 4×4 的迷宫最初长什么样：

![图1 初始 4x4：16 个独立集合](images/fig1.png)

16 个格子，每格四周都是墙，谁也不通谁。在并查集眼里，这就是 16 个集合，`parent[i] = i`，每个格子自己当根。内墙一共 24 面(竖墙 12 面、横墙 12 面)，一面没拆。

从零做一个能玩的迷宫，听起来困难重重，但拆开看就四步：

(1) 初始时每个格子是独立集合，所有墙都在；
(2) 随机选一个格子，再随机选它的一面墙；
(3) 墙对面的格子如果**不在同一个集合**，拆墙并 `union`；
(4) 重复，直到所有格子同属一个集合。

随机选格、选墙的过程就是这样：

![图2 随机选格 5，再选它右边的墙](images/fig2.png)

例如上图抽中了 5 号格，又抽中它右边那面墙，对面是 6 号格。先别急着抡锤子，查户口。根不一样会怎样？看这张图：

![图3 两边不同集合：拆墙 + union](images/fig3.png)

`find(5)=5`、`find(6)=6`，根不一样，说明这面墙是两块地盘之间唯一的口子。于是 `union(5,6)`：集合数从 16 变成 15，墙上开出一个通道。

那要是两边已经是一伙的呢？看这张图：

![图4 两边已连通：跳过这面墙](images/fig4.png)

图上 1、2、5、6 已经通过三面墙连成一棵树，`find(1)` 和 `find(2)` 返回同一个根。这时候再拆 1-2 这面墙，就多出第二条路，围出一个环。所以**根相同就跳过**，这面墙只能继续立着(墙忍不住吐槽："你俩本来就是一伙的，我白拆了！")。

核心就是一句话：**每拆一面墙，就把两个集合并成一个；拆到只剩一个集合，迷宫就通了**。

### 一维编号和二维坐标，别对错号

上面的 5、6 是格子编号。并查集的数组是一维的，而格子是二维摆的，中间得换一次号。

规则只有一条：`id = x * cols + y`，`x` 是行，`y` 是列，`cols` 是列数。具体怎么换，看这张图：

![图5 一维编号与二维坐标互换](images/fig5.png)

例如格子 `(1,2)`：`id = 1 * 4 + 2 = 6`。反过来，`x = id / cols`，`y = id % cols`，`6 / 4 = 1`，`6 % 4 = 2`，又回到 `(1,2)`。

为什么乘的是 `cols`，不是 `rows`？因为数组是按行铺开的：一行有 `cols` 个格子，跨过一行就要跳过 `cols` 个编号。4×4 时 rows 和 cols 都是 4，写错了也看不出来；一换成 8×12，立刻全错位。

旧版本在这里还留了个坑：判断邻居时把棋盘大小写死成了 14。换成 8×8，判断会太松，把越界的、甚至下一行的格子当成邻居；换成 16×16，又会太紧，右边几列永远没有右邻居。**尺寸必须走变量**，正确的写法是 `y + 1 < cols`、`x + 1 < rows`，两个方向各用各的。

### 为什么一定是连通、而且没有环

看到这里有人会想：不就是随机拆墙嘛，闭着眼睛拆，最后总能通吧？

当然不可以。如果见到墙就拆，通道会越拆越多，迷宫出现大量环路：明明一条路能到，偏偏绕出三四条，走起来像进了循环电梯。更糟的是，你可能拆了半天，还有两个角落根本没接上。

并查集版的两条保证，其实藏在两个细节里。

**连通**：每次成功的 `union` 都会让集合数减 1。16 个格子从 16 个集合开始，减到 1 个集合，正好需要 15 次成功合并，也就是拆 15 面墙。循环的终止条件就是"只剩一个集合"，所以生成结束时必定全连通。

顺带说一句，不少写法只盯着起点和终点同根，这两点通了就收工；可剩下某个角落可能还是孤岛。本文改成拆够 `rows * cols - 1` 面，再用 `isConnected()` 全量校验，才是真的全通。

**无环**：只有 `find(a) != find(b)` 才拆墙。把格子看成顶点、拆掉的墙看成边，每次加边都连接两个不同的连通块，这就永远围不出环。最终 16 个顶点、15 条边、连通，正好是一棵树。

连通块是怎么一块块并大的？看这张图：

![图6 连通块一步步合并](images/fig6.png)

上图换成 3×3 看得更清楚：拆 4 面墙剩 5 个集合，拆 6 面剩 3 个，拆 7 面剩 2 个。每拆一面，集合数正好减 1，同色的块一块块并大。

拆到最后，4×4 的迷宫长这样：

![图7 最终迷宫是一棵生成树](images/fig7.png)

4×4 的最终迷宫，16 个格子、15 条通道、9 面墙还立着。任意两个格子之间有且只有一条路，**连通且无环，就是一棵生成树**。这也是迷宫"走得进去、走得出来、还绕不出去"的根本原因。

你可能会问：这不就是 Kruskal 吗？没错，**把墙当成边、把格子当成点，随机拆墙就是 Kruskal 在网格图上跑了一遍**，只不过我们不按权值排序，而是把边洗牌。

### 代码：洗牌代替乱抽，每面墙只判一次

按上面"随机抽格子、随机抽墙"的写法，会碰到两个小麻烦：抽到边界要重抽，抽到同一集合的墙也要重抽，越到后面空转越多。

所以实现上换了个等价写法：**把所有候选墙洗牌，按顺序过一遍**。每面墙最多判一次，能拆就拆，拆够 `rows * cols - 1` 面就收工。效果一样随机，但不会反复抽同一面墙。

洗牌好比发牌：364 面墙当一副牌打乱，再一张张发，发到能拆的就拆。随机是不是就可以乱来？随机的是顺序，规矩一条没少。

并查集部分就是老两样：路径压缩 + 按大小合并。先补三句话：`parent[x]` 是 x 的上级，根指向自己；`find(x)` 顺上级找到根，并把沿途节点直接挂到根上(路径压缩)；`union(a,b)` 把小树的根接到大树的根下(按大小合并)。判连通就是看 `find(a)==find(b)`。

```java
public int find(int x) {
    if (parent[x] != x) {
        parent[x] = find(parent[x]);   //路径压缩：走过的路直接接到根上
    }
    return parent[x];
}

public boolean union(int a, int b) {
    int ra = find(a);
    int rb = find(b);
    if (ra == rb) {
        return false;              //已经是一伙的，合并不了
    }
    if (size[ra] < size[rb]) {     //小树挂大树，树高才压得住
        parent[ra] = rb;
        size[rb] += size[ra];
    } else {
        parent[rb] = ra;
        size[ra] += size[rb];
    }
    count--;
    return true;
}
```

生成部分的关键循环：

```java
Collections.shuffle(walls, new Random(seed));   //随机顺序，每面墙只判一次
for (int[] w : walls) {
    int a = w[0] * cols + w[1];    //二维坐标转一维编号
    int b = w[2] * cols + w[3];
    if (!uf.union(a, b)) {         //同一集合：拆了就成环，跳过
        skippedWalls++;
        continue;
    }
    removedWalls++;
    if (w[0] == w[2]) {
        openRight[w[0]][w[1]] = true;   //左右相邻，拆的是竖墙
    } else {
        openDown[w[0]][w[1]] = true;    //上下相邻，拆的是横墙
    }
    if (removedWalls == rows * cols - 1) {
        break;                     //n 个格子连成一棵树，只要 n-1 面墙
    }
}
```

这里**需要注意**：拆墙和 `union` 必须同时做。只改并查集不记录墙，下一屏画面还是原样；只拆墙不 `union`，后面就会重复拆出环。两个数组 `openRight`、`openDown` 就是给渲染层看的"墙还在不在"。

完整代码，需要的自取：

```java
import java.util.*;

/**
 * @author bigsai
 */
class UnionFind {
    private final int[] parent;   //parent[i]：i 的上级，根指向自己
    private final int[] size;     //size[i]：只有根上的值有意义
    private int count;            //当前还剩几个集合

    public UnionFind(int n) {
        parent = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;    //初始化：各自为王
            size[i] = 1;
        }
        count = n;
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);   //路径压缩：走过的路直接接到根上
        }
        return parent[x];
    }

    public boolean union(int a, int b) {
        int ra = find(a);
        int rb = find(b);
        if (ra == rb) {
            return false;              //已经是一伙的，合并不了
        }
        if (size[ra] < size[rb]) {     //小树挂大树，树高才压得住
            parent[ra] = rb;
            size[rb] += size[ra];
        } else {
            parent[rb] = ra;
            size[ra] += size[rb];
        }
        count--;
        return true;
    }

    public boolean connected(int a, int b) {
        return find(a) == find(b);
    }

    public int count() {
        return count;
    }
}

/**
 * 并查集版迷宫生成器：格子是顶点，墙是待选的边，拆墙就是 union。
 */
class MazeGenerator {
    private final int rows;
    private final int cols;
    private final boolean[][] openRight;   //openRight[x][y]：(x,y) 与右边打通
    private final boolean[][] openDown;    //openDown[x][y]：(x,y) 与下边打通
    private final UnionFind uf;
    private int removedWalls;              //已经拆掉几面墙
    private int skippedWalls;              //因为两端已连通而跳过的墙

    public MazeGenerator(int rows, int cols) {
        this.rows = rows;
        this.cols = cols;
        this.openRight = new boolean[rows][cols];
        this.openDown = new boolean[rows][cols];
        this.uf = new UnionFind(rows * cols);
    }

    /** 把所有内墙洗牌，按随机顺序拆；两端不同集合才拆，拆够 n-1 面就收工 */
    public void generate(long seed) {
        List<int[]> walls = new ArrayList<>();
        for (int x = 0; x < rows; x++) {
            for (int y = 0; y < cols; y++) {
                if (y + 1 < cols) {
                    walls.add(new int[]{x, y, x, y + 1});   //右边的墙
                }
                if (x + 1 < rows) {
                    walls.add(new int[]{x, y, x + 1, y});   //下面的墙
                }
            }
        }
        Collections.shuffle(walls, new Random(seed));   //随机顺序，每面墙只判一次

        for (int[] w : walls) {
            int a = w[0] * cols + w[1];    //二维坐标转一维编号
            int b = w[2] * cols + w[3];
            if (!uf.union(a, b)) {         //同一集合：拆了就成环，跳过
                skippedWalls++;
                continue;
            }
            removedWalls++;
            if (w[0] == w[2]) {
                openRight[w[0]][w[1]] = true;   //左右相邻，拆的是竖墙
            } else {
                openDown[w[0]][w[1]] = true;    //上下相邻，拆的是横墙
            }
            if (removedWalls == rows * cols - 1) {
                break;                     //n 个格子连成一棵树，只要 n-1 面墙
            }
        }
    }

    /** 校验：所有格子是否同属一个集合 */
    public boolean isConnected() {
        int root = uf.find(0);
        for (int x = 0; x < rows; x++) {
            for (int y = 0; y < cols; y++) {
                if (uf.find(x * cols + y) != root) {
                    return false;
                }
            }
        }
        return true;
    }

    /** 相邻两格之间有没有路，直接查墙，不用查并查集 */
    public boolean canGo(int x1, int y1, int x2, int y2) {
        if (x1 == x2 && Math.abs(y1 - y2) == 1) {
            return openRight[x1][Math.min(y1, y2)];
        }
        if (y1 == y2 && Math.abs(x1 - x2) == 1) {
            return openDown[Math.min(x1, x2)][y1];
        }
        return false;
    }

    public int totalWalls() {
        return rows * (cols - 1) + cols * (rows - 1);
    }

    public int removedWalls() {
        return removedWalls;
    }

    public int skippedWalls() {
        return skippedWalls;
    }

    /** 用字符画把迷宫打印出来 */
    public String render() {
        StringBuilder sb = new StringBuilder();
        for (int x = 0; x < rows; x++) {
            for (int y = 0; y < cols; y++) {
                sb.append('+');
                sb.append(x > 0 && openDown[x - 1][y] ? "  " : "--");
            }
            sb.append("+\n");
            for (int y = 0; y < cols; y++) {
                sb.append(y > 0 && openRight[x][y - 1] ? ' ' : '|');
                sb.append("  ");
            }
            sb.append("|\n");
        }
        for (int y = 0; y < cols; y++) {
            sb.append("+--");
        }
        sb.append('+');
        return sb.toString();
    }
}

public class MazeDemo {
    public static void main(String[] args) {
        MazeGenerator maze = new MazeGenerator(14, 14);
        maze.generate(2024);
        System.out.println("14x14 格子数: " + 14 * 14);
        System.out.println("候选内墙: " + maze.totalWalls() + " 面");
        System.out.println("拆掉墙数: " + maze.removedWalls() + " 面, 跳过(会成环): "
                + maze.skippedWalls() + " 面, 未拆: " + (maze.totalWalls() - maze.removedWalls()) + " 面");
        System.out.println("isConnected(): " + maze.isConnected());
        System.out.println("打通的墙数 = 格子数 - 1? " + (maze.removedWalls() == 14 * 14 - 1));

        MazeGenerator small = new MazeGenerator(8, 8);
        small.generate(7);
        System.out.println("\n8x8 迷宫预览(拆 " + small.removedWalls() + " 面墙):");
        System.out.println(small.render());
        System.out.println("8x8 isConnected(): " + small.isConnected());
        System.out.println("(0,0) 向下可走: " + small.canGo(0, 0, 1, 0)
                + ", (0,0) 向右可走: " + small.canGo(0, 0, 0, 1));
    }
}
```

写个类测试一下看看：

> 14x14 格子数: 196
> 候选内墙: 364 面
> 拆掉墙数: 195 面, 跳过(会成环): 96 面, 未拆: 169 面
> isConnected(): true
> 打通的墙数 = 格子数 - 1? true
>
> 8x8 迷宫预览(拆 63 面墙):
> +--+--+--+--+--+--+--+--+
> |  |     |     |        |
> +  +--+  +--+  +--+  +--+
> |     |  |  |     |     |
> +  +--+  +  +  +  +  +--+
> |           |  |  |  |  |
> +--+--+  +  +--+  +  +  +
> |        |     |        |
> +  +--+  +  +--+  +--+  +
> |     |  |           |  |
> +  +--+--+  +--+  +--+  +
> |  |     |  |        |  |
> +  +  +  +  +--+--+--+--+
> |  |  |                 |
> +--+  +--+  +  +  +  +  +
> |     |     |  |  |  |  |
> +--+--+--+--+--+--+--+--+
> 8x8 isConnected(): true
> (0,0) 向下可走: true, (0,0) 向右可走: false

输出对得上：14×14 一共 196 个格子，候选内墙 364 面，最后拆了 195 面，正好是 `196 - 1`；`isConnected()` 为 true。中间跳过了 96 面"拆了会成环"的墙，说明判环这一步真的在干活。未拆的 169 面 = 判环跳过的 96 面 + 收工后没轮到的 73 面，树已经成了，再拆只会成环。

### 从控制台到网页：只差一层 canvas

代码里已经存好了 `openRight` 和 `openDown`，渲染到网页就一句话：**遍历每个格子，墙还在就画一条线，拆掉的不画**。用 canvas 的 `moveTo`、`lineTo` 按格子坐标描一遍，再把方块画在格子 `(x,y)` 的中心就行，前端代码不用贴一大段。

canvas 上的线没有属性，只有坐标，这和习惯的面向对象思维不太一样(画布可不管你在内存里存了几个对象)。所以墙的状态一定要单独存，画的时候现算。

方块移动时，判断"能不能往右走"不是去查并查集，而是查 `openRight[x][y]` 这面墙还在不在。这一点很重要，也是一个容易误解的地方。

有人会在这里补一句"并查集不能压缩路径"，理由是移动时要判断两个格子是否**直接相连**，而不是绕一圈相连。听起来有道理，其实把两件事混了：**相邻格能不能走，是"这面墙拆没拆"的问题，查墙数组就行；并查集管的是"远不远"，不是"挨不挨"**。既然移动不依赖并查集，路径压缩当然可以放心用。

想加关卡也简单：把 `rows`、`cols` 换成 8×8、14×14，重新生成即可。尺寸全部走变量，再也不会出现"换个棋盘就穿墙"的事。

### 并查集 vs BFS：谁该干哪件事

那为什么不用 BFS 生成迷宫？BFS 当然也能生成，随机挖洞、随机游走都是成熟做法，还能顺便给出最短路径。两者的分工，看这张图：

![图8 并查集与 BFS 的分工对比](images/fig8.png)

差别在"问题是什么"。并查集擅长的是**边一条条加进来、连通性被反复询问**：每次 `union` 和 `find` 近乎 O(1)，生成 196 个格子总共 O(E·α(V))，E 是内墙数。BFS 擅长的是**从一个点出发、按层扩散找最短路**，单次 O(V+E)；如果每拆一面墙都重新 BFS 判连通，195 面墙就是 195 次重复劳动。

所以别拿并查集去替代 BFS：**并查集回答"通不通"，BFS 回答"怎么走最近"**。生成迷宫用前者，走迷宫求最短路线，还得后者出马。

### 结语

到这里，并查集生成迷宫就讲完了。四步拆墙法、`id = x * cols + y` 的编号转换、为什么结果一定是一棵生成树，最后落到能跑的 Java 代码和 canvas 渲染上。面试里遇到"手写一个随机迷宫"，你可以先问一句"能用并查集吗"，然后淡定开写。

这次重写也顺手修了旧版本三处问题：把写死的棋盘大小换成 `rows`/`cols`，把"不能路径压缩"的注释改成了"移动查墙、压缩照用"，还有两处错别字。代码能跑，图能对上，才算真的讲清楚。

迷宫还能往上加东西：权重不同的墙、房间、死胡同，甚至用 BFS 验证最短路径；这些先不展开，等你要做一个小游戏时再回来改 `generate` 就行。
