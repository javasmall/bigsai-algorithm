# 数据结构与算法—快速幂与矩阵快速幂(二进制拆分、取模与斐波那契)

前面讲位运算时，我们把整数当成 32 个开关；这一篇继续用二进制，只不过拆的对象换成了整个指数。

假如面试官甩给你一道题：求 2^1000000000 mod 1_000_000_007，你会怎么写？

很多人的第一反应是开个 for 循环，乘一次算一次。指数是 13 时这招很好使，指数涨到十亿，循环就要跑十亿次；就算你不在乎时间，long 也装不下 2^63 以后的结果(乘到 2^63 就开始乱套)。一个嫌慢，一个嫌大，朴素循环就这么卡死了。

这一篇把快速幂的二进制拆分、迭代和递归写法、取模，以及矩阵快速幂求斐波那契一次捋顺。

### 循环乘：老实人的 O(n)

先看最老实的写法，拿一个 result 从 1 开始，循环 exp 次，每次乘一个 base：

```java
long result = 1;
for (int i = 0; i < exp; i++) {
    result *= base;
}
```

exp=13 时乘 13 次，得到 8192，没毛病。但它的时间复杂度是 **O(exp)**，乘多少次完全看指数的脸色。

你可能会问：那我把 exp 换成 long，总能算 2^1000000000 了吧？当然不可以。long 只有 64 位，2^63 就超过它的上限了；就算搬出大数类，十亿次乘法也够你等到怀疑人生。

所以问题不在算得准不准，而在**乘得太多**。要把十亿次乘法压成几十次，得从指数的二进制表示上打主意。

### 把指数拆成二进制

13 的二进制是 1101，也就是 13 = 8 + 4 + 1。代进幂里：

**2^13 = 2^8 × 2^4 × 2^1**

原本 13 个 2 连乘，现在只要三个因子相乘。这就像凑 13 块钱，不用掏 13 个一元硬币，拿 8 元、4 元、1 元三张就够(钱包表示轻松多了)。

那 2^8、2^4、2^1 从哪来？**让底数自己平方**：2 平方得 4，4 平方得 16，16 平方得 256。每平方一次，指数翻倍；把二进制里为 1 的那几份挑出来乘在一起，就凑出了 2^13。

具体可以看这张图：

![图1 2^13 的二进制拆分](images/fig1.png)

例如上图，13 的二进制是 1101，从右往左的权值分别是 1、2、4、8；为 1 的是 bit0、bit2、bit3 这三位，对应 2^1=2、2^4=16、2^8=256。三个因子一乘，256×16×2=8192。中间那个 2^2 因为该位是 0，直接跳过。

a^8 在旁边插嘴："我是 a^4 平方出来的，一步顶八步！"确实，一次平方就从 a^4 蹦到了 a^8。

核心就是**一句话：快速幂不是少乘，而是把指数拆成 2 的幂次，再用不断平方的底数去凑**。

### 13 次变 7 次，十亿次变 43 次

数一数乘法次数。朴素版算 2^13 要乘 13 次；快速幂里，平方 4 次、累乘 3 次，一共 7 次。图里 4 个青格是平方，3 个粉格是累乘。

具体对比看这张图：

![图2 朴素 O(n) 与快速幂 O(logn) 的对比](images/fig2.png)

指数越大，差距越夸张。1e9 的二进制是 30 位，其中 13 个 1；快速幂做 30 次平方、13 次累乘，一共 43 次。**十亿次和四十三次，这就是 O(n) 和 O(logn) 的差别**。

别小看这个 log。指数每翻一倍，快速幂只多一次平方；朴素版却要多乘一倍。数据一大，一个还在跑，一个早就交卷了。

### 迭代版：底数平方，指数右移

快速幂有递归和迭代两副面孔，先看迭代版，它最贴近刚才的画面。代码里会先带着 `mod` 走，取模的门道下一节再细说。循环里固定做三件事：

(1) 看 exp 的最低位，**是 1 就把 base 乘进 result**；
(2) **base 自乘**，准备好下一份；
(3) **exp 右移一位**，把刚处理完的位丢掉。

一直重复到 exp 变成 0。

整个过程看这张图：

![图3 迭代快速幂：底数平方、指数右移](images/fig3.png)

