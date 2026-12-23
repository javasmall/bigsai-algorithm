# 数据结构与算法—散列表(哈希函数、冲突处理、扩容与手写HashMap)

散列表，说白了就是**不再比大小，直接把 key 算成地址**。

查找这件事，我们一路升级：顺序表从头扫，O(n)；排好序做二分，或者上二叉排序树、跳表，O(logn)。可面试官有时候会追问一句：还能不能更快？

O(logn) 已经很香了(确实香)。但有没有一种办法，连"比"都不比，算一下就知道数据在哪？哈希表就是答案：一个大数组加一个哈希函数，平均 O(1) 存取。这篇把哈希函数、冲突处理、装载因子和扩容过一遍，最后手写一个能跑起来的链地址法 HashMap。

### 哈希函数：把 key 算成下标

数组按下标访问是 O(1)，这个我们都知道。可数组的下标是 0、1、2 这样的连续整数，业务里的 key 却是学号、身份证号、字符串，怎么塞进去？

哈希函数就是干翻译的：**输入一个 key，输出一个数组下标**。

```text
index = hash(key) % capacity
```

capacity 是桶数组的长度，取余保证下标落在 0 到 capacity-1 之间。比如 capacity=8，key=18，18%8=2，18 就住 2 号桶。

整个流程三步：key 进哈希函数，算出哈希值；哈希值对容量取余；拿着下标直接访问数组。具体可以看这张图：

![图1 key 经哈希映射为下标](images/fig1.png)

通过上图可以看到，18、25、32 各走各的通道，最后落到 0 到 7 号桶里。**算出来的下标就是数据的新地址**，不用从头找。

你可能会问：哈希函数随便写一个 `key % capacity` 不就行了？当然不是。一个好的哈希函数至少要满足三条。

- **确定性**：同一个 key，每次算出来必须是同一个下标。今天算出 2，明天算出 5，存进去就再也找不回来了。
- **均匀**：key 映射到每个桶的概率尽量一样，别让一堆 key 挤在同一个桶里。
- **高效**：计算本身得是 O(1)，最好只有几次加减乘除和位运算；哈希函数里再套个 O(n) 的循环，那就本末倒置了。

常见构造方法有三种，点到为止。**直接定址法**最简单：`hash(key) = key - min`，key 连续且范围小时一人一个坑，绝不冲突；但 key 稀疏时会浪费大量空桶，比如 key 是 1 和 1000000，中间一百万个格子全空着。

**除留余数法**是 `hash(key) = key % p`，p 一般取质数。它实现简单、速度飞快，是最常用的一种。具体看这张图：

![图2 除留余数法示例](images/fig2.png)

上图容量取 8，18 落在 2 号桶，25 落在 1 号，32 落在 0 号；容量取 7 时，18、25、32 相差 7，齐刷刷挤进 4 号桶(选 p 真是个技术活)。**p 选得不好，哈希函数再快也白搭**。

**平方取中法**也不难：先把 key 平方，再取中间几位。比如 1234²=1522756，掐头去尾取中间三位 227。平方之后每一位都受原 key 的多个数位影响，分布更均匀；缺点是 key 很大时得处理大数。

这三种会用一个、知道各自适用场景就行，面试一般不会让你现场证明哈希函数的均匀性。

### 冲突：鸽子多了，窝不够

哈希函数设计得再好，冲突也躲不掉。

为什么？**鸽巢原理**：如果有 n 个 key，却只有 m 个桶，n>m 时，必定至少有一个桶塞进两个 key。就算 n≤m，哈希函数把远大于桶数的 key 空间压进有限的下标空间，冲突也依然可能发生。

就像快递柜：取件码算出来的格口就那么多个，包裹一多，总有人分到同一格。(快递柜不会帮你把包裹叠起来，哈希表得自己想办法。)具体看这张图：

![图3 两个 key 落到同一桶](images/fig3.png)

上图 18 和 26 都算到了 2 号桶。26 只能摊手：“咱俩撞车了，我先到的，你排队！”

冲突不是 bug，是数学。**好的哈希表不是消灭冲突，而是优雅地处理冲突**。常见套路就两大类：链地址法和开放寻址法。

### 链地址法：每个桶挂一条链表

链地址法的思路特别直白：**每个桶不存一个元素，而是挂一条链表**。冲突的 key 就往后接，像快递柜一格挂了一串袋子。具体长这样：

![图4 链地址法结构](images/fig4.png)

上图桶数组有 8 个格子，2 号桶挂着 18 → 26 两个节点，5 号桶挂着 21。查找 26 时，先算到 2 号桶，再顺着链表比较，两步就找到。

具体操作就三句话：

