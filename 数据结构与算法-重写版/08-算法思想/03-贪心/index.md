# 数据结构与算法—贪心算法(活动选择、区间选点与区间覆盖)

贪心最迷惑人的地方，就是**每一步都看似对，合起来未必对**。

贪心大概是算法思想里最"不像算法"的一个：没有状态表，没有递归树，很多时候排个序、扫一遍就完事了。可它也是最容易翻车的一个——代码三行，答案全错，而且错得理直气壮(因为它每一步看起来都很对)。

动态规划当然能兜底，但状态一多，光是定义 `dp[i][j]` 就能劝退一半人。有些问题不用这么麻烦：**每一步都选当前最好的，最后就是全局最优**。这篇就把"什么时候能、凭什么能、什么时候不能"捋清楚。

### 贪心到底在贪什么

> 贪心算法在对问题求解时，总是做出在当前看来是最好的选择，不从整体最优上加以考虑。

简单的说，贪心就是**把一个大问题拆成一串小决定，每一步只盯着眼前，选完就再也不回头**。

就像吃自助餐：每一轮只拿当前最贵的那道，不看胃还剩多少。大多数时候你确实吃回本了，可要是前面拿了三盘硬菜，最后连甜品都塞不下(胃：你礼貌吗)。**只看眼前一步，是贪心的效率来源，也是它的风险来源**。

那凭什么有的问题贪心就对？得同时满足两个前提：

- **贪心选择性质**：每一步的局部最优选择，一定属于某个全局最优解；
- **最优子结构**：做完这个选择后，剩下的问题和原问题是同一类，且它的最优解能拼成全局最优。

两个前提什么关系？看这张图：

![图1 贪心的两个前提](images/fig1.png)

上图左边管"敢选"，右边管"选完还能解"，两个都满足才能一路贪到底。只有前者，子问题解不动；只有后者，第一步就可能选歪。

核心就是**一句话：贪心不是短视，而是短视之后还能保证不亏**。

### 凭什么说它不会错：交换论证

你可能会问：每一步都选最好的，凭什么最后就是全局最好？万一后面有个坑呢？

这就得靠**交换论证**，套路很固定：假设存在一个最优解 OPT，它的第一步没有选贪心选择 g，而是选了 x。我们把 OPT 里的 x 换成 g，证明换完之后**依然是一个合法解，而且不会更差**。

换完第一步，剩下的部分还是同类子问题，继续换第二步、第三步……最后 OPT 被一步步换成贪心解，长度(或代价)一点没变差，所以贪心解也是最优解。

好比打牌：手里这张 x 也能打，但换成 g 之后牌型没散、点数没降，为什么不换？**交换论证干的就是这件事：把"最优解"往贪心解的方向掰，一次掰一步，掰到底还不亏**。

换的时候还得证明两件事：换完仍然合法(比如区间不重叠)，且不破坏后面的可行性。这两句话写不出来，贪心就只是猜的。

### 活动选择：谁先结束谁先上

先看最经典的**活动选择**：一间会议室，给你一堆会议的开始、结束时间，最多能排几个不冲突的会议？

直觉上有三种贪法：最早开始的先排？时长最短的先排？最早结束的先排？前两个都不行。最早开始的可能从早占到晚；最短的可能卡在中间，把左右两场都挡了。

正确的贪法是**按结束时间排序，能选就选**：

(1) 所有区间按**结束时间**从小到大排序；
(2) 记下上一个选中区间的结束点 `lastEnd`；
(3) 依次看每个区间，**开始时间 ≥ lastEnd** 就选它，并更新 `lastEnd`。

过程不复杂，看图：

![图2 活动选择：按结束时间排序后依次挑选](images/fig2.png)

例如上图，先选 A1[1,4]；A2、A3 的开始时间都小于 4，跳过；A4 从 5 开始，接得上，选；A5 跳过；A6 从 8 开始，接得上，选；A7 跳过；A8 从 12 开始，接得上。最后 4 个，就是答案。

A1 探出头："我先结束，后面还能塞更多。"

为什么最早结束的一定对？交换论证一句话：任何最优解里排在第一个的活动，都可以换成结束最早的那个 g。g 结束得更早，**留给后面的空档只会更大**，不会把后面的活动挤掉。所以选 g 不亏，剩下的部分继续贪。

代码不复杂：

```java
public static int maxActivities(int[][] intervals) {
    if (intervals == null || intervals.length == 0) {
        return 0;
    }
    int[][] arr = intervals.clone();
    Arrays.sort(arr, Comparator.comparingInt(a -> a[1]));   //结束早的站前面
    int count = 0;
    int lastEnd = Integer.MIN_VALUE;                        //上一个选中区间的结束点
    for (int[] cur : arr) {
        if (cur[0] >= lastEnd) {                            //接得上才选，边界相等不算重叠
            count++;
            lastEnd = cur[1];
        }
    }
    return count;
}
```

