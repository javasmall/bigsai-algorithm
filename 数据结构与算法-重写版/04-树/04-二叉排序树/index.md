# 数据结构与算法—二叉排序树(查找、插入、删除与退化)

数据放数组里，查起来是快，可往中间插一个，后面的人全得起身挪座位；换成链表，插是方便了，可找一个数得从头点到尾，手指都点酸了。这个两难，几乎每个写过 CRUD 的人都碰过。

那有没有一种结构，**查得比链表快，插得比数组省事**？

有，就是今天要手写的 BST。看完这一篇，你不光能搞懂它的查找、插入、删除，还能把最绕的“删双孩子节点”一次讲透，面试再被问也不慌。

### 数组和链表，各瘸一条腿

数组像一排编了号的座位，按编号找人一步到位；可要在中间插队，后面所有人都得往后挪一格，插入是 O(n)。

链表像手拉手的一队人，找到位置后插进去只要改两根手指；可找位置本身得从头一个个问过去，查找也是 O(n)。

一个查得快、插得慢，一个插得快、查得慢。**能不能把“比较”这件事做成树形，让每次比较都砍掉一半？** 这就是 BST 想干的事。

### BST 是啥：每个节点都是一道判断题

先看定义：

> 二叉排序树(BST)或者是一棵空树，或者是具有下列性质的二叉树：左子树上所有节点的值都小于根节点的值，右子树上所有节点的值都大于根节点的值，左右子树也分别是二叉排序树。

它也常被叫作二叉搜索树，名字不同，规矩一样。

简单的说，每个节点都是一道判断题：**比我小往左，比我大往右**。

它就像我们玩的猜数字：你猜 50，我告诉你“大了”，你下一把只在 1 到 49 里猜，一次砍掉一半。

先看一棵具体的树：

![图1 BST 样例](images/fig1.png)

例如上图，8 是根，左边 3、1、6、4、7 全都小于 8，右边 10、14、13 全都大于 8；再看 3 这棵子树，1 在左、6 在右，同样守规矩。

注意定义里说的是**整棵子树**，不是只看左右孩子。只要有一个孙子辈的值跑错边，这棵树就不是 BST。

把中序遍历走一遍：1 3 4 6 7 8 10 13 14，正好从小到大。这不是巧合，左边全小、右边全大，“左-根-右”走完自然有序。**BST 把有序性写进了结构里，查找只要一路比大小。**

### 查找：一路比大小

查找的流程很直白：

(1) 从根节点开始，和当前节点比。

(2) 相等，命中，返回 true。

(3) 小了往左走，大了往右走；走到 null 还没命中，说明不存在。

具体看这张图：

![图2 查找 7 的路径](images/fig2.png)

例如查 7：7<8，往左到 3；7>3，往右到 6；7>6，往右到 7，命中。路径是 8 → 3 → 6 → 7，一共比了三次。

具体实现代码为：

```java
public boolean search(int value) {
    TreeNode team = root;              //team：当前走到哪个节点
    while (team != null) {
        if (value == team.value) {
            return true;
        }
        team = value < team.value ? team.left : team.right;
    }
    return false;
}
```

那平均 O(logn) 是怎么来的？

理想情况下，每层节点数翻倍：1、2、4、8……，n 个节点的高度大约是 log2(n+1)。100 万个节点，理想高度才 20 层，比链表的一百万次比较少太多了。

但这个 logn 有个前提：**树得比较矮**。BST 自己并不保证这一点，一旦长成链条，最坏就是 O(n)，后面会看到它怎么长歪。

### 插入：走到空位挂上

插入和查找像一对双胞胎，区别只在最后一步：查找是找值，插入是找空位。

(1) 从根开始，拿待插入值和当前节点比。

(2) 小了往左，大了往右。

(3) 走到空位，把新节点挂上去。

具体看这张图：

![图3 插入 5 的落位](images/fig3.png)

例如插入 5：5<8 往左到 3；5>3 往右到 6；5<6 往左到 4；5>4 往右，右边空着，挂上。中序变成 1 3 4 5 6 7 8 10 13 14。

具体实现代码为：