(1) put：算出下标，桶里已有相同 key 就更新 value，没有就头插到链表最前面。
(2) get：算出下标，顺着链表挨个比 key，相等就返回。
(3) remove：算出下标，找到节点后让前驱的 next 跨过它；删的是头节点，就改桶指针。

这里**需要注意**：比较 key 要用 `equals`，不能用 `==`。Integer 在 -128 到 127 范围内 `==` 可能碰巧对，超出范围就是两个对象，地址不同，`==` 永远 false(这个坑面试很爱问)。

链表一长，查找不就退化成 O(n) 了吗？确实。JDK 8 的 HashMap 给了一个补丁：**链表长度 ≥8 且容量 ≥64 时，把链表转成红黑树**，桶内查找从 O(n) 变成 O(logn)；容量不够 64 时先扩容，而不是急着树化。

为什么是 8？官方注释给过解释：均匀哈希下，链表长度达到 8 的概率大约在千万分之一量级，正常情况根本到不了；真到了 8，说明哈希函数或者数据分布有问题，树化是兜底。阈值 6 时再退化成链表，中间留个缓冲，避免反复横跳。

我们手写的版本先不树化，把链地址法的主干跑通；树化的条件记住，面试够用了。

具体 put 的代码为：

```java
public void put(K key, V value) {
    if (key == null) {
        throw new IllegalArgumentException("key 不能为 null");
    }
    int index = indexFor(key, table.length);
    for (Node<K, V> node = table[index]; node != null; node = node.next) {
        if (node.key.equals(key)) {
            node.value = value;    //key 已存在，只更新 value
            return;
        }
    }
    if (size + 1 > threshold) {
        resize();    //确认是新 key，再扩容
        index = indexFor(key, table.length);    //扩容后下标可能变，重算
    }
    table[index] = new Node<>(key, value, table[index]);    //头插
    size++;
}
```

### 开放寻址法：这格有人，往后挪

链地址法用链表消化冲突，开放寻址法更省事：**所有元素都住在数组里，冲突了就按规则另找一个空位**。

最常见的线性探测：算出的位置被占了，就往后看一格；还占着，再往后一格，走到数组末尾就绕回开头。**这好比教室里按学号找座位，座位有人就往后挪一个。**

```text
index = (hash(key) + i) % capacity，i = 0,1,2...
```

走一遍就懂了：

![图5 开放寻址线性探测](images/fig5.png)

上图 18 本来该住 2 号桶，可 2 号被 26 占了；看 3 号，被 27 占了；看 4 号，空的，18 住下。查找时也按同样的路走：先看 2 号，不是；再看 3 号、4 号，直到命中或者遇到空位。

这里**需要注意**：删除不能直接把格子清空，否则后面的元素就断线了。比如删了 26，查 18 走到 2 号看见空位，会以为 18 不存在。解决办法是打一个**墓碑**标记：格子逻辑上删了，但探测链不能断。

线性探测的毛病是**堆积**：一旦出现一段连续被占的格子，后来者全得排在这段后面，越堆越长。看这张图：

![图6 线性探测的堆积问题](images/fig6.png)

上图 2 到 7 号连续占了 6 格，新来的 34 本来该去 2 号，结果一路探到 8 号，整整走了 7 步。**堆积不是某一次冲突造成的，是冲突会互相传染**。

为了缓解堆积，还有两种探测方式：

- **二次探测**：`(hash(key) + i²) % capacity`，步长是 1、4、9、16…… 跳着找，不会挤成一长串；但它有**二次堆积**，而且容量选不好可能有些格子永远探不到。
- **双重哈希**：`(hash1(key) + i * hash2(key)) % capacity`，用第二个哈希函数决定步长。分布最好，但要多算一次哈希，而且 hash2 的结果必须和容量互质，才能保证探遍全表。

开放寻址的优点是**不用指针、缓存友好**，数组一块连续内存，CPU 缓存命中率高；缺点是**装载因子不能高**，一般到 0.5 到 0.7 就得扩容，而且删除麻烦。链地址法对高装载因子更宽容，但节点分散，缓存不友好。

### 装载因子与扩容：挤到 0.75 就搬家

不管哪种冲突处理，都绕不开一个指标：**装载因子 loadFactor = size / capacity**。

size 是已经存了多少个元素，capacity 是桶数组的长度。装载因子越大，桶越挤，冲突越多，查找越慢；装载因子太小，空桶一大堆，浪费内存。**它衡量的是“挤不挤”，也是扩容的触发器**。

Java 的 HashMap 默认阈值是 **0.75**：size 超过 capacity × 0.75 就扩容。为什么是 0.75？官方给的是时间和空间的折中：再高，冲突明显变多；再低，内存浪费。说白了就是拍脑袋拍出来的经验值(但这个值经过大量实践检验，挺稳)。具体看这张图：

