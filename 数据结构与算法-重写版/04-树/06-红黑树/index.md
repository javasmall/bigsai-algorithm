# 数据结构与算法—红黑树(五条性质、四种插入修复)

你有没有想过，红黑树凭什么敢说自己平衡？它不记录高度，也不要求左右高度差不超过 1，只靠几条颜色规矩。真问到这儿，多数人只能憋出一句"红的不能挨着红的"(至于为什么，自己也说不清)。

上一篇AVL树，我们把严格平衡讲透了：左右高度差超过1就旋转。查询确实稳，但删除时可能一路回溯、多次旋转，像一位强迫症宿管，被子叠歪一厘米都要掀了重新叠。

红黑树走的是另一条路：**不追求处处严格平衡，只守住"黑高"这条底线**。这篇把五条性质、两倍路径的推导和四种插入修复一次讲清，面试再被追问，你能从黑高讲起。

### 先看一棵红黑树

先不急着背性质，看一棵具体的树：

![图1 一棵红黑树](images/fig1.png)

这棵树是后面代码插入10、20、30、15、25、5、1、35之后的结果。红节点有10、25、35、1，黑节点有20、5、15、30，每个缺孩子的指针都补了小黑块NIL。

仔细看：红节点10的孩子5和15都是黑色；红节点25、35的孩子都是NIL，也是黑色。再从根20往下数黑节点(不算根自己，算NIL)：走20→10→5→1→NIL是2个，走20→30→25→NIL也是2个。**红色可以灵活穿插，黑色的账必须一样**，这就是红黑树的脾气。

### 五条性质，一条都不能少

红黑树的正式定义是这么说的：

> 一棵红黑树必须同时满足：
> (1) 每个节点非红即黑；
> (2) 根节点是黑色；
> (3) 每个叶子节点(NIL)是黑色；
> (4) 红节点的两个孩子都必须是黑色；
> (5) 从任一节点到它所有叶子节点的路径上，黑节点数目相同。

简单的说，前四条管"颜色别乱穿"，第五条管"每条路的黑账一样长"。逐条看图示：

![图2 五条性质逐条图示](images/fig2.png)

第(1)条不用解释。第(2)(3)条是把边界补齐：根黑给整棵树定基调，NIL黑让"空孩子"也能参与黑高计数。看着像凑数，其实少了它们，第(5)条就没法自洽。

真正干活的是第(4)(5)条。**第(4)条禁止红红相邻，等于给红节点数量封了顶**：黑节点之间最多夹一个红节点。第(5)条保证每条路的黑节点数一样，红色怎么夹都行，黑色的账不许变。

### 核心洞察：最长路径最多是两倍

先定义一个关键概念：**黑高(bh)**，就是从某节点往下到NIL，路上经过的黑节点数(不算起点，算NIL)。性质(5)保证了：不管走哪条路，这个数都一样。

有了黑高，最长路径的界限就好推了。任取一条从根到NIL的路径：

- 它至少有bh个黑节点，所以路径长度至少是bh；
- 红节点不能相邻，所以红节点数最多等于黑节点数，路径长度最多是2bh。

于是**最长路径 ≤ 2×最短路径**。这就是"近似平衡"：不要求左右高度差≤1，只要求最长的一条也不超过最短的两倍。

看一棵专门构造的小树，它正好把这个两倍用满：

![图3 最长路径与最短路径](images/fig3.png)

左边最短路径20→10→NIL，2步；右边最长路径20→30→25→27→NIL，4步，正好是2倍。两条路的黑节点数(不含根)都是2，谁也没多占黑色的便宜。

你可能会问：只保证两倍，高度还能是O(logn)吗？当然可以。黑高每多一层，节点数至少翻倍，所以bh ≤ log2(n+1)；树高最多2bh，也就是**h ≤ 2log2(n+1) = O(logn)**。

所以红黑树不是不平衡，只是把标准从"高度差≤1"放宽到"最长不超过两倍"。AVL就像一把钢尺，红黑树就像一根松紧带：能拉，但最多两倍。

### 插入：新节点为什么先染红？

插入的第一步和普通BST一样：按大小一路往下找空位，把新节点挂成叶子。真正的问题是，新节点该染什么颜色？

