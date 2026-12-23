# 数据结构与算法—素数筛(试除、埃氏筛、欧拉筛)

判断一个数是不是素数，这题谁都会写：从 2 试到 n-1，能整除就不是素数。可面试官话锋一转，"那求 10 万以内所有素数呢"？按老办法写个双层循环，跑是能跑出来，就是慢得让人想关机。

这一篇把优化链一次走完：**试除 → 埃氏筛 → 欧拉筛**，求一批素数的复杂度能从 n√n 一路压到 O(n)。看完你不光会写，还能把"为什么 break"讲明白。

### 先判一个数：试到 √n 就够

> 素数(质数)是大于 1、且只能被 1 和自身整除的整数。

简单的说，除了 1 和它自己，找不到第三个能整除它的数。最直接的写法是把 [2, n-1] 挨个试一遍，有一个能整除，它就是合数。这段代码五分钟能写完，复杂度 O(n)。

拿它去求 10 万以内的素数？当然不可以。判断一个 10 万的数，要试近 10 万次；10 万个数累加起来就是几十亿次取模，这不是"慢"，是"下班前跑不完"。

问题出在枚举的范围太大。其实**试到 √n 就够了**：

(1) n 是合数，一定能写成 n = a × b，且 a ≤ b；
(2) 于是 a ≤ √n、b ≥ √n，小因子一定落在前半段；
(3) [2, √n] 里一个能整除的都没有，后半段更不可能有。

以 100 为例，因子是 2×50、4×25、5×20、10×10，全是一左一右成对出现，中间卡在 √100 = 10：

![图1 试除到 √n 就够](images/fig1.png)

通过上图可以看到，红线右边的 50、25、20 都不用试，它们只是左边小因子的"另一半"。**判断单个数是 O(√n)**，别记成 O(logn)——那是二分的待遇，试除可没这福气(记错了，面试官一追问就露馅)。

具体代码为：

```java
//试除：只需要试到 √n
public static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long) i * i <= n; i++) {   //i*i 会溢出，先转 long 再比
        if (n % i == 0) return false;
    }
    return true;
}
```

这里我写 `i * i <= n` 而不是 `i <= Math.sqrt(n)`：开方是浮点运算，n 贴近 int 上限时会算歪。但 `i * i` 自己也会溢出，所以先转 `long` 再比(这个坑，踩过的人都不吭声)。

顺手算笔账：判一个 10 万，朴素要试 10 万次，试到 √n 只要 316 次，差了三百多倍。

### 一批素数：一个个判就亏了

单个数 O(√n) 已经很体面，可"求 n 以内所有素数"是另一回事。每个数都从 2 试到 √n，总共约 n√n 次。

n = 10 万时 √n 才 316，乘上 10 万就是两三千万次。更要命的是，**每个数都从零开始试，前面的结论一点没留下**。

那把判断结果存起来复用呢？存是可以存，但存的还是"这个数是不是素数"，下次碰到新数照样得从头除。

真正的浪费在另一头：**2 是素数，2 的所有倍数就全是合数，这件事根本不用算**。

### 埃氏筛：拿素数当筛孔，把倍数划掉

筛法的思路特别朴素：**先把所有人当成素数，再用已知的素数把它的倍数一个个划掉**。

这就像淘米：水一搅，瘪谷子浮上来，一勺撇掉；撇过一遍，剩下的才是好米。素数是筛孔，它的倍数是瘪谷子(真淘米一遍就完，这里一个合数可能被好几个筛孔筛过，这正是埃氏筛要还的债)。

从 2 往后扫，扫到一个**没被划掉**的数，它一定是素数(比它小的素数都没能划掉它)，然后把它范围内的倍数全划掉：

(1) 2 没被划掉，是素数，把 4、6、8……全划掉；
(2) 3 没被划掉，是素数，把 6、9、12……划掉，6 又挨了一刀；
(3) 4 已经被划掉，跳过；5 没被划掉，收下，继续划。

![图2 埃氏筛：划掉 2 的倍数](images/fig2.png)

上图只画了第一轮：2 留下，4 到 30 之间的 14 个偶数全被打上红叉。盯住 6，它在 2 这轮被划一次，等下 3 那轮还要被划一次。它要是有嘴，大概会说："我不是素数，可也用不着划我两遍吧。"

![图3 埃氏筛多轮：2、3、5 依次划](images/fig3.png)

