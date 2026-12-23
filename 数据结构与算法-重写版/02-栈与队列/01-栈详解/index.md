# 数据结构与算法—栈详解(手写两套栈，再战括号匹配)

假如面试官现在让你手写一个栈，只给你一个数组和两个变量，你敢不敢直接下笔？

栈这东西，谁都能说一句"后进先出"，可真让你手写一个，坑就来了：`top` 到底指栈顶还是下一个空位？判空写 `top == 0` 还是 `top == -1`？入栈先判满还是先加一？(这些边界最容易翻车)

面试官也爱拿它开局：概念人人会背，手写才见真章。通过本文，我们把顺序栈、链栈各写一遍，再用它拿下括号匹配和最长有效括号，**保证你下次能稳稳手写出来**。

### 栈到底是个啥？

> 栈是限定仅在表尾进行插入和删除的线性表，允许操作的一端叫栈顶，另一端叫栈底，元素遵循后进先出(LIFO)的规则。

简单的说，**栈就是一个只开一个口的线性表**：进从这个口，出也从这个口，中间的人想插队？没门，运算受限嘛。

你可以把它想象成食堂窗口那一摞盘子：洗好的盘子往上放，用的时候从最上面拿。**最后放上去的，最先被拿走**，这就是 LIFO。现实里你还能从中间抽一个，栈可不允许。

具体可以看这张图：

![图1 栈的 LIFO 与 top 指针](images/fig1.png)

上图里依次 `push(1)`、`push(2)`、`push(3)`，`top` 一路跟着新元素往上走；随后两次 `pop`，先弹出 3，再弹出 2。你看，**只有栈顶在动，栈底的老元素一直没挪窝**。

栈的抽象数据类型(ADT)只规定能做什么，不管底层怎么存。接口如下：

```java
interface Stack<T> {
    void push(T value);   // 入栈：放到栈顶
    T pop();              // 出栈：弹出并返回栈顶
    T peek();             // 只看栈顶，不弹出
    boolean isEmpty();    // 栈是否为空
}
```

四个操作，**push/pop/peek 都只碰栈顶，isEmpty 负责兜底**。至于栈顶在数组里还是在链表头，那是实现的事。

### 顺序栈：数组 + top 指针

顺序栈用数组存，栈底固定在 0 号位，栈顶随元素增减移动。这里先定死一个约定：

**`top` 表示栈顶元素的下标，空栈时 `top = -1`**。

为什么是 -1？因为 0 号位可能真的存着元素，拿 0 当空栈标记就分不清了。让 `top` 指向"下一个空位"，空栈时为 0 不行吗？行，但**判空、判满、入栈、出栈必须整套配套**，两种约定混着写，必出边界 bug。

空栈和满栈长这样：

![图2 顺序栈的空与满](images/fig2.png)

左边空栈 `top = -1`，右边装了 5 个元素，`top = 4`，正好等于 `data.length - 1`。所以：

- 判空：`top == -1`
- 判满：`top == data.length - 1`
- 入栈：先判满，满了扩容，再 `data[++top] = value`
- 出栈：先判空，再 `return data[top--]`

**顺序千万不能反**。先 `++top` 再判满，越界就找上门了；出栈不判空，`top` 会掉到 -1 以下，直接数组越界。

还有个常见坑：**扩容后 `top` 不用改**。它记录的是元素下标，不是数组容量；新数组只是把老元素按原位置搬过去，栈顶还是那个栈顶。

扩容也简单：申请一个两倍大的数组，把 `0..top` 的元素搬过去。单次扩容 O(n)，但每翻倍才搬一次，**均摊下来入栈还是 O(1)**，和顺序表的追加一个道理。

### 链栈：入栈就是头插

数组栈怕满，链栈不怕：要多大有多大，只要内存还够。链栈把**链表头部当栈顶**，`top` 指向第一个节点，入栈就是一次头插：

(1) 创建新节点 `node`。
(2) `node.next = top`，让新节点先拉住旧栈顶。
(3) `top = node`，栈顶改认新节点。

具体可以看这张图：

![图3 链栈入栈的头插过程](images/fig3.png)

例如上图 `push(3)`：第一步让 3 的 `next` 指向原来的栈顶 2，第二步把 `top` 移到 3 身上。**两步都是 O(1)**，不用扩容，也不用搬家。

