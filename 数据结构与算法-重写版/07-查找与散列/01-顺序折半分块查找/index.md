# 数据结构与算法—顺序查找、折半查找与分块查找(附二分边界模板)

数据存进数组只是第一步，真正天天要干的活是把它找出来。很多人觉得查找没啥可讲：顺序查找谁不会，折半查找早背下来了。可真到面试手写，`low`、`high`、`mid` 一摆，边界立刻乱套：要么死循环，要么答案就在眼前却返回 -1。

二分难的不是"分"，是**把区间定死、把边界收干净**。这篇把顺序、折半、分块三种查找一起过，再送你 lowerBound 和 upperBound 两个模板，看完至少能一眼看出二分的错写在哪。

### 顺序查找：没规矩，那就从头问

顺序查找最朴素：从第一个元素开始，挨个和 target 比，相等就返回下标，比完一圈没有就返回 -1。

它就像在通讯录里找一个只记得名字的人，只能一页一页翻过去(累是累，但管用)。

具体实现代码为：

```java
static int sequentialSearch(int[] a, int target) {
    for (int i = 0; i < a.length; i++) {
        if (a[i] == target) {
            return i;              //找到就交差
        }
    }
    return -1;                     //问完一圈都没有
}
```

拿 `[1,3,5,7,9,11,13]` 找 9 走一遍：

![图1 顺序查找逐个比对](images/fig1.png)

红色的 `i` 从 0 号位一路问过去，前四个都不是，走到 4 号位才碰上 9。灰色格子是已经问过、可以排除的，剩下的青色格子还没轮到。

**顺序查找不挑数据**，有序无序都能用，代价是最坏比较 n 次，平均 (n+1)/2 次，复杂度 **O(n)**。数据几万个还扛得住；上百万还每次扫一遍，那就很慢很慢了。

如果查得特别频繁，还可以在数组头部放一个哨兵 target，从后往前比，循环里只判断相等，省掉越界检查(知道有这回事就行)。

### 折半查找：每次砍掉一半

数据一旦有序，就不必从头问了。折半查找每次拿中间元素比一下：比 target 小，左半边整个扔掉；比 target 大，右半边扔掉。

这不就是小时候的猜数字游戏嘛：你说"大了"，我就往小里猜，范围一次砍一半，十次以内必中。

拿 `[1,3,5,7,9,11,13]` 找 13，三步收工：

![图2 折半查找三步缩小范围](images/fig2.png)

第一步 `low=0, high=6, mid=3`，`a[3]=7 < 13`，0~3 全排除，`low` 跳到 4；第二步 `mid=5`，`a[5]=11` 还是小，`low` 跳到 6；第三步 `low=high=6`，`mid=6`，正好是 13。mid 摊摊手："一半不可能，我直接砍掉。"

迭代版实现代码为：

```java
static int binarySearch(int[] a, int target) {
    int low = 0;
    int high = a.length - 1;       //闭区间 [low, high]
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (a[mid] == target) {
            return mid;
        } else if (a[mid] < target) {
            low = mid + 1;         //mid 比过了，大胆排除
        } else {
            high = mid - 1;
        }
    }
    return -1;
}
```

这里有个细节：为什么写 `low + (high - low) / 2`，不写 `(low + high) / 2`？因为 low 和 high 都是十几亿时，两者一加就超过 int 的上限，变成负数，mid 成了负下标，直接数组越界。**先减后加，`high - low` 最多是一个数组长度，稳稳落在 int 范围内**。JDK 的 `Arrays.binarySearch` 用的是 `(low + high) >>> 1`，无符号右移一位，效果一样。

递归版思路一模一样，只是把"改指针"换成"缩参数"：

```java
static int binarySearchRec(int[] a, int low, int high, int target) {
    if (low > high) {
        return -1;                 //区间空了，收工
    }
    int mid = low + (high - low) / 2;
    if (a[mid] == target) {
        return mid;
    }
    if (a[mid] < target) {
        return binarySearchRec(a, mid + 1, high, target);
    }
    return binarySearchRec(a, low, mid - 1, target);
}
```

复杂度是 **O(logn)**：n 每次减半，最多比较 log₂n + 1 次。2¹⁰ 才 1024，2²⁰ 接近一百万，也就是说一百万数据二十步左右就锁定(这就是 log 的可怕之处)。前提只有一个：**数组必须有序**。递归版代码短，但每层调用都要压栈，空间是 O(logn)；迭代版只用几个变量，空间 O(1)。

