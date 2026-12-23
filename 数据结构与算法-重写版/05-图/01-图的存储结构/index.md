# 数据结构与算法—图的存储结构(邻接矩阵、邻接表、十字链表、邻接多重表)

存图这件事，说白了就一句话：**顶点放哪，边放哪**。

树好存，是因为它有天然的父子关系：每个节点认一个爹，指针顺着往下挂就行。图不一样，**随便拎出两个顶点都可能连着边**，谁也不是谁的父亲，存树那套父子指针根本套不上。

所以很多人学图，算法还没开始就卡住了：一张图摆在面前，到底拿什么装它？通过本文，我们把邻接矩阵、邻接表、十字链表、邻接多重表、边集数组这五种存法捋一遍，保证你能轻松搞定图的存储，以后拿到图一眼挑出顺手的那个。

### 先把几个词捋清楚

图不复杂：**一堆顶点，加上连接它们的边**，记作 G=(V,E)。

- **有向图**：边带箭头，叫弧，`<A,B>` 只能从 A 到 B；**无向图**：边不带箭头，`(A,B)` 两头都能走。
- **权**：边上附带的数，距离、票价都行。带权的图叫**网**。
- **度**：一个顶点连了几条边。有向图分**入度**和**出度**，度 = 入 + 出。
- **路径**：从 A 走到 E 经过的顶点序列；首尾相同叫回路。
- **连通**：无向图里任意两点都能走通；有向图里任意两点互相可达，叫**强连通**。

还有个便宜的结论：无向图所有顶点的度加起来等于 2E，每条边被两头各数一次；有向图的入度总和等于出度总和，都等于 E。等会儿代码跑完，我们就拿它验账。

先看今天的主角：

![图1 有向带权图](images/fig1.png)

上图 5 个顶点、8 条弧。A 有两条出边，C 有三条入边，这两个数后面每种存法都得能查出来。

### 邻接矩阵：一张 V×V 的大表

最直白的存法：开一个 V 行 V 列的二维数组，行是起点，列是终点。`matrix[i][j]` 填 i 到 j 的权值，没边填 ∞，自己到自己填 0。

先看这张表：

![图2 邻接矩阵](images/fig2.png)

对着图看：A 行 B 列是 10，就是 A→B 的权；A 行 D 列是 ∞，说明 A 到 D 没有直达的弧。

- 查边：`matrix[i][j]` 一次下标，**O(1)**，这是矩阵最大的底气。
- 遍历邻居：扫一行，O(V)。
- 空间：不管几条边，都占 V² 个格子，**O(V²)**。

没边为什么非填 ∞，填 0 不是更省事？因为权值本身可能就是 0(免费换乘也是 0 元)，用 0 表示“没边”，就和“权为 0 的边”撞车了。∞ 是个态度明确的“此路不通”。

无向图的矩阵沿对角线对称，`matrix[i][j]` 和 `matrix[j][i]` 永远相等，存一半就够。

矩阵的坑在 ∞ 的取值：代码里常拿 `Integer.MAX_VALUE` 当 ∞，做最短路松弛时 `MAX + 10` 直接溢出成负数(稍不留神就栽在这)。要么先判 ∞，要么换个更大的 long。

### 邻接表：每个顶点挂一串邻居

矩阵的问题是格子按 V² 长，可大部分格子是 ∞。现实里的图大多稀疏，5 个点 8 条边，25 个格子里只有 8 个有用。

邻接表的思路很朴素：**给每个顶点发一根链子，链上只挂它真正指出去的边**。数组 heads[V] 存每根链的头，链上的节点记三样：邻接到谁、权值多少、下一条在哪。

这就像手机通讯录：矩阵是全年级花名册，人手一页，谁跟谁熟都得填；邻接表是你自己的通讯录，只存真正会打电话的人(省纸，但想反查谁存了自己就麻烦了)。

具体长这样：

![图3 邻接表](images/fig3.png)

