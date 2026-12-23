# 数据结构与算法—递归(三要素、调用栈、记忆化)

你有没有过这种体验：递归代码盯着看，怎么看怎么懂，轮到自己写，第一行就卡住？

递归是那种“看的时候会、写的时候废”的典型：代码短得像首诗，一跑起来不是 StackOverflowError，就是答案莫名其妙(别慌，这是每个人的必经阶段)。更气人的是，盯着那三行代码在脑子里模拟，绕两层就绕丢了。

递归不是靠“脑内模拟”学会的，而是靠**看清它怎么一层层压、又一层层回**。读完这篇，你一定能说清三要素、画得出调用栈，顺手把该记忆化的记忆化、该改迭代的改迭代。

### 递归到底在干嘛？

> 递归：函数直接或间接调用自身，把原问题转化为结构相同、规模更小的子问题来求解。

简单的说，递归就是**自己不干活，把活交给小一号的自己**，等小一号把答案带回来，自己再补上这一层的加工。

那它凭什么停得下来？靠的就是**三要素**：

- **初始条件**：最小的那档，答案直接给，比如 `0! = 1`、`fib(1) = 1`；
- **边界(终止)**：什么时候不再往下问，代码里就是一个 `if`；
- **递归关系**：大问题怎么用小的那档拼出来，比如 `n! = n × (n-1)!`。

这三样缺一个都不行：少边界，就是无底洞；少初始，答案没有底；少递推关系，那就根本接不回来。

![图1 递归三要素](images/fig1.png)

这就像在电影院问排数：你问前排自己坐第几排，前排再往前问，问到第一排，才得到“第 1 排”这个答案，再一排排加 1 传回来。**初始条件就是第一排的答案，递归关系就是那声“+1”，边界就是“别再往前问了”。**

所以写递归的门槛不在“把每一步想清楚”，而在于**只处理当前这一层，剩下的整包甩给下一层**。

(顺便说一句：忘了写边界不会死循环，而是直接给你一个 StackOverflowError，脾气很爆。)

### 阶乘：最短的递归

阶乘的关系一眼能看出来：`5! = 5 × 4!`，而 `4! = 4 × 3!`……一路缩到 `0! = 1`。

三要素对号入座：初始条件是 `0! = 1`，边界是 `n == 0`，递归关系是 `n! = n × (n-1)!`。这个例子里初始条件和边界刚好重合，都落在 `n == 0` 上。代码短得不像话：

```java
static long factorial(int n) {
    if (n == 0) {                       // 出口：0 的阶乘是 1
        return 1;
    }
    return n * factorial(n - 1);        // 大问题交给小一号的自己
}
```

函数名和调用名必须一致，手滑写成别的名字，编译器当场就翻脸，一点情面都不讲。

`factorial(5)` 走起来是两段路：

(1) **展开**：5 → 4 → 3 → 2 → 1 → 0，参数一路减 1，每层都没算完，先压着；
(2) **回溯**：碰到 `0! = 1` 触底，然后 1×1、2×1、3×2、4×6、5×24 一层层乘上来。

![图2 5! 的展开与回溯](images/fig2.png)

红色箭头往下是“问”，蓝色箭头往上是“答”。每层手里都压着一句 `n * ?`，那个问号得等下面回来才补得上(像不像你等外卖时的状态)。

**递归的执行顺序是先一路到底，再原路返回：去的时候带参数，回来的时候带结果。**

### 汉诺塔：把 n-1 个盘子打包托运

汉诺塔的规则大家都熟：三根杆 A、B、C，一次搬一个盘子，大盘不能压小盘，目标是把 A 上的一摞整体搬到 C。

只有 1 个盘子时直接 A→C，一步完事。那 2 个、3 个呢？硬想三步五步，脑子很快就糊了。这时候**换个视角：把上面 n-1 个盘子看成一个整体**，好比搬家时先把零碎全塞进一个箱子，之后只搬箱子。

(1) 把上面 n-1 个，从 A 借助 C，整体挪到 B；
(2) 把最底下那个大盘，从 A 直接搬到 C；
(3) 再把 B 上那 n-1 个，借助 A，整体挪到 C。

至于“n-1 个具体怎么挪”，不归这一层管，交给下一层的 `hanoi(n-1, ...)`，它自己会照同样的套路办。**你只跟“负责搬 n 个盘子的人”打交道，他把 n-1 个的活转包出去。**

3 个盘子的递归树长这样：

![图3 汉诺塔 3 盘的 7 步递归树](images/fig3.png)

