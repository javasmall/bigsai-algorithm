# 数据结构与算法—分治(二分、归并、快排、最大子段和、最近点对)

先说个场景：面试官把 10 万个点推到你面前，让你找出距离最近的一对。两两比较当然能算，可那个耗时，面试大概就聊不下去了。分治这名字听着唬人，拆开就是"分而治之"；不少人知道归并、快排都算分治，真让他从零设计一个分治解法，又不知道从哪下刀(很多人也是盯着题发呆)。

先说个画面。小时候的存钱罐，攒一阵倒出来一堆零钱，一块的五毛的混在一起，直接数又慢又容易错。怎么办？**先按面值分成几小堆，每堆数清楚，再把结果加起来**。数一小堆和数一大堆，方法一模一样，只是量小了好数。

分治的味道就在这。读完这篇，你一定能搞懂分治的三步，拿下最大子段和与最近点对，还能说清它和动态规划到底差在哪。

### 分治三步：分解、解决、合并

先看正经定义：

> 分治(divide and conquer)：把一个复杂问题分成两个或多个相同或相似的子问题，直到子问题可以简单直接求解，原问题的解由子问题的解合并而成。

"简单的说"，分治就三步：

(1) **分解**：把原问题拆成若干个规模更小、形式相同的子问题；
(2) **解决**：子问题小到能直接算就直接算，否则继续递归地分；
(3) **合并**：把子问题的解拼成原问题的解。

也有人把这三步叫"分、治、合"，一个意思。三步的关系看这张图：

![图1 分治三步：大问题拆成两个子问题再合并](images/fig1.png)

上图拿最大子段和举例：9 个数一分为二，左半算左半的、右半算右半的，最后合起来。左右两块各干各的，颜色都不一样，谁也碍不着谁。

能用分治的问题，一般要满足三条：**缩小到一定程度能直接解**、**子问题相互独立**、**子问题的解能合并**。三条里最容易被忽略的是第二条，后面讲分治和 DP 的区别，靠的就是它。

分治和递归是一回事吗？并不是。**分治是思想，递归只是实现手段**。归并排序可以用循环自底向上写，一样是分治；而递归还能求阶乘，那跟分治没半点关系。

### 三个老朋友：二分、归并、快排

其实你早就见过分治，只是没往这个筐里装。

**二分查找**：每次把有序区间从中间切一刀，跟中点比一下，答案在哪半边是确定的，另一半直接扔掉。它只递归一边，是分治里的"偏科生"，复杂度 O(logn)。

**归并排序**：对半切，两边各自排好，再把两个有序段并起来。分的时候不干活，活全在合的时候干。

**快速排序**：选个基准，小的甩左边、大的甩右边，再递归两边。它反过来，分的时候就把活干完了，合的时候啥也不用做。

三个例子点到为止，细节在各自的篇目里。这里记住一句话就行：**分治的活，要么在分的时候干，要么在合的时候干**。

### 最大子段和：答案可能横跨中线

先看题：给一个整数数组，求**连续子数组**的最大和。比如 `[-2,1,-3,4,-1,2,1,-5,4]`，答案是 `6`，来自 `[4,-1,2,1]`。

最直接的想法是枚举所有区间，O(n²) 起步，数据一大就废。分治怎么做？

把数组从中点劈成左右两半，最大子段只有三种落法：

(1) **完全在左半**：递归求左半的最大子段和；
(2) **完全在右半**：递归求右半的最大子段和；
(3) **横跨中线**：这一段一定包含 `a[m]` 和 `a[m+1]`，再向两边延伸。

三种情况摆在一起看：

![图2 最大子段和的三种情况](images/fig2.png)

前两种递归就完事了，麻烦的是第三种。图上第三行 `[4,-1,2,1]` 就是跨中线的那一段，左边的 4 和右边的 2、1 都得算进来。

第三种怎么算？**从中点往左扫，记录左半的最大后缀和；再从 `m+1` 往右扫，记录右半的最大前缀和；两者相加**。跨中线的段必须两边都沾，一边至少取一个数。还是拿刚才的数组，看看这两个和是怎么扩出来的：

![图3 跨中点：从中点向两边扩](images/fig3.png)

拿例子走一遍。中线切在 `a[4]=-1` 和 `a[5]=2` 之间：

- 往左累加：`-1`、`3`、`0`、`1`、`-1`，最大是 **3**，取的是 `4,-1`；
- 往右累加：`2`、`3`、`-2`、`2`，最大也是 **3**，取的是 `2,1`；
- 跨中最大就是 `3+3=6`，比左半的 4、右半的 4 都大。