![图7 装载因子与扩容](images/fig7.png)

上图容量 8、放了 6 个元素，loadFactor=6/8=0.75；再插一个就变成 7/8=0.875，超过 0.75，触发扩容：容量翻倍到 16，所有元素按新容量重新算下标，这个过程叫 **rehash**。图中橙色的就是被 rehash 的节点。

扩容为什么非要翻倍，1.5 倍不行吗？

当然可以，很多语言实现就用 1.5 倍。翻倍的好处有两个：一是容量始终是 2 的幂，JDK 可以用 `(capacity - 1) & hash` 代替取模，位运算比除法快；二是扩容后元素只有两种去向——**要么留在原下标，要么搬到“原下标 + 旧容量”**，不用每个都重新算一遍完整哈希。

不过我们手写的版本用的是取模，翻倍主要是为了简单，同时保持容量是 2 的幂，和 JDK 的思路对齐。

rehash 的代价是 O(n)：n 个节点全要重新分配。单看这一次，很贵；但把账摊开：容量 1、2、4、8……每次扩容搬的元素数量是 1、2、4……等比数列，总和不到 2n。**平摊到 n 次插入上，每次只多付常数代价，所以 put 的均摊复杂度还是 O(1)**。

这就是动态数组那一套均摊分析，换了个场景又见面了。

### 平均 O(1)，最坏 O(n)

散列表的复杂度，要分平均和最坏来说。

**平均 O(1)**：哈希函数均匀、装载因子有上限时，每个桶的平均长度是 loadFactor，查找、插入、删除都只需要算一次下标，再扫常数个节点。

**最坏 O(n)**：所有 key 都撞到一个桶里，链表长度 n，查找退化成遍历链表。JDK 8 树化后，桶内最坏降到 O(logn)，但前提是链表长度和容量都达标。

空间复杂度 O(n)，桶数组加节点，没毛病。

和 BST、跳表比，散列表的优缺点都很鲜明：

![图8 链地址法、开放寻址与红黑树化对比](images/fig8.png)

**哈希表用“算”换“比”**：它不维护顺序，换来平均 O(1)；BST 和跳表维护顺序，稳定 O(logn)，还能做范围查询、找前驱后继、按序遍历。

所以选型很简单：只做等值查找、去重、缓存，用哈希表；要范围查询、排序、找最接近的 key，用 TreeMap、跳表或者 B+ 树。**哈希表不是万能的，它只是把“等值查找”这一件事做到了极致**。

面试里还常问：HashMap 为什么无序？因为下标是哈希算出来的，跟插入顺序没关系；扩容一 rehash，顺序还会变。想要顺序，老老实实用 LinkedHashMap 或 TreeMap。

### 完整代码：手写一个链地址法 HashMap

思路捋完，直接上完整代码，需要的自取。为了便于观察，我加了 `capacity()`、`bucketLength()`、`bucketKeys()` 几个辅助方法。

resize 里有个细节：先用 next 记住后继，再按新容量重算下标，最后挂到新桶的链头。**next 不先存下来，节点一断链就找不回来了**。