多轮图更清楚：2 划掉 14 个，3 只新增了 9、15、21、27 这 4 个，5 更省，只新增一个 25。**越往后能划掉的越少，因为大部分合数早被小素数收拾了**。

具体代码为：

```java
//埃氏筛：返回 [0, n] 内所有素数
public static List<Integer> sieveEratosthenes(int n) {
    boolean[] isPrime = new boolean[n + 1];
    Arrays.fill(isPrime, true);
    isPrime[0] = isPrime[1] = false;            //0 和 1 不是素数
    for (int i = 2; (long) i * i <= n; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= n; j += i) {   //从 i*i 开始划，前面早被划过了
                isPrime[j] = false;
            }
        }
    }
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= n; i++) {
        if (isPrime[i]) primes.add(i);
    }
    return primes;
}
```

内层起点是 `i * i`，不是 `i + i`。为什么？

因为比 i×i 小的 i 的倍数都长成 i×k，k 比 i 小，它一定有个比 i 更小的质因子，早被那一轮划掉了。比如 5 的倍数 10、15、20 都死在 2 和 3 手里，5 只管从 25 开始扫。**省下的这一截，全是重复劳动**。

埃氏筛的复杂度是 O(nloglogn)。loglogn 长得极慢，n 取 10 万时才 4 出头，所以它已经非常能打。

### 欧拉筛：每个合数只标一次

埃氏筛还有个不痛快的地方：6 被 2 划一次、被 3 又划一次，30 更惨，被 2、3、5 各划一刀。**一个合数有几个小质因子，就要被标几次**。

能不能让每个合数只标一次？能，这就是欧拉筛(线性筛)。

它的规矩只有一条：**每个合数，只在它的最小质因子那一轮被标**。实现上不再"素数 × 倍数"地扫，而是拿当前的 i 去乘已知素数。

这就像班主任点名：每个学生只跟自己的班主任报一次到，绝不许串班。

![图4 欧拉筛：12 只被 2×6 标一次](images/fig4.png)

上图走了 12 和 18 两个数：i = 6 时，6 × 2 = 12 被标上；紧接着 6 % 2 == 0，立刻 break，所以 6 × 3 = 18 这步压根不执行。18 留给谁？留给 i = 9 时的 9 × 2。

为什么 6 不能标 18？因为 18 = 2 × 9，最小质因子是 2。6 × 3 里的 3 不是最小质因子，这一标就是纯纯的重复。

具体代码为：

```java
//欧拉筛：每个合数只在最小质因子处标一次
public static List<Integer> sieveEuler(int n) {
    boolean[] isPrime = new boolean[n + 1];
    Arrays.fill(isPrime, true);
    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;
    int[] prime = new int[n + 1];                //已经找到的素数
    int count = 0;
    for (int i = 2; i <= n; i++) {
        if (isPrime[i]) prime[count++] = i;      //没被标过，就是素数
        for (int j = 0; j < count && (long) i * prime[j] <= n; j++) {
            isPrime[i * prime[j]] = false;
            if (i % prime[j] == 0) break;        //整除就停，后面有人管
        }
    }
    List<Integer> primes = new ArrayList<>();
    for (int i = 0; i < count; i++) primes.add(prime[i]);
    return primes;
}
```

`if (i % prime[j] == 0) break;` 这行是全篇的灵魂，也是面试最爱追问的一句。

这里**需要注意**边界：数组开 n+1，循环条件就得是 `<= n`，两边必须对齐。写成数组 1000001、上界却 `<= 100000` 这种，跑小数据一点毛病没有，n 一大就悄悄漏掉一截合数(这种错最难查)。

设 i % prime[j] == 0，即 i = prime[j] × k。若不停手，下一个要标的是 i × prime[j+1]，它等于 prime[j] × (k × prime[j+1])。这个数的最小质因子是 prime[j]，它该在 i' = k × prime[j+1] 那一轮被标。而 k × prime[j+1] > i，说明**那一轮还没到，现在标就是抢跑，将来必然重标**。

你可能会问：停得这么果断，会不会漏标？

不会。合数 x 的最小质因子是 p，当 i 走到 x/p 时，prime 从小到大乘，乘到 p 之前都不会 break(x/p 的质因子都不小于 p)，所以 x 一定在这一次被标上。

一停一标，每个合数恰好被标一次，**总标记次数不超过 n，复杂度 O(n)**。

### 三种方法摆一起

n = 10 万这组数据最直观：

