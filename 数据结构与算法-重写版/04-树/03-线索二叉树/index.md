# 数据结构与算法—线索二叉树(中序线索化、不用栈的遍历)

线索二叉树，说白了就是**让空指针转岗**：左指针空着，就去当前驱；右指针空着，就去当后继。名字听着像另一个物种，拆开只有这一句话。

这事的痛点特别朴素——**二叉树里一大半指针都是 null，中序遍历却还要另外借一个栈**。也难怪面试官爱在这儿加码：

面试官：写个中序遍历。你：递归，三行。面试官：不用递归呢？你：用栈，也还行。面试官：那既不用递归、也不用栈呢？(空气突然安静)

很多人对它的印象就停在"听过名字"，知道它跟遍历有关，真让写就懵了。看完这一篇，你不光能搞懂线索是什么，还能手写中序线索化和不用栈的遍历，下次再被问到，稳稳接住。

### 先算一笔空指针的账

n 个节点的二叉树，每个节点两个指针域，总共 2n 个。除了根节点，每个节点都被父节点的一条边指着，所以真正用掉的只有 n-1 个。

剩下的 2n-(n-1)，化简就是 n+1 个，全是 null。

拿下面这棵 5 个节点的树算：10 个指针域，连孩子只用掉 4 条，剩下 6 个空着，正好 n+1=6：

![图1 5 节点二叉树与 6 个空指针](images/fig1.png)

对着图数：①到⑥就是那 6 个空指针。叶子 1 和 3 各空两个，4 和 5 各空一个右指针，只有 2 把两个指针都用上了。

一半以上的指针在睡大觉，null 们也很委屈："我占着编制，却没活干。"

### 中序序列里的"邻居"，正好塞进去

要塞空位，得先知道塞什么。线索化填的是**前驱**和**后继**，这两个词是某种遍历次序里的相邻节点；中序线索只是选了中序这一种。

这棵树的中序是 1 2 3 4 5。对 3 来说，前驱是 2，后继是 4；首节点 1 没有前驱，尾节点 5 没有后继：

![图2 中序序列与前驱后继](images/fig2.png)

把中序序列想象成一队人：每个人左手搭着前一个，右手搭着后一个。**原来空着的指针，正好腾出来干这件事**——左空就指前驱，右空就指后继。

这样指向前驱、后继的指针，就叫**线索**。

### 先看成品：线索化之后长什么样

先不急着写代码，看看改造完的树，心里有个谱：

![图3 中序线索化后的树](images/fig3.png)

黑实线还是孩子；红虚线是左线索，指向前驱；蓝虚线是右线索，指向后继。3 的左右都空，就左手牵 2、右手牵 4；4 的右边空，右手直接牵住 5。

那 2 的前驱是 1、后继是 3，怎么一条线索都没有？其实也很容易，**线索只填空位，不抢孩子的位置**。2 的两个指针都被真孩子占着，前驱后继只好"记在脑子里"，留给遍历时现找。

这句话就是线索化的全部纪律，记牢它，后面就不会乱。

### 怎么区分"孩子"和"线索"？

指针还是那个指针，里面存的却可能是两种东西，总得有个记号。所以每个节点加两个标记：

![图4 线索二叉树的节点结构](images/fig4.png)

leftTag=0 表示 left 指向左孩子，=1 表示指向前驱；rightTag 同理。图中节点 4 的 leftTag=0、rightTag=1，右边那条就是线索。

两个 tag 就像给指针挂了张工牌，上面写着它今天演的是"孩子"还是"线索"。

(两个 int 多花 8 字节，C 里用位域压成 2 bit，嵌入式才是真省。)

### 线索化：pre 永远落后一步

线索化就是按中序走一遍，走到哪个节点，就把它空着的指针接上。关键是**用 pre 记住上一个访问的节点**。

对当前节点 node，只做三件事：
(1) **node.left 为空**，让它指向 pre，leftTag 置 1；
(2) **pre 不为空且 pre.right 为空**，让 pre.right 指向 node，rightTag 置 1；
(3) pre = node，然后继续按中序往右走。

