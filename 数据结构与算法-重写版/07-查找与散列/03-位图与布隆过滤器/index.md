# 数据结构与算法—位图与布隆过滤器(40亿个数判存在，512MB就够了)

40 亿个整数，问某个数在不在，先倒下的往往不是算法，是内存。

面试里最常见的答法是塞进HashSet，查询O(1)，很香。可一个Integer对象16字节，HashMap的Node又要32字节，再加table数组，40亿个元素乘下来200GB都打不住。这不是算法问题，是内存问题(这笔账很多人没算过)。

排序后二分呢？40亿个int本身就要16GB，还没算排序的开销。这篇就把账算到底：位图怎么用512MB装下40亿个数，布隆过滤器又怎么用更少的位回答"在不在"。

### 先算一笔内存账

HashSet像个负责过头的班主任，给每个学生都建一份档案袋；可我们只想知道"来没来"，花名册上画个勾就够了。

位图就好比那本花名册，**每个数只占1个bit，0表示不在，1表示在**。40亿按2³²算，2³²个bit除以8，正好512MB。三种存法放一起对比一下：

![图1 HashSet、int[] 与位图的内存对比](images/fig1.png)

看图，HashSet约200GB，int[]要16GB，位图只要512MB。同样的40亿个数，内存差了四百倍。

**判存在只需要一个"在不在"的答案，一个bit就够，没必要给每个数配一间房**。

### 位图：一个bit管一个数

> 位图(BitMap)：用一段连续的二进制位表示整数集合，第n位为1表示n存在，为0表示不存在。

位图底层就是一个long数组，每个long有64位，正好管64个数。先看看它的结构：

![图2 位图结构与置位、查询](images/fig2.png)

要把100放进去：wordIndex = 100 / 64 = 1，选中words[1]；bitIndex = 100 % 64 = 36，定位第36位；再把1L左移36位，和words[1]按位或，这一位就置1了。

查5就反过来：wordIndex = 0，bitIndex = 5，取出words[0]的第5位，是0，说明5不在。

具体实现代码为：

```java
public void set(int n) {
    words[n / 64] |= 1L << (n % 64);   //1L 不能写成 1
}

public boolean get(int n) {
    return (words[n / 64] & (1L << (n % 64))) != 0;
}

public void clear(int n) {
    words[n / 64] &= ~(1L << (n % 64));
}
```

三个方法的核心都只有一行，**除法和取模负责定位，移位和与或负责改位**。把40亿个数依次set一遍，再从小到大扫位输出，天然就是有序的，还顺手去了重(别小看这一步，排序都省了)。这就是位图排序，复杂度O(n + 值域/64)，值域不大时比比较排序还快。Java自带的BitSet也是这套思路，内部同样是long[]。

这里**需要注意**：`1L`的L不能丢。写成`1 << 36`，Java按int移位，只取低5位，36 % 32 = 4，你置的是第4位(这种bug查起来能让人怀疑人生)。

移位数也要先`% 64`，因为long的移位只取低6位，`1L << 64`绕一圈还是`1L`。还有个小坑：int最大约21亿，真要用位图装40亿个数，参数n和容量都得换成long，数组下标再强转成int；思路还是那三句。

为啥非用long，int不行吗？行，就是数组长一倍，算下标还多一次乘除；long一次管64个，顺手。

### 位图不是万能的

位图这么省，是不是以后判重都上它？未必。

**位图的大小由值域决定，跟你存了几个数没关系**。存1、10⁹、10¹⁸这三个数，也得开10¹⁸个bit，约125PB，比HashSet还离谱。

所以它只适合**值域不大、比较稠密**的整数：40亿个数、用户ID、年龄、成绩。值域稀疏，或者要存字符串，位图就没辙了。遇到负数也不慌，整体加个偏移量搬到非负区间，和计数排序一个套路。

那字符串判重怎么办？这就轮到布隆过滤器了。

### 布隆过滤器：k个哈希，k个bit

它和位图经常一起出现，但分工不同：**位图管连续整数，布隆管任意对象**。

> 布隆过滤器(Bloom Filter)：用k个哈希函数把元素映射到m位的位数组，查询时k位全为1才判"可能存在"，否则"一定不存在"。

思路很朴素：先把字符串哈希成整数，再按位图存。只不过它不存一个位置，而是用k个哈希函数算出k个位置，全部置1。

具体分两步：

(1) add：算出k个位置，全部置1；
(2) mightContain：k位全为1才返回"可能存在"，中途遇到0就返回"一定不存在"。

