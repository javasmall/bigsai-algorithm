# 数据结构与算法—AVL树(平衡因子、四种旋转、插入与删除)

上一篇 BST，我们眼看着它长歪：10、20、30、40 一路往右插，最后成了一条链，查找从 O(logn) 掉回 O(n)，辛辛苦苦建的树，白建了。

这一篇给它配一位严格的班长——AVL树(AVL是两位发明者Adelson-Velsky和Landis的名字缩写)。班长的规矩只有一条：**任何节点的左右子树高度差都不许超过1，超了当场旋转纠正**。

四种失衡怎么认、插入删除怎么转、最少节点怎么推，这一篇一次讲透。面试再被问“AVL怎么保持平衡”，你能画着图讲清楚。

### 先看一棵“端水”的树

> AVL树是一棵二叉排序树，且每个节点的左右子树高度之差的绝对值不超过1。

简单的说，它先得是一棵BST，讲究有序；再加一条纪律——平衡。这里先统一约定：**空树高度为0，叶子高度为1**。

平衡因子(BF)=左子树高度-右子树高度，合法值只有-1、0、1三种。看这棵依次插入了30、20、10、50、60、40的树：

![图1 平衡因子标注的AVL树](images/fig1.png)

上图每个节点旁边都挂了高度和BF：根30左高2右高2，BF=0；节点20左高1右空，BF=+1；叶子们的BF都是0。没有一个越界，所以它是一棵合法的AVL树。

你可能会问：为什么不用节点个数来衡量平衡？因为节点多不代表树高，一棵“矮胖”的树节点再多，查找也只走层数。**高度才决定查找路径的长度**，所以AVL盯的是高度，不是节点数。

核心一句话：**AVL的平衡，不是左右节点数相等，而是左右高度差不超过1**。

### 四种失衡，其实就四张图

平衡因子一旦变成+2或-2，就得旋转。失衡的形状只有四种，名字两个字母：**第一个字母是孩子方向，第二个字母是孙子方向**，这名字起得跟绕口令似的。LL、RR是“直”的，一次旋转；LR、RL是“拐”的，两次旋转。

**LL：右旋**

在A的左孩子的左子树里插入，导致A左边比右边高2。设A的右子树C高度为H，左孩子B的右子树BR也是H，而B的左子树BL因为刚插入，高度变成H+1。

于是B高H+2，A高H+3，BF(A)=(H+2)-H=+2。看这张图：

![图2 LL失衡与右旋](images/fig2.png)

为什么右旋能降高度？把B扶上来，A退到B的右边，B原来的右子树BR高H，拆下来挂到A的左边。转完A左边是BR(H)、右边是C(H)，高度H+1；B左边BL(H+1)、右边A(H+1)，高度H+2。整棵子树从H+3回落到H+2，正好是插入前的高度。

拿30、20、10走一遍：10插在20左边，30的BF变成+2；右旋30，20上位，10和30一左一右，根变成20。节点30这才松了口气：“我左边终于不压秤了。”

右旋的代码就是四行指针搬运：

```java
private TreeNode rightRotate(TreeNode oldRoot) {
    TreeNode newRoot = oldRoot.left;
    TreeNode temp = newRoot.right;
    newRoot.right = oldRoot;   //新根接管旧根
    oldRoot.left = temp;       //旧根左边接回新根原来的右子树
    updateHeight(oldRoot);     //先更新下面的
    updateHeight(newRoot);     //再更新上面的
    return newRoot;
}
```

**RR：左旋**

RR是LL的镜像：在A的右孩子的右子树插入。A左边C高H，右孩子B高H+2，其中左子树BL高H、右子树BR高H+1，BF=-2。**左旋A**，B上位，A退到B的左边，B原来的左子树BL高H，整棵挂到A的右边。转完A左右都是H，高H+1；B左右都是H+1，高H+2。**左旋把A右边多出来的那层交给B接走，BL再挪到A右边补位，两边就齐了**。

