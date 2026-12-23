# 数据结构与算法—字符串哈希与Rabin-Karp(把比较字符串变成比较数字)

字符串哈希，说白了就是把一串字符压成一个整数，比串变成比数。

先看一个场景：给你一篇十万字的论文，再给你一段两百字的句子，问有没有抄。最直接的办法是拿着句子从论文第一个字开始对，对不上就整体右移一位再来。这就是**暴力匹配**，最坏要比较 n×m 次。

十万乘两百就是两千万次，电脑还扛得住；可查重系统一天要跑几百万篇呢？(那就不是慢一点，是慢到下班)

痛点很清楚：**每次比较子串，都得把字符从头到尾看一遍**。你可能会问：能不能让字符串像整数一样，瞄一眼就知道相不相等？

当然可以，办法就是给每个字符串算一个数字指纹，这就是**字符串哈希**。

### 字符串哈希：给每个串算一张"身份证"

> 字符串哈希：把字符串看成 base 进制的数，每个字符对应一个数值，按位置加权求和，再对模数取余。

简单地说，就是把 `abc` 当成三位数来读，只不过逢 131 进一。公式是 `h = (h * base + c) % mod`：从左往右扫，每读一个字符，先把旧哈希乘 base，再加上当前字符的值。

**同类字符用同一个 base，同一个字符永远映射成同一个数**，结果才稳定。这就像给每个串发了一张身份证，以后比串不用看脸，比号码就行。

base 为什么偏爱 131？它比字符集大，又是质数，算出来的值散得开。要是取 10，二十六个字母挤在十个桶里，冲突会明显变多。

拿 `abc` 手算，规定 a=1、b=2、c=3，base=131：
(1) 读到 a：h = 0×131 + 1 = 1；
(2) 读到 b：h = 1×131 + 2 = 133；
(3) 读到 c：h = 133×131 + 3 = 17426。

展开就是 `1×131² + 2×131 + 3`，也就是 17161 + 262 + 3。看图：

![图1 abc 按 base=131 展开成多项式](images/fig1.png)

上图把字符、位权、字符值三层拆开，最后落到 17426。**字符是系数，base 是进制的底，哈希值就是这个多项式取模后的结果**。这一步，就是字符串哈希的全部家底。

a 为什么不映射成 0？因为 0 当系数会让高位"隐身"：`a` 算出 0，`aa` 也算出 0×131+0=0，两个不同的串白撞在一起。所以字符值从 1 开始最省心。

17426 没取模是因为它太小。五个字符就顶不住了，`zzzzz` 的哈希超过 77 亿，int 早就装不下。**取模不是可选项，而是把数字摁回可控范围**(哈希身份证也会撞号，后面细说)，模数一般选大质数 `1_000_000_007`。

### 滚动哈希：窗口右移，只改头尾

单串哈希是会算了，可主串上每个长度 m 的窗口都重算，还是 O(nm)，等于白忙。

看窗口滑动：旧窗口 `abc`，右移一格变成 `bcd`。**中间两个字符根本没动，动的只有头尾**：

![图2 窗口从 abc 滑到 bcd](images/fig2.png)

图里每滑一步，左边吐出 a，右边吞进 d，b、c 原地不动。窗口自己都忍不住说："我滑一步只改头尾，中间不用重算。"

哈希也只改两处：减掉旧头、左移、补上新尾，写成公式就是 `h = (h − 旧头×base^(m−1)) × base + 新尾`，再取模：

![图3 滚动哈希公式拆解](images/fig3.png)

上图拆成三步，红色是变化的量：
(1) 旧哈希 H(abc)=17426；
(2) 减最高位：17426 − 1×131² = 265；
(3) 左移补新位：265×131 + 4 = 34719。

验算：`bcd` 展开是 2×131² + 3×131 + 4 = 34322 + 393 + 4 = 34719，一模一样。**一减一乘一加，全是常数操作**，O(m) 就这么降成了 O(1)。当然，前提是窗口长度固定：模式串多长，窗口就多长。

顺序**需要注意**：先减、再乘、最后加，一步都不能换。先乘的话旧头的贡献也被放大，减不干净。

