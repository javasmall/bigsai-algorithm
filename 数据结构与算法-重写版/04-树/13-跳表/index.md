# 数据结构与算法—跳表(多层索引、随机层数、期望O(logn))

**跳表不靠旋转。每个节点能上几层，交给一枚硬币决定。**

链表这玩意儿，插队、删人只要改两根指针，快得很；可一到查找，就得从 head 开始一个个数过去，O(n)。数据一多，找个元素像在一条没有路标的街上挨家挨户敲门(链表自己都急得想哭)。

那能不能给链表修一条“快速通道”，让它也享受一下二分的待遇？

这就是跳表要干的事。**索引是用空间换时间，跳表是用随机换平衡。** 通过本文，你不仅能搞懂它为什么快，还能手写一个能查、能插、能删的跳表，面试官让你现场写，也不虚。

### 跳表：给链表修几条快车道

先看一张对比图：

![图1 单链表 vs 跳表](images/fig1.png)

上面是单链表，查 7 要从 head 一路数 7 个节点；下面是跳表，同样的 10 个节点，多了 L2、L1 两层索引，先坐快线到 4，再换慢车到 6，最后一步到 7，5 步搞定。节点 5 在底下吐槽：“你直接从我头上飞过去了！”(它确实被跳过了，没办法)。

跳表的正式定义是这样：

> 跳表(SkipList)是在有序链表上增加多级索引的随机化数据结构，查找、插入、删除的期望复杂度都是 O(logn)。

关键词就三个：**有序链表、索引、随机化**。有序是前提，索引是手段，随机化是不用旋转也能平衡的秘密。

说得再直白一点，底层还是一根有序链表，每隔几个节点抽一个“代表”放到上一层，上一层再抽一次，直到最顶层只剩几个节点。**这就像地铁**：L0 是每站都停的慢车，L1 只停大站，L2 只停换乘站；去某一站，先坐快线到大站，再换慢车。

当然，地铁线路是固定的，跳表的索引却是插入时随机长的。

你可能想，加一层索引不就完了？当然不可以。一层只能把范围砍一半，查找还是 O(n)；要接近二分，就得多加几层，让每层替下一层挡掉一半节点。

每个节点有两根指针：**right 向右，down 向下**，分别指向同层的下一个和下一层的自己。head 是哨兵，key 设成 `Integer.MIN_VALUE`，保证比所有业务 key 都小；**highLevel** 是当前层数。L0 也算一层，所以空表时 highLevel=1(别小看这个 1，后面收层靠它兜底)。

多层索引长这样：

![图2 多层索引结构](images/fig2.png)

上图 L0 一个不落，L1 抽一半，L2 再抽一半；同一个 key 在它出现的各层都有副本，靠 down 串起来。理想情况下，Lk 层有 n/2^k 个节点，层数约 log2 n。

但理想结构维护不起：插入删除一折腾，“隔一个抽一个”的队形就散了，修回去得动一大片。跳表干脆不修，**让每个节点抛硬币决定长多高**，只保证期望上整齐。

### 查找：能往右就往右，不能就往下

查找的规则只有四条：

(1) 从 head 出发，站在最高层；
(2) 右边有节点，且右边 key < 目标，往右走；
(3) 右边为空，或右边 key > 目标，往下走；
(4) 遇到 key 相等，返回；走到 null，说明没有。

**能往右就往右，不能就往下一层**，这句话就是跳表查找的全部。走一遍就懂了：

![图3 查找 7 的路径](images/fig3.png)

以 1 到 10 为例，找 7：第一步，L2 的 head 右边是 4，4<7，往右；第二步，4 的右边是 8，8>7，从 4 往下；第三步，L1 的 4 右边是 6，6<7，往右；第四步，6 的右边是 8，8>7，从 6 往下；第五步，L0 的 6 右边正是 7，找到。

5 步，单链表要数 7 个节点。节点 5 又探出头：“我从头到尾没动，你就过去了。”(路径在 L1 就从 4 跳到了 6)。

查找的代码只有几行：

```java
public SkipNode search(int key) {
    SkipNode team = head;
    while (team != null) {
        if (!team.head && team.key == key) {    //哨兵不算数据节点
            return team;
        }
        if (team.right == null || team.right.key > key) {
            team = team.down;    //右边到头或太大，往下走
        } else {
            team = team.right;   //右边还小，继续往右
        }
    }
    return null;
}
```

右边 key 等于目标时，为什么不直接返回？判断统一放在循环开头：右边相等就先走过去，下一轮用 `!team.head && team.key == key` 一次搞定，分支里不用重复写返回；`!team.head` 还顺手挡住了哨兵，业务 key 是 MIN_VALUE 时特别关键。