另外，折半要求数据能随机访问：数组按下标取数是 O(1)，链表想拿到中间节点得先走一半，二分反而更慢。

那我把数据先排好序，不就一劳永逸了？

当然不可以。排序本身要 O(nlogn)，更麻烦的是后续插入：往有序数组里插一个数，后面所有人都得挪窝，一次 O(n)。**查得多、改得少，折半才划算**。

### 二分边界模板：lowerBound 与 upperBound

真正干活时，数组里往往有重复元素。这时候"找到 5"没意义，业务要的是"第一个 5"或"最后一个 5"。

lowerBound 找**第一个 ≥ target 的位置**，upperBound 找**第一个 > target 的位置**。看 `[2,2,2,3,3,5]`：

![图3 lowerBound 与 upperBound 的边界](images/fig3.png)

三个 2 占了 0、1、2 号位：lowerBound(2) 指向 0，upperBound(2) 指向第一个 3 的位置 3，两者一减 `3-0=3`，正好是 2 出现的次数。lowerBound(3) 也是 3，upperBound(3) 指向 5 的位置 5。

两个模板只差一个符号：

```java
//第一个 >= target 的下标，找不到返回 n
static int lowerBound(int[] a, int target) {
    int low = 0;
    int high = a.length;           //半开区间 [low, high)
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (a[mid] < target) {
            low = mid + 1;         //mid 和它左边都不够格
        } else {
            high = mid;            //mid 可能是答案，留着
        }
    }
    return low;
}

//第一个 > target 的下标，找不到返回 n
static int upperBound(int[] a, int target) {
    int low = 0;
    int high = a.length;
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (a[mid] <= target) {    //等于也要往右走
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}
```

记法很简单：**`<` 是 lower，`<=` 是 upper**，判断成立就往右走。返回的 `low` 是第一个"合格"的位置，找不到时等于 n，正好当下标插入点；数组下标从 0 开始，n 就是末尾。

区间为什么用半开 `[low, high)`，跟前面的闭区间不一样？

因为半开区间的"空"只有一种写法 `low == high`，循环条件统一是 `low < high`，不用纠结 `mid-1` 还是 `mid`。**区间定了，循环条件和收缩方式就跟着定了**，这就是模板不写错的关键。

### 三种写错的二分：死循环与漏解

模板背得再熟，不如看看它怎么错。下面三种写法，都是面试和刷题里的常客。

**错误一：闭区间配 `low < high`。** 拿 `[1,3,5,7,9,11,13]` 找 13，mid 依次落在 3、5，`low` 刚跳到 6，循环条件 `6 < 6` 不成立，直接返回 -1。13 明明在最后一个，却被漏掉了。

**错误二：半开区间配 `low <= high`。** 找 0 时，`high` 一路被压成 `mid`，最后 `low=high=0`，mid 永远是 0，循环转不停；要是找一个比所有数都大的值，mid 还能走到 `a.length`，直接数组越界。

**错误三：收缩写 `low = mid`。** 找 13 时 `low` 卡在 5、`high=6`，mid 算出 5，`11 < 13` 又把 `low` 设回 5，区间再也缩不动，死循环。

三种错误，病根是同一个：**区间、循环条件、收缩方式没配套**。

闭区间 `[low, high]` 配 `low <= high`，收缩写 `mid ± 1`；半开区间 `[low, high)` 配 `low < high`，收缩写 `high = mid`。再加一句：**mid 比过了就必须排除，没比过的才留着**。下笔前先问自己一句：我的区间是闭的还是半开的，比背十遍模板都管用。

### 分块查找：块间有序，块内随便

折半虽快，可它要求整个数组有序，插入一次就得搬一堆人。有没有折中：**不用全有序，查找又比 O(n) 快**？

有，分块查找。它把数组切成若干块，规矩只有一条：**第 i 块的最大值，必须小于第 i+1 块的最小值**。块与块之间有序，块内部随便站。

这就像图书馆找书：先看楼层指示牌，确定在哪一层，再到那层的书架上挨本找。指示牌就是**索引表**，每块记一个最大值。

![图4 分块查找的索引表与三个块](images/fig4.png)

上图 12 个数分成 3 块，每块 4 个。索引表里存着每块的最大值 33、45、60 和起始下标 0、4、8。注意块内是乱的：第一块 24、18、9、33 谁也不服谁，但整块都小于第二块最小的 36。

查找分两步：先查索引表，确定 target 可能在哪一块；再进那一块顺序查。

![图5 分块查找的查找路径](images/fig5.png)

