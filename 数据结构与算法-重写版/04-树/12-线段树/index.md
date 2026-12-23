# 数据结构与算法—线段树(建树、区间查询与懒标记)

十万个数、十万次区间求和，真靠一个 for 循环从头加到尾？一次 O(n)，十万次就是一百亿次运算，风扇转冒烟都不一定跑得完。

区间求和、区间最值这两个需求你肯定不陌生，数据一千个时随便写都没事，量级一上来，朴素做法立刻见底。

前缀和倒是能把查询降到 O(1)，可它有个硬伤：数组一改，后面的前缀和全得跟着重算；更别说区间最值，前缀和根本无从下手。那有没有一种结构，**查询快、修改也快，求和求最值都能干**？

有，就是线段树。套路一句话就能说清：**把区间一层层对半切开，每个节点替一段区间记账，查询和修改都只走 O(logn) 层**。通过本文，你一定能搞懂怎么建、怎么查、怎么改，还能手写一个带懒标记的版本。

### 每个节点管一段：线段树长啥样

先打个比方。小区物业要统计人口，不可能每次都挨家挨户敲门，于是设了层级：楼栋管理员管一栋楼，片区管家管几栋楼，最后汇总到物业总部。你问某个片区多少人，总部直接报数；哪户搬走了，管理员沿着汇报链改一遍就行。

线段树也是这个思路：**每个节点负责一个区间 [l,r]，存这个区间的汇总信息，比如和、最大值**。物业总部好比根节点，管着 [1,n]；从中间切开，左孩子管 [l,mid]，右孩子管 [mid+1,r]，一直切到单个元素。结构画出来是这样：

![图1 区间 1 到 8 的对半拆分树](images/fig1.png)

上图是 [1,8] 的拆分：根管 8 个数，下一层各管 4 个，再下一层各管 2 个，最后是 8 个叶子。每一层区间长度减半，8 个数只用了 4 层。**区间对半切，树高自然就是 logn 级别**，这是线段树所有操作都快的根源。

非得对半切吗？三等分、四等分行不行？行是行，但二分最好写，`mid=(l+r)/2`，层数也最稳，复杂度分析清清爽爽。

### 数组存树：2i 和 2i+1

树画出来了，代码里怎么存？难道真要写个 Node 类，挂上 left、right 指针？

不用。线段树的形状很规整，用数组就能装下：**根节点放在下标 1，节点 i 的左孩子是 2i，右孩子是 2i+1**。下标和区间的对应关系，看这张图就明白了：

![图2 线段树的数组存储下标](images/fig2.png)

例如上图，节点 1 管 [1,8]，左孩子是节点 2，管 [1,4]；右孩子是节点 3，管 [5,8]。节点 2 的孩子就是 4 和 5，一路类推。下标和区间一一对应，找孩子只要乘 2，连指针都省了。

**这里需要注意**：下标从 1 开始，2i 和 2i+1 才成立；要是从 0 开始，孩子就变成 2i+1 和 2i+2，别记混。

还有个经典问题：数组开多大？答案是 **4n**。有人会算，n 个叶子加上内部节点也就 2n 左右，开 2n 不够吗？不够。n 不是 2 的幂时，这棵树不是满二叉树，编号会往右跳，最深的节点下标可能接近 4n(开小了就是一场越界事故)。所以统一开 4n，图个省心。

### 建树：先到叶子，再往回加

存储想清楚了，建树就三步：

(1) 如果 l==r，说明到叶子了，直接存 a[l]；
(2) 否则算出 mid，递归建左子树和右子树；
(3) 左右都建好后，**把两个孩子的值加起来**，存进当前节点。

建完之后，每个节点存的值如下图：

![图3 建树后每个节点存的值](images/fig3.png)

例如上图，先递归到最左边，叶子 [1,1] 存 1；回来建 [2,2] 存 3；再回溯到 [1,2]，1+3=4。右边同理，[3,3] 是 5、[4,4] 是 7，合并出 [3,4]=12……一直加回根节点，[1,8]=64。

**建树是后序遍历：先处理孩子，再处理自己**。顺序反了，合并时孩子还没值，算出来全是 0。

建树的代码就是一次后序递归：

