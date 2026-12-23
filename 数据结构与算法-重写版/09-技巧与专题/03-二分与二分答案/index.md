# 数据结构与算法—二分与二分答案(边界模板、分割数组、运香蕉)

你有没有想过，二分查找的代码为什么总是"一看就会、一写就废"？思路三岁小孩都懂，一上边界就开始作妖，不是死循环就是差一。

更别提"二分答案"了：连个有序数组都不给你，让你对答案二分，很多人当场懵圈。

其实二分的骨架特别小，难的是**把区间定义死、把 check 写对**。这一篇就把这两件事捋顺，面试再让你手写，稳稳拿下。

### 二分查找：三步砍一半

先看最普通的二分。有序数组里找一个数，就像玩猜数字：你说一个中间值，对方只回"大了"或"小了"，每问一次，范围砍一半。**10 亿个数，最多问 30 次就能锁定**，这就是 O(logn) 的底气。

一个个比过去不也能找到？数据上亿时 O(n) 和 O(logn) 差着好几个数量级，面试官可不会等你扫完。

这里统一用**左闭右开区间 [left, right)**，循环条件写 `while (left < right)`，中间值写 `left + (right - left) / 2`。为什么这么写？左闭右开时空区间就是 left == right，天然好判断；减法写法也不会让两个大下标相加溢出。

具体看这组数据，在 [1,3,5,7,9,11,13] 里找 9：

![图1 二分查找三步缩区间](images/fig1.png)

第 1 步，left=0、right=7，mid=3，a[3]=7 小于 9，左半边连同 mid 都不可能，left=mid+1=4；第 2 步，mid=5，a[5]=11 大于 9，right=mid=5；第 3 步，mid=4，正好是 9，返回下标 4。三次，收工。

二分看着简单，真正的手感在"区间不变式"：每一轮开始时，目标一定还在 [left,right) 里。只要这个不变式成立，最后 left==right 时，要么正好命中，要么停在它该插入的位置。

要是找不到呢？循环结束时 left 停在第一个大于等于 target 的位置，这个位置刚好是 target 该插入的地方——后面的 lowerBound 就是直接把它返回。

### lowerBound 和 upperBound：只差一个等号

刷题很少让你"找一个数"，更多是找边界：第一个大于等于 target 的位置(lowerBound)，和第一个大于 target 的位置(upperBound)。数组里有重复元素时，这俩才是刚需。

拿 a=[1,2,2,2,4,5]、target=2 举例：

![图2 重复元素的两个边界](images/fig2.png)

lowerBound 要第一个 2，所以 a[mid] 等于 target 时不能停，得继续往左收：`right = mid`；只有 a[mid] < target 才 `left = mid + 1`。图中 mid=3 时 a[3]=2，right 收到 3；mid=1 时 a[1]=2，right 收到 1；mid=0 时 a[0]=1<2，left 挪到 1，最后返回 1。

upperBound 要第一个大于 2 的位置，条件改成 `a[mid] <= target` 就往右走：mid=3 时 left 挪到 4；mid=5 时 a[5]=5>2，right 收到 5；mid=4 时 a[4]=4>2，right 收到 4，最后落在 4。**两个模板只差一个等号：lowerBound 判 `<`，upperBound 判 `<=`**。

这就像查字典找第一个以某字母开头的词：翻到中间发现字母小了，就往后翻；发现刚好，也不能停，得继续往前确认是不是第一个。

代码几乎一样：

```java
//第一个 >= target 的位置；都不满足时返回 a.length
public static int lowerBound(int[] a, int target) {
    int left = 0, right = a.length;          //[left, right)
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (a[mid] < target) {
            left = mid + 1;                  //mid 太小，答案在右边
        } else {
            right = mid;                     //mid 可能是答案，保留
        }
    }
    return left;
}

//第一个 > target 的位置
public static int upperBound(int[] a, int target) {
    int left = 0, right = a.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (a[mid] <= target) {
            left = mid + 1;                  //小于等于都排除
        } else {
            right = mid;
        }
    }
    return left;
}
```