![图3 RR失衡与左旋](images/fig3.png)

**注意：RR型要做左旋**，名字描述的是形状，不是动作，很多人一上来就转反，名字和动作反着来，确实坑。比如10、20、30一路往右，10失衡，左旋后20当根。

**LR：先左后右**

LR是插入在A的左孩子B的右子树，形状拐了一下。此时B左边BL高H，B的右边D高H+1(假设插入发生在D的左子树，DL高H、DR高H-1)，A右边C高H。B高H+2，A高H+3，BF=+2。

这时候只右旋A行不行？当然不可以。直接右旋会把D搬到A左边，D高H+1，A的BF变成+1；可B的右边接了A(高H+2)，B的BF变成-2——**失衡只是从A转移到了B**。就像把拐弯的胳膊硬掰直，关节没对准，白费劲。

正确做法分两步：**先对B左旋**，把D提上来。转完B左边BL(H)、右边DL(H)，高H+1；D左边B(H+1)、右边DR(H-1)，高H+2。

**再对A右旋**，D上位：A左边接DR(H-1)、右边C(H)，高H+1；D左边B(H+1)、右边A(H+1)，高H+2，BF=0。两转之后，整棵子树回到H+2。**双旋的关键就是先把拐拉直，再按LL处理**。

![图4 LR失衡与双旋](images/fig4.png)

30、10、20就是标准LR：先左旋10，让20站到30左边；再右旋30，20当根。

**RL：先右后左**

RL是LR的镜像：插入在A的右孩子B的左子树。B右边BL高H，B的左边D高H+1(假设插入发生在D的右子树，DR高H、DL高H-1)，A左边C高H，BF=-2。先对B右旋，把D提上来；再对A左旋，D上位。转完A左边C(H)、右边DL(H-1)，高H+1；D左边A(H+1)、右边B(H+1)，高H+2。**先右后左，同样是把拐拉直再转正**。

![图5 RL失衡与双旋](images/fig5.png)

10、30、20就是RL：先右旋30，再左旋10，20当根。

### 插入：一路向下，一路回弹

单个旋转懂了，插入就顺了。插入走的是递归：一路往下找空位，挂上新节点；然后递归往回弹，每弹一层就更新高度、算BF、看要不要转。

为什么要回溯？因为新节点只可能让它到根这条路径上的节点失衡，其他子树没动。**第一个失衡的节点转完，整棵子树高度就还原了，上面的祖先自然没事**。

既然只影响一条路径，为什么还要从下往上全更新？因为高度是自底向上算的，不更新下面的，上面的BF就是旧数据，转不转全看运气。

![图6 插入后回溯与第一次失衡](images/fig6.png)

拿30、20、10、50、60走一遍：插入60后，60→50(BF=-1，安全)→30(BF=-2，第一次失衡)。30的右边右边深，是RR，左旋30，50上位；回到20一看，左1右2，BF=-1，收工。

这里代码判断用“孩子的平衡因子”，而不是拿插入值去比大小。插入时两者都能用，但删除时根本没有“插入值”，统一看BF才不容易翻车。

```java
private TreeNode rebalance(TreeNode node) {
    updateHeight(node);
    int bf = balanceFactor(node);
    if (bf > 1) {
        if (balanceFactor(node.left) < 0) node.left = leftRotate(node.left); //LR
        return rightRotate(node);                                            //LL
    }
    if (bf < -1) {
        if (balanceFactor(node.right) > 0) node.right = rightRotate(node.right); //RL
        return leftRotate(node);                                                  //RR
    }
    return node;
}
```

### 删除：补上旧版本没讲的那一段

AVL的删除，很多文章一笔带过，但面试真问起来，删除才是最容易露馅的地方，面试官最爱在这儿加问一句。

删除分三种情况：叶子直接删；只有一个孩子，用孩子顶替；有两个孩子，找右子树的最小节点(后继)来替换，再去右子树里把后继删掉。

