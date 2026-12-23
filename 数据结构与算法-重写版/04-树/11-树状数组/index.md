# 数据结构与算法—树状数组(lowbit、管辖区间与逆序对)

前缀和与树状数组都能答"区间和是多少"，可一改数，一个当场露馅，一个面不改色。

先说个场景：一个数组，两个操作——把某个数改掉，问某段区间的和。你可能觉得这有啥难的？前缀和嘛，查询 O(1)。可一旦要改数，前缀和就露馅了：改 a[3]，s[3] 到 s[n] 全部得重算，一次 O(n)。数据一百万、操作一百万，直接卡死(谁卡过谁知道)。

树状数组就是来治这个病的：**改一个数 O(logn)，查一段和也是 O(logn)**，代码还短得离谱。通过本文，你一定能搞懂 lowbit、管辖区间、上爬下跳，还能顺手用它秒掉逆序对。

### 改一个数，前缀和就全废了

先把两种朴素做法摆出来。

做法一：只存原数组。查询区间和就从 l 加到 r，O(n)；改数 O(1)。

做法二：维护前缀和 s[i] = a[1] + … + a[i]。查询区间和 s[r] - s[l-1]，O(1)；可改 a[3] 时，s[3]、s[4]……s[n] 全变了，O(n)。

一个查询快、一个修改快，鱼和熊掌。这就是很多人写题时的尴尬：查询和修改，总有一个要跪。

有没有办法让两边都别太慢？

有，**把前缀和拆成 logn 段，每段找一个小队长管起来**。这就是树状数组干的事。它就像小区分片包干：每个片区有个片长，改一户人家，只通知管到它的片长，再逐级往上汇报。

同一件事，两种结构的代价差得很直观，同样是改 a[3]，左边要动 6 格，右边只动 3 格：

![图1 朴素前缀和与树状数组的修改代价对比](images/fig1.png)

上图 n=8，a[3] 从 5 改成 15。左边的 s[3..8] 一个不落全要重算；右边的 tree 只动了 tree[3]、tree[4]、tree[8] 三格。n 越大，这个差距越离谱：n 是一百万时，左边要重算近百万个数，右边只爬二十来层。

**前缀和是提前把账算死，树状数组是把账分片记活**。这类边改边查的需求，通常就叫**动态前缀和**。

### tree[i] 到底管哪一段？

先记住一条规则：

> tree[i] 管辖 a 的一段区间 [i - lowbit(i) + 1, i]，长度正好是 lowbit(i)。

说白了，**tree[i] 只对自己那一段负责，段长就是 lowbit(i)**。注意它存的是这一整段的和，不是单个 a[i]。

为什么起点是 i - lowbit(i) + 1？i 的二进制末尾有 k 个 0，说明它是 2^k 的奇数倍，往前数 2^k 个，正好是一整块。

拿 8 个数 a = [1, 3, 5, 7, 9, 11, 13, 15] 摆一摆：

![图2 tree[i] 的管辖区间](images/fig2.png)

图中每条覆盖条就是一段：tree[1] 管 [1,1]，tree[2] 管 [1,2]，tree[4] 管 [1,4]，tree[8] 管 [1,8]；右边的 tree[6] 管 [5,6]，tree[7] 管 [7,7]。8 个 tree 各管一段，长的罩着短的，层层嵌套。

比如 tree[6] = 20，就是 a[5] + a[6] = 9 + 11；tree[8] = 64，是全部 8 个数之和。

再算一个前缀和试试：prefix(6) = tree[6] + tree[4] = 20 + 16 = 36。两段互不重叠，正好拼成 [1,6]，查询时根本不用一个个去加 a。

为什么偏偏是这样切？看下标就明白了。prefix(7) 的 7 是二进制 111，每次扣掉最低位的 1：7 → 6 → 4 → 0，扣下来的三段正好是 [7,7]、[5,6]、[1,4]。**二进制里有几个 1，前缀和就最多拆成几段**，这就是 logn 的来源。

tree[6] 在旁边插嘴：“1 到 4 不归我管，别来烦我。”(分工明确，挺好)

### lowbit：x & -x 到底在干嘛

上面那个 lowbit(i)，定义就一行：

```java
public static int lowbit(int x) {
    return x & -x;
}
```