例如找 38：第一步拿 38 和索引表的 33 比，38 更大，说明不在第 0 块，整块跳过，灰色格子就是被跳过的；第二步和 45 比，38 ≤ 45，锁定第 1 块；第三步在块内挨个比，41 不是，38 是，返回下标 5。索引表的 45 发话了："33 都拦不住你，那就在我这块翻吧。"

分块查找的代码分两段，先建索引表，再进块里找：

```java
static int blockSearch(int[] a, int target) {
    int n = a.length;
    int blockSize = (int) Math.ceil(Math.sqrt(n));   //块大小约等于 √n
    int blockCount = (n + blockSize - 1) / blockSize;
    int[] indexMax = new int[blockCount];            //索引表：每块最大值
    for (int b = 0; b < blockCount; b++) {
        int start = b * blockSize;
        int end = Math.min(start + blockSize, n);
        int max = a[start];
        for (int i = start + 1; i < end; i++) {
            if (a[i] > max) {
                max = a[i];
            }
        }
        indexMax[b] = max;
    }
    int b = 0;
    while (b < blockCount && target > indexMax[b]) {
        b++;                       //整块都比 target 小，跳过
    }
    if (b == blockCount) {
        return -1;
    }
    int start = b * blockSize;
    int end = Math.min(start + blockSize, n);
    for (int i = start; i < end; i++) {
        if (a[i] == target) {
            return i;              //块内只能老实挨个比
        }
    }
    return -1;
}
```

为什么是 O(√n)？设 n 个元素分成 b 块、每块 s 个，索引表最多比 b 次，块内最多比 s 次，总共 b+s。由 `b*s=n`，当 b=s=√n 时 b+s 最小，约 2√n。**所以分块查找的量级是 O(√n)**：一万个数据最多比两百次左右，比顺序的一万次强太多。索引表改用折半查，前面 b 次能压到 logb，但块内 s 次省不掉。

### 插值查找与选型对比

插值查找是折半的变种，mid 不再取正中，而是按比例猜：

```java
int mid = low + (target - a[low]) * (high - low) / (a[high] - a[low]);
```

就像查字典，找 "z" 开头的字不会翻到中间，而是直接往后估。**数据分布均匀时，它平均 O(loglogn)**，比折半还快一丢丢；数据一边挤一边空，就退化成 O(n)。实际写的时候先判 `target` 越界和 `a[high] == a[low]`，乘法用 `long`，再把 `mid` 夹在 `[low, high]` 内，否则会负下标或越界。

四种查找怎么选：

![图6 四种查找的对比与选型](images/fig6.png)

一句话总结：**先看数据有没有序，再看你是查得多还是改得多**。

| 查找 | 有序性要求 | 时间复杂度 | 适用场景 |
|---|---|---|---|
| 顺序查找 | 无 | O(n) | 数据少、无序、频繁插入 |
| 折半查找 | 全部有序 | O(logn) | 静态数据、查多改少 |
| 分块查找 | 块间有序，块内无序 | O(√n) | 插入较多，只维护块间有序 |
| 插值查找 | 有序且分布均匀 | 平均 O(loglogn)，最坏 O(n) | 学号、电话这类均匀数值 |

### 完整代码与运行结果

把上面的方法装进一个类，加上 main 跑一遍：

