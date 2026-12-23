# 数据结构与算法—KMP(最长相等前后缀、next 数组、线性匹配)

KMP 的本质，是不让主串指针回头。

字符串匹配听起来像送分题：给你一个主串 text，再给一个模式串 pattern，问 pattern 第一次出现在哪。可真要手写一个不超时的版本，很多人就卡住了。面试官再追问一句“最坏情况为什么是 O(nm)”和“next 数组到底怎么求”，场面就容易安静(别慌，这篇就是来填坑的)。

通过本文，你不仅能搞懂 KMP 每一步在干什么，还能手写 next 数组和匹配代码，把这笔复杂度账算得明明白白。

### 暴力匹配：为什么它慢？

先看最直白的做法。把模式串对齐到主串的每一个起点，然后逐位比较；一旦失配，起点右移一位，主串指针退回新起点，模式串指针归零，重新比。

看一个具体例子，主串是 `abababacaba`，模式串是 `ababaca`。从下标 0 开始对齐，前 5 个字符 `ababa` 一路相等，到下标 5 时，主串是 `b`，模式串是 `c`，失配。具体过程看这张图：

![图1 暴力匹配失配回退](images/fig1.png)

如图1，前 5 个字符一路匹配，第 6 次比较在下标 5 失配。可下一轮起点只从 0 挪到 1，主串指针从 5 退回 1，前面那 5 次成功比较全部作废。**失配一次，回退一串，这就是暴力匹配的病根**。

回退有这么严重吗？看最坏情况。主串是 `aaaa...a`，模式串是 `aaaa...ab`，每个起点都要比到模式串的最后一位才失配，起点有 n-m+1 个，每个起点比 m 次，复杂度就是 **O(nm)**。数据一多，这个数字很难看。

那失配以后，把模式串往后挪一格、主串指针退回去重比，不行吗？当然不行，问题就出在“退回去”这三个字上。**主串指针每退一次，就可能把之前读过的东西再读一遍**。

先剧透一下两者的区别：

![图2 暴力与 KMP 的指针对比](images/fig2.png)

如图2，暴力匹配的主串指针就像坐电梯，失配就往下掉；KMP 的主串指针就像单行道，只准往前开，能来回挪的只有模式串。**一个退 i，一个只退 j，差距就从这里开始**。

### 已经比过的，能不能不算了？

注意看图1里那 5 个相等的字符。它们不只是“比过了”，它们还告诉了我们一件更重要的事：**主串 `text[0..4]` 的内容就是 `ababa`**。

既然已经知道这 5 个字符长什么样，为什么还要让主串指针回去重读？**已经匹配上的那段，信息不能浪费**，这是 KMP 的核心洞察。

那模式串该往右挪多少呢？挪一格行不行？挪两格行不行？这里不能拍脑袋，得看已经匹配的那段里，有没有一段前缀能和它的后缀对上。

先把概念立住：

> 最长相等前后缀(border)：一个字符串的某个真前缀，恰好也等于它的某个真后缀，其中长度最长的那个，就叫它的 border。

“真”字很重要，前后缀都不能取整个串，否则任何串的 border 都是它自己，那就没意义了。

拿 `abab` 来说，它的前缀有 `a`、`ab`、`aba`，后缀有 `b`、`ab`、`bab`。两边唯一对得上的是 `ab`，长度 2，所以 `abab` 的 border 就是 `ab`。画出来更直观：

![图3 最长相等前后缀](images/fig3.png)

看图3，前缀的 `ab` 和后缀的 `ab` 长得一模一样。已经匹配的 `ab` 可以开口说一句：“我还能接着用，别从头再来！”

这就是 KMP 敢跳的底气：**模式串右移时，只要让它的前缀对上已匹配段的后缀，前面那段就不用再比了**。

你可能会问：`abab` 的 border 是 `ab`，那 `ababa` 呢？它的前缀 `aba` 和后缀 `aba` 也对得上，border 长度是 3。注意这两个 `aba` 在位置上可以重叠，border 只看内容相不相等，不管有没有叠在一起。

### next 数组：把“能复用多少”提前算好

border 是“已经匹配的那段”的性质，可匹配过程中我们没空临时去算。那就提前把模式串每一位的 border 长度算好，存进一个数组，这就是 **next 数组**，有的资料也叫它 prefix 数组。

定义很干脆：`next[i]` 等于模式串 `pattern[0..i]` 的最长相等前后缀长度。有的教材会把 `next[0]` 设成 -1，那是另一套下标约定；本文统一用长度版，手算和代码能直接对上。考研教材常见的 1-based 写法(next[1]=0、值整体加 1)也能换算：把本文的下标和值各加 1 即可。

next 数组就像提前写好的备忘录：失配了翻到该去的那一页，不用现场重算。

还是用 `ababaca`，逐位手算一遍：

