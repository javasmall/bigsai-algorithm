# 数据结构与算法—LRU 与 LFU(手写 O(1) 缓存淘汰)

LRU 和 LFU 都叫缓存淘汰，脾气却完全不一样：一个盯着"最近"，一个数着"次数"。同样是缓存满了，它们赶走的人可能正好相反。

先说个场景：手机内存就那么点，后台开了一堆应用，系统总得杀掉几个。杀谁？杀错了，你切回去就得重新加载，进度全没了。缓存也是同一个道理，**它就像一个小冰箱**：容量就那么大，新东西要进来，旧东西就得有人腾位置。

这也是面试的高频手撕题，面试官往椅子上一靠："写个 LRU 吧，get 和 put 都要 O(1)。"这一篇把这两种策略的结构和代码都捋清楚，真上手写的时候不慌。

### 缓存满了，先赶谁走？

问题是：缓存能装 k 个键值对，现在满了，又来了一个新 key，总得挑一个"倒霉蛋"删掉。

最省事的办法是随便删一个。可这样合理吗？当然不可以。一个三分钟前刚被查过的数据，和一个三小时没人碰的数据，价值能一样吗？

于是有了两种经典思路：

- **LRU(Least Recently Used)**：淘汰**最久没有被访问**的那个，看的是"最近"。
- **LFU(Least Frequently Used)**：淘汰**访问次数最少**的那个，看的是"次数"。

拿容量 3 的缓存举例。里面躺着 1、2、3 号，2 号是 3 分钟前访问的，1 号是 1 分钟前，3 号刚刚；可要论次数，1 号被访问了 5 次，2 号 3 次，3 号只有 1 次。现在 4 号要进来：

![图1 缓存满了，LRU 与 LFU 分别淘汰谁](images/fig1.png)

通过上图可以看到，同样是"满了"，两边选的人完全相反：**LRU 赶走 2 号，LFU 赶走 3 号**。谁对？没有标准答案，得看你的数据长什么样。

先记住一句话：**LRU 赌"最近用过的还会再用"，LFU 赌"用得多的还会再用"**。

### LRU：把刚用过的搬到最前面

LRU 的规则简单粗暴：**谁刚被访问，谁就排到最前面；要淘汰就动队尾**。

这就像手机的后台应用列表，你刚切出去聊微信，微信就排在最前面；几天没点开的应用早被挤到末尾，系统一缺内存先拿它们开刀。

#### 结构：HashMap + 双链表

想法很朴素，可要求一提就麻烦了：get 和 put 都得 O(1)。

- 用数组或单链表存，查找是 O(n)，get 直接废了；
- 只用 HashMap，查找是 O(1)，可它记不住"谁先谁后"，淘汰时找不到最旧的那个。

所以你可能会问：能不能让两个结构各干各擅长的事？

当然可以，这就是 LRU 的经典组合：**HashMap 负责 O(1) 找到节点，双链表负责 O(1) 调整顺序**。map 的 key 是缓存的 key，value 直接存节点引用；链表按访问时间排队，**头是最新，尾是最旧**。具体结构可以看这张图：

![图2 LRU 结构：HashMap 指向双链表节点](images/fig2.png)

上图里 key 1、2、3 都挂在 map 上，每个箭头直接指到链表里的节点，不用从头遍历。链表顺序是 3 → 1 → 2，说明 3 最新、2 最旧。**查找走 map，调序走链表，两边都是 O(1)**。

你可能会追问：那用单链表行不行？头插、删头都方便，看起来够用。

不行的点在于删除。get 命中后要把节点从原位摘下来再插到头，删除时得改**前驱的 next**；单链表只认后一个，想找前驱就得从头再走一遍，O(n) 又回来了(这就是单链表最大的软肋)。**双链表有 pre 指针，摘节点才是真正的 O(1)**。

#### get：命中就搬到头部

get 的逻辑就三步：

