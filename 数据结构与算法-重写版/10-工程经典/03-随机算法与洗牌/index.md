# 数据结构与算法—随机算法与洗牌(Fisher-Yates、蓄水池、随机快排)

随机算法的本质，是拿一点运气，换掉最坏情况。

洗牌这活儿，听着像"我上我也行"：一个数组，循环几遍随机交换，看起来够乱就完事了。可真要较真，**"看起来乱"和"真的均匀"差着十万八千里**。面试官要是让你证明每种排列等概率，不少写法当场就露馅。

随机化还有更实用的一面：有序数组喂给普通快排会退化成 O(n²)，随机挑个 pivot 就稳了。随机算法有意思的地方就在这：**它不承诺每次都快，但让最坏情况变得很难遇上**。这一篇把 Fisher-Yates、蓄水池抽样、随机快排都手写一遍，再说清它们为什么对。

### 先看一个"看起来对"的洗牌

最顺手的写法是这样：

```java
for (int i = 0; i < n; i++) {
    int j = random.nextInt(n);   //全范围抽
    swap(a[i], a[j]);
}
```

每次从整副牌里抽一张，和当前位置换。乱不乱？真乱。均匀吗？**真不均匀**。先别急着争，我们把正确的写法立起来，再回头看它到底错在哪。

### Fisher-Yates：从后往前发牌

正确的做法，是把"发出去的牌"真正从牌堆里拿走。这就像发牌：牌一旦发到你手里，就从牌堆里消失了，不会再被下一个人抽到。

(1) i 从 n-1 开始，一路往前走到 1；
(2) 在 **[0, i]** 里等概率取一个 j；
(3) 交换 a[i] 和 a[j]。换完，位置 i 就**钉死**了，以后再也不碰它。

整个流程如下图所示：

![图1 Fisher-Yates 的三步交换](images/fig1.png)

例如上图 n=5：i=4 时抽到 j=2，`5` 换到 2 号位，`3` 换到 4 号位；i=3 时抽到 j=0，`4` 和 `1` 互换；i=2 时抽到 j=1，`5` 和 `2` 互换；i=1 时抽到 j=1(自己，不换)，i=0 没得换，收工，得到 `[4,5,2,1,3]`。

为什么这样就均匀？第 i 步有 i+1 种选择，整条选择链共有 n×(n-1)×…×2×1 = **n!** 条，每条概率都是 1/n!。而任意一个排列都能被某条链造出来——从结果倒推每一步换了谁就行。n! 条链对应 n! 个排列，正好一一对应，所以**每个排列的概率都是 1/n!**。

具体实现代码为：

```java
public static void shuffle(int[] a) {
    shuffle(a, ThreadLocalRandom.current());
}

public static void shuffle(int[] a, Random rnd) {
    for (int i = a.length - 1; i > 0; i--) {
        int j = rnd.nextInt(i + 1);   //0..i，闭区间
        swap(a, i, j);
    }
}
```

这里**需要注意**：`nextInt(bound)` 是左闭右开，所以参数得写 `i + 1`，写成 `i` 就永远抽不到自己。循环条件 `i > 0` 也对，i=0 时只剩自己，换不换都一样。

### 错误写法到底错在哪

有了正确写法，再回头看那个"全范围交换"，问题就清楚了。

n=3 时，3 步、每步 3 种选择，一共 3³ = 27 条等概率走法；而排列只有 3! = 6 个。27 不能被 6 整除，**从个数上就不可能均分**。

到底偏成什么样？看这张图：

![图2 错误洗牌与正确洗牌的分布对比](images/fig2.png)

上图左边红条是错误写法：`123` 出现 4 次(14.8%)，`132` 出现 5 次(18.5%)，相对差约 25%(绝对差 3.7 个百分点)。右边蓝条是 Fisher-Yates，6 个排列全是 16.7%。同样是"随机交换"，差距就是这么来的。

原因也不难想：错在把已经换走的元素又放回候选池，谁在谁手里，概率早就歪了。Fisher-Yates 每一步都把位置 i 钉死，后面的步骤碰不到它；全范围交换没有这道保险，前面刚换好的元素，后面还可能被抽中换走，于是同一个排列会被不同走法重复凑出来，重复的次数还不一样。**随机不是"随便换"，均匀也不是"看起来乱"**。

### 蓄水池抽样：不知道水有多深

洗牌的前提是你知道一共有多少张牌。可有些流你根本不知道长度，比如日志、传感器数据，还只准扫一遍。蓄水池就像一个只留 k 个座位的试吃摊：前 k 个人直接坐下，后面每来一个人，摊主都以一定概率换掉一位老食客。