每往下一层，范围就缩小一截；层数期望 logn，每层期望常数步，所以查找期望 O(logn)。推导放后面。

### 插入：一路记下“从哪儿跳下来”

插入比查找麻烦：查找不动结构，插入要动指针，还要决定新节点长几层。

第一步，先查重。search(key) 找到就更新 value，不重复插；找不到才往下走。zset 里同一个 member 也是更新分数。

这里有个坑：每层是独立节点，同一个 key 有好几份 value。只改 search 返回的那份，底层还是旧值；所以要顺着 down 把每份都改掉。代码就几行：

```java
SkipNode exist = search(key);
if (exist != null) {
    SkipNode copy = exist;
    while (copy != null) {    //重复 key：每一层的副本都要更新
        copy.value = value;
        copy = copy.down;
    }
    return;
}
```

第二步，记录下降路径。开一个 **update[]** 数组，`update[i]` 存第 i 层新节点左边那个前驱。

为什么要记？新节点可能长好几层，每层都要插一次；不记的话，插完底层再找上层前驱，又得从头走一遍(那可真是白跑)。记录过程看这张图：

![图4 插入 17：记录下降路径](images/fig4.png)

把 17 插进 3、6、7、9、12、19 里：从 L2 开始，head 右边 9<17，走到 9；右边空了，记下 update[2]=9，往下。L1 同样记下 update[1]=9；L0 走到 12，右边 19>17，记下 update[0]=12。

这三个前驱好比 17 的落脚点，倒着看，正好是一条从下到上的插入通道。

第三步，抛硬币定层数。randomLevel() 从 level=1 开始，每抛到一次正面就加一层，直到反面或者碰到 MAX_LEVEL。

```java
private int randomLevel() {
    int level = 1;    //最底层人人有份
    while (level < MAX_LEVEL && random.nextDouble() < P) {
        level++;
    }
    return level;
}
```

![图5 抛硬币决定层数](images/fig5.png)

17 的运气是正、正、反：L0 必中，第一次正面升到 L1，第二次正面升到 L2，第三次反面停下，所以 level=3，L0、L1、L2 各插一个 17。

你可能会问：层数这么随便，万一所有节点都只长一层，跳表不就退化成链表了？概率确实存在，但 n 个节点全不升层的概率是 (1/2)^n，n 一大就小到可以忽略；而且我们看的是期望，不是某次运气。

第四步，newLevel 比 highLevel 高时，顶部要加哨兵；空表第一次就抛到 3 层，得先补出 L2、L1 的 head。

```java
while (newLevel > highLevel) {    //新节点比当前最高层还高
    SkipNode newHead = new SkipNode(Integer.MIN_VALUE, null, true);
    newHead.down = head;
    head = newHead;
    update[highLevel] = newHead;
    highLevel++;
}
```

这时候**需要注意**了：新 head 的 down 要指向老 head，新 head 自己也要写进 update[]，不然最高层没地方插。

第五步，从下往上逐层插。每层新建一个节点，先连右边，再改左边，最后挂 down：

```java
SkipNode downNode = null;
for (int i = 0; i < newLevel; i++) {
    SkipNode node = new SkipNode(key, value, false);
    node.right = update[i].right;    //先连右边
    update[i].right = node;          //再改左边，顺序不能反
    node.down = downNode;            //再挂上下一层的新节点
    downNode = node;
}
```

![图6 插入后各层指针变化](images/fig6.png)

上图 17 在 L0 插到 12 和 19 之间，在 L1、L2 插到 9 后面。**顺序一定不能反**：先让 17 抓住 19，再让 12 松手改抓 17；如果先改 12.right，19 就彻底找不到了。

down 也一样，从下往上挂：L0 的 17 先建好，L1 的 17.down 指过去，最后才是 L2；反过来，上层 down 只能指向 null。

### 删除：把每层的线剪断

删除和插入共用一半思路：先记 update 路径，再逐层断开。

(1) 从最高层往下，找到每层第一个 key >= 目标的节点的前驱，记进 update[i]；
(2) 如果 update[i].right 的 key 正好等于目标，就让 update[i].right = update[i].right.right，跨过它；
(3) 所有层处理完，如果顶层空了，head 往下退，highLevel 减一。

![图7 删除 9](images/fig7.png)

9 在 L2、L1、L0 都有：L2 的前驱是 head，L1、L0 的前驱都是 7。三处分别把 right 跨过 9，9 就从每层消失了；红色虚线就是跨过它的新指针。