7 个叶子正好是 7 步：A→C、A→B、C→B、A→C、B→A、B→C、A→C。**总步数是 2ⁿ - 1**，n=3 是 7 步，n=64 就是 1.8×10¹⁹ 步，按一秒一步得搬五千多亿年。

### 斐波那契：两行代码的递归

斐波那契的定义更省事：`F(1)=F(2)=1`，之后 `F(n)=F(n-1)+F(n-2)`。

```java
static long fib(int n) {
    if (n == 1 || n == 2) {             // 出口：前两项都是 1
        return 1;
    }
    return fib(n - 1) + fib(n - 2);     // 拆成两个更小的自己
}
```

看着挺美，`fib(10)` 也是秒出 55。但先别忙着夸它优雅，来看看 `fib(4)` 在栈里是怎么走的：

![图4 fib(4) 的调用栈](images/fig4.png)

每调用一次，JVM 就在栈上压一个**栈帧**，里面装着这一层的参数 `n`、局部变量，还有“算完回到哪一行”的返回地址。压栈弹栈的顺序，就像食堂叠餐盘：最后摞上去的那个，最先被拿走。`fib(4)` 压着等 `fib(3)`，`fib(3)` 压着等 `fib(2)`，到底了才开始弹。

栈帧们的心声大概是：**“我还没算完，等我下面那层回来。”**

**递归深度有多深，栈就得占多大，空间是 O(h)。** JVM 默认栈也就 512KB 到 1MB，递归深到几千上万层，就可能给你一个 StackOverflowError。

### 重复计算：递归树上的冤枉活

看懂了栈，再看 fib 的调用树，问题就藏不住了：

![图5 斐波那契递归树：同色就是同一道题](images/fig5.png)

`fib(5)` 一共调用了 **9 次**，可不同的值只有 5 个。`fib(3)` 被算了两遍，`fib(2)` 算了三遍，左边刚算完，右边又从头来一遍。

n 小的时候没感觉，n=40 呢？调用次数两亿上下，CPU 就在那儿反复算 1+1。那 n 再大点也能算？**悬**。n=50 就奔着几百亿次去了，等到天亮都不一定有结果。

**递归的慢，往往不是慢在调用，而是慢在同一道题反复做。**

### 记忆化：算过的记小本本

既然是重复做同一道题，那就**算完记下来，下次直接抄答案**。开一个 `memo` 数组，`memo[n]` 存 `fib(n)` 的结果。

```java
static long fibMemo(int n, long[] memo) {
    if (n == 1 || n == 2) {
        return 1;
    }
    if (memo[n] != 0) {                 // 表里有，直接拿
        return memo[n];
    }
    memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    return memo[n];
}
```

![图6 记忆化：第二次直接查表](images/fig6.png)

第一次遇到 `fib(3)`，老老实实往下算，算出 2 就写进 `memo[3]`；第二次再遇到，一层都不用往下走，直接把 2 取走。**同一道题，只算一次。**

复杂度也跟着变脸：朴素版是 O(2ⁿ) 级别的指数增长，记忆化之后每个 n 只算一次，时间 **O(n)**，代价是一张 O(n) 的表。这就是“拿空间换时间”最朴素的样子。面试里问“斐波那契怎么优化”，从记忆化答起基本不会错。

你可能会问：那它和动态规划是什么关系？记忆化是**自顶向下**，从 n 往下拆，用到谁算谁；DP 是**自底向上**，从 1 开始把表填满。方向相反，记的是同一本账。

### 递归转迭代：链表反转

递归写着爽，可深度一大就爆栈。有些递归能干脆改成循环，最典型的就是链表反转。

递归版的思路很“甩锅”：先把 `head.next` 后面整段翻好，回来再处理自己。关键动作全在回溯的两行：

```java
static ListNode reverseRecursive(ListNode head) {
    if (head == null || head.next == null) {    // 空表或只剩一个，直接返回
        return head;
    }
    ListNode newHead = reverseRecursive(head.next);   // 先翻后面
    head.next.next = head;                  // 后一个节点指回来
    head.next = null;                       // 自己断开，不然就成环了
    return newHead;
}
```

![图7 链表反转：最后一层回溯改指针](images/fig7.png)

递归一路深入到最后一个节点 3，它就是新头；回溯到 2 时让 3 指回 2、2 断开；回溯到 1 时让 2 指回 1、1 断开。**改指针的动作全发生在“回”的路上，去的时候一根指针都没动。**

迭代版把这套动作摊平，三个指针 `pre`、`cur`、`next` 走一遍：