先全部读进内存再洗牌不行吗？数据上亿就不行了，内存先撑爆。

蓄水池抽样的规矩很朴素，用一个大小 k 的 `reservoir` 装结果：

(1) 前 k 个元素，直接放进池子；
(2) 从第 k+1 个开始(下标从 0 数，别数错)，以 **k/(i+1)** 的概率选中它，其中 `i` 是当前元素的下标；
(3) 选中后，在池子里随机挑一个位置 j 替换。

整个替换过程如下图所示：

![图3 蓄水池抽样的替换过程](images/fig3.png)

上图 k=3：1、2、3 先入池；第 5 个元素 5 以 3/5 的概率进池，抽中 j=1，把 2 换了出去；第 8 个元素 8 以 3/8 的概率进池，抽中 j=2，把 3 换了出去。没抽中就什么都不做，池子原样不动。

为什么每个人最后都是 k/n？新元素以 k/(i+1) 进池；之后每来一个 t，它被换掉的概率是 (k/(t+1))×(1/k)=1/(t+1)，活下来就是 t/(t+1)。一路连乘得 (i+1)/n，再乘进入概率，正好 **k/n**。前 k 个元素同理，从第 k 步起一路活下来，也是 k/n。

具体实现代码为：

```java
public static int[] reservoirSample(int[] stream, int k) {
    return reservoirSample(stream, k, ThreadLocalRandom.current());
}

static int[] reservoirSample(int[] stream, int k, Random rnd) {
    int[] reservoir = new int[k];
    for (int i = 0; i < stream.length; i++) {
        if (i < k) {
            reservoir[i] = stream[i];        //前 k 个先占坑
        } else {
            int j = rnd.nextInt(i + 1);
            if (j < k) {                      //命中概率 k/(i+1)
                reservoir[j] = stream[i];
            }
        }
    }
    return reservoir;
}
```

注意 `j < k` 这个判断，它把"以 k/(i+1) 的概率进池"和"随机替换哪个位置"合并成了一步。空间 O(k)，时间 O(n)，流再长也只扫一遍。

### 随机化快排：给 pivot 一点运气

普通快排固定选末尾当 pivot，遇到有序数组就惨了：每次左边 n-1 个、右边 0 个，递归 n 层，复杂度退化成 O(n²)，数据大一点还可能栈溢出。

随机化很简单：**每次从当前区间里随机挑一个位置，和末尾交换，再照常 partition**。有序数据再也占不到便宜，因为 pivot 落在哪里全看运气。pivot 好比每轮请来的裁判，站在分界线上，比它小的去左边，大的去右边，两边人数越接近，递归树越矮。

两种 pivot 的递归树对比如下：

![图4 固定 pivot 与随机 pivot 的递归树](images/fig4.png)

上图左边是固定末尾：8、7、6……一路单边，树退化成一条链；右边随机抽到 4，两边都不空，树是平衡的，期望比较次数 O(nlogn)。

你可能会问：随机抽也可能抽到端点啊？当然可能。但"每次都抽到端点"的概率低到可以忽略，**随机化不消灭最坏情况，只是把它变成小概率事件**。严谨一点说，任意两个元素被比较，当且仅当在它俩之间(两头都算，别漏)第一个被选中的 pivot 是它俩之一，概率 2/(j-i+1)，把所有对加起来就是 O(nlogn)。

关键代码为：

```java
private static void quickSort(int[] a, int left, int right,
                              Random rnd, boolean randomPivot) {
    if (left >= right) {
        return;
    }
    int p = randomPivot ? left + rnd.nextInt(right - left + 1) : right;
    swap(a, p, right);                 //pivot 先挪到末尾
    int pivot = a[right];
    int less = left;                   //less 左边都小于 pivot
    for (int i = left; i < right; i++) {
        comparisons++;                 //统计用，不影响排序
        if (a[i] < pivot) {
            swap(a, less++, i);
        }
    }
    swap(a, less, right);              //pivot 归位
    quickSort(a, left, less - 1, rnd, randomPivot);
    quickSort(a, less + 1, right, rnd, randomPivot);
}
```

最坏仍是 O(n²)，但要让一亿个数每次都抽到端点，比连续中彩票还难。

### 蒙特卡洛与拉斯维加斯

随机算法分两派，面试常问区别。

- **蒙特卡洛**：时间固定，答案**可能错**。比如 Miller-Rabin 素性测试、布隆过滤器、Karger 最小割。错一次不要紧，多跑几轮把错误率压下去。
- **拉斯维加斯**：答案**一定对**，时间随机。比如随机快排、随机选择、洗牌、蓄水池。跑多久不确定，但交卷就是满分。

