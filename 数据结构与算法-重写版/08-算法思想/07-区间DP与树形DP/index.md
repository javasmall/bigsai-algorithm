# 数据结构与算法—区间 DP 与树形 DP：石子合并与没有上司的舞会

前面几篇聊动态规划，状态基本都是一维的"前 i 个"：前 i 阶楼梯、前 i 家房子、前 i 件物品，闭着眼都能写出 `dp[i]`。可题目一换，很多人当场卡住：石子是一段一段合并的，公司是一层一层汇报的，这个"前 i 个"往哪儿套？(这个状态表确实容易把人绕晕)

其实不是你不会 DP，是**子问题的形状变了**。这一篇，你一定能搞懂这两类 DP 的状态怎么设、枚举顺序怎么定，手写石子合并和没有上司的舞会都不在话下。

### 子问题是什么形状，状态就是什么形状

先回忆一下 DP 的本质：大问题拆成小问题，把小问题的答案记下来。**状态定义，就是把"小问题"翻译成一句话**。

- 如果小问题是"前 i 个物品"，状态就是一个下标 `dp[i]`；
- 如果小问题是"第 i 堆到第 j 堆这一段"，状态就得捏住两个端点 `dp[i][j]`；
- 如果小问题是"以 u 为根的这棵子树"，状态就得带一个节点编号 `dp[u]`。

所以别急着写方程，先问自己：**我拆出来的子问题，到底长什么样？** 是区间就配两个端点，是子树就配一个节点，状态自然就跟着长出来了。

打个比方，一维 DP 就像排队，你只关心前面有几个人；区间 DP 就像从一根绳子上剪一段，得同时捏住两个头；树形 DP 就像公司里一个部门交报表，部门内部先汇总，再往上报。绳子两头、部门上下级，就是状态的形状。

### 区间 DP：石子合并

> 一排石子，第 i 堆有 `stones[i]` 个。每次只能合并相邻的两堆，代价是两堆石子数之和，合并后的新堆放回原位。问把所有石子合并成一堆的最小总代价。

先别急着上 DP。很多人第一反应是贪心：每次挑相邻和最小的一对合。看着挺顺，其实不一定最优。拿 `[4,3,3,4]` 试试：先合中间两个 3，总代价 30；要是先合 4+3、再合 3+4，总代价只要 28。**局部最省，不等于全局最省**，相邻这两个字就是紧箍咒，贪心看不到后面。

那把合并顺序全枚举一遍？n 堆石子有 Catalan 级别的合并方案，n=20 就上亿了，这条路直接堵死。

换 DP。最后一步一定是这样：把区间 `[i,j]` 分成左右两段，各自先合并成一堆，再把这两堆合并。这个"切一刀"的位置记为 k，于是：

`dp[i][j]` 表示把第 i 堆到第 j 堆合并成一堆的最小代价。

最后合并左右两堆时，付出的代价就是整个区间的石子总数 `sum(i,j)`，谁也躲不掉。所以转移方程是：

```text
dp[i][j] = min(dp[i][k] + dp[k + 1][j] + sum(i, j))    i <= k < j
```

方程有了，先看看石子排成一排是什么样：

![图1 石子合并：一排石子，只能合并相邻两堆](images/fig1.png)

上图就是一排石子的样子，每次只能动相邻的两堆，合并代价是两堆之和。合并出来的 9 放回原位，接着还能和右边的 9、4 继续合。图下方那段红色括号，就是区间 DP 盯住的"一段"。

k 到底怎么枚举？其实很容易，k 从 i 一路试到 j-1，把每个切法都算一遍，取最小的那个。**一个区间有多少种切法，就枚举多少次**。

不过比 k 更容易翻车的是填表顺序。算 `dp[0][3]` 要用 `dp[0][1]`、`dp[2][3]`、`dp[0][2]`、`dp[1][3]`，它们都是**更短的区间**；你要是按行从上往下填，`dp[1][3]` 还没算，拿到的就是 0，答案直接错得离谱。