这里**需要注意**：顺序不能反。如果先 `top = node`，再 `node.next = top`，新节点的 `next` 就指向了自己，整个栈当场变成死循环。新节点探出头："我一来就站最上面！"

出栈更简单：记下 `top.data`，然后 `top = top.next`，旧节点没人引用，交给 GC 就行。

链栈的每个节点多存一个 `next` 指针，空间开销比数组栈大；但换来了按需分配，不会有一整块空数组闲着。**多花一点指针空间，换一份随用随取的灵活**。

两种实现怎么选？**数组栈内存连续、缓存友好，适合元素个数可控的场景；链栈不用扩容，适合大小飘忽不定的场景**。刷题时为了快，大家常用数组模拟栈；工程里则更推荐 `ArrayDeque`，Java 自带的 `Stack` 是继承 `Vector` 的老古董，同步开销大，面试提一嘴很加分。

### 应用一：括号匹配(力扣20)

> 给定一个只包括 `(`、`)`、`[`、`]`、`{`、`}` 的字符串，判断括号是否有效：左括号必须用相同类型的右括号闭合，且必须以正确顺序闭合。

这题简直是为栈量身定做的。你想，**最后出现的左括号，应该最先被右括号消掉**，这不就是后进先出嘛！

规则就三条：

- 遇到左括号，入栈；
- 遇到右括号，和栈顶比对：栈空或类型不匹配，直接 `false`；匹配就弹出；
- 扫描结束，**栈必须为空**，否则说明还有左括号没配上。

以 `( [ ] )` 为例：

![图4 括号匹配的推进过程](images/fig4.png)

第一步读 `(`，入栈；第二步读 `[`，入栈；第三步读 `]`，栈顶正好是 `[`，配对弹出；第四步读 `)`，栈顶是 `(`，配对弹出。最后栈空，返回 `true`。

空字符串也算有效：循环一次都不进，最后 `isEmpty()` 返回 `true`，刚好对上题目的约定。

你可能会问：`( [ ) ]` 这种呢？第三步读 `)` 时栈顶是 `[`，类型对不上，直接判死。**栈只认栈顶，想跳过 `[` 去拿 `(`？不可能的**。

代码也很短：

```java
public static boolean isValid(String s) {
    Stack<Character> stack = new ArrayStack<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) {
                return false;          // 右括号多出来了
            }
            char left = stack.pop();
            if ((c == ')' && left != '(') ||
                (c == ']' && left != '[') ||
                (c == '}' && left != '{')) {
                return false;          // 类型对不上
            }
        }
    }
    return stack.isEmpty();            // 左括号必须全部配完
}
```

### 应用二：最长有效括号(力扣32)

> 给定一个只含 `(` 和 `)` 的字符串，找出最长有效括号子串的长度。

先说实话，这题用栈也能做，而且更直观：栈里存还没匹配的左括号下标，栈底垫一个 `-1` 当边界；遇到 `)` 就弹一个，用 `i - 新栈顶` 更新答案。下面再用线性 DP 写一遍，没学过 DP 的话，只看栈解法也够用了。

定义 **`dp[i]` 表示以 `i` 结尾的最长有效括号长度**。注意是"以 i 结尾"，不是"前 i 个里最长的"，这个定义是整个解法的地基。

如果 `s[i] == '('`，以左括号结尾不可能有效，`dp[i] = 0`，直接跳过。

如果 `s[i] == ')'`，分两种情况：

**情况一：前一个是左括号，形如 `……()`**。这一对直接凑成 2，还能接上 `i-2` 结尾的有效块：

`dp[i] = dp[i-2] + 2`(越界时 `dp[i-2]` 记 0)。

**情况二：前一个是右括号，形如 `……))`**。先看 `i-1` 收尾的有效块有多长，也就是 `dp[i-1]`。跨过这块，看它前面的字符 `j = i - dp[i-1] - 1`：

- 若 `j < 0` 或 `s[j] != '('`，当前 `)` 没人配，`dp[i] = 0`；
- 若 `s[j] == '('`，它正好和当前 `)` 配对，于是 `dp[i] = dp[i-1] + 2 + dp[j-1]`，再接上 j 前面那一块。

以 `s = ( ) ( ( ) )` 为例：

![图5 最长有效括号的线性 DP](images/fig5.png)