```java
private TreeNode insert(TreeNode node, int value) {
    if (node == null) {
        return new TreeNode(value);
    }
    if (value < node.value) {
        node.left = insert(node.left, value);
    } else if (value > node.value) {
        node.right = insert(node.right, value);
    }
    return node;                        //相等就不插，本文约定不含重复值
}
```

插入的代价也是树高，平均 O(logn)。重复值这里直接忽略，也可以加个 count 字段计数，看你的需求。

### 删除：先拿叶子和单亲练手

删除才是 BST 的真正难点。删掉一个节点，还得让剩下的节点继续满足左 < 根 < 右，按孩子个数分三种情况。

**情况一：叶子节点**

叶子没有孩子，删它最省事：父节点把指向它的指针置空就行。这时候树上已经有刚插入的 5，它不影响删 7。具体看这张图：

![图4 删除叶子 7](images/fig4.png)

例如删 7，7 是 6 的右孩子，删掉后 6.right=null。就像队伍最后一个人离开，不用安排谁补位。

叶子 7 倒是很洒脱：“我没孩子，说走就走。”

**情况二：只有一个孩子**

把孩子提上来顶替自己。图里为了演示，先在 1 的右边补了一个 2(删完 7 之后插的)。过程看这张图：

![图5 删除单孩子 1](images/fig5.png)

删 1 时，1 只有右孩子 2，于是 2 直接顶到 1 的位置，3 的左指针改成指向 2。

对应代码就两句：左孩子空，返回右孩子；右孩子空，返回左孩子。**顶上来的是整棵子树，父子关系原封不动，BST 性质自然保留。**

你可能会问：孩子自己还有孩子怎么办？没关系，提上来的是一整棵子树，不是单个节点，顺序不会乱。

### 双孩子删除：为什么不能让孩子直接顶班

如果 3 有两个孩子：左边 2，右边 6，6 还带着 4、5。这时候想把 3 删掉，谁来坐 3 的位置？

最直觉的想法是让左孩子 2 或者右孩子 6 直接顶上去。这样做不是绝对不行，但很别扭：让 6 上位，6 自己还带着左子树 4、5，2 这整棵左子树得找地方挂；要把 2 塞进 4 的左边，就得**把两棵子树重新拼一遍**，指针一多很容易丢节点。让 2 上位也一样，6 那一大坨要整体接到 2 右边，2 自己若有右子树还得另找位置。

所以不能随便拉一个孩子，得找一个“资历刚好”的节点：**它要比左子树所有节点都大，又要比右子树所有节点都小**。

这样的节点只有两个：**左子树的最大值(前驱)**，或者**右子树的最小值(后继)**。

具体看这张图：

![图6 双孩子删除第一步](images/fig6.png)

看 3 这棵子树：左子树最大是 2，因为从 3 往左走一步，再一路向右走到底就是 2；右子树最小是 4，从 3 往右走一步，再一路向左走到底就是 4。

为什么偏偏是它们？2 是比 3 小的里面最大的，把它放上去，左边剩下的都比 2 小；右边全都比 3 大，当然也比 2 大。4 同理。

还有一个关键点：**左子树最大节点一定没有右孩子，右子树最小节点一定没有左孩子**。所以把它复制上去之后，回头删它时，它最多只有一个孩子，问题就退化成前两种情况了。

这不就是把难题变成自己会做的题嘛！

本文选左子树最大 2：先把 3 的值改成 2，再回到左子树里把原来的 2 删掉。替换过程看这张图：

![图7 双孩子删除第二步](images/fig7.png)

具体实现代码为：

```java
root.value = maxValue(root.left);              //① 接班人 2 上位
root.left = deleteNode(root.left, root.value); //② 回左子树删掉原来的 2
```

这里的 `root` 是当前子树的根，不是整棵树的根，别被名字骗了。

这两行有两个坑。第一，第二行删的是 `root.value`，也就是刚复制过来的 2，不是原来的 3；第二，结果一定要接回 `root.left`。

要是手滑写成 `root.right = deleteNode(root.left, root.value)`，右子树 6、4、5 会被整棵覆盖，节点悄悄就丢了。更阴险的是，剩下的中序可能还是有序的，肉眼不一定看得出来，得靠节点数或查找才能发现。

这就是很多人手写 BST 删除时翻车的地方，**接回哪边，比复制哪个值更容易错**。

### 完整代码与实跑

把上面的零件拼起来，得到一棵能查、能插、能删的 BST：