- 空间：V 个头 + E 个边节点，**O(V+E)**，边少就真的省。
- 遍历邻居：顺着链走，O(出度)，比扫一行 V 快。
- 查边 i→j：得在 i 的链上找，**O(出度)**，不如矩阵的 O(1)。

插边用**头插法**，新节点直接怼到链头，O(1) 完事。代价是链上顺序和输入顺序相反：A 先连 B 后连 C，链上却是 C 在前。

坑也在这：**有向图的邻接表，出边是亲儿子，入边是别人家的孩子**。想找“谁指向 C”，得把 5 根链全翻一遍，O(V+E)。在反图上搜索、反复查入边这类活儿，邻接表就有点别扭了。

### 十字链表：出边入边，两本账一起记

邻接表找入边慢，那就再建一个逆邻接表专门存入边？可以是可以，但一条弧存两份，改一处还得改两处。

no no no，有更省的办法。**一条弧只存一个节点，让它同时挂在两根链上**：一根按弧尾串出边，一根按弧头串入边。这就是**十字链表**。

这就像一个人记了两本账：一本记“我借给谁”，一本记“谁借了我”，同一笔钱只写一次，两本账里都能翻到。

弧节点五个域：`tailvex` 和 `headvex` 是起点终点，`weight` 是权值，`tlink` 指向**同弧尾**的下一条弧，`hlink` 指向**同弧头**的下一条弧。顶点节点两个指针：`firstOut` 指第一条出弧，`firstIn` 指第一条入弧。

记法很简单：**h 记 head，t 记 tail，看字母就知道串的是哪一头**。

结构长这样：

![图4 十字链表](images/fig4.png)

对着图走一遍 B：firstOut 指到 B→C，沿 tlink 走到 B→D，两条出边齐了；firstIn 指到 A→B，沿 hlink 往后是 null，入边就一条。C 是反过来的大户：入边三条(A→C、B→C、D→C)，出边一条(C→E)，两根链各走各的，互不打架。

空间还是 O(V+E)，一条弧一个节点，没有翻倍。**代价是指针多了一倍，写起来容易晕**，这也是它面试常考、工程里却少有人手写的原因。

### 邻接多重表：一条无向边只存一份

无向图用邻接表，有个隐形的浪费：一条边 (A,B) 在 A 的链上存一份，在 B 的链上又存一份，一共 2E 个节点。

一条边多存一份能有多大事？平时确实没事，可一旦要删边、要标记“这条边走过没有”，两份就得同步改，漏一个就出鬼。

**邻接多重表**把一条边压成一个节点，两个端点共用：`ivex`、`jvex` 是两端，`ilink` 串下一条依附于 ivex 的边，`jlink` 串下一条依附于 jvex 的边，再加一个权值。

看图：

![图5 邻接多重表](images/fig5.png)

看 B 的链：firstEdge 指到 e1(A,B)，B 是 jvex，走 jlink 到 e3(B,C)；在 e3 里 B 变成了 ivex，改走 ilink 到 e4(B,D)。**同一条链上走 ilink 还是 jlink，取决于当前顶点在这个节点里是 i 还是 j**，这是它最容易写错的地方。

好处也实在：E 条边就 E 个节点，省一半；删一条边只删一个节点，不用两头对账。

### 边集数组：把所有边摊在桌上

最后一种最没技术含量，却最对某些算法的胃口：两个数组 `from[]`、`to[]`，再加一个 `weight[]`，一条边占一个下标。

查边 O(E)，一条条比；遍历邻居还是 O(E)。日常存图它基本垫底。

但 Kruskal 就爱它：把边按权值排个序，从小到大一条条试，用并查集判环。矩阵和邻接表想做这件事，都得先把边抠出来重排，**边集数组天生按边组织，最方便按权排序**。

### 五种存法怎么选