它的作用是**留下 x 二进制里最低位的那个 1，其余全清零**。6 的二进制是 110，最低位的 1 在 2 这一位，所以 lowbit(6) = 2；8 是 1000，最低位的 1 就是 8 本身。再试两个：lowbit(7) = 1，lowbit(12) = 4。

具体怎么算出来的，看这张图：

![图3 lowbit 计算示例](images/fig3.png)

6 取负变成补码 11111010，和 00000110 一与，只剩 00000010，也就是 2；8 取负是 11111000，一与还是 00001000，也就是 8。

你可能会问：为什么 x & -x 这么神？其实很容易。-x 就是 x 取反加一，x 末尾那一串 0 取反变 1、加一又全部进位变回 0，只有最低位那个 1 被保留下来，高位则全部取反。一与之后，**只有这一位两边都是 1**，结果自然就是它。

这里**需要注意**：x = 0 时 lowbit 也是 0，循环会原地打转。所以树状数组的下标一律从 1 开始，a[0] 这一格空着不用(禁区，别闯)。

### 更新：i += lowbit(i) 一路往上爬

知道谁管哪段，更新就好办了：改 a[i]，所有管到 i 的 tree 都得跟着改。

(1) 从 k = i 出发，改 tree[k]；
(2) 令 **k += lowbit(k)**，跳到下一个管到 i 的位置；
(3) 重复到 k 超过 n。

还是拿 a[3] += 10 举例：

![图4 更新路径 3 → 4 → 8](images/fig4.png)

第一步改 tree[3]：5 变 15；第二步 k = 3 + 1 = 4，tree[4] 从 16 变 26；第三步 k = 4 + 4 = 8，tree[8] 从 64 变 74；再下一步 8 + 8 = 16 越界，停。

为什么是这三格？因为管到 3 的区间只有 [3,3]、[1,4]、[1,8]，对应的正是 tree[3]、tree[4]、tree[8]。其它 tree 要么在 3 左边，要么管的段根本不跨过 3。

那凭什么 i += lowbit(i) 就一定能跳到“下一个管我的”？因为加上 lowbit 相当于把最低位的 1 往上进位，新区间的右端点变大、长度翻倍，左端点只会往左扩，原来那段自然被包进去了。

每爬一次，管辖长度至少翻倍，所以最多爬 logn 次。**更新 O(logn)，稳的**。还要记清一点：改的是 tree，不是原数组；原数组你自己维护，tree 只负责区间和。

具体实现就一个循环：

```java
public void add(int i, int delta) {
    if (i < 1 || i > n) {
        throw new IllegalArgumentException("下标从 1 开始");
    }
    for (int k = i; k <= n; k += lowbit(k)) {
        tree[k] += delta;
    }
}
```

### 查询：i -= lowbit(i) 一路下跳

查询 prefix(i) 就是反过来：从 i 出发，每次把最低位的 1 扣掉，把沿途的 tree 加起来。

(1) 从 k = i 出发，sum += tree[k]；
(2) 令 **k -= lowbit(k)**；
(3) k 变成 0 时停。

查 prefix(7)：

![图5 查询路径 7 → 6 → 4](images/fig5.png)

k=7，加上 tree[7]=13，管 [7,7]；k=7-1=6，加上 tree[6]=20，管 [5,6]；k=6-2=4，加上 tree[4]=16，管 [1,4]；k=4-4=0，停。13 + 20 + 16 = 49，正好是 1 到 7 的和。

那为什么直接加 tree[k]，而不是一个个加 a？因为 tree[k] 存的是一整段的和，加一次顶一段，少加一段就漏数了。

看图底下那一条：三段拼起来严丝合缝。查询好比把一张纸条按 lowbit 撕开，**每次减 lowbit，就是撕掉最右边的一段**，撕到 0 正好撕完。每步最多 logn 段，**查询也是 O(logn)**。

那区间和呢？prefix(r) - prefix(l-1) 呗。比如 range(2,5) = prefix(5) - prefix(1) = 25 - 1 = 24，和直接相加 3+5+7+9 的结果一样。树状数组里没有专门存区间和的地方，全靠两个前缀和作差，**这也是它只认“可逆运算”的原因**。

