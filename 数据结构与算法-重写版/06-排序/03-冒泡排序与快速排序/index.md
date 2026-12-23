# 数据结构与算法—冒泡排序与快速排序(挖坑填数、三数取中)

冒泡大概是所有人写下的第一个排序：两层循环，相邻两个比大小，谁大谁往后挪，闭着眼都能敲出来。可一到快排，画风就变了：指针走着走着越界了，递归停不下来，或者跑完一看，数组只排好了一半。

快排不就是"小的放左边、大的放右边"吗，能有多难？难就难在**原地划分**这四个字：既要省空间，又要把每个数安排明白，指针稍微走快一步，坑就填错了。这篇就盯着这些坑写，看完你至少能搞定两件事：手写一个带提前退出的冒泡，和一个不会死循环、不会越界的快排。

### 冒泡：相邻比较，谁大谁往后挪

冒泡的思想一句话：**从左往右，相邻两个比大小，大的那个往右换一位**。走完一趟，最大的数就像气泡一样"冒"到了末尾。

这就像一群人按身高排队，教练只让相邻两人比个子，高的往后退一步；比到最后，最高的自然站到队尾。

我们先把一趟走完。拿 `[5,8,3,1,9,2,7,4]` 举例，j 从 0 扫到 6，每次只看 j 和 j+1：

![图1 冒泡第一趟：相邻比较与交换](images/fig1.png)

对着图走一遍：5 和 8 比，5 小，不动；8 和 3 比，8 大，换，数组变成 `[5,3,8,1,9,2,7,4]`；8 再和 1 比，换；8 和 9 比，终于老实了；接着 9 一路和 2、7、4 换，最后停在末尾。**一趟 7 次比较、5 次交换，最大值 9 落位**。

注意，9 不是"跳"到末尾的，而是一格一格换过去的。想一步到位？那是选择排序的思路；冒泡只认相邻交换。

一趟只干一件事：**把当前范围内最大的数送到末尾**。那第二趟呢？

当然是把剩下的数里最大的送到倒数第二。第二趟不用再看到最后一位，因为 9 已经定了；第三趟再少看一位……每趟的终点都往前缩一格。

![图2 冒泡多趟：尾巴越来越长](images/fig2.png)

上图四趟下来，橙色尾巴从 1 个长到 4 个。第 4 趟结束时，数组碰巧已经有序了，可算法自己并不知道，还会傻乎乎地跑第 5、6、7 趟。

都排好了还跑，不是白费力气吗？**加一个标志位就能让它提前收工**。

做法很简单：每趟开始时把 `changed` 置为 false，凡是发生交换就置 true；一趟下来如果还是 false，说明一个都没换，数组已经有序，直接 break。

![图3 提前退出：一趟没有交换就结束](images/fig3.png)

第 5 趟只扫前 3 对，3 次比较全是"不换"，`changed` 保持 false，循环立刻结束。**最好情况是数组本来有序，只跑一趟，O(n)**；最坏和平均还是 O(n²)。

冒泡的代码就两层循环，加一个标志位：

```java
public static void bubbleSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        boolean changed = false;              //每趟先假定没人换
        for (int j = 0; j < a.length - 1 - i; j++) {
            if (a[j] > a[j + 1]) {            //严格大于才换，相等不动，所以稳定
                int temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
                changed = true;
            }
        }
        if (!changed) {                       //一趟没交换，已经有序
            System.out.println("第" + (i + 1) + "趟没有交换，提前结束");
            break;
        }
        System.out.println("第" + (i + 1) + "趟: " + Arrays.toString(a));
    }
}
```

两个细节别写反：内层终点是 `a.length - 1 - i`，每趟少看一个；交换条件是 `>` 而不是 `>=`，相等不换，**冒泡才是稳定的**。空间只用了 temp，**O(1)**。

### 快排：选个基准，把数组分成两半

冒泡一趟只解决一个数，n 个数就要 n 趟，O(n²) 跑不掉。快排换了个思路：**随便挑一个基准 pivot，把比它小的都扔左边，比它大的都扔右边**；pivot 的位置一次就定死了，左右两段再各自重复。

这就像班主任按身高分两队：拉一个同学当标尺，比他矮的站左边，比他高的站右边；两队各自再拉标尺、再分。分到每队只剩一个人，全队就排好了。

