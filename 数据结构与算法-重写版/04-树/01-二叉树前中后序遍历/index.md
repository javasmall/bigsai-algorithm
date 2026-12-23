# 数据结构与算法—二叉树前中后序遍历(递归、非递归、Morris)

假如面试官此刻把纸推过来，只写一行字："别用递归，拿栈写个后序遍历。"递归三行谁都会，可换成栈，有人停在前序，有人卡在中序，能一路写到后序的，已经能让面试官抬一下眼皮。

**后序非递归是这条路上最容易翻车的一关**：访问完右子树还得回到根，光靠一个栈，分不清"我是从左边回来的，还是从右边回来的"。

这一篇把前中后序的递归、非递归和由前序+中序建树一次捋完，最后再送一个加分项 Morris 遍历。看完你不光能默写，还能说清每一步为什么这么压栈。

### 先看一棵树，三种顺序差在哪

先请出今天的主角，一棵按层序编号 1 到 7 的满二叉树：

![图1 样例二叉树](images/fig1.png)

根是 1，左孩子 2、右孩子 3，再往下一层是 4、5、6、7。**后面所有图、所有代码，用的都是这棵树**。

三种遍历的名字，说的其实是"根"在什么时候被访问：
- **前序**：根 → 左子树 → 右子树，先访问根；
- **中序**：左子树 → 根 → 右子树，根夹在中间；
- **后序**：左子树 → 右子树 → 根，根留到最后。

可以把每个节点想象成一个房间：前序是"进门先拍照，再逛左屋右屋"；中序是"先逛左屋，回来拍一张，再去右屋"；后序是"左右屋都逛完，出门前再拍一张"。**照片还是那些照片，只是按下快门的时机不同**。

前序的访问路线和次序如图：

![图2 前序访问路径](images/fig2.png)

从 1 出发先拍照，再一头扎进左子树：2、4；4 没孩子了，退回 2 再去 5；左子树逛完退回 1，这才轮到右子树 3、6、7。**前序结果是 1 2 4 5 3 6 7**。

中序则是一路向左钻到底，再回头：

![图3 中序访问路径](images/fig3.png)

先钻到最左的 4，拍一张；退回 2，拍一张；再去 5；然后回到 1 拍，接着右子树 6、3、7。**中序结果是 4 2 5 1 6 3 7**，根 1 正好把左右子树分在两边。

后序最沉得住气，根永远最后出场：

![图4 后序访问路径](images/fig4.png)

4、5 逛完才轮到 2，6、7 逛完才轮到 3，最后才是 1。**后序结果是 4 5 2 6 7 3 1**。根 1 等得最久，它委屈地说：我明明是老大，凭啥最后才出场？

### 递归版：三行代码，只差一句

三种递归的骨架一模一样，差别只在"访问根"这一句放在哪：

```java
if (root == null) return;   //三种遍历共用的出口，千万别漏

//前序：先访问，再递归左右
res.add(root.val);
preorderRecursive(root.left, res);
preorderRecursive(root.right, res);

//中序：左递归回来再访问
inorderRecursive(root.left, res);
res.add(root.val);
inorderRecursive(root.right, res);

//后序：左右都回来，最后访问
postorderRecursive(root.left, res);
postorderRecursive(root.right, res);
res.add(root.val);
```

你可能会问：就这么挪一行，至于吗？其实很容易想明白，**递归的顺序就是访问的顺序**，你把访问根的那一句放在最前、中间、最后，得到的就是前序、中序、后序。递归出口都是 `root == null`，千万别漏，漏了就是栈溢出给你脸色看。

不过递归写得再顺手，面试官一句"不准用递归"，就得换条路。

### 非递归前序：先压右，再压左

递归底层本来就是借系统栈干活，现在不过是我们自己拿一个 `Stack` 出来，把"回来"这件事管起来。

前序最简单：弹出一个就访问，然后把它的孩子压进去。**注意顺序，先压右孩子，再压左孩子**，因为栈是后进先出，左孩子后压，下一轮就先出来(典型的后来居上)。

具体流程：
(1) 根节点入栈；
(2) 弹出栈顶，访问它；
(3) **右孩子不为空就压右，左孩子不为空再压左**；
(4) 栈空则结束，否则回到(2)。

对着图看三步栈状态：

![图5 非递归前序的栈状态](images/fig5.png)