```java
private void build(int node, int l, int r, int[] a) {
    if (l == r) {
        tree[node] = a[l];              //叶子：直接存原数组
        return;
    }
    int mid = (l + r) / 2;
    build(node * 2, l, mid, a);         //先建左子树
    build(node * 2 + 1, mid + 1, r, a); //再建右子树
    tree[node] = tree[node * 2] + tree[node * 2 + 1];   //回溯合并
}
```

每个节点只访问一次，总共约 2n 个节点，所以**建树的时间复杂度是 O(n)**。

### 查询 [2,5]：三种关系，拼出答案

树建好了，来查区间 [2,5] 的和。查询的过程，就是拿查询区间 [ql,qr] 去和节点区间 [l,r] 比关系。一共三种：

(1) **完全不相交**：r < ql 或 qr < l，求和直接返回 0，别浪费时间；**如果维护的是最大值，要返回 `Integer.MIN_VALUE`**，因为 0 会把负数结果污染成 0；
(2) **完全覆盖**：ql <= l 且 r <= qr，整个节点都是答案的一部分，直接返回 tree[node]；
(3) **部分覆盖**：只有一部分重合，那就把区间劈成两半，递归问左右孩子。

查询 [2,5] 的路线如下图：

![图4 查询 2 到 5 时被完全覆盖的节点](images/fig4.png)

例如上图查询 [2,5]：根 [1,8] 是部分覆盖，往下走；[1,4] 和 [5,8] 也都只覆盖一部分，继续拆。到了 [2,2] 发现整段都在 [2,5] 里，直接拿 3；[3,4] 也整段命中，拿 12；右边 [5,5] 整段命中，拿 9。[1,1]、[6,6]、[7,8] 这些和查询区间不相交，直接返回 0。

最后 3 + 12 + 9 = 24，查询结束。你看，**真正出力的只有 3 个整段节点**，其余分支要么被剪掉，要么只负责指路。

为什么这样是 O(logn)？每一层最多只有两个边界节点需要继续拆，中间的节点要么整段命中、要么整段不相交，全都提前收工。层数是 logn，所以查询最多碰 O(logn) 个节点。

查询的代码照着三种关系写就行：

```java
public int querySum(int ql, int qr) {
    return querySum(1, 1, n, ql, qr);
}

private int querySum(int node, int l, int r, int ql, int qr) {
    if (qr < l || r < ql) {
        return 0;                       //完全不相交，直接剪掉
    }
    if (ql <= l && r <= qr) {
        return tree[node];              //完全覆盖，整段交货
    }
    pushDown(node, l, r);               //要用孩子，先还懒账
    int mid = (l + r) / 2;
    return querySum(node * 2, l, mid, ql, qr)
         + querySum(node * 2 + 1, mid + 1, r, ql, qr);
}
```

代码里的 pushDown 先留个悬念，讲完懒标记你就懂了。

### 单点修改：改一个叶子，沿途都改

查询会了，修改也不难。比如把 a[3] 从 5 改成 10。

(1) 从根往下，根据下标 3 和 mid 的关系，决定往左还是往右；
(2) 走到叶子 [3,3]，把值改成 10；
(3) **原路回溯**，每个祖先重新用两个孩子求和。

这条回溯路径如下图：

![图5 单点修改第三个元素的回溯路径](images/fig5.png)

例如上图，路径是 [1,8] → [1,4] → [3,4] → [3,3]。叶子从 5 改成 10，回溯时 [3,4] 从 12 变成 17，[1,4] 从 16 变成 21，根从 64 变成 69。**只改一条链，其他节点一动不动**。

这里**需要注意**：一定要先改到底，再回溯更新。要是先更新父节点再递归，父节点用的还是孩子的旧值，改完就是一笔糊涂账。

路径长度就是树高，所以**单点修改的时间复杂度也是 O(logn)**。代码同样是一条递归链：