这就像小区保安认人：他不记身份证号，只记三个特征——戴眼镜、格子衫、双肩包。三个都对上，他说"可能是你"；有一个不对，那肯定不是你。具体映射过程看这张图：

![图3 三个哈希把 abc 映射到三个 bit](images/fig3.png)

看图，abc经过三个哈希落到第4、10、11位，三位都置1，登记完成。

查xyz时，三个哈希算出3、11、14。第3位是0，程序读到这一位就返回false，**后面两位根本不用看**。查询过程是这样的：

![图4 查询 xyz 时有一位是 0，直接判不存在](images/fig4.png)

**布隆过滤器只有两种回答：一定不存在、可能存在。它不会把加过的元素说成不存在，但可能把没加过的说成存在**。这也是面试常问的点：布隆说"在"不可全信，说"不在"一定可信。它的add和mightContain都只算k次哈希、看k个bit，复杂度O(k)，跟元素个数n没关系。

### 误判是怎么来的

接着加入bigsai和java，16位里已经有8位是1。这时查一个从没加过的nobody，它算出的三个位置是0、5、8——巧了，这三位分别被bigsai和java点亮过，全是1。看这张图：

![图5 三个 bit 恰好全为 1，产生误判](images/fig5.png)

于是布隆回答：可能存在。可nobody压根没来过，这就是一次**误判(false positive)**。

某个bit也很委屈："我被置1了，但我也不知道是谁干的"。它只知道自己被点亮，至于是谁点的，一概不记得。

**布隆丢掉了"谁"的信息，只留下"有没有"**。加过的元素，k个位置在add时一定被置1，之后只置1不清0，所以绝不会漏报(no false negative)。

这也解释了它的脾气：位越满越容易误判，所以m要给够；可m给太大又费内存，工程上就是拿空间换误判率。

### 为什么不能删

删掉一个元素，把它的k位清0不就行了？当然不可以。

这些位是大家共用的。假设另一个元素也算到了第11位，你把abc的第11位清0，它立刻从"可能存在"变成"一定不存在"——**漏报比误报严重得多**。

所以布隆过滤器**只增不删**。真要支持删除，就把每个bit换成小计数器，add加1、删除减1，这是计数布隆过滤器；代价是空间翻几倍。

误判率由位数组m、哈希个数k、元素个数n决定，近似公式是 p ≈ (1 − e^(−kn/m))^k，推导不展开。

直觉是：n越大、m越小，位被占得越满，误判率越高；k太大，位填得快、查询也慢。最优k大约在 (m/n)ln2 附近。k个哈希最好彼此独立，工程上用加盐近似；不然算出来的位置总扎堆，等于白置。

反着用也行：给定n和能忍受的p，m ≈ −n·ln p / (ln2)²。一亿个元素、1%的误判，m约9.6亿位(约120MB)，k取7。

拿上面的例子验算：m=16、k=3、n=3，p约7.96%；k不变，把m加到64，p会降到0.23%——位数翻4倍，误判率降了三十多倍。

### 代码与运行结果

两个类都不长，完整代码在下面，需要的自取。为了让位数组能直接打印，布隆只开16位(m=16, k=3)，真实场景按公式算。工程上不用自己造轮子，Guava的BloomFilter、RedisBloom的BF.ADD/BF.EXISTS都是现成的。