替换完还没完，**要从被删位置一路回溯到根**，每层更新高度、算BF。删除和插入最大的不同是：**插入最多做一次调整，单旋或双旋；删除可能转多次**。因为一次旋转可能把这棵子树的高度降低，上面的祖先原本刚好平衡，这下也失衡了。

看这棵30、20、50、10、40、70、60的树，删30：

![图7 删除后的回溯与旋转](images/fig7.png)

30有两个孩子，后继是40。40上位后，右子树变成50(右70，70左60)，50的BF=-2；它的右孩子70左重，是RL，先右旋70、再左旋50，60上位。转完回到根40，左右都是2，平衡。**一次删除，回溯路上转了两次**。

所以删除的代码结构是：替换→递归删后继→回溯时更新高度→rebalance。每一层只做“至多一次单旋或双旋”；所谓多次旋转，可能在不同层各来一次，也可能像这里一样，在同一个点做一次双旋。

### 回头看一眼：四种情况总览

插入和删除都走完了，再把四种失衡摆到一张表里：

![图8 四种失衡总览](images/fig8.png)

旋转不是玄学，就像三个人换座位：谁在中间谁坐主位，两边各带一棵子树。记不住就记一句：**先看形状是直还是拐，直的单旋，拐的双旋；旋转方向永远是把中间大小的节点扶上去**。LL右旋、RR左旋，LR先左后右，RL先右后左。

### 高度与最少节点

最后一个理论点：高度为h的AVL树，最少需要多少个节点？

要让高度为h、节点又最少，根的两棵子树高度只能取h-1和h-2，差1已经是极限，于是**N(h)=N(h-1)+N(h-2)+1**(有的资料直接记作F(h)=F(h-1)+F(h-2)+1)。

边界要对齐高度约定：本文空树h=0、叶子h=1，所以**N(0)=0，N(1)=1**。算出来0、1、2、4、7、12、20……这就是斐波那契的变种，N(h)=Fib(h+2)-1(Fib是斐波那契数)。

![图9 高度与最少节点数](images/fig9.png)

那另一棵子树为什么不能取 h-3？取了高度差就是2，根先失衡了，那就不是AVL。

这个递推反过来很有用：节点数按斐波那契长，高度就只能是O(logn)，大约h≤1.44log₂(n+2)。**节点越多，高度涨得越慢，这就是AVL查询稳的底气**。

### 复杂度：稳定，但有代价

查找走一条从根到叶的路径，高度O(logn)，所以查找O(logn)。插入和删除先花O(logn)找位置，回溯也是O(logn)层，每层旋转是常数次指针修改，合计还是O(logn)。空间上递归栈O(logn)，节点本身O(n)。

对比一下最坏情况：

![图10 BST退化与AVL对比](images/fig10.png)

BST有序插入退化成链，查找O(n)；AVL无论怎么插，高度都被压在O(logn)。稳定是要付出代价的：AVL对平衡太严格，插入删除经常旋转，适合**读多写少**的场景；写多的地方，红黑树这类“放松一点”的平衡树会更划算。

### 完整代码

思路捋顺，代码其实不难。节点多存一个height，四个旋转是“改指针+更新高度”，插入删除共用rebalance。