排序 O(nlogn)，扫描 O(n)，总共 **O(nlogn)**，空间就几个变量。面试被问"为什么按结束时间排"，说出交换论证那两句就够了。

### 区间选点：一个点尽量多罩

第二个问题：数轴上有若干闭区间，最少用几个点，能让每个区间都至少包含一个点？

贪法：**按右端点排序，当前区间没被罩住，就把点插在它的右端点上**。

为什么插右端点？点越靠右，越能罩住后面那些左端点更靠右的区间；插在左端点，稍偏右的区间就漏了(这就是"贪"的方向)。

具体过程看这张图：

![图3 区间选点：点插在右端点](images/fig3.png)

上图 5 个区间排好序后：第一个 [1,3] 没被覆盖，点插在 3，顺手罩住 [2,4] 和 [3,5]；[6,8] 没被罩住，点插在 8，又罩住 [7,9]。两个点搞定。

这里**需要注意**边界：区间是闭的，点落在端点上也算覆盖，所以判断是否要新点是 `point < left || point > right`，端点不能漏。

换成代码也就几行：

```java
public static int minPoints(int[][] intervals) {
    if (intervals == null || intervals.length == 0) {
        return 0;
    }
    int[][] arr = intervals.clone();
    Arrays.sort(arr, Comparator.comparingInt(a -> a[1]));
    int count = 0;
    long point = Long.MIN_VALUE;                            //上一个点的位置
    for (int[] cur : arr) {
        if (point < cur[0] || point > cur[1]) {              //这个点没罩住当前区间
            count++;
            point = cur[1];                                  //点在右端点，尽量往右罩
        }
    }
    return count;
}
```

复杂度是 **O(nlogn)**，瓶颈在排序。

### 区间覆盖：每一棒都跑最远

第三个问题稍难一点：给一个目标段 [targetL, targetR]，用最少的区间把它盖满。

贪法变成了"接力"：**按左端点排序，每轮在左端点接得上的区间里，挑右端点最远的那个**，把已覆盖位置推到它的右端点，再继续下一轮。

整个接力过程看这张图：

![图4 区间覆盖：每轮选延伸最远的](images/fig4.png)

例如目标 [1,12]：第一轮 [1,4] 伸到 4；第二轮候选是 [2,6] 和 [4,8]，选更远的 [4,8]；接着 [8,11]；最后 [11,14] 越过 12。4 个区间，红链一路接过去。

**这里最容易写错的是断档**：如果某一轮所有候选的右端点都不超过当前位置，说明中间空了，怎么选都盖不满，要返回 -1。另外目标段起点可能没有区间接得上，也要返回 -1。

落到代码上：

```java
public static int minCover(int[][] intervals, int targetL, int targetR) {
    if (intervals == null || intervals.length == 0 || targetL > targetR) {
        return -1;
    }
    int[][] arr = intervals.clone();
    Arrays.sort(arr, Comparator.comparingInt(a -> a[0]));
    int used = 0;
    int cur = targetL;                                      //目前已经铺到的位置
    int i = 0;
    while (cur < targetR) {
        int best = cur;
        while (i < arr.length && arr[i][0] <= cur) {         //左端点接得上的都能当候选
            best = Math.max(best, arr[i][1]);
            i++;
        }
        if (best == cur) {                                   //一个都接不上，断档了
            return -1;
        }
        used++;
        cur = best;
    }
    return used;
}
```

每轮 `i` 只往前走，不回退，所以排序之后整体是 **O(nlogn + n)**。

### 贪心什么时候会错

看到这儿，是不是觉得贪心挺稳？当然不是。看一个三枚硬币的反例：面值 [1,3,4]，凑 6。

贪心每次拿最大的：先拿 4，剩 2 只能拿两个 1，一共 **3 枚**；而最优解是 3 + 3，只要 **2 枚**。

两条路摆在一起看：

![图5 硬币 [1,3,4] 凑 6：贪心输给最优解](images/fig5.png)

上图把两条路并排摆出来，差距一眼就能看到。问题出在哪？**拿 4 这个选择，不属于任何最优解**——它把局面拆成了一个更贵的子问题。贪心选择性质不成立，后面的最优子结构再漂亮也救不回来。

所以 [1,3,4] 这种币制不能用贪心，老老实实上 DP；而像人民币 [1,2,5,10]，贪心恰好是对的(这是币制的巧合，不是贪心的通例)。

### 贪心还是 DP，怎么判断

面试里最常被追问的就是这一句：这题用贪心还是动态规划？

判断流程看这张图：

![图6 贪心与 DP 的判断树](images/fig6.png)

上图这条路可以照着走：先假设贪心成立，试着写交换论证；写得出，基本就稳了。写不出，就去构造反例；找到反例就换 DP，找不到也别硬赌，拿暴力对拍几组小数据。