| 存储 | 空间 | 查边 i→j | 遍历邻居 | 典型场景 |
|---|---|---|---|---|
| 邻接矩阵 | O(V²) | O(1) | O(V) | 稠密图、Floyd、频繁判边 |
| 邻接表 | O(V+E) | O(出度) | O(出度) | 稀疏图、DFS/BFS 主力 |
| 十字链表 | O(V+E) | O(出度) | 出/入分开 | 有向图、入边出边都要 |
| 邻接多重表 | O(V+E) | O(度) | O(度) | 无向图、频繁删边 |
| 边集数组 | O(E) | O(E) | O(E) | Kruskal、按边排序 |

选型路径也画出来了：

![图6 五种存储对比与选型](images/fig6.png)

选型就一句话：**稠密图用矩阵，稀疏图用邻接表**。V=1000、E 接近 100 万，矩阵的 100 万格基本不浪费；E 只有几千，邻接表的几千个节点能把矩阵按在地上摩擦。

再细一点：有向图又要顺着走又要逆着走，选十字链表；无向图要省空间、经常删边，选邻接多重表；算法按边权排序处理，选边集数组。

面试里问“图怎么存”，大多数人只答矩阵和邻接表。你把这五种摆出来，再补一句“选型看稀疏程度和算法需求”，这题就答满了。

### 两版代码，跑同一张图

光看图不够，代码得落地。定一个 `Graph` 接口，矩阵版和邻接表版各实现一遍，建同一张 5 顶点 8 条弧的图，再比比输出。

```java
interface Graph {
    void addEdge(int from, int to, int weight);
    void print();
    void printDegrees();
}
```

矩阵版的核心是初始化和填格：

```java
for (int i = 0; i < n; i++) {
    Arrays.fill(matrix[i], INF);   //没边先全部拉黑
    matrix[i][i] = 0;              //自己到自己记 0
}
matrix[from][to] = weight;
```

邻接表版，头插法两行搞定：

```java
Edge node = new Edge(to, weight);
node.next = heads[from];    //先连旧链
heads[from] = node;         //再改链头，顺序别反
```

两个版本塞进同一个类，完整代码在下面：