例如上图 exp=13：第 1 步最低位是 1，result 从 1 变 2，base 从 2 变 4，exp 从 13 变 6；第 2 步最低位是 0，result 不动，base 变 16，exp 变 3；第 3 步最低位是 1，result 变 32，base 变 256，exp 变 1。最后一位再收一次，32×256=8192。

具体实现代码为：

```java
public static long fastPow(long base, long exp, long mod) {
    long result = 1;
    base %= mod;
    while (exp > 0) {
        if ((exp & 1) == 1) {
            result = result * base % mod;   //当前位是 1，收下这一份
        }
        base = base * base % mod;           //底数平方，准备下一位
        exp >>= 1;                          //指数右移，处理下一位
    }
    return result;
}
```

偶数位的时候 result 没动，会不会漏乘？其实不会。**每一位的 base 都是底数的对应次幂，只有该位为 1 才需要它；为 0 说明这一份不该出现，跳过才是对的**。

顺便说一句，`exp & 1` 和 `exp % 2` 对非负指数结果一样，但前者更快，也更像"看最低位"这个动作。

细心的你可能发现，exp 归零后 base 还会再平方一次，这次是白算的；所以图里只画了 3 步平方。标准写法图省事，留着也无伤大雅，想抠掉就把平方挪到右移之后再加个判断。

### 取模：每一步都取，别攒到最后

刚才的代码里，每一步都带着 `% mod`。乘法次数降下来了，可 2^1000000000 这个数本身还是大得离谱。**快速幂解决"乘得慢"，取模解决"装不下"**。

取模有一条很好用的性质：

**(a × b) % mod = ((a % mod) × (b % mod)) % mod**

所以每做完一次乘法就取一次模，让数字始终待在 mod 以内。取模就像给数字套了个紧箍咒，每长一截就勒回去，根本不给它膨胀的机会。

两条路的区别看这张图：

![图4 每步取模，防止溢出](images/fig4.png)

例如上图，上面那条路把 2 的幂一路攒着，2^50 已经是 1.1e15，2^63 直接顶破 long；下面那条路每乘一次就取模，base 和 result 始终小于 mod，乘出来的中间值小于 mod²。

mod 取 1_000_000_007 时，mod² ≈ 1e18，还在 long 的 9.22e18 以内，安全。这里**需要注意**两点：一是 base 进来先 `% mod`，防止传进来就超范围；二是模数全文统一，别一会儿 1e9+7 一会儿 1e8+7。

### 递归版：一半一半地乘

迭代版像流水线，递归版更像分治：要求 a^n，先求 a^(n/2)，再平方。

```java
public static long fastPowRec(long base, long exp, long mod) {
    if (exp == 0) {
        return 1;
    }
    long half = fastPowRec(base, exp / 2, mod);
    long square = half * half % mod;
    if ((exp & 1) == 1) {
        return square * (base % mod) % mod;
    }
    return square;
}
```

偶数时 a^n = (a^(n/2))²，奇数时再多乘一个 a。**递归深度是 log₂exp，十亿的指数也就 30 层，不用担心爆栈**。

这里**必须注意**：递归版和迭代版要用同一个 mod。有些旧版本把递归版写成 `10000007`，比迭代版少一个 0；小指数时碰巧都能过，指数一大，两版结果就对不上。本文统一为 `1_000_000_007`。

### 指数再大、指数为负、底数是复数

指数大到 long 的上限 9.22e18？循环次数是 log₂(9.22e18) ≈ 63，还是几十次。**快速幂怕的从来不是指数大，而是你不会拆**。

指数为负呢？实数域里把底数取倒数，负指数就变正指数；模运算里得先求逆元。mod 是质数且底数不是它的倍数时，`a^(mod-2)` 就是 a 的逆元(费马小定理)，于是 `a^(-n)` 可以化成 `(a^(mod-2))^n`。

底数还能是复数。复数乘法 `(a+bi)(c+di) = (ac-bd) + (ad+bc)i` 同样满足结合律，也有单位元 1，所以 `(a+bi)^n` 也能用这套骨架算，快速幂的代码一行都不用改。

说到这儿，快速幂的真正前提就浮出来了：**只要一种乘法满足结合律、有单位元，就能用快速幂**。整数、复数、矩阵，全是这套骨架的乘客。

### 矩阵快速幂：把递推装进矩阵

先补一嘴矩阵乘法。两个 k×k 矩阵相乘，结果的第 i 行第 j 列，等于左边第 i 行和右边第 j 列对应相乘再相加：