前两步 `()` 让 `dp[1] = 2`；`i=4` 又是一对 `()`，`dp[4] = dp[2] + 2 = 2`；重点看 `i=5`：前一个是 `)`，`j = 5 - dp[4] - 1 = 2`，`s[2]` 正好是 `(`，于是 `dp[5] = dp[4] + 2 + dp[1] = 2 + 2 + 2 = 6`。**前半块的 2、配对的 2、后半块的 2，一块都没漏**。

`dp[0]` 天然是 0，循环从 1 开始；`i-2`、`j-1` 的越界都用三元表达式兜住，不用单独写一堆 if。

具体实现代码为：

```java
public static int longestValidParentheses(String s) {
    int n = s.length();
    int[] dp = new int[n];        // dp[i]：以 i 结尾的最长有效括号长度
    int max = 0;
    for (int i = 1; i < n; i++) {
        if (s.charAt(i) == '(') {
            continue;             // 左括号结尾，不可能有效
        }
        if (s.charAt(i - 1) == '(') {
            // 情况一：……()
            dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2;   // 接上 i-2 结尾的有效块
        } else {
            // 情况二：……))
            int j = i - dp[i - 1] - 1;              // 跨过前一个有效块
            if (j >= 0 && s.charAt(j) == '(') {     // 找到能配对的左括号
                dp[i] = dp[i - 1] + 2 + (j >= 1 ? dp[j - 1] : 0); // 前块 + 配对 + 更前面的块
            }
        }
        max = Math.max(max, dp[i]);                 // 随时更新答案
    }
    return max;
}
```

两层循环？没有，**一遍扫描 O(n)，空间 O(n)**。这就是 DP 比栈省心的地儿：状态定义清楚了，转移就是照抄。

### 栈还能干嘛？

除了括号题，栈在后端和基础课里到处串场：

![图6 栈的应用全景](images/fig6.png)

- **表达式求值**：一个栈存操作数，一个栈存运算符，遇到优先级低的运算符就先算前面，这块后面单独开一篇细讲；
- **DFS 非递归**：一条路走到黑，走不通就弹栈退回上一个岔口；
- **撤销/前进**：撤销栈弹出最近操作，再压进重做栈，Ctrl+Z 就是两次栈操作；
- **函数调用**：方法调用压栈，返回弹栈，递归太深撑爆的就是它，所以叫 `StackOverflowError`。

栈和递归到底啥关系？**递归是写法，栈是它背后的账本**。JVM 帮你压栈，你只是没看见而已。

### 完整代码：两套栈 + 两道题

思路捋清了，直接开撸。完整代码贴出来，需要的自取。一个文件里只能有一个 public 类，把下面整段存成 `StackDemo.java` 就能跑：