```java
/**
 * @author bigsai
 */
class BitMap {
    private final long[] words;

    public BitMap(int maxValue) {
        this.words = new long[maxValue / 64 + 1];   //一个 long 管 64 个数
    }

    public void set(int n) {
        words[n / 64] |= 1L << (n % 64);            //先定位 long，再定位 bit；1L 不能写成 1
    }

    public void clear(int n) {
        words[n / 64] &= ~(1L << (n % 64));         //取反再与，只抹掉这一位
    }

    public boolean get(int n) {
        return (words[n / 64] & (1L << (n % 64))) != 0;
    }
}

class BloomFilter {
    private final long[] words;
    private final int bitCount;    //m：一共多少位
    private final int hashCount;   //k：几个哈希函数
    private int size;              //n：已经加了多少个元素

    public BloomFilter(int bitCount, int hashCount) {
        this.bitCount = bitCount;
        this.hashCount = hashCount;
        this.words = new long[(bitCount + 63) / 64];
    }

    private int index(String key, int salt) {
        int h = key.hashCode();
        h = h * 31 + salt * 0x9E3779B9;   //加盐：同一份 hashCode 搅出 k 个位置
        h ^= h >>> 16;
        h *= 0x7FEB352D;
        h ^= h >>> 15;
        h *= 0x846CA68B;
        h ^= h >>> 16;
        return Math.floorMod(h, bitCount);
    }

    public void add(String key) {
        for (int i = 0; i < hashCount; i++) {
            int p = index(key, i);
            words[p / 64] |= 1L << (p % 64);
        }
        size++;
    }

    public boolean mightContain(String key) {
        for (int i = 0; i < hashCount; i++) {
            int p = index(key, i);
            if ((words[p / 64] & (1L << (p % 64))) == 0) {
                return false;   //一位是 0，直接判"一定不存在"
            }
        }
        return true;            //k 位全是 1，只能说"可能存在"
    }

    public double falsePositiveRate() {
        double free = 1 - Math.exp(-1.0 * hashCount * size / bitCount);
        return Math.pow(free, hashCount);
    }

    public int usedBits() {
        int used = 0;
        for (long w : words) {
            used += Long.bitCount(w);
        }
        return used;
    }

    public String bits() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < bitCount; i++) {
            sb.append((words[i / 64] & (1L << (i % 64))) != 0 ? '1' : '0');
        }
        return sb.toString();
    }
}

/**
 * @author bigsai
 */
public class BloomDemo {
    public static void main(String[] args) {
        BitMap bitMap = new BitMap(100);
        bitMap.set(1);
        bitMap.set(5);
        bitMap.set(100);
        System.out.println("位图存入 1、5、100");
        System.out.println("查 5：" + bitMap.get(5));
        System.out.println("查 6：" + bitMap.get(6));
        bitMap.clear(5);
        System.out.println("clear(5) 后再查 5：" + bitMap.get(5));

        BloomFilter filter = new BloomFilter(16, 3);
        filter.add("abc");
        filter.add("bigsai");
        filter.add("java");
        System.out.println();
        System.out.println("布隆过滤器 m=16，k=3");
        System.out.println("位数组：" + filter.bits());
        System.out.println("下标  ：0123456789012345");
        System.out.println("已置 1 的位数：" + filter.usedBits() + " / 16");
        System.out.println("查 abc：" + filter.mightContain("abc"));
        System.out.println("查 xyz：" + filter.mightContain("xyz"));
        System.out.println("查 nobody(没加过)：" + filter.mightContain("nobody"));
        System.out.printf("误判率估算：%.2f%%%n", filter.falsePositiveRate() * 100);
    }
}
```

写个类测试一下看看：

> 位图存入 1、5、100
> 查 5：true
> 查 6：false
> clear(5) 后再查 5：false
>
> 布隆过滤器 m=16，k=3
> 位数组：1000110010111100
> 下标  ：0123456789012345
> 已置 1 的位数：8 / 16
> 查 abc：true
> 查 xyz：false
> 查 nobody(没加过)：true
> 误判率估算：7.96%

位图这边，5在、6不在，clear之后5也不在了。布隆这边，abc返回true，xyz返回false，nobody从没加过却也返回true——这就是刚才的误判。**口径要分清**：16 位里实际亮了 8 位，如果按当前 50% 的占用率粗算(k=3)，误判率约 0.5³=12.5%；输出里的 7.96% 是按公式 (1-e^(-kn/m))^k 算的期望值，两者不是同一张位图的实测结果。

### 用在哪

缓存穿透是最经典的场景。有人拿不存在的id疯狂请求，Redis没有，请求全砸到数据库。在Redis前挂一个布隆过滤器，先过一遍：一定不存在的直接返回空，**数据库连被敲门的资格都没有**。整个流程看这张图：

![图6 布隆过滤器拦截缓存穿透](images/fig6.png)

注意，布隆说"可能存在"的请求还得放行，它只负责挡掉确定没有的那部分，再配合空值缓存，效果更稳。

爬虫URL去重也常用：上亿条URL，存完整字符串太费内存，只存64位哈希也要800MB；用布隆，一百多MB就能扛，误判的代价只是少爬一个页面。

垃圾邮件判断、黑名单过滤也是同一个套路。HBase、LevelDB这些存储引擎也会用布隆判断key可不可能在数据文件里，省掉一次磁盘IO。

**只关心在不在、能容忍一点误判、数据量大到内存装不下**，这三条凑齐，布隆就该上场了。

### 结语

到这里，位图和布隆过滤器就讲完了。40 亿个数的内存账、wordIndex 和 bitIndex 的定位、布隆为什么"宁可错报、绝不漏报"、为什么不能删，都过了一遍。

两个结构都不复杂，代码加起来也就几十行。真正容易翻车的是细节：`1L` 丢了 L、移位数忘了 `% 64`、把 50% 占用率直接代进公式。这几处我都在正文里点了名，自己写的时候照着核一遍就行。