```java
/**
 * @author bigsai
 */
public class MyHashMap<K, V> {
    private static class Node<K, V> {
        final K key;
        V value;
        Node<K, V> next;

        Node(K key, V value, Node<K, V> next) {
            this.key = key;
            this.value = value;
            this.next = next;
        }
    }

    private static final int DEFAULT_CAPACITY = 16;
    private static final float LOAD_FACTOR = 0.75f;

    private Node<K, V>[] table;
    private int size;
    private int threshold;    //size 超过它就要扩容
    private int resizeCount;

    public MyHashMap() {
        this(DEFAULT_CAPACITY);
    }

    @SuppressWarnings("unchecked")
    public MyHashMap(int capacity) {
        table = (Node<K, V>[]) new Node[capacity];
        threshold = (int) (capacity * LOAD_FACTOR);
    }

    //让高位也参与运算，低位分布更均匀
    private int hash(K key) {
        int h = key.hashCode();
        return h ^ (h >>> 16);
    }

    private int indexFor(K key, int capacity) {
        //& 去掉符号位，负数也能落进数组
        return (hash(key) & 0x7fffffff) % capacity;
    }

    public void put(K key, V value) {
        if (key == null) {
            throw new IllegalArgumentException("key 不能为 null");
        }
        int index = indexFor(key, table.length);
        for (Node<K, V> node = table[index]; node != null; node = node.next) {
            if (node.key.equals(key)) {
                node.value = value;    //key 已存在，只更新 value
                return;
            }
        }
        if (size + 1 > threshold) {
            resize();    //确认是新 key，再扩容
            index = indexFor(key, table.length);    //扩容后下标可能变，重算
        }
        table[index] = new Node<>(key, value, table[index]);    //头插
        size++;
    }

    public V get(K key) {
        int index = indexFor(key, table.length);
        for (Node<K, V> node = table[index]; node != null; node = node.next) {
            if (node.key.equals(key)) {
                return node.value;
            }
        }
        return null;
    }

    public V remove(K key) {
        int index = indexFor(key, table.length);
        Node<K, V> prev = null;
        Node<K, V> node = table[index];
        while (node != null) {
            if (node.key.equals(key)) {
                if (prev == null) {
                    table[index] = node.next;    //删的是链表头
                } else {
                    prev.next = node.next;       //跨过当前节点
                }
                size--;
                return node.value;
            }
            prev = node;
            node = node.next;
        }
        return null;
    }

    @SuppressWarnings("unchecked")
    private void resize() {
        Node<K, V>[] oldTable = table;
        int newCapacity = oldTable.length * 2;    //容量翻倍
        Node<K, V>[] newTable = (Node<K, V>[]) new Node[newCapacity];

        for (int i = 0; i < oldTable.length; i++) {
            Node<K, V> node = oldTable[i];
            while (node != null) {
                Node<K, V> next = node.next;    //先记下后继，断链后还能继续
                int index = indexFor(node.key, newCapacity);    //按新容量重算
                node.next = newTable[index];    //挂到新桶的链头
                newTable[index] = node;
                node = next;
            }
        }
        table = newTable;
        threshold = (int) (newCapacity * LOAD_FACTOR);
        resizeCount++;
    }

    public int size() {
        return size;
    }

    public int capacity() {
        return table.length;
    }

    public double loadFactor() {
        return (double) size / table.length;
    }

    public int resizeCount() {
        return resizeCount;
    }

    public int bucketLength(int index) {
        int count = 0;
        for (Node<K, V> node = table[index]; node != null; node = node.next) {
            count++;
        }
        return count;
    }

    public String bucketKeys(int index) {
        StringBuilder sb = new StringBuilder();
        for (Node<K, V> node = table[index]; node != null; node = node.next) {
            if (sb.length() > 0) {
                sb.append(" -> ");
            }
            sb.append(node.key);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        MyHashMap<Integer, Integer> map = new MyHashMap<>();
        for (int i = 0; i < 12; i++) {
            map.put(i, i * 10);    //0..11 先住进去
        }
        for (int i = 32; i < 40; i++) {
            map.put(i, i * 10);    //32..39 和 0..7 在容量 32 时同桶
        }
        System.out.println("插入 20 个 key 后：size=" + map.size()
                + ", capacity=" + map.capacity()
                + ", loadFactor=" + map.loadFactor()
                + ", 扩容 " + map.resizeCount() + " 次");
        System.out.println("桶 0：" + map.bucketKeys(0) + "(长度 " + map.bucketLength(0) + ")");
        System.out.println("桶 7：" + map.bucketKeys(7) + "(长度 " + map.bucketLength(7) + ")");
        System.out.println("桶 11：" + map.bucketKeys(11) + "(长度 " + map.bucketLength(11) + ")");

        System.out.println("get(32) = " + map.get(32));
        System.out.println("remove(32) = " + map.remove(32));
        System.out.println("删除后：size=" + map.size()
                + ", 桶 0：" + map.bucketKeys(0)
                + "(长度 " + map.bucketLength(0) + ")");
        System.out.println("get(32) = " + map.get(32));
        System.out.println("get(0) = " + map.get(0));
    }
}
```

跑一下看看：

```text
插入 20 个 key 后：size=20, capacity=32, loadFactor=0.625, 扩容 1 次
桶 0：32 -> 0(长度 2)
桶 7：39 -> 7(长度 2)
桶 11：11(长度 1)
get(32) = 320
remove(32) = 320
删除后：size=19, 桶 0：0(长度 1)
get(32) = null
get(0) = 0
```

输出对得上：20 个 key，容量从 16 扩到 32，桶 0 里 32 和 0 撞在一起，长度 2；删掉 32 后再查就是 null，0 还在。**冲突、扩容、删除三条线都跑通了**。

### 结语

到这里，散列表就讲完了。哈希函数的三条要求、三种常见构造，冲突的鸽巢原理，链地址法和开放寻址法，装载因子与 2 倍扩容，还有平均 O(1)、最坏 O(n) 的复杂度，都过了一遍。

手写版到这儿够用了。真去翻 JDK 源码，还有两处没展开：树化的细节(8 上 6 下、容量门槛 64)和容量为 2 的幂时那套位运算寻址。等你哪天要抠性能，再回头补这两块，主干不会变。