![图5 三种方法复杂度对比](images/fig5.png)

单个试除 316 次很体面，可全求就是两三千万次；埃氏筛掉到几十万，欧拉筛再压到十万。**同一个问题，换个思路就差两个数量级**。

面试官追问复杂度时，别只报结论，把"每个合数被标几次"这句话补上，档次立刻不一样。

### 还能用在哪

**区间素数**：求 [L, R] 里的素数，R 大到 10^9 时数组开不下。但 √R 只有三万多，先筛出 [2, √R] 的素数，再拿它们去划 [L, R]，下标整体平移 L 就行。

**质因数分解**：欧拉筛顺手记下每个数的最小质因子(spf)，分解时每次除掉 spf，几步就到底。很多数论题都是这么起手的。

### 完整代码与测试

方法都放进一个类，main 里数 100 以内的素数，再让两种筛互相校对：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

/**
 * @author bigsai
 */
public class PrimeSieve {

    //试除：只需要试到 √n
    public static boolean isPrime(int n) {
        if (n < 2) return false;
        for (int i = 2; (long) i * i <= n; i++) {   //i*i 会溢出，先转 long 再比
            if (n % i == 0) return false;
        }
        return true;
    }

    //埃氏筛：返回 [0, n] 内所有素数
    public static List<Integer> sieveEratosthenes(int n) {
        List<Integer> primes = new ArrayList<>();
        if (n < 2) {
            return primes;                  //0、1 以内没有素数，直接返回空表
        }
        boolean[] isPrime = new boolean[n + 1];
        Arrays.fill(isPrime, true);
        isPrime[0] = isPrime[1] = false;            //0 和 1 不是素数
        for (int i = 2; (long) i * i <= n; i++) {
            if (isPrime[i]) {
                for (int j = i * i; j <= n; j += i) {   //从 i*i 开始划，前面早被划过了
                    isPrime[j] = false;
                }
            }
        }
        for (int i = 2; i <= n; i++) {
            if (isPrime[i]) primes.add(i);
        }
        return primes;
    }

    //欧拉筛：每个合数只在最小质因子处标一次
    public static List<Integer> sieveEuler(int n) {
        boolean[] isPrime = new boolean[n + 1];
        Arrays.fill(isPrime, true);
        if (n >= 0) isPrime[0] = false;
        if (n >= 1) isPrime[1] = false;
        int[] prime = new int[n + 1];                //已经找到的素数
        int count = 0;
        for (int i = 2; i <= n; i++) {
            if (isPrime[i]) prime[count++] = i;      //没被标过，就是素数
            for (int j = 0; j < count && (long) i * prime[j] <= n; j++) {
                isPrime[i * prime[j]] = false;
                if (i % prime[j] == 0) break;        //整除就停，后面有人管
            }
        }
        List<Integer> primes = new ArrayList<>();
        for (int i = 0; i < count; i++) primes.add(prime[i]);
        return primes;
    }

    public static void main(String[] args) {
        List<Integer> byEratosthenes = sieveEratosthenes(100);
        List<Integer> byEuler = sieveEuler(100);
        System.out.println("100 以内素数个数：" + byEuler.size());
        System.out.println("前 10 个：" + byEuler.subList(0, 10));
        System.out.println("两种筛法结果一致：" + byEratosthenes.equals(byEuler));

        Set<Integer> sieveSet = new HashSet<>(sieveEuler(200));
        int mismatch = 0;
        for (int i = 0; i <= 200; i++) {
            if (isPrime(i) != sieveSet.contains(i)) mismatch++;
        }
        System.out.println("试除与欧拉筛在 0..200 上结论不一致的个数：" + mismatch);
    }
}
```

运行结果：

> 100 以内素数个数：25
> 前 10 个：[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
> 两种筛法结果一致：true
> 试除与欧拉筛在 0..200 上结论不一致的个数：0

25 个素数、前 10 个排到 29；两筛一字不差，试除也零分歧，三条路走到的是同一个答案。

### 结语

到这里，素数筛就讲完了。试除把范围收到 √n，埃氏筛拿素数当筛孔划倍数，欧拉筛再用"最小质因子只标一次"把复杂度压到线性。

下次再被问"求 1 到 n 的素数"，别急着双层循环，先想想能不能把结论留下来复用——**筛法的本质不是算得更快，而是算过的不再算**。笔者水平有限，文中若有疏漏，欢迎大佬们指正。
