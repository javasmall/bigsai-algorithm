# 数据结构与算法—B树与B+树(磁盘、分裂、MySQL索引)

**B+树长得矮胖，不是审美问题，是被磁盘的脾气逼出来的。**

这两个名字，很多人背得很熟："B+树矮胖、叶子有链表、MySQL 拿它做索引"。可再往下问一句"它到底解决了什么问题"，就卡壳了，背完就忘的不在少数。

其实一点都不玄。把"磁盘读一次有多贵"这笔账算明白，它为什么长成这个样子，就是水到渠成的事。这一篇把B树的查找、插入分裂、删除合并讲完，再回答"MySQL为什么选B+树"。

### 先算一笔磁盘的账

二叉树在内存里是真能打：一千万条数据，每次比较砍掉一半，log₂(10⁷)≈23.3，算上根节点就是24层，看着挺美。

可它不在内存里，它在磁盘上。

磁盘读数据不是"读一个字节"，而是**按块读**：你哪怕只要一个key，也得把这一整块(比如16KB)搬进内存。**每往下走一层，就是一次磁盘I/O**。

磁盘块在旁边看不下去了，嘟囔一句："我一次能搬16KB，你别老敲门。"

24层就是24次I/O。机械盘一次随机读按10ms算，24次就是240ms，这还只是查一条记录。

![图1 二叉树每层一次I/O与B树一次搬一整块的对比](images/fig1.png)

左边是二叉树，一层一个节点，红色那行数着I/O：每下一层敲一次门。右边是B树，一个节点塞了几百上千个key，一次I/O把整块搬进来，剩下的比较全在内存里做。

同样一千万条数据：二叉树二十多次I/O，1000叉的B树只要3次。**差了将近一个数量级**。

### 节点搞大点不就行了？

你可能会问：既然节点越大树越矮，那干脆一个节点塞一万个key，两层就完事，不是更快？

当然不可以。

**节点的大小不是想多大就多大，它得刚好装进一个磁盘块**。块是16KB，你搞个160KB的节点，读它就得十次I/O，等于白忙活；节点太大，内存里也缓存不了几页。

所以B树的设计目标特别朴素：**让一个节点刚好填满一个磁盘块，在块里多塞key，把树压矮**。这就是它的核心思路。

### m阶B树，规矩就三条

> 一棵m阶B树，每个节点最多有m个孩子、m-1个key；除根节点外的每个**内部节点**至少有ceil(m/2)个孩子，每个非根节点至少有ceil(m/2)-1个key；所有叶子节点都在同一层。

简单的说，B树就像一棵**矮胖的多叉搜索树**：一个节点里排着好几个有序的key，key与key之间夹着指向孩子的指针。

拿4阶B树举例，规矩翻译过来就是：

- 每个节点最多4个孩子、3个key；
- 非根**内部节点**至少有ceil(4/2)=2个孩子；每个非根节点不管是不是叶子，至少有1个key；
- 根节点可以特殊一点，至少2个孩子(整棵树只有根一个节点时例外)；
- 所有叶子必须一样深，谁也不许偷偷长个。

先看看一棵4阶B树长什么样：

![图2 4阶B树的结构](images/fig2.png)

上图就是一棵4阶B树：根[10,20]两个key、三个孩子，key之间那些粉色小格就是孩子指针。10左边的孩子全比10小，10和20之间的落在中间，20右边的都更大。三个叶子[5,6,7]、[12,17]、[30]整整齐齐码在同一层。

找B树里的一个key，就好比去图书馆找书：先看楼层，再看书架，最后看格子，三步到位，不用一层层数过去。

### 查找：节点里比一比，挑个孩子往下走

B树的查找和BST一个思路，只是每一步多了"节点内比较"这一小步：

(1) 从根节点开始，在节点内部找key，**相等就命中**；
(2) 没找到，就看key落在哪两个key之间，走对应的孩子指针；
(3) 走到叶子还没找到，说明树里没有这个key。

![图3 B树查找17的路径](images/fig3.png)

例如上图查17：第一步在根[10,20]里比，17比10大、比20小，走中间那个孩子；第二步进到[12,17]，先比12，再比17，相等，命中。

节点里只有3个key，挨个比就行；真到了数据库里，一个节点上千个key，就在节点内用**二分**，一次节点访问只要log₂(1000)≈10次比较。跟磁盘I/O比起来，这点CPU时间几乎可以忽略。