这里的关键不是"分"，而是**怎么在原地分**。开两个新数组装小的和大的，当然可以，但每层都要额外 O(n) 空间，递归一路下来总分配量 O(nlogn)，峰值也有 O(n)，太败家。快排的招牌是**原地划分**，只借用几个指针。

### 挖坑填数：pivot 先腾个位置

假设还是取最左边的数当 pivot(先讲最朴素的版本，优化后面再说)。整个划分用"挖坑填数"五步：

(1) 把 `a[low]` 存进 `pivot`，low 位置空出来，当成一个**坑**；
(2) high 从右往左找**第一个小于 pivot** 的数，填进左坑；
(3) low 从左往右找**第一个大于 pivot** 的数，填进右坑；
(4) 重复 (2)(3)，直到 low 和 high 相遇；
(5) 把 pivot 填进相遇的位置，返回这个下标。

**为什么必须 high 先走？** pivot 在最左边，最后相遇的位置要放一个**不大于 pivot** 的数。high 先走，停下时它指向的数一定 ≤ pivot；low 先走，停下时可能指向 > pivot 的数，填进 0 号坑就错了。

我们先看第 1 步。pivot=5，low=0，high=7：

![图4 挖坑第1步：high 从右找小](images/fig4.png)

5 被存进变量，0 号位成了一个坑；high 从 7 号位往左看，第一个 4 就小于 5，停住，把 4 填进 0 号坑。数组变成 `[4,8,3,1,9,2,7,坑]`，**坑换到了 7 号位**。4 在心里嘀咕："我比 pivot 小，我该去左边！"

接着轮到 low。low 从 0 往右找大于 5 的数：

![图5 挖坑第2步：low 从左找大](images/fig5.png)

4 不大于 5，过；8 大于 5，停。把 8 填进 7 号坑，数组变成 `[4,坑,3,1,9,2,7,8]`，坑又换到 1 号位。8 还挺有理："我比 pivot 大，右边才是我的位置！"

然后又是 high：8、7 都大于 5，跳过，2 小于 5，填进 1 号坑；low：2、3、1 都小于 5，跳过，9 大于 5，填进 5 号坑。此时 low=high=4，循环结束，只剩 4 号位一个坑。

你会发现，坑永远只有一个：填了左边，右边成坑；填了右边，左边成坑，**这不就是接力赛嘛**。

光看文字容易晕，我们把每一步的数组状态摆出来：

| 步骤 | 动作 | 数组状态(坑的位置) |
|---|---|---|
| 开始 | 取出 pivot=5 | 5 8 3 1 9 2 7 4(坑在 0) |
| 1 | high 找到 4 | 4 8 3 1 9 2 7 坑(坑在 7) |
| 2 | low 找到 8 | 4 坑 3 1 9 2 7 8(坑在 1) |
| 3 | high 找到 2 | 4 2 3 1 9 坑 7 8(坑在 5) |
| 4 | low 找到 9 | 4 2 3 1 坑 9 7 8(坑在 4) |
| 5 | 相遇，pivot 归位 | 4 2 3 1 5 9 7 8 |

最后一步，把 pivot 填回 4 号坑：

![图6 pivot 归位前后对比](images/fig6.png)

归位后左边 `[4,2,3,1]` 全小于 5，右边 `[9,7,8]` 全大于 5，**5 的最终位置就这么定了，以后都不用再动它**。

为什么非要挖坑，直接交换不行吗？交换也能做，但每次交换要三次赋值，还得处理相遇点的边界；挖坑每次只搬一个数，最后补一次 pivot，**赋值更少，边界也更干净**。

具体实现代码为：

```java
public static int partition(int[] a, int low, int high) {
    int pivot = a[low];                      //挖出基准，low 位置成坑
    while (low < high) {
        while (low < high && a[high] >= pivot) {
            high--;                          //右指针找小于 pivot 的
        }
        a[low] = a[high];                    //填左坑，high 位置成新坑
        while (low < high && a[low] <= pivot) {
            low++;                           //左指针找大于 pivot 的
        }
        a[high] = a[low];                    //填右坑，low 位置成新坑
    }
    a[low] = pivot;                          //相遇，pivot 归位
    return low;
}
```

这里有两个**最容易翻车**的地方：

- 内层两个 while 都必须带 `low < high`，否则 high 一路减到 -1，或者 low 冲过头，**数组越界**；
- 填坑的赋值是 `a[low] = a[high]`，不是交换。先想清楚"坑在哪"，再决定谁填谁。

### 递归：左右两段各自再来一遍