染黑不是更省事吗？当然不可以。**新节点染黑，等于在它所在的那条路上凭空多记了一个黑节点**，性质(5)当场被破坏；而且其他路径没变，想修都不知道从哪头修。

染红就温和多了。红色不记入黑高，性质(5)不受影响；唯一可能出问题的是"父红我也红"，也就是性质(4)。这个破坏是局部的，只涉及父、祖父、叔叔几个节点，修起来有章法。

所以记住第一句话：**新节点先染红，红是试用期，黑才是转正**。接下来看父节点脸色，分四种情况处理。

### 四种情况，逐个拆

约定当前节点为z，父p，祖父g，叔叔u；叔叔就是父节点的兄弟。

**case1：父黑，直接结束**

先看最省心的情况：

![图4 case1 父黑](images/fig4.png)

新节点5挂在10左边，父10是黑色。红节点不改黑高，父黑又不会红红相邻，所以什么都不用做。插入20、25、5、35时都是它(代码输出里动作是"无")。

**case2：父红叔红，染色上移**

插入15的时候，现场是这样的：

![图5 case2 父红叔红](images/fig5.png)

父10红，叔30红。父红我也红，已经犯规，但叔叔也红，说明祖父20两边红得对称。做法：**父、叔染黑，祖父染红，当前节点上移到祖父**。

父叔染黑后，祖父两边各多一个黑节点，黑高都加1；把祖父染红，正好把这1个黑扣回来，子树的账不变。上移后祖父的父亲是黑就收工，还是红就继续；祖父是根，最后补黑。

**case3：父红叔黑，当前是内侧孩子**

先看折线长什么样：

![图6 case3 内侧孩子](images/fig6.png)

插入15到10、20：15是20的左孩子，20是10的右孩子，拐了一下，这就是"内侧"。内侧不能直接转祖父，**折线没拉直，转完还是红红相邻**。

做法是先对父20右旋：15顶上来，20退到右边，折线变成10→15→20的直线，15和祖父10形成"外侧"；颜色先不动，交给case4。

**case4：父红叔黑，当前是外侧孩子**

接着上图往下走：

![图7 case4 外侧孩子](images/fig7.png)

父15红，叔NIL黑，15在外侧。动作是：**父15染黑、祖父10染红，再对祖父10左旋**。15上位当这棵子树的根，10和20一左一右。

为什么转完就好了？15是黑色，坐上新子树根，黑高补回来了；10是红色，孩子都是黑；20是红色，孩子是NIL黑。红红相邻没了，黑高也没变，上面的祖先完全感觉不到这棵子树动过。case4转完直接结束，不用再往上查。

主测试里插入30也是case4：10黑→20红→30红，20染黑、10染红，再左旋10，根从10变成20。

四种情况汇总一下：

| 情况 | 条件 | 动作 | 后续 |
|---|---|---|---|
| case1 | 父黑 | 什么都不做 | 结束 |
| case2 | 父红、叔红 | 父叔染黑，祖父染红 | z上移到祖父，继续 |
| case3 | 父红、叔黑、z在内侧 | 旋转父，把折线拉直 | 转case4 |
| case4 | 父红、叔黑、z在外侧 | 父黑、祖父红，旋转祖父 | 结束 |

左右对称：**上面的例子画的是右半边**(20 是祖父的右孩子)，下面代码给的是左半边；两边完全镜像，看代码时把 left/right 互换即可。代码里用`if (parent == grandpa.left)`分两边。把左半边翻译成代码，骨架就是这样：

```java
Node parent = node.parent;
Node grandpa = parent.parent;
//父在祖父左边这一半，另一半照镜子
if (parent == grandpa.left) {
    Node uncle = grandpa.right;
    if (isRed(uncle)) {                 //case2
        setColor(parent, BLACK);
        setColor(uncle, BLACK);
        setColor(grandpa, RED);
        node = grandpa;
    } else {
        if (node == parent.right) {     //case3
            node = parent;
            leftRotate(node);
            parent = node.parent;
            grandpa = parent.parent;
        }
        setColor(parent, BLACK);        //case4
        setColor(grandpa, RED);
        rightRotate(grandpa);
    }
}
```

### 删除：知道结论就够了

删除比插入难，面试一般问思路，真让你手写完整删除的并不多(真遇上，多半是想看你慌不慌)。