```java
static ListNode reverseIterative(ListNode head) {
    ListNode pre = null;
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;       // 先存：不然改完就找不到后面了
        cur.next = pre;                 // 再断：当前节点指向前一个
        pre = cur;                      // pre 前移
        cur = next;                     // cur 前移
    }
    return pre;
}
```

这里**需要注意**顺序：`next = cur.next` 必须在 `cur.next = pre` 之前，先存后断，反了就失联。空间上迭代版只用三个指针，**O(1)**，递归版却压了 n 层栈，**O(n)**。

二叉树遍历也是同一个套路。前序递归三行，顺序就是定义；改成迭代，无非是自己拿一个栈，替 JVM 记住回来的路：

```java
static void preOrder(TreeNode root) {
    if (root == null) return;
    System.out.print(root.val + " ");
    preOrder(root.left);
    preOrder(root.right);
}

static void preOrderIter(TreeNode root) {
    Deque<TreeNode> stack = new ArrayDeque<>();
    if (root != null) stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        System.out.print(node.val + " ");
        if (node.right != null) stack.push(node.right);   // 右先压
        if (node.left != null) stack.push(node.left);     // 左后压，先出
    }
}
```

**递归转迭代，不是把栈消灭了，而是把系统栈搬到了你自己手里。** 空间还是 O(h)，只是 h 再大也撞不上 JVM 的栈上限。想真正做到 O(1)，前序还有 Morris 遍历那条路。

### 递归 vs 迭代：到底用哪个

![图8 递归 vs 迭代](images/fig8.png)

- **可读性**：递归贴近数学定义，树、图、分治、回溯写起来一目了然；迭代要自己维护指针和栈，代码更长。
- **空间**：递归白搭一个 O(h) 的调用栈；迭代常常 O(1)，但显式栈版一样是 O(h)。
- **风险**：递归怕两件事，忘了出口、深度失控；迭代怕边界写错，多跑一圈少跑一圈都难受。
- **性能**：递归有压栈弹栈的固定开销，常数比循环大；不过多数时候这点开销不是瓶颈。

还有个小知识：**Java 并不做尾递归优化**，别指望写成尾递归就能省栈。深度不可控的场景，老老实实改迭代。

一句话：**树、图、回溯放心用递归；线性结构、性能敏感、深度说不准的，用迭代。**

### 完整代码与运行结果

把上面的方法收进一个类，`5!`、`fib(10)`、3 盘汉诺塔、两种链表反转、两种前序遍历各跑一遍：