```java
public void updatePoint(int idx, int val) {
    updatePoint(1, 1, n, idx, val);
}

private void updatePoint(int node, int l, int r, int idx, int val) {
    if (l == r) {
        tree[node] = val;               //到叶子，直接改
        lazy[node] = 0;                 //单点赋值，叶子上的旧标记作废
        return;
    }
    pushDown(node, l, r);               //有懒标记先下传，别把旧值当新值
    int mid = (l + r) / 2;
    if (idx <= mid) {
        updatePoint(node * 2, l, mid, idx, val);
    } else {
        updatePoint(node * 2 + 1, mid + 1, r, idx, val);
    }
    tree[node] = tree[node * 2] + tree[node * 2 + 1];   //回溯更新祖先
}
```

### 区间修改与懒标记：先记我账上，用到再算

单点修改很轻松，那要是把 [2,5] 里每个数都加 2 呢？

最直接的想法：对区间里每个位置都调用一次单点修改。可区间长度是 n 的时候，这就退化成 O(n) 了，线段树辛辛苦苦攒的优势，一下子全还回去。

所以得换个思路。这里要用线段树最精髓的一招：**懒标记(lazy)**。

还是拿小区记账打比方。物业通知：2 号楼到 5 号楼，每户补贴 2 元。片区管家难道要挨家挨户跑一遍？不用。他在账本上写一句“每户 +2”，总账先加上 2×户数，具体到户的钱，等有人来查再算。

线段树也是这个逻辑：当某个节点的区间**被修改区间完全覆盖**时，直接更新它的 sum，再打上一个 lazy 标记，然后**立刻返回，不再往下递归**。打完标记后的状态如下图：

![图6 区间修改 2 到 5 加 2 时打上懒标记的节点](images/fig6.png)

例如上图，[2,5] +2 会被拆成 [2,2]、[3,4]、[5,5] 三个整段节点。每个节点自己加上 add × 区间长度：[2,2] 是 3+2=5，[3,4] 是 17+4=21，[5,5] 是 9+2=11，同时打上 lazy +2。它们的祖先顺着回溯更新，根从 69 变成 77。

懒标记自己说就是：**“先记我账上，用到再算”**。能拖就拖，但绝不赖账。

那欠下的账什么时候还？当查询或者修改**只覆盖节点的一部分**，需要用到孩子的数据时，就得把 lazy 下传，这就是 pushDown。下传过程如下图：

![图7 懒标记下传给两个孩子](images/fig7.png)

例如上图，要访问 [3,4] 的孩子，先把 lazy +2 分别加到 [3,3] 和 [4,4] 上：孩子的 sum 加上 2 × 孩子区间长度，孩子的 lazy 也累加 +2，然后**清空父节点的 lazy**。这样账就从父节点转到了孩子头上，一分不少。

你可能会问：lazy 能不能不下传，查询时直接把父节点的标记算进去？理论上要额外记录一路的标记，越写越绕；**统一 pushDown，逻辑最干净**，也不容易错。

区间修改和 pushDown 的实现如下：

```java
public void updateRange(int ql, int qr, int add) {
    updateRange(1, 1, n, ql, qr, add);
}

private void updateRange(int node, int l, int r, int ql, int qr, int add) {
    if (qr < l || r < ql) {
        return;                            //完全不相交，直接回
    }
    if (ql <= l && r <= qr) {
        tree[node] += add * (r - l + 1);   //整段加，总和加 add×长度
        lazy[node] += add;                 //先记账，孩子以后再说
        return;
    }
    pushDown(node, l, r);                  //只覆盖一部分，得往下走
    int mid = (l + r) / 2;
    if (ql <= mid) {
        updateRange(node * 2, l, mid, ql, qr, add);
    }
    if (qr > mid) {
        updateRange(node * 2 + 1, mid + 1, r, ql, qr, add);
    }
    tree[node] = tree[node * 2] + tree[node * 2 + 1];   //孩子变了，自己重算
}

private void pushDown(int node, int l, int r) {
    if (lazy[node] == 0 || l == r) {
        return;                            //没欠账，或者是叶子
    }
    int mid = (l + r) / 2;
    int leftLen = mid - l + 1;
    int rightLen = r - mid;
    tree[node * 2] += lazy[node] * leftLen;
    lazy[node * 2] += lazy[node];
    tree[node * 2 + 1] += lazy[node] * rightLen;
    lazy[node * 2 + 1] += lazy[node];
    lazy[node] = 0;                        //账已结清
}
```