删除先按BST的规矩来：叶子直接删，一个孩子用孩子顶，两个孩子找后继替换。麻烦的是**删掉一个黑节点**：某条路的黑高突然少1，性质(5)被破坏，得从兄弟那边"借"黑节点。

修复按兄弟的颜色和孩子情况分四种：兄弟红、兄弟黑且两个孩子都黑、兄弟黑且近侄红、兄弟黑且远侄红；左右镜像再翻一倍，就是八种。每种对应一组染色和旋转，最多转3次。

工程上很少自己写删除，Java里直接用`TreeMap`就行，它的`deleteEntry`和`fixAfterDeletion`就是这套逻辑。我们要能说清"为什么删黑麻烦、最多3次旋转、整体O(logn)"，就够了。

### 和AVL怎么选？

把两种树摆在一起看：

![图8 红黑树与AVL对比](images/fig8.png)

| 维度 | AVL | 红黑树 |
|---|---|---|
| 平衡标准 | 左右高度差≤1，严格 | 最长≤2×最短，近似 |
| 树高 | 约1.44log2n，更矮 | 最多2log2(n+1)，略高 |
| 查找 | O(logn)，通常更快 | O(logn)，常数略大 |
| 插入调整 | 最多1次单旋或双旋 | 最多2次旋转 |
| 删除调整 | 回溯路上可能转O(logn)次 | 最多3次旋转 |
| 适用场景 | 读多写少、查询敏感 | 读写混合、通用容器 |

一句话：**AVL查得稳，红黑写得省**。AVL把高度压得更低，查询路径短；但插入删除动不动就旋转，写多的场景吃亏。红黑树放宽到两倍，查询只差一个常数，调整次数却少得多。

既然红黑树查得稍慢，为什么工程里更常见？大部分场景读写混合，少转几次比少走一两层更划算；而且两倍高度听起来吓人，实际n=100万时也就40层左右，和AVL的30层差不了几层。

### 工程里到处是它

Java的`TreeMap`和`TreeSet`底层就是红黑树。`TreeMap`的每个`Entry`都带一个`color`字段，`get`、`put`、`remove`都是O(logn)，key还能自动排序。

HashMap在JDK 8之后也用上了红黑树：同一个桶的链表长度达到8，并且表容量不小于64，就转成红黑树。**为什么要树化？** 哈希冲突严重时链表查询会退化成O(n)；**为什么偏偏选红黑树？** HashMap增删频繁，红黑树旋转少，比AVL合适。

Linux的CFS调度器也用它。每个调度实体按`vruntime`挂在红黑树上，每次挑`vruntime`最小的那个运行，也就是树的最左节点；进程频繁入队出队，红黑树的O(logn)插入删除和较少的旋转正好对口。内核里的`rb_insert_color`、`rb_erase`，就是这套逻辑的C实现。

### 完整代码

思路捋顺，代码其实不难。节点比BST多存一个`parent`和一个`red`，左旋右旋就是搬指针，`insertFixup`就是四种情况的翻译。