所以**必须按区间长度从小到大枚举**：先算长度为 1 的区间，它们的值本来就是 0；再算长度 2、3……直到 n。这样每次用到的短区间都已经填好了，具体看这张表：

![图2 区间 DP 表：只填上半三角，按长度递增](images/fig2.png)

上图就是 n=4 的 dp 表，左下半边用不到，只填右上三角。红色箭头是填充方向：长度 2 的对角线先填，再长度 3，最后才是右上角那个 `dp[0][3]`。

顺序捋顺了，再回来看一次切分：

![图3 分割点 k：左右两段各自最优，再合并](images/fig3.png)

例如上图合并 `[4,5,9,4]`，在 k=1 处切：左边 `[4,5]` 先合成 9，右边 `[9,4]` 先合成 13，两边各自都是最优；最后 9+13 再付一次总和 22，总代价 44。图里那个分割点说得挺实在："从我这切开，两边各自最优再合并。"

核心代码：

```java
static int stoneMerge(int[] stones) {
    int n = stones.length;
    int[] pre = new int[n + 1];
    for (int i = 0; i < n; i++) {
        pre[i + 1] = pre[i] + stones[i];      //前缀和，sum(i,j) 一秒算出
    }
    int[][] dp = new int[n][n];
    for (int len = 2; len <= n; len++) {       //按长度从小到大，顺序不能反
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = Integer.MAX_VALUE;
            int sum = pre[j + 1] - pre[i];
            for (int k = i; k < j; k++) {      //枚举分割点
                dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + sum);
            }
        }
    }
    return dp[0][n - 1];
}
```

这里有两个**需要注意**的地方：一是 `dp[i][j]` 要先用 `Integer.MAX_VALUE` 占位，不然 0 会把最小值抢走；二是长度 1 的区间本身就是 0，不用初始化，循环从 len=2 开始正好(这个顺序一反，前面全白算)。

复杂度顺手算一下：状态有 O(n²) 个，每个状态枚举 O(n) 个 k，合起来 **O(n³)**。n=100 大概是百万次，n=500 就上亿了，所以看到题目 n 在 300 以内，基本可以往区间 DP 上想。

### 环形石子：断环成链，复制一倍

石子摆成一圈怎么办？最后一堆和第一堆也能合并，原来的 `dp[0][n-1]` 就不够用了，因为环没有"头"。

这时候**断环成链**：随便找个位置剪开，环就成了一排；但剪开的位置有 n 种，每种都要试。有个很省事的技巧：把数组复制一份接在后面，长度变成 2n，然后在这条 2n 的链上做区间 DP，具体看这张图：

![图4 环形石子：断环成链，数组复制一倍](images/fig4.png)

上图就是断环成链的过程：4 堆石子围成一圈，剪一刀拉直，再接上一份自己，得到 8 堆。长度为 n 的窗口 `[i, i+n-1]` 就对应"从第 i 堆剪开"的那种断法，n 个窗口取最小就是答案。

写成一行就是 `min(dp[i][i + n - 1])`，i 从 0 到 n-1。区间长度仍然只算到 n，因为超过 n 的窗口没有意义；复杂度还是 **O(n³)**，只是常数大了几倍(要在 2n 的链上枚举长度为 n 的窗口)。

### 树形 DP：没有上司的舞会

> 公司是一棵树，每个员工有一个快乐值。直接上司和下属不能同时参加舞会，问怎么选人能让快乐值总和最大。

这题的子问题不是一段，而是一棵子树。状态得跟着树走：对每个节点 u，我们关心两件事——**u 去，还是不去**。所以：

`dp[u][0]` 表示 u 不去时，以 u 为根的子树能拿到的最大快乐值；
`dp[u][1]` 表示 u 去时，以 u 为根的子树能拿到的最大快乐值。

你可能会问：代码里根怎么找？其实很容易，谁没有父亲谁就是根，扫一遍 `hasParent` 就出来了，先看看这棵树：

![图5 树形 DP：一棵公司树，CEO、主管、员工](images/fig5.png)