**c[i][j] = a[i][0]×b[0][j] + a[i][1]×b[1][j] + … + a[i][k-1]×b[k-1][j]**

具体乘法过程看这张图：

![图5 2×2 矩阵乘法](images/fig5.png)

例如上图，左边第一行 [1,1] 乘右边第一列 [1,1]，1×1+1×1=2，就是 c00；第一行乘第二列，1×1+1×0=1，就是 c01。一个 k 阶矩阵乘法要算 k² 个元素，每个元素 k 次乘加，所以是 **O(k³)**。

那矩阵和斐波那契有什么关系？斐波那契的递推是 F(n)=F(n-1)+F(n-2)，**每一项都是前两项的线性组合**。线性组合，正好可以写成矩阵乘法：

![图6 斐波那契转移矩阵](images/fig6.png)

把 F(n) 和 F(n-1) 摞成一个列向量，转移矩阵 [[1,1],[1,0]] 一乘，就得到下一对。这个矩阵怎么来的？把 `F(n)=F(n-1)+F(n-2)` 写成两行：第一行需要前两项的系数 1、1；第二行表示 `F(n-1)=F(n-1)`，系数 1、0。拼起来就是 M。不断展开：

**[F(n); F(n-1)] = M^(n-1) × [F(1); F(0)]**

于是求 F(n) 变成了求 M 的 n-1 次幂。矩阵的幂，当然也能用快速幂——底数从整数换成矩阵，乘法换成矩阵乘法，骨架一模一样。

**为什么能用矩阵？因为线性递推可以写成矩阵乘，而矩阵乘法满足结合律**，快速幂只认这一条。

### 矩阵快速幂代码

把整数快速幂的乘法换成矩阵乘法，就是矩阵快速幂：

```java
public static long[][] matrixPow(long[][] m, long exp, long mod) {
    int k = m.length;
    long[][] result = new long[k][k];
    for (int i = 0; i < k; i++) {
        result[i][i] = 1;                  //单位矩阵，相当于整数里的 1
    }
    long[][] base = new long[k][k];
    for (int i = 0; i < k; i++) {
        for (int j = 0; j < k; j++) {
            base[i][j] = m[i][j] % mod;
        }
    }
    while (exp > 0) {
        if ((exp & 1) == 1) {
            result = multiply(result, base, mod);
        }
        base = multiply(base, base, mod);
        exp >>= 1;
    }
    return result;
}

private static long[][] multiply(long[][] a, long[][] b, long mod) {
    int k = a.length;
    long[][] c = new long[k][k];
    for (int i = 0; i < k; i++) {
        for (int t = 0; t < k; t++) {
            if (a[i][t] == 0) {
                continue;                   //剪掉 0，少做无用的乘法
            }
            for (int j = 0; j < k; j++) {
                c[i][j] = (c[i][j] + a[i][t] * b[t][j]) % mod;
            }
        }
    }
    return c;
}
```

这段和整数版比，只换了两样东西：result 从 1 变成单位矩阵，`*` 变成 `multiply`，其余原封不动。**骨架不变，只换乘法**。

矩阵版复杂度是 **O(k³ logn)**，这里的 n 就是指数：每轮最多两次矩阵乘法，每次 O(k³)，一共 logn 轮。斐波那契是 2 阶矩阵，k=2，所以是 O(log n)。

坑也在这儿：**矩阵乘法不满足交换律**，累乘顺序别乱写。这里 result 在左、base 在右，和整数版 `result * base` 保持一致。

### 手撕 F(10)

光说不练假把式，走一遍 F(10)。n=10，指数是 n-1=9，二进制 1001。

具体步骤看这张图：

![图7 矩阵快速幂求 F(10)](images/fig7.png)

从 M^1 开始不断平方：M^1=[[1,1],[1,0]]，M^2=[[2,1],[1,1]]，M^4=[[5,3],[3,2]]，M^8=[[34,21],[21,13]]。9 的二进制是 1001，只需要 M^8 和 M^1，乘起来 M^9=[[55,34],[34,21]]，第一行第一列就是 F(10)=55。

对一下数列：0、1、1、2、3、5、8、13、21、34、55，没错。M^n 的结构就是 [[F(n+1),F(n)],[F(n),F(n-1)]]，四个位置全是斐波那契数，这不是巧合。

具体实现代码为：