```java
import java.util.Arrays;

/**
 * @author bigsai
 */
public class GraphDemo {

    static final int INF = Integer.MAX_VALUE;

    interface Graph {
        void addEdge(int from, int to, int weight);

        void print();

        void printDegrees();
    }

    static class MatrixGraph implements Graph {
        private final int[][] matrix;
        private final String[] names;
        private final int n;

        MatrixGraph(String[] names) {
            this.names = names;
            this.n = names.length;
            this.matrix = new int[n][n];
            for (int i = 0; i < n; i++) {
                Arrays.fill(matrix[i], INF);   //没边先全部拉黑
                matrix[i][i] = 0;              //自己到自己记 0
            }
        }

        @Override
        public void addEdge(int from, int to, int weight) {
            matrix[from][to] = weight;
        }

        @Override
        public void print() {
            System.out.printf("%6s", "");
            for (String name : names) {
                System.out.printf("%6s", name);
            }
            System.out.println();
            for (int i = 0; i < n; i++) {
                System.out.printf("%6s", names[i]);
                for (int j = 0; j < n; j++) {
                    System.out.printf("%6s", matrix[i][j] == INF ? "INF" : String.valueOf(matrix[i][j]));
                }
                System.out.println();
            }
        }

        @Override
        public void printDegrees() {
            int sumOut = 0, sumIn = 0;
            for (int i = 0; i < n; i++) {
                int out = 0, in = 0;
                for (int j = 0; j < n; j++) {
                    if (i != j && matrix[i][j] != INF) out++;
                    if (i != j && matrix[j][i] != INF) in++;
                }
                sumOut += out;
                sumIn += in;
                System.out.println(names[i] + "  出度 " + out + "  入度 " + in);
            }
            System.out.println("出度总和 " + sumOut + "，入度总和 " + sumIn);
        }
    }

    static class ListGraph implements Graph {
        static class Edge {
            int to;
            int weight;
            Edge next;

            Edge(int to, int weight) {
                this.to = to;
                this.weight = weight;
            }
        }

        private final Edge[] heads;
        private final String[] names;
        private final int n;

        ListGraph(String[] names) {
            this.names = names;
            this.n = names.length;
            this.heads = new Edge[n];
        }

        @Override
        public void addEdge(int from, int to, int weight) {
            Edge node = new Edge(to, weight);
            node.next = heads[from];    //先连旧链
            heads[from] = node;         //再改链头，顺序别反
        }

        @Override
        public void print() {
            for (int i = 0; i < n; i++) {
                StringBuilder line = new StringBuilder(names[i] + ":");
                for (Edge e = heads[i]; e != null; e = e.next) {
                    line.append(" -> ").append(names[e.to]).append("(").append(e.weight).append(")");
                }
                System.out.println(line);
            }
        }

        @Override
        public void printDegrees() {
            int[] in = new int[n];
            for (int i = 0; i < n; i++) {
                for (Edge e = heads[i]; e != null; e = e.next) {
                    in[e.to]++;
                }
            }
            int sumOut = 0, sumIn = 0;
            for (int i = 0; i < n; i++) {
                int out = 0;
                for (Edge e = heads[i]; e != null; e = e.next) out++;
                sumOut += out;
                sumIn += in[i];
                System.out.println(names[i] + "  出度 " + out + "  入度 " + in[i]);
            }
            System.out.println("出度总和 " + sumOut + "，入度总和 " + sumIn);
        }
    }

    public static void main(String[] args) {
        String[] names = {"A", "B", "C", "D", "E"};
        int[][] edges = {
                {0, 1, 10}, {0, 2, 30}, {1, 2, 5}, {1, 3, 40},
                {2, 4, 60}, {3, 2, 25}, {3, 4, 20}, {4, 0, 35}
        };

        Graph matrix = new MatrixGraph(names);
        Graph list = new ListGraph(names);
        for (int[] e : edges) {
            matrix.addEdge(e[0], e[1], e[2]);
            list.addEdge(e[0], e[1], e[2]);
        }

        System.out.println("===== 邻接矩阵 =====");
        matrix.print();
        System.out.println();
        System.out.println("===== 邻接表(头插，链上顺序和输入相反) =====");
        list.print();
        System.out.println();
        System.out.println("===== 度：两版必须一样 =====");
        System.out.println("-- 矩阵版 --");
        matrix.printDegrees();
        System.out.println("-- 邻接表版 --");
        list.printDegrees();
    }
}
```

main 里把两种存法都跑一遍，输出如下：

```text
===== 邻接矩阵 =====
           A     B     C     D     E
     A     0    10    30   INF   INF
     B   INF     0     5    40   INF
     C   INF   INF     0   INF    60
     D   INF   INF    25     0    20
     E    35   INF   INF   INF     0

===== 邻接表(头插，链上顺序和输入相反) =====
A: -> C(30) -> B(10)
B: -> D(40) -> C(5)
C: -> E(60)
D: -> E(20) -> C(25)
E: -> A(35)

===== 度：两版必须一样 =====
-- 矩阵版 --
A  出度 2  入度 1
B  出度 2  入度 1
C  出度 1  入度 3
D  出度 2  入度 1
E  出度 1  入度 2
出度总和 8，入度总和 8
-- 邻接表版 --
A  出度 2  入度 1
B  出度 2  入度 1
C  出度 1  入度 3
D  出度 2  入度 1
E  出度 1  入度 2
出度总和 8，入度总和 8
```

矩阵和邻接表算出来的度一模一样，出度总和、入度总和都等于 8，和握手定理对上了。头插法让链上顺序和输入相反，所以 A 的链是 C 在前、B 在后，但出边一条没少。

### 结语

到这里，图的存储结构就讲完了。我们捋了五个术语、五种存法，还写了两版能跑的代码。**没有最好的存储结构，只有最配当前算法的存储结构**，这句话你多念两遍。

下次拿到一张图，先问自己两句：边多不多？算法要不要反着查？答案基本就出来了。

真想记牢，建议你拿文章里那张 5 点 8 弧的图，在纸上把十字链表和邻接多重表各画一遍：弧节点挂在哪两根链上，顶点节点指哪两个头，画顺了才算真会。