第一步栈里只有 1；第二步弹出 1 访问，压入 3、2，栈顶变成 2；第三步弹出 2 访问，压入 5、4。**每次都是右边的先垫底，左边的先出头**，所以出栈顺序恰好是 1 2 4 5 3 6 7。

代码短得不像话：

```java
public static List<Integer> preorderStack(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        res.add(node.val);                    //弹出即访问
        if (node.right != null) stack.push(node.right);   //先压右
        if (node.left != null) stack.push(node.left);     //再压左，它先出来
    }
    return res;
}
```

那先压左再压右行不行？行是行，那出来就是"根右左"，正好是后序反转法的前身，后面马上用到。

### 非递归中序：一路向左压到底

中序不能弹出就访问，因为根得等左子树逛完。那弹出就访问行不行？不行，那样根就跑到左子树前面去了。

办法是**先把左孩子一路压到底，弹出来访问，再转向右子树**：

```java
while (!stack.isEmpty() || cur != null) {
    while (cur != null) {
        stack.push(cur);      //路过先记下，不访问
        cur = cur.left;       //一路向左
    }
    cur = stack.pop();
    res.add(cur.val);         //左边到底了，访问
    cur = cur.right;          //再去右子树
}
```

![图6 非递归中序：一路向左压栈](images/fig6.png)

以图6为例，从 1 开始把 1、2、4 依次压栈，4 的左孩子为空，弹出 4 访问；4 没有右孩子，接着弹出 2 访问，再转向 2 的右孩子 5……**压栈是"根、左"，出栈就成了"左、根"**，中序自然就出来了。

这里**需要注意**：外层循环的条件是"栈不空**或者** `cur` 不空"，两个都不能少。栈空了但 `cur` 还有右子树，得继续；`cur` 空了但栈里还有祖先没访问，也得继续。

### 非递归后序：pre 指针是那把钥匙

后序是三道坎里最高的一道。前序和中序，节点弹出后就不用再管了；后序不行，**弹出根的时候，得先确认右子树到底逛完没有**。

弹都弹出来了，还能不知道右边逛没逛？问题就在这，第一次弹出 2 时，可能刚从左边回来，右边还挂着一棵 5；也可能右边早就逛完，这次是真的要走了。**光看栈，这两种情况长得一模一样**。

所以需要一个见证人：`pre` 指针，记录**上一次真正访问过的节点**。它就像夹在书里的书签，告诉你上次读到哪一页。弹出节点时看一眼：
- 右孩子为空，或者**右孩子正好是 `pre`**，说明右边逛完了，访问自己，`pre` 指向自己；
- 否则说明右边还没逛，把自己**重新压回栈里**，先转向右孩子。

回炉重造的前后对比：

![图7 非递归后序：pre 指针的前后对比](images/fig7.png)

上图上半部分，第一次弹出 2 时 `pre` 还是 4，右孩子 5 不等于 `pre`，说明 5 还没逛，2 乖乖回炉；下半部分，5 访问完 `pre` 变成 5，2 再次弹出时右孩子正好等于 `pre`，这才访问 2。**同一个 2，两次弹出的命运完全不同，区别全在 `pre`**。

代码：

```java
public static List<Integer> postorderStack(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Stack<TreeNode> stack = new Stack<>();
    TreeNode temp = root;    //枚举的临时节点
    TreeNode pre = null;     //上一次访问的节点
    while (!stack.isEmpty() || temp != null) {
        while (temp != null) {
            stack.push(temp);
            temp = temp.left;                  //一路向左
        }
        temp = stack.pop();
        if (temp.right == pre || temp.right == null) {
            res.add(temp.val);                 //右边逛完了，访问
            pre = temp;                        //记下这次访问
            temp = null;                       //逼自己回栈里取下一个
        } else {
            stack.push(temp);                  //右边没逛，回炉重造
            temp = temp.right;
        }
    }
    return res;
}
```

还有个**骚操作**：后序是"左右中"，整个反过来就是"中右左"，而"中右左"不就是把前序的"根左右"改成先右后左嘛！所以照前序的写法先压左再压右，得到"中右左"，最后把结果翻转一下，就是后序。

```java
public static List<Integer> postorderReverse(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        res.add(node.val);
        if (node.left != null) stack.push(node.left);    //先压左
        if (node.right != null) stack.push(node.right);  //再压右，右先出
    }
    Collections.reverse(res);   //中右左 -> 左右中
    return res;
}
```