```java
import java.util.Arrays;

/**
 * @author bigsai
 */
public class SearchDemo {

    //顺序查找：无序也能用，从头挨个问
    static int sequentialSearch(int[] a, int target) {
        for (int i = 0; i < a.length; i++) {
            if (a[i] == target) {
                return i;              //找到就交差
            }
        }
        return -1;                     //问完一圈都没有
    }

    //折半查找(迭代)：闭区间 [low, high]
    static int binarySearch(int[] a, int target) {
        int low = 0;
        int high = a.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;   //先减后加，防止溢出
            if (a[mid] == target) {
                return mid;
            } else if (a[mid] < target) {
                low = mid + 1;         //mid 比过了，大胆排除
            } else {
                high = mid - 1;
            }
        }
        return -1;
    }

    //折半查找(递归)
    static int binarySearchRec(int[] a, int low, int high, int target) {
        if (low > high) {
            return -1;                 //区间空了，收工
        }
        int mid = low + (high - low) / 2;
        if (a[mid] == target) {
            return mid;
        }
        if (a[mid] < target) {
            return binarySearchRec(a, mid + 1, high, target);
        }
        return binarySearchRec(a, low, mid - 1, target);
    }

    //第一个 >= target 的下标，找不到返回 n
    static int lowerBound(int[] a, int target) {
        int low = 0;
        int high = a.length;           //半开区间 [low, high)
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (a[mid] < target) {
                low = mid + 1;         //mid 和它左边都不够格
            } else {
                high = mid;            //mid 可能是答案，留着
            }
        }
        return low;
    }

    //第一个 > target 的下标，找不到返回 n
    static int upperBound(int[] a, int target) {
        int low = 0;
        int high = a.length;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (a[mid] <= target) {    //等于也要往右走
                low = mid + 1;
            } else {
                high = mid;
            }
        }
        return low;
    }

    //分块查找：索引表里存每块的最大值
    static int blockSearch(int[] a, int target) {
        int n = a.length;
        int blockSize = (int) Math.ceil(Math.sqrt(n));   //块大小约等于 √n
        int blockCount = (n + blockSize - 1) / blockSize;
        int[] indexMax = new int[blockCount];
        for (int b = 0; b < blockCount; b++) {
            int start = b * blockSize;
            int end = Math.min(start + blockSize, n);
            int max = a[start];
            for (int i = start + 1; i < end; i++) {
                if (a[i] > max) {
                    max = a[i];
                }
            }
            indexMax[b] = max;
        }
        int b = 0;
        while (b < blockCount && target > indexMax[b]) {
            b++;                       //整块都比 target 小，跳过
        }
        if (b == blockCount) {
            return -1;
        }
        int start = b * blockSize;
        int end = Math.min(start + blockSize, n);
        for (int i = start; i < end; i++) {
            if (a[i] == target) {
                return i;              //块内只能老实挨个比
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] sorted = {1, 3, 5, 7, 9, 11, 13};
        System.out.println("有序数组：" + Arrays.toString(sorted));
        System.out.println("顺序查找 9：" + sequentialSearch(sorted, 9));
        System.out.println("顺序查找 8：" + sequentialSearch(sorted, 8));
        System.out.println("折半查找 13：" + binarySearch(sorted, 13));
        System.out.println("折半查找 6：" + binarySearch(sorted, 6));
        System.out.println("递归折半 11：" + binarySearchRec(sorted, 0, sorted.length - 1, 11));

        int[] dup = {2, 2, 2, 3, 3, 5};
        System.out.println("重复数组：" + Arrays.toString(dup));
        System.out.println("lowerBound(2)：" + lowerBound(dup, 2));
        System.out.println("upperBound(2)：" + upperBound(dup, 2));
        System.out.println("2 出现了 " + (upperBound(dup, 2) - lowerBound(dup, 2)) + " 次");
        System.out.println("lowerBound(3)：" + lowerBound(dup, 3));
        System.out.println("upperBound(3)：" + upperBound(dup, 3));
        System.out.println("lowerBound(4)：" + lowerBound(dup, 4));

        int[] blocks = {24, 18, 9, 33, 41, 38, 45, 36, 52, 60, 55, 49};
        System.out.println("分块数组：" + Arrays.toString(blocks));
        System.out.println("分块查找 38：" + blockSearch(blocks, 38));
        System.out.println("分块查找 50：" + blockSearch(blocks, 50));
        System.out.println("分块查找 24：" + blockSearch(blocks, 24));
    }
}
```

实际跑一遍：

> 有序数组：[1, 3, 5, 7, 9, 11, 13]
> 顺序查找 9：4
> 顺序查找 8：-1
> 折半查找 13：6
> 折半查找 6：-1
> 递归折半 11：5
> 重复数组：[2, 2, 2, 3, 3, 5]
> lowerBound(2)：0
> upperBound(2)：3
> 2 出现了 3 次
> lowerBound(3)：3
> upperBound(3)：5
> lowerBound(4)：5
> 分块数组：[24, 18, 9, 33, 41, 38, 45, 36, 52, 60, 55, 49]
> 分块查找 38：5
> 分块查找 50：-1
> 分块查找 24：0

对照输出看：折半找 13 落在下标 6，和图上第三步一致；重复数组里 lowerBound(2)=0、upperBound(2)=3，一减正好 3 个；分块找 38 返回 5，就是第二块里的第二个位置。

### 结语

到这里，顺序、折半、分块三种查找就讲完了。顺序查找不挑数据，折半查找靠有序把范围对半砍，分块查找用"块间有序、块内无序"做折中；二分真正难的不是"分"，而是边界：**区间、循环条件、收缩方式三者配套，mid 比过就排除**。

这几套模板都不长，坑全在差一的地方。笔者水平有限，文中若有疏漏，欢迎指正。