两派的差别可以看这张图：

![图5 蒙特卡洛与拉斯维加斯对比](images/fig5.png)

一句话记：**一个拿正确性换时间，一个拿时间换正确性**。蒙特卡洛像蒙选择题，快，但可能错；拉斯维加斯则要验算到确定为止，慢一点，但交卷一定对。洗牌和随机快排都属于后者，答案永远正确，只是快慢看运气。

### 随机数也有脾气

同样是 `nextInt`，选错了工具，结果可能又慢又不安全。

- `Random`：48 位线性同余，线程安全靠 CAS，多线程抢同一个实例会打架。
- `ThreadLocalRandom`：每个线程一份，没有竞争，并发场景首选。
- `SecureRandom`：密码学安全，慢，抽奖发钱、生成 token 用它。

种子也要留心。`new Random(42)` 每次跑出来一模一样，测试复现很方便，但线上抽奖用固定种子，等于把答案提前告诉别人(这就不是抽奖，是发奖)。种子一样，序列就一样，这在测试里是好事，在抽奖里是事故。无参 `new Random()` 会用时间和计数器播种，别自己拍脑袋传个常量。

还有两个小坑：`nextInt(bound)` 左闭右开，bound 必须大于 0；`Math.random()` 内部共享一个 `Random`，高并发下并不划算。

### 工程里的随机

随机在工程里最常见的四个落点：

![图6 随机算法的四个工程落点](images/fig6.png)

- **抽奖**：洗牌取前 k 个，天然不重复；"一人只能中一次"得在业务层再去重。
- **A/B 分流**：用 `Math.floorMod(userId.hashCode(), 100)` 定组，同一个用户每次都进同一组。每次请求重新 random，用户会一会看到 A 一会看到 B。
- **负载均衡**：纯随机挑一台已经够散；"两次随机取较闲"再多抽一次，长尾立刻短一截。
- **随机化算法**：快排、快速选择、Treap、跳表，都是拿随机换平衡，躲开最坏情况。

### 完整代码与测试

把上面的方法装进一个类，main 里洗 1..10、从 1..100 的流里抽 5 个、再排个序：

