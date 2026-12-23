# 数据结构与算法—二叉树层序遍历(分层、之字形、右视图)

同样是遍历一棵树，前中后序像一把钻头，认准一条路往树底扎；层序像往水里丢一颗石子，波纹一圈一圈往外荡。**一个往下钻，一个往外扩，DFS 和 BFS 的分水岭就在这儿**。

钻头那套大家写得熟，可面试官换个问法——"把每一层打印出来""从右边看这棵树是什么样"——不少人当场就卡住，是不是有点熟悉？

今天把普通层序、分层版、之字形、右视图一网打尽，最后再和 DFS 正面比一比。看完这篇，面试再让你"一层一层来"，你能稳稳写出来。

### 层序遍历，为啥非得用队列？

层序遍历，听名字就知道是**按层**遍历：先第0层，也就是根节点，再第1层，一层扫完再下一层。同一层里，从左到右。

> 层序遍历：从根节点开始，自上而下、自左向右，依次访问每一层的节点。

简单的说，就是军训点名：教官从第一排开始，一排一排点，谁也别想插队。队列正好是这个脾气：**先进先出，先来先服务**。**层序遍历就是 BFS 在二叉树上的样子**，队列就是它的发动机。

用栈行不行？栈是后进先出，刚把 2、3 压进去，转头 3 就先出来了，一路往右子树钻，这不又变成 DFS 了嘛。

1..7 的满二叉树，层序结果如下：
![图1 1..7 的满二叉树与层序结果](images/fig1.png)

对着图看：第0层只有 1；第1层是 2、3；第2层是 4、5、6、7。**每一层单独装一个 List，合起来就是 [[1], [2, 3], [4, 5, 6, 7]]**。

为什么队列能保证这个顺序？核心就一句话：**当前层还没处理完，下一层只能在队尾排队**。处理 2 时把它俩孩子 4、5 塞到队尾，前面还站着 3，所以 3 一定先于 4、5 出队。兄弟永远排在孩子前面，层序自然就出来了。

队列拍拍胸脯：“我只认先来后到，后来的，请到队尾。”也正因为如此，入队时**必须先左后右**；顺序一反，同一层就变成从右往左了。

### 队列是怎么一层层推的？

光看结果不过瘾，我们把 queue 扒开看。整个过程就三个关键状态：
![图2 队列推进的三个关键状态](images/fig2.png)

(1) 根节点 1 入队，此时 `queue = [1]`；
(2) 1 出队，访问它，再把左孩子 2、右孩子 3 依次入队，`queue = [2, 3]`；
(3) 2 出队，4、5 入队，queue 变成 `[3, 4, 5]`；接着 3 出队，6、7 入队，`queue = [4, 5, 6, 7]`。

这时候第1层刚好处理完，队列里整整齐齐全是第2层。**入队顺序是先左后右，出队顺序才是从左到右**，这两步顺序一反，结果就乱套了。

核心循环代码为：

```java
Queue<TreeNode> queue = new ArrayDeque<>();
queue.add(root);
while (!queue.isEmpty()) {
    TreeNode node = queue.poll();   //队头出队
    System.out.print(node.val + " ");
    if (node.left != null) {
        queue.add(node.left);       //左孩子排到队尾
    }
    if (node.right != null) {
        queue.add(node.right);      //右孩子再排到队尾
    }
}
```

这段能打出 `1 2 3 4 5 6 7`，但它把所有节点揉成了一条线。面试要的是分层，怎么办？

### 分层版：先把 size 按住

分层的关键，是**在每一层开始前，先数清楚这一层有多少个节点**。这个数就是 `size = queue.size()`，然后只循环 size 次。

那直接写 `for (int i = 0; i < queue.size(); i++)` 行不行？当然不可以。循环里孩子还在不断入队，`queue.size()` 会越变越大，第1层没处理完，第2层就被你顺手吃了(面试官就爱在这儿挖坑)。

正确姿势如图：
![图3 分层版固定 size](images/fig3.png)

第0层开始时 `size = 1`，只处理 1；第1层开始时 `size = 2`，只处理 2、3；第2层开始时 `size = 4`，只处理 4、5、6、7。**size 一旦记下就不再变，后来入队的孩子再热闹，也不归这一轮管**。

具体代码为：