取模之后还要留个心眼：减法可能减出负数，Java 里用 `(x % mod + mod) % mod` 掰回正数最省事。

### 冲突：哈希相同，不代表字符串相同

哈希一样就认为字符串一样，岂不是永远不会错？

no no no。哈希是把无限多的字符串塞进有限的模数里，**不同的串完全可能算出同一个值**，这叫**哈希冲突**。

就像快递柜的取件码，六位数字就那么多，人一多总有人撞码；撞了不代表包裹一样，还得看收件人：

![图4 哈希冲突与双哈希](images/fig4.png)

图左边为了画出碰撞，故意把模数缩到 1000：`abc` 的 17426 取余是 426，`fks` 的 104426 取余也是 426，两个串挤进同一个桶。模数换成 10 亿级，概率会低到可以忽略(十亿分之一)，但**原理上冲突永远存在**。

工程上有三种应对：
- **大质数**：模数越大桶越多，撞的概率越低；
- **双哈希**：两个模数各算一遍，都相同才算候选，代价是多算一次；
- **模 2^64**：用 long 自然溢出代替取模，快，但值域固定，极端情况能被构造碰撞。

最稳的办法是**哈希只当筛子，筛中了再逐字符核对**，复核最多花 m 次比较，撞一次也不亏。这也正是 Rabin-Karp 的做法。

### Rabin-Karp：先筛后验

思路很朴素：先算模式串哈希，再在主串上滚动比较，哈希相等时才逐字符验。

流程三步：
(1) 算模式串哈希 `target`；
(2) 算首个窗口哈希，然后一路右滑，每次 O(1) 更新；
(3) 哈希等于 `target` 时**逐字符比对**，真相等才记录起点：

![图5 Rabin-Karp 先筛后验流程](images/fig5.png)

图里①预处理，②滚动扫描，③命中复核；复核不过说明只是撞了哈希，继续滑，正确性不受影响。

`highest` 存的是 base^(m−1)，m 很长时它也要取模；每一步的乘加都控制在 10 亿乘 131 的量级，用 long 不会溢出。

具体实现代码为：

```java
import java.util.ArrayList;
import java.util.List;

/**
 * @author bigsai
 */
public class RabinKarp {
    private static final long BASE = 131;
    private static final long MOD = 1_000_000_007;

    public static long hash(String s, long base, long mod) {
        long h = 0;
        for (int i = 0; i < s.length(); i++) {
            h = (h * base + (s.charAt(i) - 'a' + 1)) % mod;
        }
        return h;
    }

    private static boolean same(String text, int start, String pattern) {
        for (int i = 0; i < pattern.length(); i++) {
            if (text.charAt(start + i) != pattern.charAt(i)) {
                return false;
            }
        }
        return true;
    }

    public static List<Integer> rabinKarp(String text, String pattern) {
        List<Integer> res = new ArrayList<>();
        int n = text.length(), m = pattern.length();
        if (m == 0 || m > n) return res;

        long target = hash(pattern, BASE, MOD);
        long highest = 1;                    //base^(m-1)，窗口最高位的权重
        for (int i = 1; i < m; i++) {
            highest = highest * BASE % MOD;
        }

        long h = hash(text.substring(0, m), BASE, MOD);
        if (h == target && same(text, 0, pattern)) res.add(0);

        for (int i = m; i < n; i++) {
            long out = text.charAt(i - m) - 'a' + 1;   //从窗口左边出去
            long in = text.charAt(i) - 'a' + 1;        //从窗口右边进来
            h = (h - out * highest % MOD + MOD) % MOD; //先减最高位，+MOD防负数
            h = (h * BASE + in) % MOD;                 //再左移，补新位
            int start = i - m + 1;
            if (h == target && same(text, start, pattern)) {
                res.add(start);                        //哈希撞了也不怕，逐字符复核
            }
        }
        return res;
    }

    public static void main(String[] args) {
        String text = "ababcababa";
        String pattern = "aba";
        System.out.println("模式串哈希 = " + hash(pattern, BASE, MOD));
        System.out.println("匹配起点 = " + rabinKarp(text, pattern));
        System.out.println("abc 哈希 = " + hash("abc", BASE, MOD));

        int m = 3;
        long highest = 1;
        for (int i = 1; i < m; i++) highest = highest * BASE % MOD;
        long h = hash(text.substring(0, m), BASE, MOD);
        for (int i = 0; i + m <= text.length(); i++) {
            if (i > 0) {
                long out = text.charAt(i - 1) - 'a' + 1;
                long in = text.charAt(i + m - 1) - 'a' + 1;
                h = (h - out * highest % MOD + MOD) % MOD;
                h = (h * BASE + in) % MOD;
            }
            String win = text.substring(i, i + m);
            long again = hash(win, BASE, MOD);
            System.out.println("窗口" + i + " " + win + " 滚动=" + h
                    + " 重算=" + again + " 一致=" + (h == again));
        }
    }
}
```