```java
import java.util.ArrayList;
import java.util.List;

/**
 * @author bigsai
 */
public class AVLTree {
    private static class TreeNode {
        int value;
        int height;          //叶子高度为1，空树高度为0
        TreeNode left;
        TreeNode right;

        TreeNode(int value) {
            this.value = value;
            this.height = 1;
        }
    }

    private TreeNode root;
    private final List<String> actions = new ArrayList<>();

    public int height() {
        return height(root);
    }

    public int rootValue() {
        return root == null ? -1 : root.value;
    }

    private int height(TreeNode node) {
        return node == null ? 0 : node.height;
    }

    private void updateHeight(TreeNode node) {
        node.height = 1 + Math.max(height(node.left), height(node.right));
    }

    //平衡因子 = 左高 - 右高
    private int balanceFactor(TreeNode node) {
        return height(node.left) - height(node.right);
    }

    private TreeNode rightRotate(TreeNode oldRoot) {
        TreeNode newRoot = oldRoot.left;
        TreeNode temp = newRoot.right;
        newRoot.right = oldRoot;     //新根接管旧根
        oldRoot.left = temp;         //旧根左边接回新根原来的右子树
        updateHeight(oldRoot);       //先更新下面的
        updateHeight(newRoot);       //再更新上面的
        actions.add("右旋 " + oldRoot.value);
        return newRoot;
    }

    private TreeNode leftRotate(TreeNode oldRoot) {
        TreeNode newRoot = oldRoot.right;
        TreeNode temp = newRoot.left;
        newRoot.left = oldRoot;
        oldRoot.right = temp;
        updateHeight(oldRoot);
        updateHeight(newRoot);
        actions.add("左旋 " + oldRoot.value);
        return newRoot;
    }

    //先更新高度，再看平衡因子，需要就转
    private TreeNode rebalance(TreeNode node) {
        updateHeight(node);
        int bf = balanceFactor(node);
        if (bf > 1) {
            if (balanceFactor(node.left) < 0) {
                node.left = leftRotate(node.left);   //LR：先把左边转直
            }
            return rightRotate(node);                //LL：右旋
        }
        if (bf < -1) {
            if (balanceFactor(node.right) > 0) {
                node.right = rightRotate(node.right); //RL：先把右边转直
            }
            return leftRotate(node);                  //RR：左旋
        }
        return node;
    }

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
        } else {
            return node;             //重复值不插入
        }
        return rebalance(node);      //回溯路上更新并调整
    }

    public void delete(int value) {
        root = delete(root, value);
    }

    private TreeNode delete(TreeNode node, int value) {
        if (node == null) {
            return null;
        }
        if (value < node.value) {
            node.left = delete(node.left, value);
        } else if (value > node.value) {
            node.right = delete(node.right, value);
        } else {
            if (node.left == null) {
                return node.right;   //只有右孩子(或叶子)
            }
            if (node.right == null) {
                return node.left;    //只有左孩子
            }
            TreeNode successor = minNode(node.right);
            int oldValue = node.value;
            node.value = successor.value;
            actions.add("后继 " + successor.value + " 替换 " + oldValue);
            node.right = delete(node.right, successor.value);
        }
        return rebalance(node);      //删除后每一层都可能要转
    }

    private TreeNode minNode(TreeNode node) {
        while (node.left != null) {
            node = node.left;
        }
        return node;
    }

    public String inOrder() {
        StringBuilder sb = new StringBuilder();
        inOrder(root, sb);
        return sb.toString();
    }

    private void inOrder(TreeNode node, StringBuilder sb) {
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

    //同时检查BST有序、BF合法、height记录正确
    public boolean isAVL() {
        return check(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private boolean check(TreeNode node, long min, long max) {
        if (node == null) {
            return true;
        }
        if (node.value <= min || node.value >= max) {
            return false;
        }
        if (Math.abs(balanceFactor(node)) > 1) {
            return false;
        }
        if (node.height != 1 + Math.max(height(node.left), height(node.right))) {
            return false;
        }
        return check(node.left, min, node.value) && check(node.right, node.value, max);
    }

    public String takeActions() {
        String result = String.join("，", actions);
        actions.clear();
        return result;
    }

    private static void printState(String tag, AVLTree tree) {
        String acts = tree.takeActions();
        System.out.println(tag + " 中序=[" + tree.inOrder() + "] 根=" + tree.rootValue()
                + " 高度=" + tree.height() + " 平衡=" + tree.isAVL()
                + " 动作=[" + (acts.isEmpty() ? "无" : acts) + "]");
    }

    public static void main(String[] args) {
        System.out.println("== ① LL + RR + RL：依次插入 30,20,10,50,60,40 ==");
        AVLTree tree = new AVLTree();
        for (int v : new int[]{30, 20, 10, 50, 60, 40}) {
            tree.insert(v);
            printState("插入 " + v, tree);
        }

        System.out.println();
        System.out.println("== ② LR：依次插入 30,10,20 ==");
        AVLTree lr = new AVLTree();
        for (int v : new int[]{30, 10, 20}) {
            lr.insert(v);
            printState("插入 " + v, lr);
        }

        System.out.println();
        System.out.println("== ③ RL：依次插入 10,30,20 ==");
        AVLTree rl = new AVLTree();
        for (int v : new int[]{10, 30, 20}) {
            rl.insert(v);
            printState("插入 " + v, rl);
        }

        System.out.println();
        System.out.println("== ④ 删除双孩子节点：建树 30,10,20,70,50,40,60，删除 30 ==");
        AVLTree del = new AVLTree();
        for (int v : new int[]{30, 10, 20, 70, 50, 40, 60}) {
            del.insert(v);
        }
        del.takeActions();               //清掉建树时的动作，只看删除
        printState("删除前", del);
        del.delete(30);
        printState("删除 30", del);
    }
}
```