```java
public static long fib(int n) {
    if (n <= 0) {
        return 0;
    }
    if (n <= 2) {
        return 1;
    }
    long[][] m = {{1, 1}, {1, 0}};
    long[][] p = matrixPow(m, n - 1, MOD);
    return p[0][0];
}
```

方法里直接用了类里的 `MOD`，省得每次传模数。

这里用 n-1 次幂，是因为起始向量取的是 [F(1),F(0)]=[1,0]；如果从 [F(2),F(1)] 出发，指数就写 n-2。**两种写法都对，别混着用**。

### 完整代码与实跑

把上面的方法装进一个类，main 里跑三组数据：2^13、F(10)、F(50)。

```java
public class FastPower {
    static final long MOD = 1_000_000_007L;

    public static long fastPow(long base, long exp, long mod) {
        long result = 1;
        base %= mod;
        while (exp > 0) {
            if ((exp & 1) == 1) {
                result = result * base % mod;   //当前位是 1，收下这一份
            }
            base = base * base % mod;           //底数平方，准备下一位
            exp >>= 1;                          //指数右移，处理下一位
        }
        return result;
    }

    public static long fastPowRec(long base, long exp, long mod) {
        if (exp == 0) {
            return 1;
        }
        long half = fastPowRec(base, exp / 2, mod);
        long square = half * half % mod;
        if ((exp & 1) == 1) {
            return square * (base % mod) % mod;
        }
        return square;
    }

    public static long[][] matrixPow(long[][] m, long exp, long mod) {
        int k = m.length;
        long[][] result = new long[k][k];
        for (int i = 0; i < k; i++) {
            result[i][i] = 1;
        }
        long[][] base = new long[k][k];
        for (int i = 0; i < k; i++) {
            for (int j = 0; j < k; j++) {
                base[i][j] = m[i][j] % mod;
            }
        }
        while (exp > 0) {
            if ((exp & 1) == 1) {
                result = multiply(result, base, mod);
            }
            base = multiply(base, base, mod);
            exp >>= 1;
        }
        return result;
    }

    private static long[][] multiply(long[][] a, long[][] b, long mod) {
        int k = a.length;
        long[][] c = new long[k][k];
        for (int i = 0; i < k; i++) {
            for (int t = 0; t < k; t++) {
                if (a[i][t] == 0) {
                    continue;
                }
                for (int j = 0; j < k; j++) {
                    c[i][j] = (c[i][j] + a[i][t] * b[t][j]) % mod;
                }
            }
        }
        return c;
    }

    public static long fib(int n) {
        if (n <= 0) {
            return 0;
        }
        if (n <= 2) {
            return 1;
        }
        long[][] m = {{1, 1}, {1, 0}};
        long[][] p = matrixPow(m, n - 1, MOD);
        return p[0][0];
    }

    public static void main(String[] args) {
        System.out.println("2^13 mod 1e9+7 = " + fastPow(2, 13, MOD));
        System.out.println("递归版 2^13 = " + fastPowRec(2, 13, MOD));
        System.out.println("F(10) = " + fib(10));
        System.out.println("F(50) mod 1e9+7 = " + fib(50));
        long a = 0, b = 1;
        for (int i = 0; i < 50; i++) {
            long t = a + b;
            a = b;
            b = t;
        }
        System.out.println("F(50) 精确值 = " + a);
    }
}
```

写个类测试一下看看：

> 2^13 mod 1e9+7 = 8192
> 递归版 2^13 = 8192
> F(10) = 55
> F(50) mod 1e9+7 = 586268941
> F(50) 精确值 = 12586269025

F(50) 的真实值是 12586269025，取模后是 586268941，两个数一对，说明矩阵快速幂没算错。

### 结语

到这里，快速幂和矩阵快速幂就讲完了。指数拆成二进制、底数不断平方、每步取模防溢出，最后把同一副骨架搬到矩阵上，斐波那契也能 log 时间出结果。

矩阵快速幂的变形还有很多，比如带常数项的递推、多维状态转移，套路都是"找转移矩阵 + 快速幂"。**只要你能把递推写成矩阵乘，剩下的就是今天这点代码**。

建议你先手算一遍 2^13 和 F(10)，再改改 `fastPow` 的模数跑两组数据；等你能把"为什么每步都要取模"讲清楚，矩阵快速幂那几行代码就只是换了个乘法而已。