滚动更新真正干活的就四行，`+MOD` 是为了防止减法出现负数：

```java
long out = text.charAt(i - m) - 'a' + 1;
long in = text.charAt(i) - 'a' + 1;
h = (h - out * highest % MOD + MOD) % MOD;   //先减最高位
h = (h * BASE + in) % MOD;                   //再左移，补新位
```

写个类测试一下看看：

> 模式串哈希 = 17424
> 匹配起点 = [0, 5, 7]
> abc 哈希 = 17426
> 窗口0 aba 滚动=17424 重算=17424 一致=true
> 窗口1 bab 滚动=34455 重算=34455 一致=true
> 窗口2 abc 滚动=17426 重算=17426 一致=true
> 窗口3 bca 滚动=34716 重算=34716 一致=true
> 窗口4 cab 滚动=51616 重算=51616 一致=true
> 窗口5 aba 滚动=17424 重算=17424 一致=true
> 窗口6 bab 滚动=34455 重算=34455 一致=true
> 窗口7 aba 滚动=17424 重算=17424 一致=true

输出里 `[0, 5, 7]` 正是三个 `aba` 的起点；下面八个窗口的滚动值和重算值一一相等，说明"只改头尾"没算错。

### 复杂度与应用

预处理 O(m)，扫描每个窗口 O(1)，命中复核 O(m)。**期望 O(n+m)**，因为冲突很少，复核基本不触发。

最坏呢？如果每个窗口哈希都等于模式串、逐字符又得比到最后才见分晓，就是 **O(nm)**。比如主串全是 a、模式串也是 a 串，每个窗口都得完整比一遍。**哈希把"每次都比较"变成"偶尔才比较"，但没改变最坏的底线**。

哈希不是银弹，它拿一点冲突概率，换来实打实的常数级比较；面试官爱追问它，考的就是你懂不懂这份取舍。

这也决定了它的用武之地：
- **论文查重(plagiarism)**：按句子切块算哈希，塞进 HashSet，重复的句子自己就冒出来了；
- **子串相等判断**：预处理 `pre[i+1] = (pre[i]×base + c) % mod`，子串 `[l,r)` 的哈希就是 `pre[r] − pre[l]×base^(r−l)`，一减一比就完事；
- **最长重复子串**：二分长度 + 哈希去重(力扣 1044)；
- **二维模板匹配**：把滚动哈希扩展到行和列两个方向。

面试里被追问"冲突怎么办"，把大质数、双哈希、命中复核这三件套说出来，再补一句"要最坏 O(n+m) 就上 KMP"，基本就稳了。KMP 不靠概率、最坏也是 O(n+m)，Rabin-Karp 胜在好写、好扩展，能说出这个取舍比背模板管用。

### 结语

到这里，字符串哈希和 Rabin-Karp 就讲完了。我们捋了怎么把字符串按 base 展开成整数、窗口右移时怎么一减一乘一加地滚动、冲突为什么必然存在、以及"先筛后验"怎么把期望复杂度压到 O(n+m)。相信下次再让你在长文本里找模式串，你脑子里浮现的不再是两层循环，而是一扇只改头尾的窗口。

哈希靠概率，KMP 靠确定，这两条路的取舍，面试里能讲清比背模板值钱。笔者水平有限，有疏漏的地方欢迎指出。