```java
import java.util.ArrayDeque;
import java.util.Deque;

/**
 * @author bigsai
 */
public class RecursionDemo {

    // 阶乘：n! = n * (n-1)!，0! = 1
    static long factorial(int n) {
        if (n == 0) {                       // 出口：0 的阶乘是 1
            return 1;
        }
        return n * factorial(n - 1);        // 大问题交给小一号的自己
    }

    // 朴素斐波那契：两行代码，指数级调用
    static long fib(int n) {
        if (n == 1 || n == 2) {             // 出口：前两项都是 1
            return 1;
        }
        return fib(n - 1) + fib(n - 2);     // 拆成两个更小的自己
    }

    // 记忆化：算过的先查表，没有再往下算
    static long fibMemo(int n, long[] memo) {
        if (n == 1 || n == 2) {
            return 1;
        }
        if (memo[n] != 0) {                 // 表里有，直接拿
            return memo[n];
        }
        memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
        return memo[n];
    }

    static int hanoiMoves;                  // 统计移动步数

    // 汉诺塔：n 个盘子从 a 借助 b 移到 c
    static void hanoi(int n, char a, char b, char c) {
        if (n == 1) {                       // 出口：一个盘子直接搬
            System.out.println("第" + (++hanoiMoves) + "步：" + a + " → " + c);
            return;
        }
        hanoi(n - 1, a, c, b);              // 先把上面 n-1 个整体挪到 b
        System.out.println("第" + (++hanoiMoves) + "步：" + a + " → " + c);
        hanoi(n - 1, b, a, c);              // 再把 n-1 个从 b 挪到 c
    }

    static class ListNode {
        int val;
        ListNode next;

        ListNode(int val) {
            this.val = val;
        }
    }

    static class TreeNode {
        int val;
        TreeNode left;
        TreeNode right;

        TreeNode(int val) {
            this.val = val;
        }
    }

    static ListNode build(int... vals) {
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;
        for (int v : vals) {
            tail.next = new ListNode(v);
            tail = tail.next;
        }
        return dummy.next;
    }

    static String listToString(ListNode head) {
        StringBuilder sb = new StringBuilder();
        while (head != null) {
            sb.append(head.val).append(" -> ");
            head = head.next;
        }
        return sb.append("null").toString();
    }

    // 递归反转：先翻后面，回溯时改指针
    static ListNode reverseRecursive(ListNode head) {
        if (head == null || head.next == null) {    // 空表或只剩一个，直接返回
            return head;
        }
        ListNode newHead = reverseRecursive(head.next);   // 先翻后面
        head.next.next = head;                  // 后一个节点指回来
        head.next = null;                       // 自己断开，不然就成环了
        return newHead;
    }

    // 迭代反转：三个指针，先存后断
    static ListNode reverseIterative(ListNode head) {
        ListNode pre = null;
        ListNode cur = head;
        while (cur != null) {
            ListNode next = cur.next;           // 先存：不然改完就找不到后面了
            cur.next = pre;                     // 再断：当前节点指向前一个
            pre = cur;                          // pre 前移
            cur = next;                         // cur 前移
        }
        return pre;
    }

    // 递归前序：三行，顺序就是定义
    static void preOrder(TreeNode root) {
        if (root == null) {
            return;
        }
        System.out.print(root.val + " ");
        preOrder(root.left);
        preOrder(root.right);
    }

    // 迭代前序：自己拿一个栈，替 JVM 记住回来的路
    static void preOrderIter(TreeNode root) {
        Deque<TreeNode> stack = new ArrayDeque<>();
        if (root != null) {
            stack.push(root);
        }
        while (!stack.isEmpty()) {
            TreeNode node = stack.pop();
            System.out.print(node.val + " ");
            if (node.right != null) {
                stack.push(node.right);         // 右先压
            }
            if (node.left != null) {
                stack.push(node.left);          // 左后压，先出
            }
        }
    }

    public static void main(String[] args) {
        System.out.println("5! = " + factorial(5));
        System.out.println("fib(10) = " + fib(10));
        System.out.println("fibMemo(10) = " + fibMemo(10, new long[11]));

        System.out.println("3 盘汉诺塔：");
        hanoi(3, 'A', 'B', 'C');
        System.out.println("共 " + hanoiMoves + " 步");

        System.out.println("原链表：" + listToString(build(1, 2, 3, 4, 5)));
        System.out.println("递归反转：" + listToString(reverseRecursive(build(1, 2, 3, 4, 5))));
        System.out.println("迭代反转：" + listToString(reverseIterative(build(1, 2, 3, 4, 5))));

        TreeNode root = new TreeNode(1);
        root.left = new TreeNode(2);
        root.right = new TreeNode(3);
        root.left.left = new TreeNode(4);
        root.left.right = new TreeNode(5);
        System.out.print("前序递归：");
        preOrder(root);
        System.out.println();
        System.out.print("前序迭代：");
        preOrderIter(root);
        System.out.println();
    }
}
```

把类跑起来，输出是这样的：

> 5! = 120
> fib(10) = 55
> fibMemo(10) = 55
> 3 盘汉诺塔：
> 第1步：A → C
> 第2步：A → B
> 第3步：C → B
> 第4步：A → C
> 第5步：B → A
> 第6步：B → C
> 第7步：A → C
> 共 7 步
> 原链表：1 -> 2 -> 3 -> 4 -> 5 -> null
> 递归反转：5 -> 4 -> 3 -> 2 -> 1 -> null
> 迭代反转：5 -> 4 -> 3 -> 2 -> 1 -> null
> 前序递归：1 2 4 5 3
> 前序迭代：1 2 4 5 3

输出对得上手算：7 步、120、55，两种反转都是 `5 -> 4 -> 3 -> 2 -> 1 -> null`，两种遍历都是 `1 2 4 5 3`。

### 结语

递归这一路走下来，到这里就讲完了。我们捋了三要素(初始、边界、递推关系)、阶乘的展开与回溯、汉诺塔的层层委托、调用栈的压与弹，也看清了 fib 的重复计算，用记忆化把 O(2ⁿ) 拉回 O(n)，最后把链表反转和二叉树遍历改成了迭代。

面试里遇到“手写个递归”，先别急着敲代码，把三要素报一遍，再补一句“深度是 O(h)，深了就改迭代”，这一问基本就稳了。

说完递归，下一个问题就来了：**同一道题拆成两半、各算各的，最后怎么把答案合回来？** 那就是分治要管的事。