那如果 9 只在底层有呢？上层的前驱右边要么是更大的 key，要么是 null，判断不成立，自然就不动，代码不用特判。

删完还要**收层**：最高层被删空了，head 就往下退一层，highLevel 减一；不收的话，下次查找会从空索引开始，白跑一趟。

```java
public boolean delete(int key) {
    SkipNode[] update = new SkipNode[MAX_LEVEL];
    SkipNode team = head;
    for (int i = highLevel - 1; i >= 0; i--) {
        while (team.right != null && team.right.key < key) {
            team = team.right;
        }
        update[i] = team;
        team = team.down;
    }
    boolean removed = false;
    for (int i = 0; i < highLevel; i++) {
        if (update[i].right != null && update[i].right.key == key) {
            update[i].right = update[i].right.right;    //断开，节点交给 GC
            removed = true;
        }
    }
    while (highLevel > 1 && head.right == null) {    //顶层空了，砍掉一层
        head = head.down;
        highLevel--;
    }
    return removed;
}
```

这里有个坑：收层循环必须带 `highLevel > 1`，否则空表删到最后一层时，head.down 是 null，再访问 head.right 就 NPE 了(空表可经不起这一下)。删不存在的 key 时，removed 一直是 false，返回值让调用方知道到底删没删。

删除也是查找路径加逐层断链，期望 O(logn)。

### 期望 O(logn) 是怎么来的

前面一直说“期望”，这个期望到底怎么算？

先看层数。每个节点从 L0 往上，每升一层要抛一次硬币，概率 p=1/2。所以一个节点能长到 Lk 的概率是 (1/2)^k，Lk 层期望有 n/2^k 个节点。

L0 有 n 个，L1 期望 n/2 个，L2 期望 n/4 个……直到某一层期望不到 1 个。令 n/2^k ≈ 1，得 k ≈ log2 n，所以层数期望 O(logn)。

再严格一点：层数 ≥ k 的概率不超过 n/2^k，取 k=log2 n+c 就降到 2^-c，所以层数超过 logn 很多的概率极小。

再看查找。路径只有两个动作：往右、往下。往下的次数就是层数，O(logn)；往右呢？

每层平均扫过 2 个节点就能碰到下一个索引，期望向右 1/p=2 步(p=1/2)；乘上层数，总步数约 2·log2 n+2，扔掉常数就是 O(logn)。

空间上，每个节点在 L0 必有一份，往上每层以 1/2 的概率复制，期望副本数 1+1/2+1/4+…<2，总节点数期望 <2n，O(n)。

**注意，这是期望，不是最坏**。运气差到每次抛硬币都正面，或者所有节点都挤在底层，最坏是 O(n)；但这些概率随 n 增大指数级下降，工程上可以接受。**期望是对抛硬币取的，不是对输入取的**——面试时说出来，很加分。

![图8 期望复杂度推导](images/fig8.png)

把上面的账记成一张图：层数 logn，每层常数步，乘起来就是 logn；空间是等比数列求和，2n。当然，这成立的前提是 **MAX_LEVEL** 不小于 log2 n；8 层只够撑几百个节点，生产环境要按数据量调大，Redis 直接开到 32 层。

### 为什么 Redis 选了它

面试里常问：跳表、AVL、红黑树都能 O(logn)，为什么 Redis 的 zset 用跳表？

先看实现：AVL 四种旋转，红黑树变色加旋转，几百行；跳表就是查找加抛硬币，一百来行，手写不虚。

范围查询更顺手：`ZRANGEBYSCORE key min max` 按分数取一段，跳表底层就是有序链表，找到起点顺着 right 扫；平衡树得找中序后继，绕。

并发也友好：跳表插入只改局部几根指针，JDK 的 ConcurrentSkipListMap 可以靠 CAS 做无锁插入；平衡树一旋转牵动一片。**不过 Redis 是单线程的，选跳表主要还是因为实现简单、范围查询顺手**——antirez 的原话大意是：跳表好写、范围查询好做，没必要再引入平衡树的复杂度。

zset 是**跳表 + 哈希表**：哈希表存 member→score，O(1) 查分数；跳表按 score 有序，管范围和排名。ZSCORE 走哈希表，ZRANGE/ZRANK 走跳表；节点还多存一个 span(跨度)，所以 ZRANK 也 O(logn)。

Redis 的 p=1/4、最大 32 层；本文取 1/2 和 8 层，原理一样。p 越小越省空间，每层步数越多，是个权衡。

![图9 跳表 vs 平衡树 / Redis zset](images/fig9.png)