(1) i=0，子串 `a`，没有真前缀和真后缀，`next[0]=0`。
(2) i=1，子串 `ab`，前缀 `a`，后缀 `b`，对不上，`next[1]=0`。
(3) i=2，子串 `aba`，前缀 `a`、`ab`，后缀 `a`、`ba`，`a` 对上了，`next[2]=1`。
(4) i=3，子串 `abab`，最长的是 `ab`，`next[3]=2`。
(5) i=4，子串 `ababa`，最长的是 `aba`，`next[4]=3`。
(6) i=5，子串 `ababac` 里只有最后一位是 `c`。非空后缀都以 `c` 结尾，可真前缀碰不到这个 `c`，所以找不到相等的非空真前后缀，`next[5]=0`。
(7) i=6，子串 `ababaca`，结尾 `a` 只能对上长度为 1 的 `a`，`next[6]=1`。

把结果列成表：

![图4 next 数组逐位计算](images/fig4.png)

图4 里 `next = [0, 0, 1, 2, 3, 0, 1]`。看到这里，有人会问：每一位都把前后缀列出来比一遍，求 next 岂不是要 O(m³)？当然不用，代码里有更聪明的递推。

关键规律是：**`next[i]` 要么是 `next[i-1] + 1`，要么退到更短的 border 再试**。

拿 i=5 走一遍。`next[4]=3`，说明 `pattern[0..4]` 的 border 是 `aba`。现在想把 border 延伸到 `c`，就拿 `pattern[5]='c'` 和 `pattern[3]='b'` 比，失配；退到更短的 border，`next[2]=1`，拿 `c` 和 `pattern[1]='b'` 比，还是失配；再退到 `next[0]=0`，拿 `c` 和 `pattern[0]='a'` 比，仍失配，所以 `next[5]=0`。

i=6 时，`pattern[6]='a'` 和 `pattern[0]='a'` 对上，border 长度变成 1，`next[6]=1`。你看，每一步都只沿着 border 链往回退，没有重新枚举所有前后缀。

具体实现代码为：

```java
public static int[] buildNext(String pattern) {
    int m = pattern.length();
    int[] next = new int[m];
    int j = 0;                      //j：上一个位置的最长 border 长度
    for (int i = 1; i < m; i++) {
        while (j > 0 && pattern.charAt(i) != pattern.charAt(j)) {
            j = next[j - 1];        //延伸失败，退到更短的 border
        }
        if (pattern.charAt(i) == pattern.charAt(j)) {
            j++;                    //border 又长了一位
        }
        next[i] = j;
    }
    return next;
}
```

这里 **`j` 有两个身份**：既是“上一个位置的最长 border 长度”，也是“下一个要和 `pattern[i]` 比较的下标”。因为数组从 0 开始，长度刚好等于下一个待比下标，代码才能写得这么短。

`while` 里的 `j = next[j-1]` 是最容易看懵的一行。别急，下一节讲失配跳转时，你会发现它和匹配时用的是同一招。

### 失配了，j 该退到哪？

现在回到匹配。假设主串指针在 `i`，模式串已经匹配到 `j`，也就是 `pattern[0..j-1]` 和 `text[i-j..i-1]` 相等。此时 `text[i]` 和 `pattern[j]` 失配。

我们要找一个新的 `j'`，让模式串的前 `j'` 个字符还能和主串已匹配段的后 `j'` 个字符对上。这个 `j'` 不是别人，正是 `pattern[0..j-1]` 的最长 border 长度，也就是 **`next[j-1]`**。

所以跳转公式只有一句：**`j = next[j-1]`，主串指针 `i` 一动不动**。对齐的变化看这张图：

![图5 失配跳转](images/fig5.png)

对着图5走一遍。`i=5`、`j=5` 时失配，`next[4]=3`，于是 `j` 从 5 退到 3，模式串起点从 0 挪到 2，主串指针还停在 5。此时拿 `text[5]='b'` 和 `pattern[3]='b'` 比，对上了，继续往下走。

凭什么一次能跳 2 格？万一跳过了怎么办？看图5 里旧对齐的 `ababa`，它的后缀 `aba` 和前缀 `aba` 已经证明相等，新模式串的 `aba` 正好接在这段后缀上。**跳过的 2 格不是猜的，是被 border 证明过的**。

那如果退到 `next[j-1]` 还是失配呢？继续退，直到 `j=0`。`j=0` 时退无可退，只能让 `i` 往前走一格。对应到代码就是一个 `while`：

```java
while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
    j = next[j - 1];        //主串 i 不动，模式串往右滑
}
```

这里的循环条件 **`j > 0` 不能少**，否则 `j-1` 会变成 -1，数组直接越界(面试官最爱在这里挖坑)。

### 完整走一遍 abababacaba

把上面的零件拼起来，`kmp` 方法就出来了：