```java
/**
 * @author bigsai
 */
public class BinarySearchTree {

    private static class TreeNode {
        int value;
        TreeNode left;
        TreeNode right;

        TreeNode(int value) {
            this.value = value;
        }
    }

    private TreeNode root;

    public void insert(int value) {
        root = insert(root, value);
    }

    private TreeNode insert(TreeNode node, int value) {
        if (node == null) {
            return new TreeNode(value);
        }
        if (value < node.value) {
            node.left = insert(node.left, value);
        } else if (value > node.value) {
            node.right = insert(node.right, value);
        }
        return node;                    //相等就不插，本文约定不含重复值
    }

    public boolean search(int value) {
        TreeNode team = root;           //team：当前走到哪个节点
        while (team != null) {
            if (value == team.value) {
                return true;
            }
            team = value < team.value ? team.left : team.right;
        }
        return false;
    }

    public void delete(int value) {
        root = deleteNode(root, value);
    }

    private TreeNode deleteNode(TreeNode root, int value) {
        //这里的 root 是当前子树的根，不是整棵树的根
        if (root == null) {
            return null;
        }
        if (value < root.value) {
            root.left = deleteNode(root.left, value);
        } else if (value > root.value) {
            root.right = deleteNode(root.right, value);
        } else {
            //情况1和情况2：最多一个孩子，让孩子直接顶上来
            if (root.left == null) {
                return root.right;
            }
            if (root.right == null) {
                return root.left;
            }
            //情况3：两个孩子，找左子树最大值接班
            root.value = maxValue(root.left);
            //注意：删的是左子树里的接班人，结果必须接回 root.left
            root.left = deleteNode(root.left, root.value);
        }
        return root;
    }

    private int maxValue(TreeNode node) {
        while (node.right != null) {
            node = node.right;
        }
        return node.value;
    }

    public void inorder() {
        inorder(root);
        System.out.println();
    }

    private void inorder(TreeNode node) {
        if (node == null) {
            return;
        }
        inorder(node.left);
        System.out.print(node.value + " ");
        inorder(node.right);
    }

    public int size() {
        return size(root);
    }

    private int size(TreeNode node) {
        if (node == null) {
            return 0;
        }
        return 1 + size(node.left) + size(node.right);
    }

    public boolean isValidBST() {
        return check(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private boolean check(TreeNode node, long min, long max) {
        if (node == null) {
            return true;
        }
        if (node.value <= min || node.value >= max) {
            return false;
        }
        return check(node.left, min, node.value) && check(node.right, node.value, max);
    }

    public int height() {
        return height(root);
    }

    private int height(TreeNode node) {
        if (node == null) {
            return 0;
        }
        return 1 + Math.max(height(node.left), height(node.right));
    }

    public static void main(String[] args) {
        BinarySearchTree bst = new BinarySearchTree();
        int[] data = {8, 3, 10, 1, 6, 14, 4, 7, 13};
        for (int v : data) {
            bst.insert(v);
        }
        System.out.print("建树后中序: ");
        bst.inorder();
        System.out.println("节点数=" + bst.size() + "，高度=" + bst.height());

        System.out.println("查 7: " + bst.search(7) + "，查 9: " + bst.search(9));

        bst.insert(5);
        System.out.print("插入 5 后中序: ");
        bst.inorder();

        bst.delete(7);
        System.out.print("删除叶子 7 后中序: ");
        bst.inorder();
        System.out.println("节点数=" + bst.size());

        bst.insert(2);                  //给 1 挂个右孩子，后面演示单孩子删除
        System.out.print("补插 2 后中序: ");
        bst.inorder();

        bst.delete(1);
        System.out.print("删除单孩子 1 后中序: ");
        bst.inorder();
        System.out.println("节点数=" + bst.size());

        int before = bst.size();
        bst.delete(3);
        int after = bst.size();
        System.out.print("删除双孩子 3 后中序: ");
        bst.inorder();
        System.out.println("删除前后节点数: " + before + " -> " + after
                + "，只少了 1 个: " + (before - after == 1));
        System.out.println("BST 性质成立: " + bst.isValidBST());
        System.out.println("查 7(应 false): " + bst.search(7)
                + "，查 5(应 true): " + bst.search(5)
                + "，查 6(应 true): " + bst.search(6));

        BinarySearchTree bad = new BinarySearchTree();
        for (int i = 1; i <= 5; i++) {
            bad.insert(i);
        }
        System.out.print("顺序插入 1..5 中序: ");
        bad.inorder();
        System.out.println("节点数=" + bad.size() + "，高度=" + bad.height() + "(退化成链表)");
    }
}
```