是不是觉得非常巧妙？不过面试时我更推荐写 `pre` 指针那版，**反转法虽然短，但它是"绕"出来的，面试官追问一句"能不能不翻转"，还是得回到 `pre`**。

### 由前序+中序构造二叉树

面试里还常给两个序列让你把树还原出来。前序+中序、后序+中序都能唯一确定一棵树，**前提是节点值不重复**，而且**两个序列里必须有一个是中序**，否则分不清左右子树。

思路就三步：
(1) 前序的第一个元素就是根；
(2) 在中序里找到这个根，它左边是左子树，右边是右子树；
(3) 知道左子树有几个节点，就能把前序也切成两段，递归下去。

以我们的树为例，前序 `[1,2,4,5,3,6,7]`，中序 `[4,2,5,1,6,3,7]`。根是 1，在中序里下标为 3，所以左子树 3 个节点(4、2、5)，右子树 3 个节点(6、3、7)；前序里 1 后面的 3 个 `2,4,5` 归左边，剩下 `3,6,7` 归右边，继续递归。

每次都要在中序里找根，线性找太慢，用 `HashMap` 把"值 → 下标"存起来，找根就是 O(1)：

```java
public static TreeNode buildTree(int[] preorder, int[] inorder) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < inorder.length; i++) {
        map.put(inorder[i], i);    //值 -> 中序下标
    }
    return build(preorder, 0, preorder.length - 1, map, 0, inorder.length - 1);
}

private static TreeNode build(int[] preorder, int preStart, int preEnd,
                              Map<Integer, Integer> map, int inStart, int inEnd) {
    if (preStart > preEnd || inStart > inEnd) {
        return null;
    }
    TreeNode node = new TreeNode(preorder[preStart]);
    int rootIndex = map.get(preorder[preStart]);
    int leftLen = rootIndex - inStart;    //左子树节点个数
    node.left = build(preorder, preStart + 1, preStart + leftLen, map, inStart, rootIndex - 1);
    node.right = build(preorder, preStart + leftLen + 1, preEnd, map, rootIndex + 1, inEnd);
    return node;
}
```

**边界是这题最容易错的地方**：左子树的区间是 `[preStart+1, preStart+leftLen]`，右子树从 `preStart+leftLen+1` 开始，差一个下标就会把根重复建进去，或者丢掉一个节点。写完一定拿 7 个节点的树手推一遍。

### Morris 遍历：把叶子空指针借来用用

前面所有非递归写法都要一个栈，空间 O(h)。有没有可能**连栈都不要，空间 O(1)**？有，Morris 遍历。

它的核心洞察是：**叶子节点有大量空着的右指针，白白浪费了；不如临时借来，指向"逛完这棵子树后该回哪儿"**。这就好比在陌生城市里问路，你在路口系一根红绳做记号，回来时顺着红绳找到原路，用完再把绳子解掉。

规则只有两条，以中序为例：
- `cur` 没有左孩子：直接访问，`cur = cur.right`；
- `cur` 有左孩子：找到左子树里最右边的节点 `mostRight`。
  - 它的右指针为空：说明第一次来，**把右指针指向 `cur`(建线索)**，`cur = cur.left`；
  - 它的右指针已经指向 `cur`：说明左子树逛完了，**把指针改回 null(拆线索)**，访问 `cur`，`cur = cur.right`。

线索的建立和拆除：

![图8 Morris 遍历：线索的建立与拆除](images/fig8.png)

上图左边，`cur` 在 2，左子树最右节点是 4，4 的右指针空着，于是让 `4.right = 2`，画成红色虚线；然后 `cur` 往左走到 4。4 没有左孩子，访问 4，顺着刚建的线索回到 2。这时候再找 `mostRight`，发现 `4.right` 已经指向 2，说明左子树逛完了，**把线索拆掉，恢复成 null**，再访问 2。

代码：

```java
public static List<Integer> morrisInorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    TreeNode cur = root;
    while (cur != null) {
        if (cur.left == null) {
            res.add(cur.val);      //没有左子树，直接访问
            cur = cur.right;
        } else {
            TreeNode mostRight = cur.left;
            while (mostRight.right != null && mostRight.right != cur) {
                mostRight = mostRight.right;   //找左子树最右节点
            }
            if (mostRight.right == null) {
                mostRight.right = cur;         //建线索，先不访问
                cur = cur.left;
            } else {
                mostRight.right = null;        //拆线索，恢复原样
                res.add(cur.val);              //左子树逛完，访问自己
                cur = cur.right;
            }
        }
    }
    return res;
}
```