```java
public static int kmp(String text, String pattern) {
    if (pattern == null) {
        return -1;
    }
    if (pattern.isEmpty()) {
        return 0;
    }
    int[] next = buildNext(pattern);
    int j = 0;                      //j：模式串当前要比的下标
    for (int i = 0; i < text.length(); i++) {
        while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
            j = next[j - 1];        //主串 i 不动，模式串往右滑
        }
        if (text.charAt(i) == pattern.charAt(j)) {
            j++;
        }
        if (j == pattern.length()) {
            return i - j + 1;       //i - m + 1，首次出现的起点
        }
    }
    return -1;
}
```

代码看着不长，但**字符串匹配最怕的就是“看起来对，边界一跑就崩”**。对着图6看四个关键状态：

![图6 完整匹配过程](images/fig6.png)

(1) i 从 0 走到 4，`ababa` 全部对上，`j=5`。
(2) i=5，主串是 `b`，模式串是 `c`，失配。
(3) `j=next[4]=3`，模式串起点变成 2，`text[5]` 和 `pattern[3]` 对上，`j` 回到 4。
(4) 继续走到 i=8，`j=7`，匹配完成，返回 `8-7+1=2`。

整段过程中，主串指针从 0 一路走到 8，**一次都没有回头**。这就是 KMP 和暴力匹配最本质的区别。

写个类测试一下看看：

```java
import java.util.Arrays;

public class KmpDemo {

    public static int[] buildNext(String pattern) {
        int m = pattern.length();
        int[] next = new int[m];
        int j = 0;                      //j：上一个位置的最长 border 长度
        for (int i = 1; i < m; i++) {
            while (j > 0 && pattern.charAt(i) != pattern.charAt(j)) {
                j = next[j - 1];        //延伸失败，退到更短的 border
            }
            if (pattern.charAt(i) == pattern.charAt(j)) {
                j++;                    //border 又长了一位
            }
            next[i] = j;
        }
        return next;
    }

    public static int kmp(String text, String pattern) {
        if (pattern == null) {
            return -1;
        }
        if (pattern.isEmpty()) {
            return 0;
        }
        int[] next = buildNext(pattern);
        int j = 0;                      //j：模式串当前要比的下标
        for (int i = 0; i < text.length(); i++) {
            while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
                j = next[j - 1];        //主串 i 不动，模式串往右滑
            }
            if (text.charAt(i) == pattern.charAt(j)) {
                j++;
            }
            if (j == pattern.length()) {
                return i - j + 1;       //i - m + 1，首次出现的起点
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        String pattern = "ababaca";
        System.out.println("next = " + Arrays.toString(buildNext(pattern)));

        String text = "abababacaba";
        System.out.println("在 " + text + " 中查找 " + pattern + " -> " + kmp(text, pattern));

        String miss = "ababacb";
        System.out.println("在 " + miss + " 中查找 " + pattern + " -> " + kmp(miss, pattern));
    }
}
```

运行输出是：

> next = [0, 0, 1, 2, 3, 0, 1]
> 在 abababacaba 中查找 ababaca -> 2
> 在 ababacb 中查找 ababaca -> -1

输出和手算完全一致。你也可以把 `text` 换成别的串，多跑几组边界，比如模式串比主串长、主串里根本没有模式串的第一个字符，看看 `-1` 是不是都能稳稳返回。

### 为什么是 O(n+m)？

很多人看到 `for` 里套 `while`，第一反应是 O(nm)。其实这笔账要算在 `j` 头上。把账本画出来：

![图7 KMP 复杂度拆解](images/fig7.png)

看图7 左边，求 next 时 `i` 从 1 走到 m-1，一共 m-1 步。`j` 每次最多加 1，所以整个过程中 `j` 最多加 m 次；而 `while` 每转一圈，`j` 至少减 1，`j` 又不可能小于 0，所以 `j` 最多减 m 次。加和减都是 O(m)，求 next 就是 **O(m)**。

右边匹配同理：`i` 走 n 步，`j` 每次最多加 1，总共最多加 n 次；每次 `while` 至少让 `j` 减 1，减的总次数不会超过加的总次数，所以也是 O(n)。**`j` 的每一次下降，都是在花之前攒下来的上升，不可能凭空下降**。

把两本账合起来：**O(m) + O(n) = O(n+m)**。空间上多了一个长度为 m 的 next 数组，是 O(m)。

`while` 明明可能连续转好几圈，怎么能按一次算？因为那几圈都在还债，把 `j` 之前涨上去的高度降下来。从整个流程看，`j` 的总上升次数有限，总下降次数也就有限，均摊到每个字符上就是常数次。

### 结语

到这里，本文对 KMP 的介绍就结束了。我们捋了暴力匹配为什么要回退、border 是什么、next 怎么逐位手算、失配时为什么是 `j=next[j-1]`，最后还把 O(n+m) 的账算了一遍。

下次面试官让你手写 KMP，你可以先画一个 `abab`，指出那个 `ab`，再淡定地说一句"这段我还能接着用"。想再稳一点，拿 `abababacaba` 把 `next` 手推一遍，推到 `i=5` 那次连续回退还不乱，这题就真过关了。