返回 left 万一是 a.length 呢？那说明所有数都小于 target，插入位置就在末尾，这是合法答案。想判断存不存在，再看一眼 `left < a.length && a[left] == target` 就行。**别拿 Java 的 `Arrays.binarySearch` 当 lowerBound，重复元素时它返回哪个下标可说不准**。

### 三种写死人的错误

背下模板只是第一步，面试官最爱看你在边界上翻车。三种错法，对照着看：

![图3 三种错误写法的区间变化](images/fig3.png)

**第一种，死循环**。循环写 `while (left <= right)`，更新却写 `left = mid`。当区间只剩 [3,4]、mid 落到 3 时，left 还是 3，区间一点没缩，下一轮一模一样，程序直接卡死。**只要分支里出现 `left = mid`，mid 就必须向上取整，而且循环条件得配 `left < right`；最省心的还是直接写 `left = mid + 1`**。

**第二种，漏解**。用闭区间 [left,right]，循环 `left < right`，本该 `right = mid` 却写成了 `right = mid - 1`。mid 正好是答案时，被这一减直接踢出区间。图里找 4，最后返回 3，差一，全错。

**第三种，越界**。`mid = (left + right) / 2`，两个下标都上十亿时，相加先溢出成负数，mid 变成负的，`a[mid]` 当场数组越界。改成 `left + (right - left) / 2`，先减后加，永远超不了。

看出来没？三种错法的根子都是**区间定义和更新方式没对齐**。模板固定成左闭右开，`left = mid + 1`、`right = mid`，这三口锅一个都甩不到你头上。

### 二分答案：不查数组，查答案

前面是"在数组里找值"，二分答案更狠：**要搜的不是数组下标，而是答案本身**。

前提是答案有单调性。比如求"最小的可行值"，小于答案的全不可行，大于等于答案的全可行，排成一条轴就是 false...false,true...true。**这条分界线，就是我们要找的答案**。它就像一排开关，前面全关，后面全开。

![图4 答案轴上的 false 与 true](images/fig4.png)

做法是把答案的范围 [low, high] 当区间，mid 就是"试一下这个答案"，check(mid) 告诉你行不行：

```java
int left = low, right = high;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (check(mid)) {
        right = mid;        //mid 可行，答案可能是它，往小找
    } else {
        left = mid + 1;     //mid 不可行，往大找
    }
}
return left;                //第一个可行的答案
```

图里 mid 探出头说："我试试 20，能切成 2 段？行，那我再往小找找。"(它倒是挺积极) 注意这里 `right = mid` 而不是 `mid - 1`，因为 mid 本身可能就是答案，不能丢。当然，low 不一定是可行值，high 必须是一个一定可行的上界，不然二分到最后也没答案。

如果题目求"最大的可行值"，把可行时的移动方向反过来。完整模板是：

```java
while (left < right) {
    int mid = left + (right - left + 1) / 2;   //向上取整，防死循环
    if (check(mid)) {
        left = mid;                             //mid 可行，答案至少是 mid
    } else {
        right = mid - 1;
    }
}
return left;
```

mid 必须向上取整，否则 `left = mid` 在只剩两个元素时会原地打转。

### 例题一：分割数组的最大值

光说不练假把式，看力扣 410《分割数组的最大值》：把数组切成 m 段非空连续子数组，让"最大的那段和"尽量小，求这个最小值。

答案的范围很好定：最小是数组最大值(一段至少得装下最大的数)，最大是整个数组的和。**范围有界，check 又单调，这就是标准的二分答案**。

check(mid) 怎么判？贪心切：从头累加，和一旦超过 mid 就切一刀，最后数一数切了几段。段数不超过 m，说明 mid 可行。mid 越大，每段能装的越多，段数只会更少，这就是单调性。