拿 node=3、pre=2 这一刻看，3 的左边空着，正好指回前驱 2；建完这条，pre 才追到 3：

![图5 线索化过程中 pre 的移动](images/fig5.png)

上图①里 pre 停在 2、node 走到 3；下图②里 3.left 牵住了 2，pre 也追到了 3。**pre 永远慢一步，正好替 node 记着"上一个是谁"**。

这里**需要注意**：递归只能往真孩子走，不能顺着刚建好的线索钻回去，不然就转圈了。代码里的 `node.leftTag == 0` 就是这道闸门。

具体实现代码为：

```java
private void inorderThread(ThreadedNode node) {
    if (node == null) {
        return;
    }
    if (node.leftTag == 0) {
        inorderThread(node.left);       //只往真孩子走，别顺着线索钻回去
    }
    if (node.left == null) {
        node.left = pre;                //左空指前驱
        node.leftTag = 1;
    }
    if (pre != null && pre.right == null) {
        pre.right = node;               //前驱的右空指后继
        pre.rightTag = 1;
    }
    pre = node;                         //pre 追上来，始终落后一步
    if (node.rightTag == 0) {
        inorderThread(node.right);
    }
}
```

还有个收尾的坑：整棵树最后一个节点，右指针还是 null，但 rightTag 也要置 1，表示"它没有后继"。漏了这一步，"rightTag=0 就一定有右孩子"这个前提就不成立了，遍历到结尾容易踩空。另外，每次线索化前都要把 pre 重置成 null，不然上一棵树留下的尾巴会把新树串成一团。

### 不用栈的遍历：找后继只有两条规则

线索建好，遍历就变成"报到、找下一个、再报到"。这就像接力赛，每一棒交接时都有人直接告诉你下一棒是谁，不用回头翻名单。先一路向左走到 leftTag=1 的节点，那就是中序第一个(本例是 1)。之后每访问完一个节点，按两条规则找后继：

(1) **rightTag=1**：右指针就是线索，node=node.right，一步到位；
(2) **rightTag=0**：右指针是真孩子，先进右子树，再一路向左，走到 leftTag=1 为止。

![图6 沿线索找后继的两条规则](images/fig6.png)

对着图走一遍：1 沿右线索到 2；2 的 rightTag=0，进右孩子 4 再向左落到 3；3 沿右线索到 4；4 沿右线索到 5；5 的右线索是 null，结束。

**全程没有递归，也没有栈，额外空间只有几个指针**。时间是 O(n)：每个节点访问一次，每条线索最多走一次。

### 前序、后序能照抄吗？

中序能这么玩，是因为在"左-根-右"里，一个节点的后继要么在右子树最左，要么就是右线索，两条规则刚好覆盖。

前序也还行：有左孩子就去左孩子，没有左孩子就去右孩子，两个都没有才走右线索，同样 O(1) 空间。

**后序就不行了。** 后序是"左-右-根"，一个节点的后继经常是它的父节点；可它既没有指回父亲的指针，右指针又常被孩子占着。比如 2 的右指针指着孩子 4，后序里它的后继却是父节点 5，这个位置根本腾不出来。所以后序线索遍历还得靠栈，或者给节点加一个 parent 指针，这也是书上总把它一笔带过的原因。

### 这东西用在哪？

线索最划算的场景是**建好之后反复中序遍历**：一次线索化 O(n) 时间(递归栈 O(h))，之后每次遍历 O(n) 时间、O(1) 空间，还省掉了递归的函数调用开销。内存只有几 KB 的单片机、需要反复按中序扫描的静态数据，都很吃这一套。

你可能会问：这么省空间的结构，怎么没见谁天天用？其实也很容易，线索是"建好就定死"的，一旦插入删除，前驱后继全变了，得一条条接回去。**它是为读准备的，不是为改准备的**。

但**线索化不是白送的**。每个节点多两个标记，维护线索的代码比普通二叉树麻烦得多，所以它适合"读多写少"。

如果你只是想要 O(1) 空间、又不想永久改树，**Morris 遍历**就是另一条路：它靠临时改指针、遍历完再复原。线索二叉树是把那份"临时"变成了"永久"，各有各的取舍。