要是查99呢？根里比完走最右孩子[30]，叶子里也没有，返回false。**B树的查找，一定要走到叶子才敢说"没有"**。

### 插入：满了就分裂，中间key上提

插入的第一步永远是查找：一路走到叶子，把key放进合适的位置。麻烦的是**插满了怎么办**。

4阶B树一个节点最多3个key。现在往[12,20,30]里插17，它变成[12,17,20,30]，4个key，装不下了。

这时候就要**分裂**：把中间那个key(20)提上去交给父亲，左右两半各自成为一个节点。

![图4 插入17触发分裂的前后对比](images/fig4.png)

对着图走一遍：插入前根是[10]，右边孩子[12,20,30]已经满了；17插进去后变成[12,17,20,30]，红框表示溢出。分裂时取下标2的20上提，左边留下[12,17]，右边[30]；根本来只有10，正好把20接在右边，变成[10,20]。

分裂的核心就这几行：

```java
int mid = node.keyCount / 2;              //4个key时mid=2，中间那个是20
int upKey = node.keys[mid];               //20上提给父亲
Node right = new Node();                  //右半边独立门户
right.keyCount = node.keyCount - mid - 1;
node.keyCount = mid;                      //左半边只留[12,17]
```

这里**需要注意**两点：

- 上提的key要插进父节点的正确位置，孩子指针也得跟着挪，**先挪指针再挂新节点**，顺序反了孩子就认错爹；
- 父节点要是也满了，就继续往上裂。最坏一路裂到根，根再裂，**整棵树长高一层**。这也是B树唯一长高的方式。

### 删除：借不到就合并

删除比插入多一层顾虑：删完之后，节点里的key可能少于下限(非根至少1个key)，这叫**下溢**。

处理办法就两条：

- **借**：找相邻的兄弟借一个key。兄弟富裕(多于下限)，就把兄弟边上的key挪上来、父亲中间的key挪下去，转一圈，两边都合法；
- **合并**：兄弟也穷，那就把两个节点加上父亲中间那个key，合成一个。父亲少了一个key，可能接着下溢，继续往上处理。

删除内部节点里的key时，还要先拿**前驱或后继**顶替，再到底层去删那个前驱/后继，思路和BST删双孩子节点一样。

删除的分支多，本文不展开写(面试也更爱让你手写插入分裂)，把"借"和"合并"这两个词讲清楚，基本就够用了。

### B+树：索引归索引，数据归数据

B树已经很能打了，可MySQL的InnoDB偏偏不用它，用的是B+树。这俩长得像，差别就三条：

- **内部节点只存索引key，不存数据**，同样一个16KB的块能塞下更多key，树更矮；
- **所有数据都在叶子节点**，内部节点里的key只是"路标"；
- **叶子节点之间用链表串起来**，而且一般是双向链表。

![图5 B+树结构：内部只存索引、叶子存数据并链表相连](images/fig5.png)

上图里黄色的根[10,20]只有索引和孩子指针，一个数据都不存；青色的叶子才装着真正的key和记录。你注意看，内部节点的10、20在叶子里又出现了一次，**它们只是副本，用来指路，不是数据本身**。

还有个细节：B+树的查找**每次都要走到叶子**才算完。那不比B树多走几步吗？先记着这个问题，下一节就明白了。

### 范围查询：B+树的杀手锏

假设要查"7到17之间的所有key"。

B树怎么做？中序遍历。从7开始，中序后继可能在叶子里，也可能要爬回父节点再下去，指针跳来跳去，每跳一次都可能是一次新的磁盘I/O。

B+树怎么做？先按索引找到7所在的那个叶子，然后**顺着叶子链表一路往右扫**，扫到20比17大，停。

![图6 B+树范围查询：沿叶子链表扫描](images/fig6.png)

上图红色路径就是扫描过程：根[10,20]定位到第一个叶子，从7开始，7、10、12、17依次扫过，碰到20发现超出范围，结束。整个过程只在叶子上顺序走，**一次I/O搬进来的叶子，能连着贡献好几条记录**。

范围查询越多，这个设计越香。`where id between 100 and 200`、`order by`、分页，全是这个套路。

### MySQL为什么选B+树？