![图5 check(17) 与 check(18) 的切法](images/fig5.png)

以 nums=[7,2,5,10,8]、m=2 为例：mid=17 时，[7,2,5] 一队，10 单独一队，8 又得单独一队，3 段超了，false；mid=18 时，[7,2,5] 和 [10,8] 正好两段，true。所以答案不大于 18，继续往小试，最后落在 18。

为什么贪心切不会漏最优？每一段都尽量多装，切出来的段数就是最少的；段数最少都不超过 m，别的切法更不可能超过。

代码里 sum 用 long，溢出这事真不是吓唬人：

```java
public static int splitArray(int[] nums, int m) {
    long low = 0, high = 0;
    for (int num : nums) {
        low = Math.max(low, num);   //下限：最大的单个数
        high += num;                //上限：全部装进一段
    }
    while (low < high) {
        long mid = low + (high - low) / 2;
        if (canSplit(nums, mid, m)) {
            high = mid;             //能切，试试更小的最大值
        } else {
            low = mid + 1;
        }
    }
    return (int) low;
}

private static boolean canSplit(int[] nums, long limit, int m) {
    int parts = 1;
    long sum = 0;
    for (int num : nums) {
        if (sum + num > limit) {    //装不下，切一刀
            parts++;
            sum = num;
        } else {
            sum += num;
        }
    }
    return parts <= m;
}
```

复杂度是 O(n log(sum))，sum 是数组总和；每轮 check 扫一遍，二分 log(sum) 轮。

### 例题二：爱吃香蕉的珂珂

再看力扣 875《爱吃香蕉的珂珂》：piles 是每堆香蕉数，h 小时内吃完，求最小速度(根/小时)，吃不完一堆也得占一小时。

速度越快，用时越短，典型的单调递减。答案范围 [1, max(piles)]：最小 1，最大就是最大那堆，再快也得一小时。

![图6 速度与时间的单调递减](images/fig6.png)

check(speed) 就是算总时间：每堆需要 `(pile + speed - 1) / speed` 小时，累加不超过 h 就可行。图里 3 根/小时要 10 小时，false；4 根/小时刚好 8 小时，true。

注意 check 里一旦 hours 超过 h 就提前返回，别傻乎乎算完，数据大时这一句能省不少时间。

以 piles=[3,6,7,11]、h=8 为例，二分最后落在 4：

```java
public static int minEatingSpeed(int[] piles, int h) {
    int left = 1;
    int right = 0;
    for (int pile : piles) {
        right = Math.max(right, pile);   //速度再大也就这样
    }
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canFinish(piles, mid, h)) {
            right = mid;                 //吃得完，试试更慢
        } else {
            left = mid + 1;              //吃不完，必须加速
        }
    }
    return left;
}

private static boolean canFinish(int[] piles, int speed, int h) {
    long hours = 0;
    for (int pile : piles) {
        hours += (pile + (long) speed - 1) / speed;   //向上取整
        if (hours > h) {
            return false;                //已经超时，不用再算
        }
    }
    return true;
}
```

复杂度是 O(n log(maxPile))，和分割数组一个套路。

### 怎么判断能不能二分答案

你可能会问：怎么知道一道题能不能二分答案？盯住两个条件就够了：

- **答案范围有界**：能写出一个明确的 [low, high]，瞎猜也有边；
- **check 单调**：mid 可行之后，更大(或更小)的一侧全都可行，不会反复横跳。

两个都满足，基本就能二分。常见的信号是题目里出现"**最小化最大值**""**最大化最小值**""最少需要多少""最快多久"。要是 check 的结果一会儿 true 一会儿 false，那就别硬套，乖乖换 DP 或搜索。

范围怎么定？下界可能是 1、数组最大值、某个单个数；上界可能是总和，或者按题意推出来的上限。定得松一点没关系，只要不漏掉答案。