```java
import java.util.Arrays;
import java.util.Map;
import java.util.Random;
import java.util.TreeMap;
import java.util.concurrent.ThreadLocalRandom;

/**
 * @author bigsai
 */
public class RandomAlgorithms {

    private static long comparisons;   //只用于统计快排比较次数

    //Fisher-Yates：从后往前，i 和 [0, i] 里的随机位置交换
    public static void shuffle(int[] a) {
        shuffle(a, ThreadLocalRandom.current());
    }

    //带种子的重载：测试时结果可复现
    public static void shuffle(int[] a, Random rnd) {
        for (int i = a.length - 1; i > 0; i--) {
            int j = rnd.nextInt(i + 1);   //0..i，闭区间
            swap(a, i, j);
        }
    }

    //蓄水池抽样：流只扫一遍，等概率留下 k 个
    public static int[] reservoirSample(int[] stream, int k) {
        return reservoirSample(stream, k, ThreadLocalRandom.current());
    }

    //带种子的重载：测试时结果可复现
    static int[] reservoirSample(int[] stream, int k, Random rnd) {
        int[] reservoir = new int[k];
        for (int i = 0; i < stream.length; i++) {
            if (i < k) {
                reservoir[i] = stream[i];        //前 k 个先占坑
            } else {
                int j = rnd.nextInt(i + 1);      //0..i
                if (j < k) {                      //命中概率 k/(i+1)
                    reservoir[j] = stream[i];
                }
            }
        }
        return reservoir;
    }

    //随机化快排：pivot 随机选，避免有序数据退化
    public static void randomizedQuickSort(int[] a) {
        randomizedQuickSort(a, ThreadLocalRandom.current());
    }

    //带种子的重载：测试时结果可复现
    public static void randomizedQuickSort(int[] a, Random rnd) {
        comparisons = 0;
        quickSort(a, 0, a.length - 1, rnd, true);
    }

    //对照组：固定选末尾元素当 pivot
    public static void fixedPivotQuickSort(int[] a) {
        comparisons = 0;
        quickSort(a, 0, a.length - 1, null, false);
    }

    private static void quickSort(int[] a, int left, int right,
                                  Random rnd, boolean randomPivot) {
        if (left >= right) {
            return;
        }
        int p = randomPivot ? left + rnd.nextInt(right - left + 1) : right;
        swap(a, p, right);                    //pivot 先挪到末尾
        int pivot = a[right];
        int less = left;                      //less 左边都小于 pivot
        for (int i = left; i < right; i++) {
            comparisons++;
            if (a[i] < pivot) {
                swap(a, less++, i);
            }
        }
        swap(a, less, right);                 //pivot 归位
        quickSort(a, left, less - 1, rnd, randomPivot);
        quickSort(a, less + 1, right, rnd, randomPivot);
    }

    private static void swap(int[] a, int i, int j) {
        int tmp = a[i];
        a[i] = a[j];
        a[j] = tmp;
    }

    //穷举错误洗牌的全部 n^n 条走法，数每种排列出现几次
    public static Map<String, Integer> countWrongShuffle(int n) {
        int[] a = new int[n];
        for (int i = 0; i < n; i++) {
            a[i] = i + 1;
        }
        Map<String, Integer> counter = new TreeMap<>();
        enumerate(a, 0, counter);
        return counter;
    }

    private static void enumerate(int[] a, int step, Map<String, Integer> counter) {
        if (step == a.length) {
            String key = Arrays.toString(a);
            counter.merge(key, 1, Integer::sum);
            return;
        }
        for (int j = 0; j < a.length; j++) {
            swap(a, step, j);
            enumerate(a, step + 1, counter);
            swap(a, step, j);                 //回溯，换回来再试下一个 j
        }
    }

    public static void main(String[] args) {
        int[] a = new int[10];
        for (int i = 0; i < a.length; i++) {
            a[i] = i + 1;
        }
        shuffle(a, new Random(2026));      //固定种子，输出可复现
        System.out.println("洗牌 1..10：" + Arrays.toString(a));

        int[] small = {1, 2, 3, 4, 5};
        shuffle(small, new Random(138));
        System.out.println("固定种子 138 洗牌 1..5：" + Arrays.toString(small));

        int[] stream = new int[100];
        for (int i = 0; i < stream.length; i++) {
            stream[i] = i + 1;
        }
        int[] picked = reservoirSample(stream, 5, new Random(2026));
        Arrays.sort(picked);
        System.out.println("1..100 的流抽 5 个：" + Arrays.toString(picked));

        int[] b = new int[20];
        for (int i = 0; i < b.length; i++) {
            b[i] = i + 1;
        }
        shuffle(b, new Random(7));
        randomizedQuickSort(b, new Random(7));
        System.out.println("随机快排 1..20：" + Arrays.toString(b));

        int[] sorted = new int[1000];
        for (int i = 0; i < sorted.length; i++) {
            sorted[i] = i + 1;
        }
        fixedPivotQuickSort(sorted.clone());
        long fixed = comparisons;
        randomizedQuickSort(sorted.clone(), new Random(2026));
        long random = comparisons;
        System.out.println("有序 1..1000：固定 pivot 比较 " + fixed + " 次，随机 pivot 比较 " + random + " 次");

        System.out.println("错误洗牌 n=3 的分布：" + countWrongShuffle(3));
    }
}
```

写个类测试一下看看：

> 洗牌 1..10：[1, 9, 2, 3, 6, 4, 8, 7, 5, 10]
> 固定种子 138 洗牌 1..5：[4, 5, 2, 1, 3]
> 1..100 的流抽 5 个：[17, 23, 40, 87, 98]
> 随机快排 1..20：[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]
> 有序 1..1000：固定 pivot 比较 499500 次，随机 pivot 比较 11289 次
> 错误洗牌 n=3 的分布：{[1, 2, 3]=4, [1, 3, 2]=5, [2, 1, 3]=5, [2, 3, 1]=5, [3, 1, 2]=4, [3, 2, 1]=4}

对照一下：固定种子 138 洗 `1..5` 得到 `[4,5,2,1,3]`，和图 1 的演示一模一样；有序的 1..1000 用固定 pivot 比较了 499500 次，随机 pivot 只比较了一万次出头；错误洗牌 n=3 的分布也确实是 4、5、5、5、4、4。

### 结语

到这里，随机算法与洗牌就讲完了。洗牌的均匀靠每一步条件概率相等，蓄水池靠 k/n 的进入与存活概率，随机快排靠一个随机 pivot 把最坏情况变成小概率事件，随机数则要按场景选对工具。

下次再写洗牌，别 `random.nextInt(n)` 一把梭；**把范围收窄到 [0, i]，均匀这件事就稳了**。文中若有讲得不到位的地方，欢迎大佬补充。