```java
public static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) {
        return result;
    }
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.add(root);
    while (!queue.isEmpty()) {
        int size = queue.size();          //先记下这一层有多少个
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {  //只处理这一层的 size 个
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) {
                queue.add(node.left);
            }
            if (node.right != null) {
                queue.add(node.right);
            }
        }
        result.add(level);
    }
    return result;
}
```

空树直接返回空 List，别让 `queue.add(null)` 进去，后面 poll 出来就是一个空指针异常。

每个节点只入队、出队各一次，所以时间是 **O(n)**；队列里最多压着相邻两层，峰值不超过两层之和，量级还是 **O(最宽一层)**。满二叉树的最后一层有 n/2 个节点，**别以为一层一层走就一定省空间**。

### 之字形：一头进还是两头进？

之字形(锯齿形)是层序的高频变种：第0层从左往右，第1层从右往左，第2层再从左往右，**就像**一条蛇来回摆。

> 第一行从左到右打印，第二层从右到左，第三层再从左到右，其他行以此类推。

最省事的做法，是**偶数层尾插，奇数层头插**。普通 List 只有尾插，头插得搬家；换成双端队列 `Deque`，两头都能进，O(1) 搞定。实现上直接用 `ArrayDeque` 就行，它一样支持 `addFirst`、`addLast`，常数还小。

头插、尾插到底往哪边塞，看图最清楚：
![图4 之字形双端队列头插尾插](images/fig4.png)

以 1..7 为例：第0层 `[1]`；第1层依次读到 2、3，都用 `addFirst`，先变 `[2]` 再变 `[3, 2]`；第2层依次读到 4、5、6、7，都用 `addLast`，得到 `[4, 5, 6, 7]`。

具体代码为：

```java
public static List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) {
        return result;
    }
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.add(root);
    boolean leftToRight = true;           //第0层从左往右
    while (!queue.isEmpty()) {
        int size = queue.size();
        Deque<Integer> level = new ArrayDeque<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (leftToRight) {
                level.addLast(node.val);  //正序：尾插
            } else {
                level.addFirst(node.val); //逆序：头插
            }
            if (node.left != null) {
                queue.add(node.left);
            }
            if (node.right != null) {
                queue.add(node.right);
            }
        }
        result.add(new ArrayList<>(level));
        leftToRight = !leftToRight;       //下一层换个方向
    }
    return result;
}
```

这里**根算第0层**，所以偶数层正序、奇数层逆序。要是你把根当成第1层，奇偶就全反了(写之前先跟自己统一口径)。

不想用双端队列也行：每层先按正序收，遇到奇数层再 `Collections.reverse(level)` 翻一下。多扫一遍，还是 O(n)，代码更好懂；双端队列则是边走边插，少一次翻转。

### 右视图、每层最大值、宽度和深度

层序的变种，十有八九都藏在"每层"这两个字里。

**右视图**：从右边看树，每层只能看到最右边那个节点。注意，它**不是一路往右子树走**，而是每层的最后一个节点。右子树不够高时，左子树的节点也能露脸。比如 3 只有左孩子 6、没有右孩子，这一层最右边就轮到 6，右视图可不会等你把右子树长出来。

**每层最大值**：处理每层时顺手维护一个 max，扫完就是这一层的最大值。max 的初值别图省事写 0，节点值可能是负数，拿 `Integer.MIN_VALUE` 起步更稳。

两个应用一起看：
![图5 右视图与每层最大值](images/fig5.png)

这棵 1..7 的树，右视图是 `[1, 3, 7]`，每层最大值也是 `[1, 3, 7]`，纯属巧合，换棵树就未必一样。

**最大宽度**：所有层里节点数最多的那一层，这棵树是 4。**树的深度**：一共几层就是几，这棵树是 3。层序天然按层走，数层数、数宽度都是顺手的事。

这里**需要注意**：有些题说的"最大宽度"是按完全二叉树下标算的，中间的空位也占宽度(力扣 662 就是这种)。我们这里说的是**实打实的节点个数**，两者不是一回事。

层序还有个实用场景：**二叉树的序列化**。按层把节点写进数组，空位用 null 占住，反序列化时再按层接回去，存文件、走网络都方便。

### DFS 也能分层，为啥还学 BFS？

看到这里你可能会问：DFS 带个深度参数，不也能把节点塞进对应的层吗？能，当然能。

给 DFS 加一个 `depth`，第一次到某一层就新建 List，然后按下标塞进去：