所以跳表的三个卖点：**实现简单、范围查询友好、并发友好**。当然，需要稳定最坏 O(logn) 的场景，平衡树仍有地盘，跳表最坏是 O(n)。

### 边界：空表、重复 key、MIN_VALUE

最后捋几个边界，都是手写时容易翻车的地方。

空表：head 只有一层，highLevel=1；search 走到 null 返回 null，delete 返回 false，print 只打印一行 L0: head。插入第一个节点时，如果抛到多层，会先补 head 再插，`while (newLevel > highLevel)` 就是干这个的。

重复 key：insert 先 search，查到就更新 value，不新增节点。上面那段顺着 down 改所有副本的代码就是为它准备的；只改一份，上层和底层的值对不上，早晚出岔子。

删除不存在：update 路径照走，但每层判断都不成立，removed=false，结构不变。返回值别丢，调用方要靠它区分“删掉了”和“本来就没有”。

MIN_VALUE：head 的 key 借了 `Integer.MIN_VALUE` 当“最小值”。如果业务 key 正好是 MIN_VALUE，只比较 key 就会把哨兵当成数据节点：search 返回 head，insert 把 value 写进哨兵，查找结果就张冠李戴了。这份实现给节点加了 **head 标记**，查找时用 `!team.head && team.key == key`，哨兵永远不算命中。

不想加标记也行，规定业务 key 不能是 MIN_VALUE；但**不能假装这个边界不存在**。

### 完整代码

完整代码在下面，可以直接跑。print() 按底层 key 对齐，哪一层有这个 key 就打出来，层数结构一眼能看出来。

```java
import java.util.Random;

/**
 * @author bigsai
 */
public class SkipList {
    private static final int MAX_LEVEL = 8;    //最大层数，防止运气逆天
    private static final double P = 0.5;       //每层晋升概率，抛硬币

    public static class SkipNode {
        public final int key;
        private Integer value;
        SkipNode right;    //向右
        SkipNode down;     //向下
        boolean head;      //哨兵标记：head 不存业务数据

        SkipNode(int key, Integer value, boolean head) {
            this.key = key;
            this.value = value;
            this.head = head;
        }

        public Integer getValue() {
            return value;
        }
    }

    private SkipNode head;    //最高层的哨兵，入口
    private int highLevel;    //当前层数，L0 也算一层，至少为 1
    private final Random random;

    public SkipList() {
        this(System.currentTimeMillis());
    }

    public SkipList(long seed) {
        random = new Random(seed);
        head = new SkipNode(Integer.MIN_VALUE, null, true);
        highLevel = 1;
    }

    public int level() {
        return highLevel;
    }

    //抛硬币：正面加一层，反面就停，最多 MAX_LEVEL 层
    private int randomLevel() {
        int level = 1;    //最底层人人有份
        while (level < MAX_LEVEL && random.nextDouble() < P) {
            level++;
        }
        return level;
    }

    public SkipNode search(int key) {
        SkipNode team = head;
        while (team != null) {
            if (!team.head && team.key == key) {    //哨兵不算数据节点
                return team;
            }
            if (team.right == null || team.right.key > key) {
                team = team.down;    //右边到头或太大，往下走
            } else {
                team = team.right;   //右边还小，继续往右
            }
        }
        return null;
    }

    public void insert(int key, Integer value) {
        SkipNode exist = search(key);
        if (exist != null) {
            SkipNode copy = exist;
            while (copy != null) {    //重复 key：每一层的副本都要更新
                copy.value = value;
                copy = copy.down;
            }
            return;
        }

        SkipNode[] update = new SkipNode[MAX_LEVEL];    //记录每层下降位置
        SkipNode team = head;
        for (int i = highLevel - 1; i >= 0; i--) {
            while (team.right != null && team.right.key < key) {
                team = team.right;
            }
            update[i] = team;
            team = team.down;
        }

        int newLevel = randomLevel();
        while (newLevel > highLevel) {    //新节点比当前最高层还高
            SkipNode newHead = new SkipNode(Integer.MIN_VALUE, null, true);
            newHead.down = head;
            head = newHead;
            update[highLevel] = newHead;   //新层还没有前驱，哨兵自己就是这一层的前驱
            highLevel++;
        }

        SkipNode downNode = null;
        for (int i = 0; i < newLevel; i++) {
            SkipNode node = new SkipNode(key, value, false);
            node.right = update[i].right;    //先连右边
            update[i].right = node;          //再改左边，顺序不能反
            node.down = downNode;            //再挂上下一层的新节点
            downNode = node;
        }
    }

    public boolean delete(int key) {
        SkipNode[] update = new SkipNode[MAX_LEVEL];
        SkipNode team = head;
        for (int i = highLevel - 1; i >= 0; i--) {
            while (team.right != null && team.right.key < key) {
                team = team.right;
            }
            update[i] = team;
            team = team.down;
        }

        boolean removed = false;
        for (int i = 0; i < highLevel; i++) {
            if (update[i].right != null && update[i].right.key == key) {
                update[i].right = update[i].right.right;    //断开，节点交给 GC
                removed = true;
            }
        }

        while (highLevel > 1 && head.right == null) {    //顶层空了，砍掉一层
            head = head.down;
            highLevel--;
        }
        return removed;
    }

    public void print() {
        SkipNode bottom = head;
        while (bottom.down != null) {
            bottom = bottom.down;
        }
        SkipNode levelHead = head;
        for (int level = highLevel - 1; level >= 0; level--) {
            StringBuilder line = new StringBuilder("L" + level + ": head");
            SkipNode levelNode = levelHead.right;
            SkipNode baseNode = bottom.right;
            while (baseNode != null) {
                if (levelNode != null && levelNode.key == baseNode.key) {
                    line.append(String.format("%6s", baseNode.key + "->"));
                    levelNode = levelNode.right;
                } else {
                    line.append(String.format("%6s", ""));
                }
                baseNode = baseNode.right;
            }
            System.out.println(line);
            levelHead = levelHead.down;
        }
    }

    public static void main(String[] args) {
        SkipList list = new SkipList(17L);    //固定种子，输出可复现
        int[] keys = {3, 6, 7, 9, 12, 19, 17, 26, 21, 25};
        for (int key : keys) {
            list.insert(key, key * 10);
        }
        System.out.println("== 插入 10 个 key 后，当前层数 " + list.level() + " ==");
        list.print();

        System.out.println();
        System.out.println("查 19：" + (list.search(19) != null) + "，value=" + list.search(19).getValue());
        System.out.println("查 20：" + (list.search(20) != null));

        System.out.println();
        System.out.println("删除 9：" + list.delete(9));
        System.out.println("删除后再查 9：" + (list.search(9) != null));
        System.out.println("== 删除 9 后，当前层数 " + list.level() + " ==");
        list.print();

        System.out.println();
        list.insert(17, 777);
        System.out.println("重复插入 17（三层都有），value 变成 " + list.search(17).getValue());

        System.out.println("删除不存在的 100：" + list.delete(100) + "，层数仍是 " + list.level());
        System.out.println("再删 17：" + list.delete(17) + "，顶层空了，层数变成 " + list.level());

        SkipList empty = new SkipList(1L);
        System.out.println("空表查 1：" + empty.search(1));
        System.out.println("空表删 1：" + empty.delete(1) + "，层数 " + empty.level());
        empty.insert(Integer.MIN_VALUE, 42);
        System.out.println("插入 MIN_VALUE 后再查：" + empty.search(Integer.MIN_VALUE).getValue());
    }
}
```