这里**需要注意**：两个累加和的初值不能写 0，要写 `Integer.MIN_VALUE`。不然整段都是负数时，你会算出 0，而正确答案是那个最大的负数。

先把分治版写出来：

```java
static int maxSubArrayDivide(int[] a) {
    if (a == null || a.length == 0) {
        throw new IllegalArgumentException("数组不能为空");
    }
    return maxSub(a, 0, a.length - 1);
}

//处理 a[l..r]，返回这一段的最大子段和
private static int maxSub(int[] a, int l, int r) {
    if (l == r) {
        return a[l];                        //只剩一个数，它就是答案
    }
    int m = l + (r - l) / 2;                //这样写不怕 l+r 溢出
    int leftMax = maxSub(a, l, m);          //情况1：全在左半
    int rightMax = maxSub(a, m + 1, r);     //情况2：全在右半

    //情况3：跨中点，这一段必定含 a[m] 和 a[m+1]
    int sum = 0;
    int crossLeft = Integer.MIN_VALUE;      //初值不能是0，全是负数时会算错
    for (int i = m; i >= l; i--) {
        sum += a[i];
        crossLeft = Math.max(crossLeft, sum);
    }
    sum = 0;
    int crossRight = Integer.MIN_VALUE;
    for (int i = m + 1; i <= r; i++) {
        sum += a[i];
        crossRight = Math.max(crossRight, sum);
    }
    return Math.max(Math.max(leftMax, rightMax), crossLeft + crossRight);
}
```

分治版是 O(nlogn)。有没有更快的？当然有，这题是动态规划的看家题。`dp[i]` 表示"以 i 结尾的最大子段和"，转移就一行：`dp[i] = max(a[i], dp[i-1]+a[i])`。要么接在前一段后面，要么从自己重新开始，一遍扫完，O(n)。

```java
static int maxSubArrayDp(int[] a) {
    int best = a[0];
    int cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);   //要么接着前面，要么另起炉灶
        best = Math.max(best, cur);
    }
    return best;
}
```

同样一道题，分治 O(nlogn)，DP O(n)。**分治不是越分越香，得看问题的结构**。

### 最近点对：按 x 一刀切

再看一个更硬核的：平面上 n 个点，求距离最近的两个点。

暴力两两算一遍，O(n²)。十万个点就是五十亿次比较，跑起来够你去泡杯茶(还不一定泡得完)。

分治怎么下手？**按 x 坐标排序，从中线切成左右两半，各自递归求最小距离**，取较小的那个记作 `d`。切完是这样：

![图4 最近点对：按 x 中线分割](images/fig4.png)

左半算出 `dL`，右半算出 `dR`，`d = min(dL, dR)`。到这儿只解决了一半：最近的一对完全可能一个在左、一个在右，就像图上那条跨过中线的红线。

跨中线的怎么找？总不能左右两两配对吧。当然不可以，那又回到 O(n²) 了。

关键观察：**只有离中线小于 `d` 的点，才可能组成更近的点对**。把这些点捞出来，它们落在一条宽 `2d` 的竖直带状区里。按 y 排序，每个点只跟后面的点比，y 差一旦超过 `d` 就停。

你可能会问：这样还是要比很多次吧？还真不是。**带状区里每个点，后面最多只需要看 7 个点**。这条带状区和那 7 个点长这样：

![图5 带状区：每个点只查后面 7 个](images/fig5.png)

为什么是 7？看图上那块高 `d`、宽 `2d` 的矩形。中线正好把它切成左右两半，每半再横竖各切一刀，一共 8 个 `d/2` 见方的小格。同一边内任意两点距离都不小于 `d`，而小格对角线只有 `0.707d`，所以**每个小格最多站一个点**。把 `p` 自己也算进这 8 个格子，最多 8 个点，所以它后面最多再查 7 个。

带状区自己都忍不住开口："我虽然窄，但只查身边几个就够。"

所以合并一层：筛带状区 O(n)，按 y 扫描每点最多比 7 次，还是 O(n)。整个算法 `T(n) = 2T(n/2) + O(n)`，解出来 O(nlogn)。

这里有个坑**需要注意**：切半必须按 x 切。要是先把点按 y 排好、再按下标对半砍，切出来的两半根本不是左右两块，带状区的前提就没了。

合并部分的关键代码为：

```java
Point[] strip = new Point[n];                   //带状区：|x-midX| < d
int size = 0;
for (int i = l; i <= r; i++) {
    if (Math.abs(px[i].x - midX) < d) {
        strip[size++] = px[i];
    }
}
for (int i = 0; i < size; i++) {
    for (int j = i + 1; j < size && j <= i + 7; j++) {   //只看后面7个
        if (strip[j].y - strip[i].y >= d) {
            break;                                //y 已拉开，后面的更远
        }
        d = Math.min(d, dist(strip[i], strip[j]));
    }
}
```