pivot 归位后，数组被切成三段：左段、pivot、右段。左段和右段互不影响，各自再快排一次就行：

```java
public static void quickSort(int[] a, int low, int high) {
    if (low >= high) {
        return;                              //区间只剩 0 或 1 个数，天然有序
    }
    int pivotIndex = partition(a, low, high);
    quickSort(a, low, pivotIndex - 1);       //左段
    quickSort(a, pivotIndex + 1, high);      //右段
}
```

递归出口为什么写 `low >= high`，写 `low > high` 行不行？写 `>` 也能跑，但 `low == high` 时还要白进一次 partition，多一次函数调用，没必要。

拿刚才的例子继续分，整个划分过程就是一棵树：

![图7 快排递归划分树](images/fig7.png)

根节点 pivot=5 落在 4 号位；左段 `[4,2,3,1]` 选 4，落到段内 3 号位；右段 `[9,7,8]` 选 9，落到段内 2 号位；再往下，`[1,2,3]` 选 1、`[8,7]` 选 8……每个节点只负责把自己的 pivot 放对，放完就交给左右孩子。

### 复杂度：平均 O(nlogn)，最坏 O(n²)

快排每一层把各段加起来，正好扫过整个数组，代价 O(n)；如果每次都能把区间对半切，树高就是 logn，总代价 **O(nlogn)**。

可要是切歪了呢？**最坏情况 O(n²)**，而且触发条件很气人：数组已经有序，你还固定取端点当 pivot。

![图8 最坏情况：有序数组 + 端点 pivot 退化成链表](images/fig8.png)

看 `[1,2,3,4,5,6,7,8]`：pivot 取 1，左段为空，右段 7 个数；再取 2，右段 6 个……每次只切掉一个数，递归树退化成一条链。pivot 要和剩下的每个数比一遍，累计 7+6+…+1 = 28 次，也就是 n(n-1)/2，**O(n²)**；递归深度 7，栈空间从 O(logn) 涨到 **O(n)**。

现实里谁会拿有序数组去快排？排序前数据常常就是"基本有序"的，比如从数据库按时间读出来的一批记录，这时候朴素快排正好踩坑。

怎么救？三个常用招数：

- **随机 pivot**：每次随机选一个位置，换到 low 再划分。有序数组再也占不到便宜，最坏情况变成概率事件；
- **三数取中**：看 `a[low]`、`a[mid]`、`a[high]`，取中间大小的那个当 pivot。专治"两端是极值"的有序数组，代价只是三次比较；
- **小区间插入排序**：区间长度小于 47 时，递归开销比比较还大，直接插排收尾更快(Java 8 的 `Arrays.sort` 对基本类型用的双轴快排就用了这个阈值)。

本文代码选**三数取中**：先比三次，把中位数换到 low，后面的挖坑逻辑一个字都不用改。

三数取中的版本长这样：

```java
public static void quickSort(int[] a) {
    quickSort(a, 0, a.length - 1);
}

private static void quickSort(int[] a, int low, int high) {
    if (low >= high) {
        return;
    }
    int mid = low + (high - low) / 2;        //三数取中，防有序数组退化
    if (a[mid] < a[low]) swap(a, mid, low);  //三行比较 = 给三个数排序
    if (a[high] < a[low]) swap(a, high, low);
    if (a[high] < a[mid]) swap(a, high, mid); //走完 a[low] ≤ a[mid] ≤ a[high]
    swap(a, mid, low);                       //中位数在 mid，换到 low 当 pivot
    int pivotIndex = partition(a, low, high);
    quickSort(a, low, pivotIndex - 1);
    quickSort(a, pivotIndex + 1, high);
}
```

前面几张图是按"取最左"画的，所以根是 5；换成三数取中后，这组数据第一次会选 4，但挖坑填数的过程和递归结构完全一样。

还有个常被忽略的点：**快排是不稳定的**。划分时 high 把后面的小数往前扔，相同的两个数很可能被拆散，顺序就保不住了。冒泡稳定、快排不稳定，面试问起来别答反。

空间上，快排没有开新数组，但递归要用栈：平均 **O(logn)**，最坏 O(n)。这也解释了为什么"递归深度"值得单独优化。

把两个算法的账放在一起：

| 排序 | 平均 | 最坏 | 最好 | 空间 | 稳定 |
|---|---|---|---|---|---|
| 冒泡 | O(n²) | O(n²) | O(n) | O(1) | 稳定 |
| 快排 | O(nlogn) | O(n²) | O(nlogn) | O(logn)~O(n) | 不稳定 |