这里有个**很容易踩的坑**：query 和 updateRange 在往下递归之前，都要先 pushDown。要是忘了，孩子还是旧值，查出来的结果就会莫名其妙偏小(这个坑不显眼，但一踩一个准)。

**懒标记是加法标记，可以叠加**：同一个节点先后被打上 +2、+3，lazy 就变成 +5，孩子的账一次结清。对应的区间修改复杂度是 O(logn)：完全覆盖的节点直接停，部分覆盖的最多两条边界链。

### 复杂度：一笔账算清楚

- **建树**：每个节点只处理一次，O(n)；
- **区间查询**：每层最多两个边界节点，O(logn)；
- **单点修改**：一条根到叶子的链，O(logn)；
- **区间修改**：O(logn) 个整段节点，加两条边界链，O(logn)；
- **空间**：数组开 4n，O(n)。

别小看这个 logn。n 是一百万时，logn 才 20 左右；一次查询从一百万步降到二十步，这就是量级的差距。

这套骨架换一换就能复用：节点里存 sum，是**区间和**；存 max，就是**区间最值**；存最大子段和，就能求最大子段和。区间加、区间赋值，则是 lazy 的拿手好戏。

### 线段树 vs 树状数组

说到区间求和，还有一个绕不开的结构：树状数组(Binary Indexed Tree)。它用 lowbit 在数组上跳来跳去，代码短得吓人，常数也小。那是不是有树状数组就够了？两者的差别看这张表：

![图8 线段树与树状数组对比](images/fig8.png)

通过上图可以看到，两者都能在 O(logn) 内完成前缀查询和单点修改，但分工不一样：

- **树状数组**：代码短、空间小，只要 n，常数低，特别适合“单点改、前缀查”的求和场景；区间加 + 单点查也能用差分做。但它能处理的运算比较窄，区间最值、区间赋值这类就吃力了。
- **线段树**：代码长、空间大，要 4n，常数也大，但**通用**，只要信息能合并，比如求和、最值、最大子段和，就能上，再加 lazy 还能搞定区间加、区间赋值。

打个比方，树状数组就像一把锋利的小匕首，短小、出手快，但只会直刺；线段树就像一把瑞士军刀，沉一点、零件多一点，可什么活都能干。

所以选择很简单：**只求前缀和、追求短快，用树状数组；要区间最值、要区间修改、要各种花式合并，用线段树**。面试里两个都问，答得出区别，基本就稳了。

### 完整代码

整份代码贴在下面，`main` 里把建树、查询、单点修改、区间修改串了一遍，可以直接跑。**注意构造器约定 `a[0]` 是占位符，真实数据从 `a[1]` 开始**；如果你传普通 0-based 数组，首元素会被吞掉，先复制到 `b[1..n]` 再传：