几个信号很好用：题目里全是**区间**、**排完序再处理**、**局部最优能一路推到全局**，优先想贪心；如果**当前选择会影响后面好几个状态**、需要"留后路"比较，那多半是 DP。

一句话区分：**贪心是每一步都拍板，DP 是每一步都记账**。拍板快，但拍错了没法改；记账慢，可它把每种可能都留着。

| | 贪心 | 动态规划 |
|---|---|---|
| 决策方式 | 每步定死，不回头 | 枚举选择，留后路 |
| 前提 | 贪心选择性质 + 最优子结构 | 最优子结构 + 重叠子问题 |
| 复杂度 | 常是排序 O(nlogn) | 状态数 × 转移代价 |
| 风险 | 局部最优不等于全局最优 | 状态定义错，全盘皆输 |

### 完整代码

把三个方法放进一个类，再加 `main` 跑三组数据：

```java
import java.util.Arrays;
import java.util.Comparator;

/**
 * @author bigsai
 */
public class GreedyInterval {

    //最多不重叠区间：按结束时间排序，能选就选
    public static int maxActivities(int[][] intervals) {
        if (intervals == null || intervals.length == 0) {
            return 0;
        }
        int[][] arr = intervals.clone();
        Arrays.sort(arr, Comparator.comparingInt(a -> a[1]));   //结束早的站前面
        int count = 0;
        int lastEnd = Integer.MIN_VALUE;                        //上一个选中区间的结束点
        for (int[] cur : arr) {
            if (cur[0] >= lastEnd) {                            //接得上才选，边界相等不算重叠
                count++;
                lastEnd = cur[1];
            }
        }
        return count;
    }

    //最少点覆盖所有区间：按右端点排序，点插在当前区间的右端点
    public static int minPoints(int[][] intervals) {
        if (intervals == null || intervals.length == 0) {
            return 0;
        }
        int[][] arr = intervals.clone();
        Arrays.sort(arr, Comparator.comparingInt(a -> a[1]));
        int count = 0;
        long point = Long.MIN_VALUE;                            //上一个点的位置
        for (int[] cur : arr) {
            if (point < cur[0] || point > cur[1]) {              //这个点没罩住当前区间
                count++;
                point = cur[1];                                  //点在右端点，尽量往右罩
            }
        }
        return count;
    }

    //最少区间覆盖目标段：按左端点排序，每轮选能伸最远的
    public static int minCover(int[][] intervals, int targetL, int targetR) {
        if (intervals == null || intervals.length == 0 || targetL > targetR) {
            return -1;
        }
        int[][] arr = intervals.clone();
        Arrays.sort(arr, Comparator.comparingInt(a -> a[0]));
        int used = 0;
        int cur = targetL;                                      //目前已经铺到的位置
        int i = 0;
        while (cur < targetR) {
            int best = cur;
            while (i < arr.length && arr[i][0] <= cur) {         //左端点接得上的都能当候选
                best = Math.max(best, arr[i][1]);
                i++;
            }
            if (best == cur) {                                   //一个都接不上，断档了
                return -1;
            }
            used++;
            cur = best;
        }
        return used;
    }

    public static void main(String[] args) {
        int[][] acts = {{0, 6}, {1, 4}, {3, 5}, {5, 7}, {6, 10}, {8, 11}, {8, 12}, {12, 16}};
        System.out.println("活动选择：最多 " + maxActivities(acts) + " 个不重叠活动");

        int[][] ranges = {{1, 3}, {2, 4}, {3, 5}, {6, 8}, {7, 9}};
        System.out.println("区间选点：最少 " + minPoints(ranges) + " 个点");

        int[][] covers = {{1, 4}, {2, 6}, {4, 8}, {6, 9}, {8, 11}, {9, 12}, {11, 14}};
        System.out.println("区间覆盖：最少 " + minCover(covers, 1, 12) + " 个区间覆盖 [1,12]");
    }
}
```

编译运行，控制台输出：

> 活动选择：最多 4 个不重叠活动
> 区间选点：最少 2 个点
> 区间覆盖：最少 4 个区间覆盖 [1,12]

### 结语

贪心讲到这里，也该收尾了。我们从"每步选当前最好"讲起，用交换论证说明它为什么不会亏，又用活动选择、区间选点、区间覆盖三个问题把套路走了一遍，最后用 [1,3,4] 的反例提醒你：贪心不是万能钥匙。

相信你现在再看到区间题，会先问自己一句"能不能排序之后一路贪过去"，也能顺手写出交换论证的那两句话。面试里让你手写，先排序、再扫描、最后补一句复杂度，**这套流程走下来，稳得很**。

贪心的代码短得让人心虚，可每条结论背后都得站着一个反例。这篇把反例摆出来了，剩下的靠你拿题去磨。