```java
import java.util.ArrayList;
import java.util.List;

/**
 * @author bigsai
 */
public class RedBlackTree {
    private static final boolean RED = true;
    private static final boolean BLACK = false;

    private static class Node {
        int value;
        boolean red;
        Node left;
        Node right;
        Node parent;

        Node(int value, boolean red) {
            this.value = value;
            this.red = red;
        }
    }

    private Node root;
    private final List<String> actions = new ArrayList<>();

    private boolean isRed(Node node) {
        return node != null && node.red;
    }

    private void setColor(Node node, boolean red) {
        if (node == null || node.red == red) {
            return;
        }
        node.red = red;
        actions.add((red ? "染红 " : "染黑 ") + node.value);
    }

    //左旋：右孩子上位，旧根退到左边
    private void leftRotate(Node oldRoot) {
        Node newRoot = oldRoot.right;
        oldRoot.right = newRoot.left;          //新根的左子树过继给旧根
        if (newRoot.left != null) {
            newRoot.left.parent = oldRoot;
        }
        newRoot.parent = oldRoot.parent;       //新根先接上旧根的父亲
        if (oldRoot.parent == null) {
            root = newRoot;
        } else if (oldRoot == oldRoot.parent.left) {
            oldRoot.parent.left = newRoot;
        } else {
            oldRoot.parent.right = newRoot;
        }
        newRoot.left = oldRoot;
        oldRoot.parent = newRoot;
        actions.add("左旋 " + oldRoot.value);
    }

    //右旋：左孩子上位，旧根退到右边
    private void rightRotate(Node oldRoot) {
        Node newRoot = oldRoot.left;
        oldRoot.left = newRoot.right;
        if (newRoot.right != null) {
            newRoot.right.parent = oldRoot;
        }
        newRoot.parent = oldRoot.parent;
        if (oldRoot.parent == null) {
            root = newRoot;
        } else if (oldRoot == oldRoot.parent.right) {
            oldRoot.parent.right = newRoot;
        } else {
            oldRoot.parent.left = newRoot;
        }
        newRoot.right = oldRoot;
        oldRoot.parent = newRoot;
        actions.add("右旋 " + oldRoot.value);
    }

    public void insert(int value) {
        Node parent = null;
        Node cur = root;
        while (cur != null) {
            parent = cur;
            if (value < cur.value) {
                cur = cur.left;
            } else if (value > cur.value) {
                cur = cur.right;
            } else {
                return;             //重复值不插入
            }
        }
        Node node = new Node(value, RED);   //新节点一律先染红
        node.parent = parent;
        if (parent == null) {
            root = node;
        } else if (value < parent.value) {
            parent.left = node;
        } else {
            parent.right = node;
        }
        insertFixup(node);
    }

    private void insertFixup(Node node) {
        while (isRed(node.parent)) {        //父黑(case1)直接不进循环
            Node parent = node.parent;
            Node grandpa = parent.parent;
            if (parent == grandpa.left) {
                Node uncle = grandpa.right;
                if (isRed(uncle)) {
                    //case2：父红叔红，父叔染黑、祖父染红，当前上移
                    setColor(parent, BLACK);
                    setColor(uncle, BLACK);
                    setColor(grandpa, RED);
                    node = grandpa;
                } else {
                    if (node == parent.right) {
                        //case3：内侧孩子，先左旋父，把折线拉直
                        node = parent;
                        leftRotate(node);
                        parent = node.parent;
                        grandpa = parent.parent;
                    }
                    //case4：外侧孩子，父染黑、祖父染红，再右旋祖父
                    setColor(parent, BLACK);
                    setColor(grandpa, RED);
                    rightRotate(grandpa);
                }
            } else {
                //镜像：父是祖父的右孩子
                Node uncle = grandpa.left;
                if (isRed(uncle)) {
                    setColor(parent, BLACK);
                    setColor(uncle, BLACK);
                    setColor(grandpa, RED);
                    node = grandpa;
                } else {
                    if (node == parent.left) {
                        //case3 镜像：先右旋父
                        node = parent;
                        rightRotate(node);
                        parent = node.parent;
                        grandpa = parent.parent;
                    }
                    setColor(parent, BLACK);
                    setColor(grandpa, RED);
                    leftRotate(grandpa);
                }
            }
        }
        setColor(root, BLACK);              //根永远是黑的
    }

    public String inOrder() {
        StringBuilder sb = new StringBuilder();
        inOrder(root, sb);
        return sb.toString();
    }

    private void inOrder(Node node, StringBuilder sb) {
        if (node == null) {
            return;
        }
        inOrder(node.left, sb);
        if (sb.length() > 0) {
            sb.append(' ');
        }
        sb.append(node.value);
        inOrder(node.right, sb);
    }

    public boolean inOrderSorted() {
        String[] parts = inOrder().split(" ");
        for (int i = 1; i < parts.length; i++) {
            if (Integer.parseInt(parts[i - 1]) >= Integer.parseInt(parts[i])) {
                return false;
            }
        }
        return true;
    }

    public boolean isRootBlack() {
        return root == null || !root.red;
    }

    public boolean noRedRed() {
        return checkNoRedRed(root);
    }

    private boolean checkNoRedRed(Node node) {
        if (node == null) {
            return true;
        }
        if (node.red && (isRed(node.left) || isRed(node.right))) {
            return false;
        }
        return checkNoRedRed(node.left) && checkNoRedRed(node.right);
    }

    public boolean blackHeightValid() {
        return checkBlackHeight(root) != -1;
    }

    public int blackHeight() {
        int h = checkBlackHeight(root);
        return h == -1 ? -1 : h - 1;   //去掉根自己，含 NIL
    }

    //递归返回每条路的黑节点数(含 NIL)，不等就返回 -1
    private int checkBlackHeight(Node node) {
        if (node == null) {
            return 1;                  //NIL 是黑的，算 1
        }
        int left = checkBlackHeight(node.left);
        int right = checkBlackHeight(node.right);
        if (left == -1 || right == -1 || left != right) {
            return -1;
        }
        return left + (node.red ? 0 : 1);
    }

    public int rootValue() {
        return root == null ? -1 : root.value;
    }

    public String takeActions() {
        String result = String.join("，", actions);
        actions.clear();
        return result;
    }

    private static void printState(String tag, RedBlackTree tree) {
        String acts = tree.takeActions();
        System.out.println(tag + " 中序=[" + tree.inOrder() + "] 根=" + tree.rootValue()
                + " 动作=[" + (acts.isEmpty() ? "无" : acts) + "]");
    }

    private static void printChecks(RedBlackTree tree) {
        System.out.println("四项校验：中序有序=" + tree.inOrderSorted()
                + " 根为黑=" + tree.isRootBlack()
                + " 无红红相邻=" + tree.noRedRed()
                + " 黑高一致=" + tree.blackHeightValid()
                + "(黑高=" + tree.blackHeight() + ")");
    }

    public static void main(String[] args) {
        System.out.println("== 主测试：依次插入 10,20,30,15,25,5,1,35 ==");
        RedBlackTree tree = new RedBlackTree();
        for (int v : new int[]{10, 20, 30, 15, 25, 5, 1, 35}) {
            tree.insert(v);
            printState("插入 " + v, tree);
        }
        printChecks(tree);

        System.out.println();
        System.out.println("== case3 专测：依次插入 10,20,15 ==");
        RedBlackTree inner = new RedBlackTree();
        for (int v : new int[]{10, 20, 15}) {
            inner.insert(v);
            printState("插入 " + v, inner);
        }
        printChecks(inner);
    }
}
```