面试问稳定性，直接看最后一列。

### 完整代码与运行结果

把冒泡、快排、划分拼在一起，写个类测试一下：

```java
import java.util.Arrays;

public class ExchangeSort {

    public static void bubbleSort(int[] a) {
        for (int i = 0; i < a.length - 1; i++) {
            boolean changed = false;              //每趟先假定没人换
            for (int j = 0; j < a.length - 1 - i; j++) {
                if (a[j] > a[j + 1]) {            //严格大于才换，相等不动，所以稳定
                    int temp = a[j];
                    a[j] = a[j + 1];
                    a[j + 1] = temp;
                    changed = true;
                }
            }
            if (!changed) {                       //一趟没交换，已经有序
                System.out.println("第" + (i + 1) + "趟没有交换，提前结束");
                break;
            }
            System.out.println("第" + (i + 1) + "趟: " + Arrays.toString(a));
        }
    }

    public static void quickSort(int[] a) {
        quickSort(a, 0, a.length - 1);
    }

    private static void quickSort(int[] a, int low, int high) {
        if (low >= high) {
            return;                              //区间只剩 0 或 1 个数，天然有序
        }
        int mid = low + (high - low) / 2;        //三数取中，专治有序数组
        if (a[mid] < a[low]) swap(a, mid, low);
        if (a[high] < a[low]) swap(a, high, low);
        if (a[high] < a[mid]) swap(a, high, mid);
        swap(a, mid, low);                       //中位数换到 low，交给 partition
        int pivotIndex = partition(a, low, high);
        quickSort(a, low, pivotIndex - 1);       //左段
        quickSort(a, pivotIndex + 1, high);      //右段
    }

    public static int partition(int[] a, int low, int high) {
        int pivot = a[low];                      //挖出基准，low 位置成坑
        while (low < high) {
            while (low < high && a[high] >= pivot) {
                high--;                          //右指针找小于 pivot 的
            }
            a[low] = a[high];                    //填左坑，high 位置成新坑
            while (low < high && a[low] <= pivot) {
                low++;                           //左指针找大于 pivot 的
            }
            a[high] = a[low];                    //填右坑，low 位置成新坑
        }
        a[low] = pivot;                          //相遇，pivot 归位
        return low;
    }

    private static void swap(int[] a, int i, int j) {
        int temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }

    public static void main(String[] args) {
        int[] a = {5, 8, 3, 1, 9, 2, 7, 4};
        System.out.println("冒泡排序，初始: " + Arrays.toString(a));
        bubbleSort(a);

        int[] b = {5, 8, 3, 1, 9, 2, 7, 4};
        quickSort(b);
        System.out.println("快排结果: " + Arrays.toString(b));
    }
}
```

运行结果：

> 冒泡排序，初始: [5, 8, 3, 1, 9, 2, 7, 4]
> 第1趟: [5, 3, 1, 8, 2, 7, 4, 9]
> 第2趟: [3, 1, 5, 2, 7, 4, 8, 9]
> 第3趟: [1, 3, 2, 5, 4, 7, 8, 9]
> 第4趟: [1, 2, 3, 4, 5, 7, 8, 9]
> 第5趟没有交换，提前结束
> 快排结果: [1, 2, 3, 4, 5, 7, 8, 9]

冒泡第 5 趟一次没换，直接收工；快排的结果和冒泡一致，都是 `[1,2,3,4,5,7,8,9]`——原数组里本来就没有 6，不是排丢了。

### 结语

到这里，冒泡和快排就讲完了。冒泡靠相邻交换，一趟定一个最大值，加个 flag 最好能到 O(n)；快排靠挖坑填数，一趟把 pivot 送到最终位置，平均 O(nlogn)，最坏 O(n²)。

面试让你手写快排，记住三句话：**内层 while 必须带 low < high；填坑不是交换；递归出口写 low >= high**。这三句不出错，基本就不会死循环、不会越界了。但**大量重复元素**会让划分极端不平衡，递归深度涨到 O(n)，工程上要用三路划分或随机化。

代码不长，坑不少——指针谁先走、坑填哪边、边界带不带等号，我都在上面替你标出来了。真到自己写，最好先拿 `[5,5,5]` 和 `[1,2,3]` 两组数据各跑一遍，能过再谈优化。