写个类测试一下看看：

> == ① LL + RR + RL：依次插入 30,20,10,50,60,40 ==
> 插入 30 中序=[30] 根=30 高度=1 平衡=true 动作=[无]
> 插入 20 中序=[20 30] 根=30 高度=2 平衡=true 动作=[无]
> 插入 10 中序=[10 20 30] 根=20 高度=2 平衡=true 动作=[右旋 30]
> 插入 50 中序=[10 20 30 50] 根=20 高度=3 平衡=true 动作=[无]
> 插入 60 中序=[10 20 30 50 60] 根=20 高度=3 平衡=true 动作=[左旋 30]
> 插入 40 中序=[10 20 30 40 50 60] 根=30 高度=3 平衡=true 动作=[右旋 50，左旋 20]
>
> == ② LR：依次插入 30,10,20 ==
> 插入 30 中序=[30] 根=30 高度=1 平衡=true 动作=[无]
> 插入 10 中序=[10 30] 根=30 高度=2 平衡=true 动作=[无]
> 插入 20 中序=[10 20 30] 根=20 高度=2 平衡=true 动作=[左旋 10，右旋 30]
>
> == ③ RL：依次插入 10,30,20 ==
> 插入 10 中序=[10] 根=10 高度=1 平衡=true 动作=[无]
> 插入 30 中序=[10 30] 根=10 高度=2 平衡=true 动作=[无]
> 插入 20 中序=[10 20 30] 根=20 高度=2 平衡=true 动作=[右旋 30，左旋 10]
>
> == ④ 删除双孩子节点：建树 30,10,20,70,50,40,60，删除 30 ==
> 删除前 中序=[10 20 30 40 50 60 70] 根=30 高度=4 平衡=true 动作=[无]
> 删除 30 中序=[10 20 40 50 60 70] 根=40 高度=3 平衡=true 动作=[后继 40 替换 30，右旋 70，左旋 50]

输出里每次插入都打印了中序、根、高度和平衡检查。LL那组10一进来就右旋30，根从30变20；RR那组60一进来就左旋30，50上位；再插40又触发一次RL，根变成30。

LR/RL两组都是两次旋转后20当根；删除30时后继40上位，回溯到50先右旋70再左旋50，60顶上来。中序始终有序，平衡检查始终true，说明树既满足BST又满足AVL。

### 结语

到这里，AVL树就讲完了。我们捋了平衡因子、四种失衡的H/H+1/H+2推导、插入的回溯、删除的多重旋转，还有最少节点与O(logn)的来历。

AVL 还有几处没展开：删除时用前驱还是后继、重复值怎么计数、批量建树怎么做到 O(n)。这些等你真在项目里用上，再回头翻也不迟。