这么改来改去，树不就被弄坏了吗？其实不会，**每条线索建一次、拆一次，遍历结束时树和原来一模一样**。每个节点最多被访问两次，时间还是 O(n)，空间只用了 `cur` 和 `mostRight` 两个指针，O(1)。

前序的 Morris 更简单：建线索的时候顺手访问 `cur` 就行。后序稍微绕一点，这里先把中序吃透，日常够用了。

### 完整代码与运行结果

把上面的方法拼成一个类，`main` 里用同一棵树跑一遍：

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Stack;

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

public class TraversalDemo {

    public static void preorderRecursive(TreeNode root, List<Integer> res) {
        if (root == null) {
            return;
        }
        res.add(root.val);                   //根
        preorderRecursive(root.left, res);   //左
        preorderRecursive(root.right, res);  //右
    }

    public static void inorderRecursive(TreeNode root, List<Integer> res) {
        if (root == null) {
            return;
        }
        inorderRecursive(root.left, res);
        res.add(root.val);
        inorderRecursive(root.right, res);
    }

    public static void postorderRecursive(TreeNode root, List<Integer> res) {
        if (root == null) {
            return;
        }
        postorderRecursive(root.left, res);
        postorderRecursive(root.right, res);
        res.add(root.val);
    }

    public static List<Integer> preorderStack(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) {
            return res;
        }
        Stack<TreeNode> stack = new Stack<>();
        stack.push(root);
        while (!stack.isEmpty()) {
            TreeNode node = stack.pop();
            res.add(node.val);                                //弹出即访问
            if (node.right != null) {
                stack.push(node.right);                       //先压右
            }
            if (node.left != null) {
                stack.push(node.left);                        //再压左，它先出来
            }
        }
        return res;
    }

    public static List<Integer> inorderStack(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Stack<TreeNode> stack = new Stack<>();
        TreeNode cur = root;
        while (!stack.isEmpty() || cur != null) {
            while (cur != null) {
                stack.push(cur);       //路过先记下，不访问
                cur = cur.left;        //一路向左
            }
            cur = stack.pop();
            res.add(cur.val);          //左边到底了，访问
            cur = cur.right;           //再去右子树
        }
        return res;
    }

    public static List<Integer> postorderStack(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Stack<TreeNode> stack = new Stack<>();
        TreeNode temp = root;   //枚举的临时节点
        TreeNode pre = null;    //上一次访问的节点
        while (!stack.isEmpty() || temp != null) {
            while (temp != null) {
                stack.push(temp);
                temp = temp.left;                  //一路向左
            }
            temp = stack.pop();
            if (temp.right == pre || temp.right == null) {
                res.add(temp.val);                 //右边逛完了，访问
                pre = temp;                        //记下这次访问
                temp = null;                       //逼自己回栈里取下一个
            } else {
                stack.push(temp);                  //右边没逛，回炉重造
                temp = temp.right;
            }
        }
        return res;
    }

    public static List<Integer> postorderReverse(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) {
            return res;
        }
        Stack<TreeNode> stack = new Stack<>();
        stack.push(root);
        while (!stack.isEmpty()) {
            TreeNode node = stack.pop();
            res.add(node.val);
            if (node.left != null) {
                stack.push(node.left);    //先压左
            }
            if (node.right != null) {
                stack.push(node.right);   //再压右，右先出
            }
        }
        Collections.reverse(res);   //中右左 -> 左右中
        return res;
    }

    public static List<Integer> morrisInorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        TreeNode cur = root;
        while (cur != null) {
            if (cur.left == null) {
                res.add(cur.val);      //没有左子树，直接访问
                cur = cur.right;
            } else {
                TreeNode mostRight = cur.left;
                while (mostRight.right != null && mostRight.right != cur) {
                    mostRight = mostRight.right;   //找左子树最右节点
                }
                if (mostRight.right == null) {
                    mostRight.right = cur;         //建线索，先不访问
                    cur = cur.left;
                } else {
                    mostRight.right = null;        //拆线索，恢复原样
                    res.add(cur.val);              //左子树逛完，访问自己
                    cur = cur.right;
                }
            }
        }
        return res;
    }

    public static TreeNode buildTree(int[] preorder, int[] inorder) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < inorder.length; i++) {
            map.put(inorder[i], i);    //值 -> 中序下标
        }
        return build(preorder, 0, preorder.length - 1, map, 0, inorder.length - 1);
    }

    private static TreeNode build(int[] preorder, int preStart, int preEnd,
                                  Map<Integer, Integer> map, int inStart, int inEnd) {
        if (preStart > preEnd || inStart > inEnd) {
            return null;
        }
        TreeNode node = new TreeNode(preorder[preStart]);
        int rootIndex = map.get(preorder[preStart]);
        int leftLen = rootIndex - inStart;    //左子树节点个数
        node.left = build(preorder, preStart + 1, preStart + leftLen, map, inStart, rootIndex - 1);
        node.right = build(preorder, preStart + leftLen + 1, preEnd, map, rootIndex + 1, inEnd);
        return node;
    }

    private static TreeNode sampleTree() {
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
        TreeNode root = sampleTree();

        List<Integer> pre = new ArrayList<>();
        preorderRecursive(root, pre);
        System.out.println("前序 递归    ：" + pre);
        System.out.println("前序 非递归  ：" + preorderStack(root));

        List<Integer> in = new ArrayList<>();
        inorderRecursive(root, in);
        System.out.println("中序 递归    ：" + in);
        System.out.println("中序 非递归  ：" + inorderStack(root));
        System.out.println("Morris 中序  ：" + morrisInorder(root));

        List<Integer> post = new ArrayList<>();
        postorderRecursive(root, post);
        System.out.println("后序 递归    ：" + post);
        System.out.println("后序 pre指针 ：" + postorderStack(root));
        System.out.println("后序 反转法  ：" + postorderReverse(root));

        int[] preorder = {1, 2, 4, 5, 3, 6, 7};
        int[] inorder = {4, 2, 5, 1, 6, 3, 7};
        TreeNode rebuilt = buildTree(preorder, inorder);
        List<Integer> rebuiltPre = new ArrayList<>();
        preorderRecursive(rebuilt, rebuiltPre);
        List<Integer> rebuiltIn = new ArrayList<>();
        inorderRecursive(rebuilt, rebuiltIn);
        System.out.println("重建树 前序  ：" + rebuiltPre);
        System.out.println("重建树 中序  ：" + rebuiltIn);
    }
}
```

写个类测试一下看看：

> 前序 递归    ：[1, 2, 4, 5, 3, 6, 7]
> 前序 非递归  ：[1, 2, 4, 5, 3, 6, 7]
> 中序 递归    ：[4, 2, 5, 1, 6, 3, 7]
> 中序 非递归  ：[4, 2, 5, 1, 6, 3, 7]
> Morris 中序  ：[4, 2, 5, 1, 6, 3, 7]
> 后序 递归    ：[4, 5, 2, 6, 7, 3, 1]
> 后序 pre指针 ：[4, 5, 2, 6, 7, 3, 1]
> 后序 反转法  ：[4, 5, 2, 6, 7, 3, 1]
> 重建树 前序  ：[1, 2, 4, 5, 3, 6, 7]
> 重建树 中序  ：[4, 2, 5, 1, 6, 3, 7]

递归、非递归、Morris、重建树的结果全部对得上，说明这一圈没白写。

### 复杂度：都是 O(n)，差在空间

不管递归还是非递归，时间都是 **O(n)**，每个节点访问常数次，n 个节点就是 n 的量级。空间上：
- 递归：系统栈深度等于树高 h，O(h)，最坏退化成链表是 O(n)；
- 非递归：自己开的栈同样 O(h)；
- Morris：O(1)，这是它唯一的、也是最大的卖点。

所以别小看 O(h) 和 O(1) 的差别，**树一深，栈就是要爆的**；Morris 的意义就在这儿。

### 结语

到这里，二叉树的前中后序就讲完了。我们从一棵 1 到 7 的树出发，看清了三种顺序只是"访问根"的时机不同；递归三行搞定，非递归靠栈把"回来"的路记下来；后序用 `pre` 当见证人，分清了从左回还是从右回；再用 HashMap 玩了一手由前序+中序建树；最后用 Morris 把叶子的空指针借来当路标，做到了 O(1) 空间。

纸上得来终觉浅，建议你关掉代码，拿文里那棵 1 到 7 的树，用栈把中序和后序各推一遍，重点盯住后序里 2 那个"回炉"的瞬间；推完再去力扣 145 对一下，非递归后序的边界就稳了。

Morris 那版先别背，等 `pre` 指针写顺了再回来看，会发现它只是换了个记号。