回到开头那个问题：B树已经够矮了，InnoDB为啥还要换B+树？

**第一，树更矮。** 内部节点不存数据，一个16KB的页能装一千多个key加指针，三层B+树就能撑起十亿级别的数据。B树内部节点存数据，同样一页装的key少一大截，树自然更高。

**第二，范围扫描是刚需。** 业务里`between`、`order by`、分页比比皆是。B+树叶子有链表，找到起点顺着扫就行；B树得在树里来回跳。

**第三，查询稳定。** B+树不管命中哪个key，都得走到叶子，I/O次数一样；B树运气好在中层就命中了，运气不好才到叶子。对数据库来说，**稳定可预测比偶尔更快更重要**。

![图7 B树、B+树与BST对比](images/fig7.png)

三种树摆在一起，区别一目了然：

| 对比项 | BST | B树 | B+树 |
|---|---|---|---|
| 每个节点存什么 | 1个key | 多个key，节点里也存数据 | 内部只存索引，叶子存数据 |
| 数据在哪 | 所有节点 | 所有节点 | 只在叶子 |
| 一千万数据的树高 | 约24层 | 约3层(1000叉) | 约3层 |
| 范围查询 | 中序遍历，跨层跳 | 中序遍历，跨层跳 | 叶子链表顺序扫 |
| 点查询 | 可能中途命中 | 可能中途命中 | 一定走到叶子，稳定 |

再补个小知识：InnoDB的主键索引是聚簇索引，**整行数据就挂在主键B+树的叶子上**；二级索引的叶子存的是主键值，查完还得回主键树再查一次，这就是常说的"回表"。

### 复杂度：I/O次数是log_m n，底越大越香

B树的查找走一条从根到叶的路径，树高约log_m n，每层在节点内二分比较O(log m)。所以**总比较次数还是O(log n)**，但**磁盘I/O次数只有O(log_m n)**。

m越大，log_m n越小。m=1000时，一千万数据只要3层；m=100时也只要4层。这就是"把树压矮"的数学解释。

### 完整代码：手写一棵4阶B树

理论捋完，代码其实不长。我们用4阶B树(最多3个key、4个孩子)，节点用数组存key和孩子，插入时满了就分裂、中间key上提。