(1) 拿 key 去 map 里找，**找不到直接返回 -1**；
(2) 找到了，记下 value；
(3) 把这个节点从原位摘下，**插到链表头部**。

前后变化就是这样：

![图3 LRU get(2)：命中后把 2 搬到头部](images/fig3.png)

对着上图走一遍：访问前链表是 `3 → 1 → 2`，2 在队尾。执行 get(2)，先在 map 里一步找到 2 号节点，然后把它从队尾摘下来，插到 head 后面。访问后变成 `2 → 3 → 1`。**注意 2 的值没变，变的只是位置**，它从"最危险"一下变成了"最安全"。

对应代码就两行：先 `remove(node)`，再 `addToHead(node)`。

#### put：满了先删尾巴，再头插

put 分两种情况，这是全文最容易写错的地方。

**key 已存在**：改掉 value，然后同样搬到头部，容量不变。

**key 不存在**：

(1) 如果缓存已满，**先删掉尾节点**(最旧的那个)，同时从 map 里移除它的 key；
(2) 新建节点，插到头部；
(3) 把新 key 和节点放进 map。

整个流程是这样的：

![图4 LRU put(4)：满了删尾部 2，再把 4 头插](images/fig4.png)

例如上图容量为 3，链表是 `3 → 1 → 2`，现在 put(4,4)。第一步，浅黄框标出待淘汰的尾巴2；删除后，它才从链表和map里一起消失；第二步，4 号插到头部，链表变成 `4 → 3 → 1`。

**这里有个坑**：删尾节点时，别忘了 `map.remove(last.key)`。只删链表不删 map，map 里就留下一个找不回的幽灵节点，下一次 get 还能命中它，缓存直接乱套(这种 bug 查起来特别费劲)。

#### 哨兵：把 null 判断全干掉

上面说得轻松，真写起来，头插和尾删都得判断"链表是不是空的""是不是最后一个"。特判一多，代码就丑，还容易漏。

常见的做法是加**哨兵**：在头尾各放一个不存数据的假节点，一前一后把真节点夹在中间。有哨兵和没哨兵的差别，对比一下：

![图5 哨兵头尾：真节点夹在两个假节点之间](images/fig5.png)

有了哨兵，规则立刻统一：**最新的节点是 `head.next`，最旧的是 `tail.pre`**；插入永远插在 head 后面，删除永远有前驱后继可改，一行特判都不用写。空链表也不特殊，`head.next == tail`，摘谁都安全。

代码里的 `remove` 和 `addToHead` 因此短得可爱：

```java
private void remove(Node node) {
    node.pre.next = node.next;   //前驱直接跨过它
    node.next.pre = node.pre;    //后继认下新前驱
}

private void addToHead(Node node) {
    node.next = head.next;       //先连：新节点接上原来的第一个
    node.pre = head;
    head.next.pre = node;        //再改：原来的第一个改认新前驱
    head.next = node;            //最后 head 指向新节点
}
```

`addToHead` 里这四行的顺序**不能乱**：先把新节点的 next、pre 安顿好，再去改别人的指针，否则后面的节点就失联了。

### LFU：按频率分桶，最少用的先走

LRU 有个毛病：一次偶然的批量扫描，会把一堆只访问过一次的数据塞到头部，把真正的热数据挤出去。这就是常说的**缓存污染**。

LFU 换了个思路：**不看时间，看次数**。谁被访问得少，谁先走。

还是手机后台的比喻：LRU 是"最近没点开的先杀"，LFU 是"总共没点开几次的先杀"。一个你天天用、今天还没碰的应用，LFU 会留着；一个昨天刚下载、只打开过一次的，LFU 第一个赶它走。

#### 结构：一个 key 表 + 一堆频率桶

LFU 要同时维护两件事：key 到节点的映射，以及**同一频率的节点排成一条链表**。

- `Map<Integer, Node> map`：key → 节点，O(1) 定位；
- `Map<Integer, Node> buckets`：频率 → 该频率链表的哨兵；
- `minFreq`：当前最小的频率，淘汰时直奔它。