跑一下 main，输出如下：

```text
== 插入 10 个 key 后，当前层数 3 ==
L2: head                     9->        17->
L1: head               7->   9->        17->              25->
L0: head   3->   6->   7->   9->  12->  17->  19->  21->  25->  26->

查 19：true，value=190
查 20：false

删除 9：true
删除后再查 9：false
== 删除 9 后，当前层数 3 ==
L2: head                          17->
L1: head               7->        17->              25->
L0: head   3->   6->   7->  12->  17->  19->  21->  25->  26->

重复插入 17（三层都有），value 变成 777
删除不存在的 100：false，层数仍是 3
再删 17：true，顶层空了，层数变成 2
空表查 1：null
空表删 1：false，层数 1
插入 MIN_VALUE 后再查：42
```

输出对得上：3 层、查 19 命中、查 20 是 false、删 9 后查 9 是 false、重复插 17 只改 value、删 100 是 false、删 17 后层数 3 降到 2，空表和 MIN_VALUE 也稳。

对照输出再回头看图 6、图 7，指针就是这么一根根改的。

### 结语

到这里，跳表的几块就凑齐了：多级索引、查找的"右-下"规则、插入的 update 路径和抛硬币、删除的逐层断开，还有期望 O(logn) 的推导。

面试里让你手写，先把 head、highLevel、update[] 摆出来，再写查找，插入删除就水到渠成。

跳表不长，边界不少：空表、重复 key、MIN_VALUE、收层，哪一个漏了都能让代码当场翻车。笔者水平有限，文中若有疏漏，欢迎大佬指正。