### 完整代码与运行结果

把节点、建树、线索化、遍历拼在一起，完整代码，需要的自取：

```java
/**
 * @author bigsai
 */
class ThreadedNode {
    int data;
    ThreadedNode left;
    ThreadedNode right;
    int leftTag;    //0=左孩子，1=前驱线索
    int rightTag;   //0=右孩子，1=后继线索

    ThreadedNode(int data) {
        this.data = data;
    }
}

public class ThreadedBinaryTree {
    private ThreadedNode root;
    private ThreadedNode pre;   //线索化时，pre 永远落后 node 一步

    public ThreadedNode buildDemoTree() {
        ThreadedNode n5 = new ThreadedNode(5);
        ThreadedNode n2 = new ThreadedNode(2);
        ThreadedNode n1 = new ThreadedNode(1);
        ThreadedNode n4 = new ThreadedNode(4);
        ThreadedNode n3 = new ThreadedNode(3);
        n5.left = n2;
        n2.left = n1;
        n2.right = n4;
        n4.left = n3;
        root = n5;
        return root;
    }

    public void inorderThread() {
        pre = null;
        inorderThread(root);
        if (pre != null) {
            pre.rightTag = 1;   //最后一个节点没有后继，右指针也收成线索
        }
    }

    private void inorderThread(ThreadedNode node) {
        if (node == null) {
            return;
        }
        if (node.leftTag == 0) {
            inorderThread(node.left);       //只往真孩子走，别顺着线索钻回去
        }
        if (node.left == null) {
            node.left = pre;                //左空指前驱
            node.leftTag = 1;
        }
        if (pre != null && pre.right == null) {
            pre.right = node;               //前驱的右空指后继
            pre.rightTag = 1;
        }
        pre = node;                         //pre 追上来，始终落后一步
        if (node.rightTag == 0) {
            inorderThread(node.right);
        }
    }

    public String inorderTraverseByThread() {
        StringBuilder sb = new StringBuilder();
        ThreadedNode node = root;
        if (node == null) {
            return "";
        }
        while (node.leftTag == 0) {
            node = node.left;               //一路向左，就是中序第一个
        }
        while (node != null) {
            sb.append(node.data).append(' ');
            if (node.rightTag == 1) {
                node = node.right;          //规则一：右指针是线索，直接到后继
            } else {
                node = node.right;          //规则二：先到右孩子
                while (node != null && node.leftTag == 0) {
                    node = node.left;       //再一路向左，找右子树最左
                }
            }
        }
        return sb.toString().trim();
    }

    public static void main(String[] args) {
        ThreadedBinaryTree tree = new ThreadedBinaryTree();
        tree.buildDemoTree();
        tree.inorderThread();
        System.out.println("中序线索遍历: " + tree.inorderTraverseByThread());
        ThreadedNode n4 = tree.root.left.right;
        System.out.println("节点4 前驱=" + n4.left.data + " 后继=" + n4.right.data);
        System.out.println("节点5 rightTag=" + tree.root.rightTag + "，右指针=" + tree.root.right);
    }
}
```

写个类测试一下看看：

> 中序线索遍历: 1 2 3 4 5
> 节点4 前驱=3 后继=5
> 节点5 rightTag=1，右指针=null

输出对得上：中序是 1 2 3 4 5；节点 4 的**左指针仍是孩子 3**(leftTag=0)，**右指针才是线索**，直接指向后继 5；前驱 3 则是通过左子树找到的，不是线索。节点 5 是最后一个，右指针是 null，标记也是 1。

### 结语

到这里，线索二叉树就讲完了。我们从"n+1 个空指针"这笔账出发，搞懂了线索是拿空指针记前驱后继，节点靠两个 tag 区分孩子和线索，走了一遍 pre 落后一步的线索化，最后用两条规则实现了不用栈的中序遍历。

不过前面也说了，它是为读准备的，不是为改准备的。那如果这棵树天天插入、删除，你还愿意为省一个栈，去维护这一树线索吗？想清楚这个问题，什么时候该用它，心里就有数了。