每个节点除了 key、value，还多存一个 `freq`。节点被访问一次，就从旧频率的链表里摘出来，插到 `freq+1` 那条链表的头部。结构长这样：

![图6 LFU 频率桶：freq=1、2、3 各一条链表](images/fig6.png)

上图就是三个桶：freq=1 里是 key 4、key 2，freq=2 里是 key 7，freq=3 里是 key 5。每个桶内部仍按 LRU 排队，**桶头是最近访问的，桶尾是同一频率里最久没动的**。`minFreq` 用红色箭头指着 freq=1，因为淘汰只可能从这里发生。

#### 淘汰：minFreq 桶的尾巴

现在缓存满了，要腾位置。步骤只有三步：

(1) 找到 `minFreq` 对应的那条链表；
(2) **删掉它的尾节点**，也就是同频里最久没被访问的那个；
(3) 新节点以 `freq=1` 插进 freq=1 的桶头，同时把 `minFreq` 改回 1。

所以淘汰时不用单独维护 `minFreq`：下一次插入会把它拉回 1；如果只删不插，`minFreq` 暂时停在旧值也不影响，因为那条桶已经空了。

淘汰前后对比：

![图7 LFU 淘汰：minFreq=1 桶的尾节点 key 2 被请走](images/fig7.png)

例如上图，freq=1 的链表是 `4 → 2`，要淘汰就是尾巴 2。它临走还挺不服："一样的频率，凭啥先拿我开刀？"

为什么同频要按 LRU？因为频率只记次数，不记时间。两个都是 freq=1 的节点，谁更该走？**当然是最久没被访问的那个**，否则刚插进来的新数据会被立刻淘汰，LFU 就退化成"随机删"了。

#### 把 minFreq 维护对

`minFreq` 是 LFU 的命门，也是最容易写错的地方。

插入新节点时，它一定是 freq=1，所以 **minFreq 直接置 1**。

访问节点时，它从 `oldFreq` 搬到 `oldFreq+1`。如果搬完之后，`oldFreq` 那条桶空了，而且 `oldFreq` 正好等于 minFreq，那最小频率自然要往上走一格：`minFreq++`。桶没空就不动，因为里面还有别的节点撑着。

就这两条，别的一概不用管。**minFreq 只会被"插入"拉回 1，被"搬空"推高一格**。

### LRU 和 LFU 怎么选？

一句话：**LRU 看最近，LFU 看累计**。真到选型，还得看这几条。

| 维度 | LRU | LFU |
|---|---|---|
| 淘汰依据 | 最久没被访问 | 访问次数最少 |
| 实现复杂度 | map + 一条双链表 | map + 频率桶 + minFreq |
| 擅长 | 热点会变的场景 | 热点稳定的场景 |
| 软肋 | 一次扫描就污染 | 老数据赖着不走 |

**实现复杂度**：LRU 一个 map 加一条双链表，哨兵一加，代码不到百行；LFU 要多维护频率桶和 minFreq，节点搬来搬去，边界多一倍，错一个判断就全乱。

**访问模式**：LRU 适合"热点会变"的场景，比如新闻、商品详情，今天火的明天可能就凉了；LFU 适合"热点很稳"的场景，比如配置、字典，谁常用基本不变。

**缓存污染与历史包袱**：这俩正好是一对反着来的毛病。LRU 怕偶发的批量扫描，一次全表扫描能把热点全冲走；LFU 怕历史包袱，一个曾经被疯狂访问、后来没人用的数据，freq 高得吓人，赖着不走，新数据反而进不来(所以工程里的 LFU 都会给计数**定期衰减**)。

还有个折中方案：**LRU-K / 2Q**，把"访问过一次"和"访问过多次"分开对待，既防扫描又防历史包袱。面试聊到这儿，基本就够了。

### 工程里长什么样

纸上谈完，看看真实系统怎么用。