递归出口也简单：一段里只剩两三个点，直接两两算，不用再切。代码里还有个细节：递归返回时顺手把区间按 y 归并好，上层就不用再排一次。要是每层都重新排序，复杂度会变成 O(nlog²n)。

### 复杂度：T(n)=2T(n/2)+O(n) 怎么来的

上面两个算法的递推式长得一样，一起说。

分治把规模 n 的问题拆成 2 个 n/2 的子问题，合并或跨中线扫描花 O(n)：

> T(n) = 2T(n/2) + O(n)

光看公式没感觉，画成递归树就清楚了：

![图6 分治递归树：每层 O(n)，共 logn 层](images/fig6.png)

画成递归树：第一层 1 个问题，代价 n；第二层 2 个问题，每个 n/2，加起来还是 n；第三层 4 个 n/4，还是 n……**每一层的总代价都是 n**，而规模每次减半，减到 1 要 logn 层。层数乘每层代价，就是 **O(nlogn)**。

这也是为什么合并那一步不能太贵：要是合并本身 O(n²)，分治就白分了。

### 分治 vs 动态规划：子问题重不重叠

这俩经常被放在一起问，其实分界线很清楚：**看子问题重不重叠**。两边的子问题结构差在这：

![图7 分治 vs DP：子问题是否重叠](images/fig7.png)

分治的子问题是切开的区间，`[0..4]` 和 `[5..8]` 互不相交，每个只算一次，算完就合并，不用记账。就像几个班组各修一段路，修完接头就行。

DP 的子问题会重叠。最典型的是递归求斐波那契：`f(5)` 要 `f(4)` 和 `f(3)`，`f(4)` 又要 `f(3)` 和 `f(2)`，`f(3)` 被算了两遍，`f(2)` 更多。**同一道题被反复问**，那就别答第二遍，记小本本上，这就是记忆化。

放回最大子段和更能看出差别：分治每层都要重扫跨中线的前后缀，同一批数被扫了 logn 遍；DP 换了个状态定义，`dp[i]` 只依赖 `dp[i-1]`，连重叠都没有，从左到右一遍过。所以同样的题，分治 O(nlogn)，DP O(n)。

一句话记：**子问题不重叠，用分治；子问题重叠，用 DP 存表**。

### 完整代码与运行结果

把两个算法放进一个类，最大子段和跑题目给的例子，最近点对跑 6 个点：