```java
public int prefixSum(int i) {
    int sum = 0;
    for (int k = i; k > 0; k -= lowbit(k)) {
        sum += tree[k];
    }
    return sum;
}

public int rangeSum(int l, int r) {
    return prefixSum(r) - prefixSum(l - 1);
}
```

### 完整代码与真实输出

把建树、更新、查询拼起来，就是下面这个类。建树没有一个个 add，而是**从下往上把每段整块交给父节点**，一趟 O(n)：每个 tree[i] 先装好自己这一格，再把整段甩给 i + lowbit(i)，等轮到父节点时，孩子们早就加完了。

```java
import java.util.Arrays;

/**
 * @author bigsai
 */
public class FenwickTree {
    private final int n;          //原数组长度
    private final int[] tree;     //tree[i] 管 [i-lowbit(i)+1, i]，下标从 1 开始

    public FenwickTree(int[] nums) {
        this.n = nums.length;
        this.tree = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            tree[i] += nums[i - 1];              //先把自己这一格放进来
            int parent = i + lowbit(i);
            if (parent <= n) {
                tree[parent] += tree[i];         //再整段交给上一层
            }
        }
    }

    public static int lowbit(int x) {
        return x & -x;
    }

    public void add(int i, int delta) {
        for (int k = i; k <= n; k += lowbit(k)) {
            tree[k] += delta;                    //管到 i 的树节点，一个都跑不掉
        }
    }

    public int prefixSum(int i) {
        int sum = 0;
        for (int k = i; k > 0; k -= lowbit(k)) {
            sum += tree[k];                      //每次剥掉最低位的 1
        }
        return sum;
    }

    public int rangeSum(int l, int r) {
        return prefixSum(r) - prefixSum(l - 1);  //大前缀减小前缀
    }

    public int[] tree() {
        return Arrays.copyOf(tree, n + 1);       //tree[0] 空着，方便对照
    }

    public static long countInversions(int[] nums) {
        int n = nums.length;
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        int m = 0;
        for (int i = 0; i < n; i++) {
            if (i == 0 || sorted[i] != sorted[i - 1]) {
                sorted[m++] = sorted[i];         //原地去重，值相同的用同一个名次
            }
        }
        int[] bit = new int[m + 1];
        long count = 0;
        for (int i = n - 1; i >= 0; i--) {       //从右往左扫
            int rank = lowerBound(sorted, m, nums[i]) + 1;
            count += query(bit, rank - 1);       //右边比它小的
            update(bit, rank, 1);                //再把自己记进去
        }
        return count;
    }

    private static int lowerBound(int[] arr, int len, int target) {
        int lo = 0, hi = len - 1;
        while (lo <= hi) {
            int mid = (lo + hi) >>> 1;
            if (arr[mid] < target) {
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return lo;
    }

    private static void update(int[] bit, int i, int delta) {
        for (int k = i; k < bit.length; k += lowbit(k)) {
            bit[k] += delta;
        }
    }

    private static int query(int[] bit, int i) {
        int sum = 0;
        for (int k = i; k > 0; k -= lowbit(k)) {
            sum += bit[k];
        }
        return sum;
    }

    public static void main(String[] args) {
        int[] nums = {1, 3, 5, 7, 9, 11};
        FenwickTree fenwick = new FenwickTree(nums);
        System.out.println("原数组: " + Arrays.toString(nums));
        System.out.println("tree 内部: " + Arrays.toString(fenwick.tree()));
        System.out.println("prefix(4) = " + fenwick.prefixSum(4));
        System.out.println("range(2,5) = " + fenwick.rangeSum(2, 5));

        nums[1] += 10;                 //a[2] 从 3 变成 13(下标从 1 数)
        fenwick.add(2, 10);
        System.out.println();
        System.out.println("a[2] += 10 后: " + Arrays.toString(nums));
        System.out.println("tree 内部: " + Arrays.toString(fenwick.tree()));
        System.out.println("prefix(4) = " + fenwick.prefixSum(4));
        System.out.println("range(2,5) = " + fenwick.rangeSum(2, 5));

        int[] arr = {5, 2, 6, 1};
        System.out.println();
        System.out.println("逆序对 " + Arrays.toString(arr) + " = " + countInversions(arr));
    }
}
```