**Redis** 两种都支持。`allkeys-lru` / `volatile-lru` 按最近访问淘汰，但为了省内存，它没有维护完整链表，而是**随机采样若干个 key，挑其中最久没用的**，是个近似 LRU；`allkeys-lfu` 则给每个 key 记一个 8 位计数器，访问时概率性加一，久了还会衰减，避免老 key 永远赖着。

**MySQL 的 Buffer Pool** 用的是改良版 LRU：把链表切成 young 和 old 两段，新读进来的页先放 old 区，只有在 old 区待够时间又被访问，才有资格进 young 区。这样一次全表扫描最多污染 old 区，不会把热页冲干净。

**浏览器缓存**更直接：HTTP 响应头里的 `Cache-Control` 决定能存多久，本地缓存满了就按 LRU 清理最久没用的条目。

你看，原理就那么点，工程上全是在补它的短板。

### 完整代码与运行结果

两个缓存拼在一个类里，需要的自取：

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Set;
import java.util.TreeSet;

/**
 * @author bigsai
 */
public class LRUAndLFU {

    /** LRU：HashMap 定位 + 双链表排队，头新尾旧 */
    static class LRUCache {
        private static class Node {
            int key, value;
            Node pre, next;

            Node(int key, int value) {
                this.key = key;
                this.value = value;
            }
        }

        private final Map<Integer, Node> map = new HashMap<>();
        private final int capacity;
        private final Node head = new Node(0, 0);   //哨兵头，head.next 才是最新的
        private final Node tail = new Node(0, 0);   //哨兵尾，tail.pre 才是最旧的

        LRUCache(int capacity) {
            if (capacity <= 0) {
                throw new IllegalArgumentException("容量必须大于 0");
            }
            this.capacity = capacity;
            head.next = tail;
            tail.pre = head;
        }

        int get(int key) {
            Node node = map.get(key);
            if (node == null) {
                return -1;
            }
            moveToHead(node);       //命中就搬到头部
            return node.value;
        }

        void put(int key, int value) {
            Node node = map.get(key);
            if (node != null) {     //已存在：改值 + 提到头部
                node.value = value;
                moveToHead(node);
                return;
            }
            if (map.size() == capacity) {   //满了：先请走尾巴
                Node last = tail.pre;
                remove(last);
                map.remove(last.key);       //map 里也要删，别留幽灵
            }
            Node fresh = new Node(key, value);
            map.put(key, fresh);
            addToHead(fresh);
        }

        Set<Integer> keys() {
            return new TreeSet<>(map.keySet());
        }

        private void moveToHead(Node node) {
            remove(node);
            addToHead(node);
        }

        private void remove(Node node) {
            node.pre.next = node.next;      //前驱直接跨过它
            node.next.pre = node.pre;       //后继认下新前驱
        }

        private void addToHead(Node node) {
            node.next = head.next;          //先连：接上原来的第一个
            node.pre = head;
            head.next.pre = node;           //再改：原来的第一个改认新前驱
            head.next = node;
        }
    }

    /** LFU：key 表 + 频率桶，同频按 LRU 排队 */
    static class LFUCache {
        private static class Node {
            int key, value, freq;
            Node pre, next;

            Node(int key, int value) {
                this.key = key;
                this.value = value;
                this.freq = 1;
            }
        }

        private final Map<Integer, Node> map = new HashMap<>();
        private final Map<Integer, Node> buckets = new HashMap<>();  //频率 -> 桶哨兵
        private final int capacity;
        private int minFreq;

        LFUCache(int capacity) {
            if (capacity <= 0) {
                throw new IllegalArgumentException("容量必须大于 0");
            }
            this.capacity = capacity;
        }

        int get(int key) {
            Node node = map.get(key);
            if (node == null) {
                return -1;
            }
            touch(node);
            return node.value;
        }