上图就是我们编的公司树：CEO 的快乐值是 8，两个主管是 5 和 6，三个员工是 4、7、3。圆里的数字就是 `happy[u]`，谁和谁是直接上下级，看边就行。

转移就看 u 去不去：

- **u 不去**：孩子去不去都行，每个孩子取 `max(dp[v][0], dp[v][1])`，全部加起来；
- **u 去**：孩子一个都不能去，只能拿 `dp[v][0]`，再加上自己的 `happy[u]`。

两种状态具体长这样：

![图6 dp 的两种状态：选与不选](images/fig6.png)

上图拿主管 1 举例：不去时，两个孩子各取最大值，4+7=11；去时，两个孩子只能在家，5+0+0=5。所以主管 1 这棵子树的最优值是 11。

顺序上，算 u 之前必须先把所有孩子算完，这就是**后序遍历**：孩子先、自己后。换个说法，**孩子的报表不交上来，父亲的账根本没法算**。整个回溯顺序看这张图：

![图7 后序遍历：孩子先算，红色箭头把结果交回父亲](images/fig7.png)

上图红色的回溯箭头就是"交报表"的方向：员工 3、4 先算完，把结果交回主管 1；员工 5 交给主管 2；两个主管再交给 CEO。每个节点只在孩子全部返回后算一次，所以整棵树是 **O(n)** 的。

树形 DP 的代码：

```java
static int treeDp(int n, List<Integer>[] children, int[] happy) {
    boolean[] hasParent = new boolean[n];
    for (int u = 0; u < n; u++) {
        for (int v : children[u]) {
            hasParent[v] = true;             //有人管，说明不是根
        }
    }
    int root = 0;
    for (int u = 0; u < n; u++) {
        if (!hasParent[u]) {
            root = u;
            break;
        }
    }
    int[][] dp = new int[n][2];
    dfs(root, children, happy, dp);
    return Math.max(dp[root][0], dp[root][1]);
}

static void dfs(int u, List<Integer>[] children, int[] happy, int[][] dp) {
    dp[u][1] = happy[u];                     //去，先把自己的快乐揣兜里
    for (int v : children[u]) {
        dfs(v, children, happy, dp);         //后序：先把孩子算完
        dp[u][1] += dp[v][0];                //u 去，孩子只能不去
        dp[u][0] += Math.max(dp[v][0], dp[v][1]);  //u 不去，孩子随意
    }
}
```

树形 DP 的套路其实很固定，记住四步：**定状态(选/不选) → 按父子关系写转移 → 后序遍历先算孩子 → 答案落在根节点**。换一道"树上最大独立集""树的最小覆盖"，基本还是这个骨架。

如果树很深、怕递归爆栈，也可以先用 BFS 得到一个父亲在前的顺序，再反过来遍历，效果和后序一样。

### 两种 DP 摆在一起看

| | 区间 DP | 树形 DP |
|---|---|---|
| 子问题形状 | 一段区间 `[i,j]` | 一棵子树 `u` |
| 状态 | `dp[i][j]` | `dp[u][0/1]` |
| 依赖 | 更短的区间 | 孩子节点 |
| 顺序 | 区间长度从小到大 | 后序遍历 |
| 复杂度 | O(n³)，空间 O(n²) | O(n)，空间 O(n) |

看出来没，**状态形状决定依赖方向，依赖方向决定遍历顺序**。这句话就是这两类 DP 的总开关。

### 完整代码与运行结果

把上面的方法拼成一个类，main 里跑一遍：