写个类测试一下看看：

> 建树后中序: 1 3 4 6 7 8 10 13 14
> 节点数=9，高度=4
> 查 7: true，查 9: false
> 插入 5 后中序: 1 3 4 5 6 7 8 10 13 14
> 删除叶子 7 后中序: 1 3 4 5 6 8 10 13 14
> 节点数=9
> 补插 2 后中序: 1 2 3 4 5 6 8 10 13 14
> 删除单孩子 1 后中序: 2 3 4 5 6 8 10 13 14
> 节点数=9
> 删除双孩子 3 后中序: 2 4 5 6 8 10 13 14
> 删除前后节点数: 9 -> 8，只少了 1 个: true
> BST 性质成立: true
> 查 7(应 false): false，查 5(应 true): true，查 6(应 true): true
> 顺序插入 1..5 中序: 1 2 3 4 5
> 节点数=5，高度=5(退化成链表)

重点看删除双孩子 3 那一段：删除前 9 个节点，删除后 8 个，只少了 1 个；中序 2 4 5 6 8 10 13 14 依然有序；查 6 返回 true。

如果第二行写成 `root.right`，这里的节点数会从 9 直接掉到 6，中序里还会冒出两个 2，查 6 也会变成 false，右子树被整棵丢掉，现场非常惨烈，建议你自己改错跑一遍。

### 退化：从 BST 到一根竹竿

看到这里你也许会觉得，BST 查询这么快，岂不是完美？不不不，它有个致命软肋。先看它怎么长歪：

![图8 顺序插入退化成链表](images/fig8.png)

顺序插入 1、2、3、4、5，每次都比上一个大，只能往右挂，树长成了一条斜链，就像一根竹竿。5 个节点高度 5，查找 5 要比较 5 次，O(logn) 直接退回 O(n)。

同样 5 个数，如果插入顺序是 2、1、4、3、5，树就矮很多，高度只有 3。**BST 的 O(logn) 是平均成绩，不是保证。**

数据有序或接近有序时，它最容易退化成链表。怎么办？让树自己保持平衡。

AVL 树在插入、删除后检查左右子树高度差，超过 1 就旋转；红黑树用颜色约束加旋转，做近似平衡。平衡前后的对比如图：

![图9 BST 与 AVL 对比](images/fig9.png)

同样的 1..5，AVL 通过旋转把高度压到 3。数据量越大，O(n) 和 O(logn) 的差距越吓人：100 万个有序数据，竹竿要 100 万步，平衡树 20 步左右。

所以 Java 的 TreeMap、TreeSet 底层用红黑树，数据库索引用 B+ 树，都是在 BST 的有序性上，再加一层“保持矮”的机制。

### 复杂度与适用场景

| 操作 | 平均 | 最坏 |
|---|---|---|
| 查找 | O(logn) | O(n) |
| 插入 | O(logn) | O(n) |
| 删除 | O(logn) | O(n) |
| 中序遍历 | O(n) | O(n) |

空间是 O(n)，递归栈的深度等于树高，退化时也要 O(n)。

适用场景：需要动态增删、又要有序遍历或范围查询，比如排行榜、按 key 查一段区间、找某个数的前驱后继。

如果只是静态数据查得快，排序数组加二分更简单；如果只是 key-value 且不要求顺序，哈希表平均 O(1) 更香。**选数据结构，先看你要不要“有序”这个能力。**

面试视角：手写 BST 删除是高频题，能说清“左子树最大或右子树最小”和“为什么接班人最多一个孩子”，基本就稳了。

### 结语

到这里，二叉排序树的介绍就结束了。我们捋了 BST 的定义、查找、插入、三种删除，重点拆了双孩子删除为什么找前驱或后继，最后看了它退化成链表的样子。

BST 不难，难的是删除时那几根指针别接反。文中若有讲漏或写错的地方，欢迎指出来，我补上。