```java
import java.util.Arrays;
import java.util.Comparator;

/**
 * @author bigsai
 */
public class DivideConquerDemo {

    //==================== 1. 最大子段和：分治 ====================
    static int maxSubArrayDivide(int[] a) {
        if (a == null || a.length == 0) {
            throw new IllegalArgumentException("数组不能为空");
        }
        return maxSub(a, 0, a.length - 1);
    }

    //处理 a[l..r]，返回这一段的最大子段和
    private static int maxSub(int[] a, int l, int r) {
        if (l == r) {
            return a[l];                        //只剩一个数，它就是答案
        }
        int m = l + (r - l) / 2;                //这样写不怕 l+r 溢出
        int leftMax = maxSub(a, l, m);          //情况1：全在左半
        int rightMax = maxSub(a, m + 1, r);     //情况2：全在右半

        //情况3：跨中点，这一段必定含 a[m] 和 a[m+1]
        int sum = 0;
        int crossLeft = Integer.MIN_VALUE;      //初值不能是0，全是负数时会算错
        for (int i = m; i >= l; i--) {
            sum += a[i];
            crossLeft = Math.max(crossLeft, sum);
        }
        sum = 0;
        int crossRight = Integer.MIN_VALUE;
        for (int i = m + 1; i <= r; i++) {
            sum += a[i];
            crossRight = Math.max(crossRight, sum);
        }
        return Math.max(Math.max(leftMax, rightMax), crossLeft + crossRight);
    }

    //对照：动态规划(Kadane)，一遍扫完
    static int maxSubArrayDp(int[] a) {
        int best = a[0];
        int cur = a[0];
        for (int i = 1; i < a.length; i++) {
            cur = Math.max(a[i], cur + a[i]);   //要么接着前面，要么另起炉灶
            best = Math.max(best, cur);
        }
        return best;
    }

    //==================== 2. 最近点对：分治 ====================
    static class Point {
        double x;
        double y;

        Point(double x, double y) {
            this.x = x;
            this.y = y;
        }

        @Override
        public String toString() {
            return "(" + x + "," + y + ")";
        }
    }

    static double closestPair(Point[] points) {
        if (points == null || points.length < 2) {
            throw new IllegalArgumentException("至少需要两个点");
        }
        Point[] px = points.clone();
        Arrays.sort(px, Comparator.comparingDouble(p -> p.x));   //按 x 排一次，后面不再排
        return solve(px, 0, px.length - 1);
    }

    //处理 px[l..r]，返回最小距离；返回时 px[l..r] 已按 y 有序
    private static double solve(Point[] px, int l, int r) {
        int n = r - l + 1;
        if (n <= 3) {                                   //三个点以内，暴力最省事
            double d = Double.MAX_VALUE;
            for (int i = l; i <= r; i++) {
                for (int j = i + 1; j <= r; j++) {
                    d = Math.min(d, dist(px[i], px[j]));
                }
            }
            Arrays.sort(px, l, r + 1, Comparator.comparingDouble(p -> p.y)); //按 y 排好交回去
            return d;
        }
        int m = l + (r - l) / 2;
        double midX = px[m].x;                          //中线，按 x 切
        double dL = solve(px, l, m);
        double dR = solve(px, m + 1, r);
        double d = Math.min(dL, dR);
        mergeByY(px, l, m, r);                          //左右各自按 y 有序，归并成整段有序

        Point[] strip = new Point[n];                   //带状区：|x-midX| < d
        int size = 0;
        for (int i = l; i <= r; i++) {
            if (Math.abs(px[i].x - midX) < d) {
                strip[size++] = px[i];
            }
        }
        for (int i = 0; i < size; i++) {
            for (int j = i + 1; j < size && j <= i + 7; j++) {   //只看后面7个
                if (strip[j].y - strip[i].y >= d) {
                    break;                                //y 已拉开，后面的更远
                }
                d = Math.min(d, dist(strip[i], strip[j]));
            }
        }
        return d;
    }

    //按 y 归并两个有序段，和归并排序的 merge 一个套路
    private static void mergeByY(Point[] px, int l, int m, int r) {
        Point[] team = new Point[r - l + 1];
        int i = l;
        int j = m + 1;
        int k = 0;
        while (i <= m && j <= r) {
            if (px[i].y <= px[j].y) {
                team[k++] = px[i++];
            } else {
                team[k++] = px[j++];
            }
        }
        while (i <= m) {
            team[k++] = px[i++];
        }
        while (j <= r) {
            team[k++] = px[j++];
        }
        for (int t = 0; t < k; t++) {
            px[l + t] = team[t];
        }
    }

    private static double dist(Point a, Point b) {
        double dx = a.x - b.x;
        double dy = a.y - b.y;
        return Math.sqrt(dx * dx + dy * dy);
    }

    public static void main(String[] args) {
        int[] a = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
        System.out.println("数组：" + Arrays.toString(a));
        System.out.println("分治结果：" + maxSubArrayDivide(a));
        System.out.println("DP 结果：" + maxSubArrayDp(a));

        Point[] points = {
                new Point(0, 0), new Point(4, 3), new Point(1, 1),
                new Point(6, 5), new Point(2, 4), new Point(8, 1)
        };
        System.out.println("点集：" + Arrays.toString(points));
        System.out.printf("最近距离：%.4f%n", closestPair(points));
    }
}
```

跑一遍 main，结果如下：

> 数组：[-2, 1, -3, 4, -1, 2, 1, -5, 4]
> 分治结果：6
> DP 结果：6
> 点集：[(0.0,0.0), (4.0,3.0), (1.0,1.0), (6.0,5.0), (2.0,4.0), (8.0,1.0)]
> 最近距离：1.4142

分治和 DP 都是 6，对得上；最近距离 `1.4142`，正是 `(0,0)` 到 `(1,1)` 的 `√2`，其余点对都比它远，可以自己拿笔验一验。

### 结语

分治这条线，到这里就讲完了。我们捋了三步——分解、解决、合并，三个老朋友二分、归并、快排，手撕了最大子段和与最近点对，弄清了 `T(n)=2T(n/2)+O(n)` 为什么是 O(nlogn)，最后用"子问题重不重叠"把它和 DP 分开了。

顺便纠个错：五大常用算法是**分治、动态规划、贪心、回溯、分支限界**，不是"分治界限法"。这名字念着顺口，写进卷子是要扣分的。

面试里让你设计最近点对，别急着写双重循环，先把"按 x 切、带状区、只看 7 个"这三句说出来，剩下的就是代码了。

练手的话，拿 `[-2,1,-3,4,-1,2,1,-5,4]` 把跨中线那两个和手推一遍，再去看力扣 53；最近点对就用文末那 6 个点，自己画一次带状区，7 个点的上限会比背结论牢得多。