```java
import java.util.LinkedList;
import java.util.Queue;

/**
 * @author bigsai
 */
public class BTree {
    private static final int ORDER = 4;               //4阶：最多4个孩子
    private static final int MAX_KEYS = ORDER - 1;    //最多3个key

    private static class Node {
        int[] keys = new int[MAX_KEYS + 1];           //多留一格，先塞满再分裂
        Node[] children = new Node[ORDER + 1];        //多留一格，分裂时临时多一个孩子
        int keyCount;
        boolean leaf = true;
    }

    private static class Split {
        int upKey;        //要上交给父亲的中间key
        Node right;       //分裂出来的右半节点

        Split(int upKey, Node right) {
            this.upKey = upKey;
            this.right = right;
        }
    }

    private Node root;

    //查找：节点内挨个比，比完再下探孩子
    public boolean search(int key) {
        return search(root, key);
    }

    private boolean search(Node node, int key) {
        if (node == null) {
            return false;
        }
        int i = 0;
        while (i < node.keyCount && key > node.keys[i]) {
            i++;                          //节点里就几个key，顺序扫足够
        }
        if (i < node.keyCount && node.keys[i] == key) {
            return true;                  //在本节点命中
        }
        if (node.leaf) {
            return false;                 //走到叶子还没有，就是没有
        }
        return search(node.children[i], key);
    }

    public void insert(int key) {
        if (root == null) {
            root = new Node();
            root.keys[0] = key;
            root.keyCount = 1;
            return;
        }
        Split split = insert(root, key);
        if (split != null) {
            //根也裂了，整棵树长高一层
            Node newRoot = new Node();
            newRoot.leaf = false;
            newRoot.keys[0] = split.upKey;
            newRoot.children[0] = root;
            newRoot.children[1] = split.right;
            newRoot.keyCount = 1;
            root = newRoot;
        }
    }

    //返回null表示没裂；返回Split表示本节点裂了，要把upKey交给父亲
    private Split insert(Node node, int key) {
        int i = node.keyCount - 1;
        if (node.leaf) {
            while (i >= 0 && key < node.keys[i]) {
                node.keys[i + 1] = node.keys[i];   //给新key腾位置
                i--;
            }
            node.keys[i + 1] = key;
            node.keyCount++;
        } else {
            while (i >= 0 && key < node.keys[i]) {
                i--;
            }
            int childIndex = i + 1;
            Split split = insert(node.children[childIndex], key);
            if (split != null) {
                //孩子裂了：腾位置、接key、接新孩子
                for (int j = node.keyCount - 1; j >= childIndex; j--) {
                    node.keys[j + 1] = node.keys[j];
                }
                node.keys[childIndex] = split.upKey;
                for (int j = node.keyCount; j >= childIndex + 1; j--) {
                    node.children[j + 1] = node.children[j];
                }
                node.children[childIndex + 1] = split.right;
                node.keyCount++;
            }
        }
        if (node.keyCount > MAX_KEYS) {
            return split(node);
        }
        return null;
    }

    //把mid位置的key提上去，右半边装进新节点
    private Split split(Node node) {
        int mid = node.keyCount / 2;
        int upKey = node.keys[mid];
        Node right = new Node();
        right.leaf = node.leaf;
        right.keyCount = node.keyCount - mid - 1;
        for (int i = 0; i < right.keyCount; i++) {
            right.keys[i] = node.keys[mid + 1 + i];
        }
        if (!node.leaf) {
            for (int i = 0; i <= right.keyCount; i++) {
                right.children[i] = node.children[mid + 1 + i];
            }
        }
        node.keyCount = mid;
        return new Split(upKey, right);
    }

    //一层一行打印，方便看树形
    public String levelOrder() {
        if (root == null) {
            return "[]";
        }
        StringBuilder sb = new StringBuilder();
        Queue<Node> queue = new LinkedList<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                Node node = queue.poll();
                sb.append("[");
                sb.append(node.keys[0]);
                for (int j = 1; j < node.keyCount; j++) {
                    sb.append(",").append(node.keys[j]);
                }
                sb.append("]");
                if (i < size - 1) {
                    sb.append(" ");        //同一层的节点之间空一格
                }
                if (!node.leaf) {
                    for (int j = 0; j <= node.keyCount; j++) {
                        queue.offer(node.children[j]);
                    }
                }
            }
            if (!queue.isEmpty()) {
                sb.append("\n");
            }
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        BTree tree = new BTree();
        int[] data = {10, 20, 5, 6, 12, 30, 7, 17};
        for (int value : data) {
            tree.insert(value);
        }
        System.out.println("插入顺序：10 20 5 6 12 30 7 17");
        System.out.println("层序结构：");
        System.out.println(tree.levelOrder());
        System.out.println();
        System.out.println("查找 6  → " + tree.search(6));
        System.out.println("查找 17 → " + tree.search(17));
        System.out.println("查找 99 → " + tree.search(99));
        System.out.println();
        boolean allFound = true;
        for (int value : data) {
            allFound = tree.search(value) && allFound;   //每个插入的key都必须能查到
        }
        System.out.println("8 个 key 全部能查到：" + allFound);
    }
}
```

写个类测试一下看看：

> 插入顺序：10 20 5 6 12 30 7 17
> 层序结构：
> [10,20]
> [5,6,7] [12,17] [30]
>
> 查找 6  → true
> 查找 17 → true
> 查找 99 → false
>
> 8 个 key 全部能查到：true

输出对上了：根[10,20]，三个孩子[5,6,7]、[12,17]、[30]，8个key一个不少。查找6和17返回true，99返回false。

对着输出再看一眼分裂：插6时根[5,6,10,20]裂开，10上提；插17时右孩子[12,20,30]裂开，20上提，根变成[10,20]。**两次分裂，中间key都是往上走**。

### 结语

到这里，B树与B+树就讲完了。我们从"磁盘按块读"这个最朴素的事实出发，算清了二叉树24次I/O的账，搞懂了m阶B树的三条规矩、查找的下探、插入的分裂上提、删除的借与合并，也弄明白了B+树为什么把数据全赶到叶子、还要用链表串起来。

建议你拿文里那组 10、20、5、6、12、30、7、17，在纸上从头插一棵 4 阶 B 树，每裂一次就把父亲重画一遍；画顺了再去看 InnoDB 的页结构，那三层树就落到具体页面上了。