        void put(int key, int value) {
            Node node = map.get(key);
            if (node != null) {         //已存在：更新值再涨频率
                node.value = value;
                touch(node);
                return;
            }
            if (map.size() == capacity) {   //满了：淘汰 minFreq 桶的尾巴
                Node bucket = bucket(minFreq);
                Node victim = bucket.pre;
                remove(victim);
                map.remove(victim.key);
            }
            Node fresh = new Node(key, value);
            map.put(key, fresh);
            addToBucket(fresh);
            minFreq = 1;                //新来的永远是频率 1
        }

        Set<Integer> keys() {
            return new TreeSet<>(map.keySet());
        }

        /** 访问一次：从 oldFreq 桶搬到 oldFreq+1 桶的头部 */
        private void touch(Node node) {
            int oldFreq = node.freq;
            Node oldBucket = bucket(oldFreq);
            remove(node);
            if (oldBucket.next == oldBucket && oldFreq == minFreq) {
                minFreq++;              //只剩哨兵=空桶；空的是最小层才抬高 minFreq
            }
            node.freq++;
            addToBucket(node);
        }

        /** 新节点固定进 freq=1 的桶 */
        private void addToBucket(Node node) {
            Node bucket = bucket(node.freq);
            node.next = bucket.next;
            node.pre = bucket;
            bucket.next.pre = node;
            bucket.next = node;
        }

        /** 取某个频率的桶，没有就建一个自成一圈的哨兵 */
        private Node bucket(int freq) {
            return buckets.computeIfAbsent(freq, f -> {
                Node sentinel = new Node(0, 0);
                sentinel.pre = sentinel;
                sentinel.next = sentinel;
                return sentinel;
            });
        }

        private void remove(Node node) {
            node.pre.next = node.next;
            node.next.pre = node.pre;
        }
    }

    public static void main(String[] args) {
        LRUCache lru = new LRUCache(2);
        lru.put(1, 1);
        lru.put(2, 2);
        System.out.println("LRU get(1) = " + lru.get(1));
        lru.put(3, 3);                                  //2 最旧，被淘汰
        System.out.println("LRU 剩下的 key = " + lru.keys());
        System.out.println("LRU get(2) = " + lru.get(2));

        LFUCache lfu = new LFUCache(2);
        lfu.put(1, 1);
        lfu.put(2, 2);
        System.out.println("LFU get(1) = " + lfu.get(1));   //1 的频率涨到 2
        lfu.put(3, 3);                                  //2 频率最低，被淘汰
        System.out.println("LFU 剩下的 key = " + lfu.keys());
        System.out.println("LFU get(2) = " + lfu.get(2));

        LFUCache tie = new LFUCache(2);
        tie.put(1, 1);
        tie.put(2, 2);
        tie.get(1);
        tie.get(2);                                     //两个都是频率 2
        tie.put(3, 3);                                  //同频按 LRU，淘汰 1
        System.out.println("LFU 同频淘汰后剩下的 key = " + tie.keys());
    }
}
```

写个类测试一下看看：

> LRU get(1) = 1
> LRU 剩下的 key = [1, 3]
> LRU get(2) = -1
> LFU get(1) = 1
> LFU 剩下的 key = [1, 3]
> LFU get(2) = -1
> LFU 同频淘汰后剩下的 key = [2, 3]

重点看两处：**LRU 的 get(2) 返回 -1**，因为 put(3,3) 时 2 是队尾；**LFU 同频那组剩下 [2, 3]**，因为两个 key 都是频率 2，按 LRU 淘汰了更早被访问的 1。

### 结语

到这里，LRU 和 LFU 就讲完了。LRU 靠 **HashMap + 双链表 + 哨兵**，把查找和调序都压到 O(1)；LFU 再加一层**频率桶 + minFreq**，把"次数最少"也做到 O(1)，同频时用 LRU 兜底。

真要手写，建议从空类开始：先画链表、先接哨兵、先写 remove 和 addToHead，再往上堆 get/put；写完故意漏掉 `map.remove(last.key)` 跑一次，看看缓存怎么乱套。这种坑亲手踩一次，比看十遍都记得牢。