```java
private static void dfs(TreeNode node, int depth, List<List<Integer>> result) {
    if (node == null) {
        return;
    }
    if (depth == result.size()) {
        result.add(new ArrayList<>());   //第一次来到这一层
    }
    result.get(depth).add(node.val);
    dfs(node.left, depth + 1, result);
    dfs(node.right, depth + 1, result);
}
```

调用时从 `dfs(root, 0, result)` 开始，depth 从 0 起，正好和层号对上。

两种走法的顺序对比：
![图6 DFS 与 BFS 遍历顺序对比](images/fig6.png)

同样是 1..7 的树，DFS 前序是 `1 2 4 5 3 6 7`，BFS 层序是 `1 2 3 4 5 6 7`。**DFS 的层是靠自己带的 depth 记出来的，BFS 的层是队列白送的**。

如果只是要一份层序结果，DFS 完全能交差；但要在**每一层内部**做文章，比如层内求和、找右视图、判断是否对称，BFS 处理完一层就能收工，思路更顺。

那 BFS 是不是全面胜出？也不是。两者时间都是 O(n)，差别在空间：BFS 的队列峰值是相邻两层之和，量级是 O(最宽一层)；DFS 的递归栈最多装一条路径，是 O(树高)。**树很宽时 BFS 更吃内存，树很歪时 DFS 更吃栈**，面试被问"哪个省空间"，要看你面对的是哪种树。

### 完整代码与运行结果

把三个方法拼在一起，完整代码，需要的自取：

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;
import java.util.Queue;

/**
 * @author bigsai
 */
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class LevelOrderDemo {

    public static List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.add(root);
        while (!queue.isEmpty()) {
            int size = queue.size();          //先记下这一层有多少个
            List<Integer> level = new ArrayList<>();
            for (int i = 0; i < size; i++) {  //只处理这一层的 size 个
                TreeNode node = queue.poll();
                level.add(node.val);
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
            result.add(level);
        }
        return result;
    }

    public static List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.add(root);
        boolean leftToRight = true;           //第0层从左往右
        while (!queue.isEmpty()) {
            int size = queue.size();
            Deque<Integer> level = new ArrayDeque<>();
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (leftToRight) {
                    level.addLast(node.val);  //正序：尾插
                } else {
                    level.addFirst(node.val); //逆序：头插
                }
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
            result.add(new ArrayList<>(level));
            leftToRight = !leftToRight;       //下一层换个方向
        }
        return result;
    }

    public static List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.add(root);
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (i == size - 1) {
                    result.add(node.val);     //这一层的最后一个
                }
                if (node.left != null) {
                    queue.add(node.left);
                }
                if (node.right != null) {
                    queue.add(node.right);
                }
            }
        }
        return result;
    }

    private static TreeNode buildSampleTree() {
        TreeNode n1 = new TreeNode(1);
        TreeNode n2 = new TreeNode(2);
        TreeNode n3 = new TreeNode(3);
        TreeNode n4 = new TreeNode(4);
        TreeNode n5 = new TreeNode(5);
        TreeNode n6 = new TreeNode(6);
        TreeNode n7 = new TreeNode(7);
        n1.left = n2;
        n1.right = n3;
        n2.left = n4;
        n2.right = n5;
        n3.left = n6;
        n3.right = n7;
        return n1;
    }

    public static void main(String[] args) {
        TreeNode root = buildSampleTree();
        System.out.println("层序遍历: " + levelOrder(root));
        System.out.println("之字形: " + zigzagLevelOrder(root));
        System.out.println("右视图: " + rightSideView(root));
    }
}
```

写个类测试一下看看：

> 层序遍历: [[1], [2, 3], [4, 5, 6, 7]]
> 之字形: [[1], [3, 2], [4, 5, 6, 7]]
> 右视图: [1, 3, 7]

结果和图上一致：之字形第1层是 `[3, 2]`，右视图每层取最右，得到 `1、3、7`。

### 结语

到这里，二叉树的层序遍历就讲完了。我们从"前中后序一路往下钻"出发，用队列把节点按层排好，学会了固定 size 的分层写法、双端队列头插尾插的之字形，还顺手拿下了右视图、每层最大值、宽度和深度。面试手写时，先把分层版写稳，再改之字形，别一上来就双端队列。

三个方法加起来不到八十行，真正难的只有一个 `size`：多记一次，分层就散了；少记一次，循环停不下来。代码短，心思得细。