跑一下 main(代码里用 6 个数，图里用 8 个，因为 8 是 2 的幂，层次看得最全)：

> 原数组: [1, 3, 5, 7, 9, 11]
> tree 内部: [0, 1, 4, 5, 16, 9, 20]
> prefix(4) = 16
> range(2,5) = 24
>
> a[2] += 10 后: [1, 13, 5, 7, 9, 11]
> tree 内部: [0, 1, 14, 5, 26, 9, 20]
> prefix(4) = 26
> range(2,5) = 34
>
> 逆序对 [5, 2, 6, 1] = 4

几个关键点：prefix(4) = 16，range(2,5) = 24；a[2] 从 3 改成 13 后，prefix(4) = 26，range(2,5) = 34。tree 内部从 [0,1,4,5,16,9,20] 变成 [0,1,14,5,26,9,20]，只有 tree[2]、tree[4] 动了，和 2 → 4 的爬升路径对得上。

### 小试牛刀：逆序对

树状数组最经典的应用，就是数逆序对：i < j 但 a[i] > a[j]，问有多少对。

暴力两两比较 O(n²)，n=1e5 直接凉。换个角度：**从右往左扫，每遇到一个数，就数右边已经出现过、而且比它小的数**。

可数值可能很大甚至是负数，tree 装不下怎么办？**离散化**：排序去重，把每个值换成它的名次，值的大小关系不变，名次一定落在 1..n。比如 5 和 6 换成 3 和 4，谁大谁小一目了然；重复值共用一个名次，靠 query(rank-1) 避开。

拿 [5, 2, 6, 1] 走一遍：

![图6 逆序对：从右往左统计](images/fig6.png)

名次是 5→3、2→2、6→4、1→1。从右往左，1 的名次是 1，右边没人，query(0)=0，插入 1；6 的名次是 4，问 query(3)=1，插入 4；2 的名次是 2，问 query(1)=1，插入 2；5 的名次是 3，问 query(2)=2，插入 3。合计 0+1+1+2 = 4。

每个数问一次、插一次，都是 O(logn)，总共 O(nlogn)。核心循环就这几行：

```java
for (int i = n - 1; i >= 0; i--) {       //从右往左扫
    int rank = lowerBound(sorted, m, nums[i]) + 1;
    count += query(bit, rank - 1);       //右边比它小的
    update(bit, rank, 1);                //再把自己记进去
}
```

两个**需要注意**的坑：

- 问的是 **query(rank - 1)**，不是 query(rank)，否则会把相等的数也算成逆序对；
- 逆序对最多 n(n-1)/2，n=1e5 时约 50 亿，**int 装不下，返回值要用 long**。

### 和线段树比，选哪个？

树状数组和线段树都能做“单点改 + 区间查”，但脾气不一样。

- 树状数组：代码二三十行，常数小，跑得快，只能做**可逆合并**的运算，比如求和、异或；
- 线段树：代码长一截，常数大一些，但能维护最大值、区间加、区间赋值，带 lazy 什么都能干。

所以选型很简单：**能用树状数组就别掏线段树**，又短又快；一旦涉及区间赋值、区间最值这种不能靠作差糊弄的操作，那就得上线段树。

复杂度上，两者单次操作都是 O(logn)，空间都是 O(n)，差距主要在代码长度和常数。树状数组的常数小，是因为它只做加法和下标跳转，没有递归、没有懒标记。

树状数组的本事不止这些。搭配差分，它还能做“区间加、单点查”；用两个树状数组，甚至能凑出“区间加、区间和”。不过那都是变形，核心还是今天这套上爬下跳。

### 结语

到这里，树状数组这条线就顺了：从"改不动的前缀和"出发，用 lowbit 把前缀和拆成 logn 段，弄清 tree[i] 管 [i-lowbit(i)+1, i]，更新上爬、查询下跳，最后拿它数逆序对。空间只多一个等长的 tree，O(n)。

可要是题目把"单点改"换成"区间加"，再问"区间和"呢？一个树状数组就不够用了：要么请出差分，要么两个树状数组配合；再复杂一点，就该线段树出场了。

面试里遇到"单点修改 + 区间求和"，也别急着写线段树，先甩一个树状数组过去，二十行收工。