```java
import java.util.*;

/**
 * @author bigsai
 */
public class IntervalTreeDp {

    static int stoneMerge(int[] stones) {
        int n = stones.length;
        int[] pre = new int[n + 1];
        for (int i = 0; i < n; i++) {
            pre[i + 1] = pre[i] + stones[i];      //前缀和，sum(i,j) 一秒算出
        }
        int[][] dp = new int[n][n];
        for (int len = 2; len <= n; len++) {       //按长度从小到大，顺序不能反
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                int sum = pre[j + 1] - pre[i];
                for (int k = i; k < j; k++) {      //枚举分割点
                    dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + sum);
                }
            }
        }
        return dp[0][n - 1];
    }

    static int stoneMergeCircle(int[] stones) {
        int n = stones.length;
        int m = 2 * n;
        int[] a = new int[m];
        for (int i = 0; i < m; i++) {
            a[i] = stones[i % n];
        }
        int[] pre = new int[m + 1];
        for (int i = 0; i < m; i++) {
            pre[i + 1] = pre[i] + a[i];
        }
        int[][] dp = new int[m][m];
        for (int len = 2; len <= n; len++) {       //窗口长度最多到 n
            for (int i = 0; i + len - 1 < m; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                int sum = pre[j + 1] - pre[i];
                for (int k = i; k < j; k++) {
                    dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + sum);
                }
            }
        }
        int best = Integer.MAX_VALUE;
        for (int i = 0; i < n; i++) {
            best = Math.min(best, dp[i][i + n - 1]);   //n 个断法取最小
        }
        return best;
    }

    static int treeDp(int n, List<Integer>[] children, int[] happy) {
        boolean[] hasParent = new boolean[n];
        for (int u = 0; u < n; u++) {
            for (int v : children[u]) {
                hasParent[v] = true;              //有人管，说明不是根
            }
        }
        int root = 0;
        for (int u = 0; u < n; u++) {
            if (!hasParent[u]) {
                root = u;
                break;
            }
        }
        int[][] dp = new int[n][2];
        dfs(root, children, happy, dp);
        return Math.max(dp[root][0], dp[root][1]);
    }

    static void dfs(int u, List<Integer>[] children, int[] happy, int[][] dp) {
        dp[u][1] = happy[u];                      //去，先把自己的快乐揣兜里
        for (int v : children[u]) {
            dfs(v, children, happy, dp);          //后序：先把孩子算完
            dp[u][1] += dp[v][0];                 //u 去，孩子只能不去
            dp[u][0] += Math.max(dp[v][0], dp[v][1]);   //u 不去，孩子随意
        }
    }

    public static void main(String[] args) {
        int[] stones = {4, 5, 9, 4};
        System.out.println("石子 " + Arrays.toString(stones) + " 最小合并代价：" + stoneMerge(stones));
        System.out.println("环形石子最小合并代价：" + stoneMergeCircle(stones));

        int n = 6;
        List<Integer>[] children = new List[n];
        for (int i = 0; i < n; i++) {
            children[i] = new ArrayList<>();
        }
        children[0].add(1);
        children[0].add(2);
        children[1].add(3);
        children[1].add(4);
        children[2].add(5);
        int[] happy = {8, 5, 6, 4, 7, 3};
        System.out.println("公司树最大快乐值：" + treeDp(n, children, happy));
    }
}
```

main 跑完，输出是：

> 石子 [4, 5, 9, 4] 最小合并代价：44
> 环形石子最小合并代价：43
> 公司树最大快乐值：22

44 和前面的手算对上了；环形 43 是从 `[9,4,4,5]` 这个窗口断出来的，比直排的 44 便宜一点；公司树 22 = CEO 的 8 + 三个员工的 4+7+3，CEO 上桌，两个主管就只能在家待着。

### 结语

区间 DP 和树形 DP 讲到这里，两种形状都摆出来了。我们从一个"前 i 个"套不上的痛点出发，把状态换成一段区间 `dp[i][j]`、一棵子树 `dp[u][0/1]`；石子合并学会了按长度枚举、断环成链，没有上司的舞会学会了后序遍历、父子转移。

相信下次再看到"合并一段""树上选点"，你不会再硬套 `dp[i]`，而是先问一句：**这个子问题是什么形状？**

DP 的花样还有很多，状态压缩、数位 DP 都是在这套"定形状"的思路继续加码。把今天这两个骨架练熟，面试里让你手推石子合并，你可以直接开写。

这一篇就到这里，若哪处推导或代码有疏漏，欢迎指出来，我再补正。