```java
import java.util.EmptyStackException;

public class StackDemo {
    public static void main(String[] args) {
        Stack<Integer> arrayStack = new ArrayStack<>();
        Stack<Integer> linkedStack = new LinkedStack<>();
        for (int i = 1; i <= 3; i++) {
            arrayStack.push(i);
            linkedStack.push(i);
        }
        System.out.println("ArrayStack 第一次弹出: " + arrayStack.pop());
        System.out.println("ArrayStack 第二次弹出: " + arrayStack.pop());
        System.out.println("ArrayStack peek: " + arrayStack.peek());
        System.out.println("LinkedStack 第一次弹出: " + linkedStack.pop());
        System.out.println("LinkedStack 第二次弹出: " + linkedStack.pop());
        System.out.println("LinkedStack peek: " + linkedStack.peek());
        System.out.println("ArrayStack 为空? " + arrayStack.isEmpty());
        System.out.println("LinkedStack 为空? " + linkedStack.isEmpty());
        System.out.println("()[]{} 有效? " + isValid("()[]{}"));
        System.out.println("([)] 有效? " + isValid("([)]"));
    }

    public static boolean isValid(String s) {
        Stack<Character> stack = new ArrayStack<>();
        for (char c : s.toCharArray()) {
            if (c == '(' || c == '[' || c == '{') {
                stack.push(c);
            } else {
                if (stack.isEmpty()) {
                    return false;
                }
                char left = stack.pop();
                if ((c == ')' && left != '(') ||
                    (c == ']' && left != '[') ||
                    (c == '}' && left != '{')) {
                    return false;
                }
            }
        }
        return stack.isEmpty();
    }
}

interface Stack<T> {
    void push(T value);
    T pop();
    T peek();
    boolean isEmpty();
}

class ArrayStack<T> implements Stack<T> {
    private Object[] data;
    private int top;
    private static final int DEFAULT_CAPACITY = 2;   //缩小初始容量，方便触发扩容

    public ArrayStack() {
        data = new Object[DEFAULT_CAPACITY];
        top = -1;
    }

    @Override
    public void push(T value) {
        if (top == data.length - 1) {
            grow();                //先判满，再入栈
        }
        data[++top] = value;
    }

    @Override
    @SuppressWarnings("unchecked")
    public T pop() {
        if (isEmpty()) {
            throw new EmptyStackException();   //先判空，再出栈
        }
        T value = (T) data[top];
        data[top--] = null;        //断开引用，帮助GC
        return value;
    }

    @Override
    @SuppressWarnings("unchecked")
    public T peek() {
        if (isEmpty()) {
            throw new EmptyStackException();
        }
        return (T) data[top];
    }

    @Override
    public boolean isEmpty() {
        return top == -1;
    }

    private void grow() {
        Object[] bigger = new Object[data.length * 2];
        for (int i = 0; i <= top; i++) {
            bigger[i] = data[i];
        }
        data = bigger;
    }
}

class LinkedStack<T> implements Stack<T> {
    private static class Node<T> {
        T data;
        Node<T> next;

        Node(T data) {
            this.data = data;
        }
    }

    private Node<T> top;   //栈顶，空栈时为null

    @Override
    public void push(T value) {
        Node<T> node = new Node<>(value);
        node.next = top;       //先连：新节点拉住旧栈顶
        top = node;            //后移：top改认新节点
    }

    @Override
    public T pop() {
        if (isEmpty()) {
            throw new EmptyStackException();
        }
        T value = top.data;
        top = top.next;
        return value;
    }

    @Override
    public T peek() {
        if (isEmpty()) {
            throw new EmptyStackException();
        }
        return top.data;
    }

    @Override
    public boolean isEmpty() {
        return top == null;
    }
}
```

写个类测试一下看看：

> ArrayStack 第一次弹出: 3
> ArrayStack 第二次弹出: 2
> ArrayStack peek: 1
> LinkedStack 第一次弹出: 3
> LinkedStack 第二次弹出: 2
> LinkedStack peek: 1
> ArrayStack 为空? false
> LinkedStack 为空? false
> ()[]{} 有效? true
> ([)] 有效? false

最长有效括号的完整实现和测试也一并奉上：

```java
public class LongestValidParentheses {
    public static int longestValidParentheses(String s) {
        int n = s.length();
        int[] dp = new int[n];        //dp[i]：以i结尾的最长有效括号长度
        int max = 0;
        for (int i = 1; i < n; i++) {
            if (s.charAt(i) == '(') {
                continue;             //左括号结尾，不可能有效
            }
            if (s.charAt(i - 1) == '(') {
                dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2;   //情况一：接上i-2结尾的有效块
            } else {
                int j = i - dp[i - 1] - 1;              //情况二：跨过前一个有效块
                if (j >= 0 && s.charAt(j) == '(') {     //找到能配对的左括号
                    dp[i] = dp[i - 1] + 2 + (j >= 1 ? dp[j - 1] : 0); //前块+配对+更前面的块
                }
            }
            max = Math.max(max, dp[i]);                 //随时更新答案
        }
        return max;
    }

    public static void main(String[] args) {
        System.out.println("(() -> " + longestValidParentheses("(()"));
        System.out.println(")()()) -> " + longestValidParentheses(")()())"));
        System.out.println("()(()) -> " + longestValidParentheses("()(())"));
    }
}
```

> (() -> 2
> )()()) -> 4
> ()(()) -> 6

### 结语

到这里，栈就讲完了。我们定了 `top` 的约定，手写了顺序栈和链栈，躲过了判空、判满、指针顺序几个坑，又用栈拿下括号匹配，用线性 DP 拿下最长有效括号。**入栈出栈都是 O(1)，空间 O(n)**，这就是栈的底气。

面试里让你手写栈，先讲清 `top` 的含义，再补一句"先判满再入栈、先判空再出栈"，稳了。栈的戏份也没完：表达式求值要靠它，单调栈更是它的变体，后面都会碰面。