写个类测试一下看看：

> == 主测试：依次插入 10,20,30,15,25,5,1,35 ==
> 插入 10 中序=[10] 根=10 动作=[染黑 10]
> 插入 20 中序=[10 20] 根=10 动作=[无]
> 插入 30 中序=[10 20 30] 根=20 动作=[染黑 20，染红 10，左旋 10]
> 插入 15 中序=[10 15 20 30] 根=20 动作=[染黑 10，染黑 30，染红 20，染黑 20]
> 插入 25 中序=[10 15 20 25 30] 根=20 动作=[无]
> 插入 5 中序=[5 10 15 20 25 30] 根=20 动作=[无]
> 插入 1 中序=[1 5 10 15 20 25 30] 根=20 动作=[染黑 5，染黑 15，染红 10]
> 插入 35 中序=[1 5 10 15 20 25 30 35] 根=20 动作=[无]
> 四项校验：中序有序=true 根为黑=true 无红红相邻=true 黑高一致=true(黑高=2)
>
> == case3 专测：依次插入 10,20,15 ==
> 插入 10 中序=[10] 根=10 动作=[染黑 10]
> 插入 20 中序=[10 20] 根=10 动作=[无]
> 插入 15 中序=[10 15 20] 根=15 动作=[右旋 20，染黑 15，染红 10，左旋 10]
> 四项校验：中序有序=true 根为黑=true 无红红相邻=true 黑高一致=true(黑高=1)

输出能对上前面的图：插入30触发case4，根从10变成20；插入15触发case2，20先染红、上移后发现自己是根，又补染黑；插入1再触发一次case2；插入20、25、5、35都是case1，动作是"无"。

case3专测里，15先让20右旋，折线拉直，再让10左旋，正好是图6、图7的流程。四项校验全部true，说明中序有序、根是黑、没有红红相邻、所有路径黑高一致。

### 结语

到这里，红黑树就讲完了。我们捋了五条性质、黑高与两倍路径的推导、新节点染红的原因、四种插入修复，还有删除思路和AVL取舍。

删除那八种镜像，本文只给了结论，真要抠细节，`TreeMap` 的 `fixAfterDeletion` 比任何文章都细；但主线抓住"黑高"，其余都是围着它做修补。笔者水平有限，文中若有着色或旋转画错的地方，欢迎指正。