还有一个坑：**二分答案的复杂度是 O(n log(答案范围))**，check 里扫一遍是 O(n)，二分是 log(high-low)。答案范围上亿也不怕，log 一下也就三十来轮。

### 完整代码

把二分、边界和两道例题装进一个类，main 里各测一组：

```java
/**
 * @author bigsai
 */
public class BinarySearchDemo {

    //普通二分：找到返回下标，找不到返回 -1
    public static int binarySearch(int[] a, int target) {
        int left = 0, right = a.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (a[mid] < target) {
                left = mid + 1;
            } else if (a[mid] > target) {
                right = mid;
            } else {
                return mid;
            }
        }
        return -1;
    }

    //第一个 >= target 的位置
    public static int lowerBound(int[] a, int target) {
        int left = 0, right = a.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (a[mid] < target) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }

    //第一个 > target 的位置
    public static int upperBound(int[] a, int target) {
        int left = 0, right = a.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (a[mid] <= target) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }

    //最小化最大子数组和
    public static int splitArray(int[] nums, int m) {
        long low = 0, high = 0;
        for (int num : nums) {
            low = Math.max(low, num);
            high += num;
        }
        while (low < high) {
            long mid = low + (high - low) / 2;
            if (canSplit(nums, mid, m)) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        return (int) low;
    }

    private static boolean canSplit(int[] nums, long limit, int m) {
        int parts = 1;
        long sum = 0;
        for (int num : nums) {
            if (sum + num > limit) {
                parts++;
                sum = num;
            } else {
                sum += num;
            }
        }
        return parts <= m;
    }

    //最小吃香蕉速度
    public static int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = 0;
        for (int pile : piles) {
            right = Math.max(right, pile);
        }
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (canFinish(piles, mid, h)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    }

    private static boolean canFinish(int[] piles, int speed, int h) {
        long hours = 0;
        for (int pile : piles) {
            hours += (pile + (long) speed - 1) / speed;
            if (hours > h) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        int[] a = {1, 3, 5, 7, 9, 11, 13};
        System.out.println("binarySearch(a, 9) = " + binarySearch(a, 9));

        int[] dup = {1, 2, 2, 2, 4, 5};
        System.out.println("lowerBound(dup, 2) = " + lowerBound(dup, 2));
        System.out.println("upperBound(dup, 2) = " + upperBound(dup, 2));
        System.out.println("lowerBound(dup, 3) = " + lowerBound(dup, 3));

        int[] nums = {7, 2, 5, 10, 8};
        System.out.println("splitArray([7,2,5,10,8], 2) = " + splitArray(nums, 2));

        int[] piles = {3, 6, 7, 11};
        System.out.println("minEatingSpeed([3,6,7,11], 8) = " + minEatingSpeed(piles, 8));

        int[] piles2 = {30, 11, 23, 4, 20};
        System.out.println("minEatingSpeed([30,11,23,4,20], 6) = " + minEatingSpeed(piles2, 6));
    }
}
```

写个类测试一下看看：

> binarySearch(a, 9) = 4
> lowerBound(dup, 2) = 1
> upperBound(dup, 2) = 4
> lowerBound(dup, 3) = 4
> splitArray([7,2,5,10,8], 2) = 18
> minEatingSpeed([3,6,7,11], 8) = 4
> minEatingSpeed([30,11,23,4,20], 6) = 23

### 结语

到这里，二分与二分答案就讲完了。左闭右开的模板、lowerBound/upperBound 的一个等号、死循环/漏解/越界三种翻车现场，再加上分割数组和运香蕉两道例题，基本就是二分的全部家当。二分答案的 check 最好控制在 O(n)；如果 check 本身就要 O(nlogn)，整体会变成 O(nlogn logV)，先想想能不能线性判定。

模板就这么几行，翻车姿势倒能凑一桌；把这三种错法记住，下次手写至少不会在同一个坑里摔第二次。面试官让你手写二分，先把区间定义说清楚，再把 mid 写法讲一句，**这一步就已经赢一半了**。