```java
/**
 * 线段树：区间求和、单点修改、区间加(懒标记)
 *
 * @author bigsai
 */
public class SegmentTree {
    private final int n;
    private final int[] tree;   //tree[node] 管辖区间 [l,r] 的和
    private final int[] lazy;   //lazy[node] 待下传给孩子的加法标记

    public SegmentTree(int[] a) {
        this.n = a.length - 1;              //a[0] 占位，数据从 1 开始
        this.tree = new int[4 * n];          //4n 才够用，2n 会越界
        this.lazy = new int[4 * n];
        build(1, 1, n, a);
    }

    private void build(int node, int l, int r, int[] a) {
        if (l == r) {
            tree[node] = a[l];              //叶子：直接存原数组
            return;
        }
        int mid = (l + r) / 2;
        build(node * 2, l, mid, a);         //先建左子树
        build(node * 2 + 1, mid + 1, r, a); //再建右子树
        tree[node] = tree[node * 2] + tree[node * 2 + 1];   //回溯合并
    }

    public int querySum(int ql, int qr) {
        return querySum(1, 1, n, ql, qr);
    }

    private int querySum(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) {
            return 0;                       //完全不相交，直接剪掉
        }
        if (ql <= l && r <= qr) {
            return tree[node];              //完全覆盖，整段交货
        }
        pushDown(node, l, r);               //要用孩子，先还懒账
        int mid = (l + r) / 2;
        return querySum(node * 2, l, mid, ql, qr)
             + querySum(node * 2 + 1, mid + 1, r, ql, qr);
    }

    public void updatePoint(int idx, int val) {
        updatePoint(1, 1, n, idx, val);
    }

    private void updatePoint(int node, int l, int r, int idx, int val) {
        if (l == r) {
            tree[node] = val;               //到叶子，直接改
            lazy[node] = 0;                 //单点赋值，叶子上的旧标记作废
            return;
        }
        pushDown(node, l, r);               //有懒标记先下传，别把旧值当新值
        int mid = (l + r) / 2;
        if (idx <= mid) {
            updatePoint(node * 2, l, mid, idx, val);
        } else {
            updatePoint(node * 2 + 1, mid + 1, r, idx, val);
        }
        tree[node] = tree[node * 2] + tree[node * 2 + 1];   //回溯更新祖先
    }

    public void updateRange(int ql, int qr, int add) {
        updateRange(1, 1, n, ql, qr, add);
    }

    private void updateRange(int node, int l, int r, int ql, int qr, int add) {
        if (ql <= l && r <= qr) {
            tree[node] += add * (r - l + 1);   //整段加，总和加 add×长度
            lazy[node] += add;                 //先记账，孩子以后再说
            return;
        }
        pushDown(node, l, r);                  //只覆盖一部分，得往下走
        int mid = (l + r) / 2;
        if (ql <= mid) {
            updateRange(node * 2, l, mid, ql, qr, add);
        }
        if (qr > mid) {
            updateRange(node * 2 + 1, mid + 1, r, ql, qr, add);
        }
        tree[node] = tree[node * 2] + tree[node * 2 + 1];   //孩子变了，自己重算
    }

    private void pushDown(int node, int l, int r) {
        if (lazy[node] == 0 || l == r) {
            return;                            //没欠账，或者是叶子
        }
        int mid = (l + r) / 2;
        int leftLen = mid - l + 1;
        int rightLen = r - mid;
        tree[node * 2] += lazy[node] * leftLen;
        lazy[node * 2] += lazy[node];
        tree[node * 2 + 1] += lazy[node] * rightLen;
        lazy[node * 2 + 1] += lazy[node];
        lazy[node] = 0;                        //账已结清
    }

    public static void main(String[] args) {
        int[] a = {0, 1, 3, 5, 7, 9, 11, 13, 15};   //0 号位占位
        SegmentTree st = new SegmentTree(a);
        System.out.println("建树后 [1,8] 的和: " + st.querySum(1, 8));

        System.out.println("查询 [2,5] 的和: " + st.querySum(2, 5));

        a[3] = 10;                         //外部数组同步改一下，方便对照
        st.updatePoint(3, 10);             //线段树里也改成 10
        System.out.println("a[3] 改为 10 后，[2,5] 的和: " + st.querySum(2, 5));

        st.updateRange(2, 5, 2);
        System.out.println("区间 [2,5] 全部 +2 后，[2,5] 的和: " + st.querySum(2, 5));
        System.out.println("此时 [1,8] 的和: " + st.querySum(1, 8));
    }
}
```

把 main 跑一遍，输出如下：

> 建树后 [1,8] 的和: 64
> 查询 [2,5] 的和: 24
> a[3] 改为 10 后，[2,5] 的和: 29
> 区间 [2,5] 全部 +2 后，[2,5] 的和: 37
> 此时 [1,8] 的和: 77

结果和手算一致：24、29、37，整棵树从 69 涨到 77，加进去的 8 正好是 4 个数各加 2。

### 结语

到这里，线段树的骨架就搭完了：节点管一段区间、2i/2i+1 找孩子、build 回溯合并、query 按三种关系拆区间、updatePoint 沿路更新，还有最关键的 lazy——**整段覆盖先记账，用到孩子再下传**。

再遇到"区间求和 + 单点修改"，直接手写就行；遇到"区间加"，记得先想起懒标记(力扣 307 就是本文 build + query + updatePoint 的组合)。

代码不算长，坑却不少：pushDown 少写一处、边界差一位，结果都只是"看起来对"。这些坑我尽量在注释和正文里标出来了，真踩到时回来对一眼。

区间赋值、区间最值、扫描线求面积，都是在这副骨架上加料，把基础树写熟，变种就是换汤不换药。
