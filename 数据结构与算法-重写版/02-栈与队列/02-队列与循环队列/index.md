# 数据结构与算法—队列与循环队列

循环队列，说白了就是把数组的首尾用取模接成一个圈，让 rear 走到头还能绕回来。

栈是后进先出，后来的先走；队列正好相反，**先来先服务**。名字大家都熟，可一到手写就露馅：数组队列出队要整体搬元素，搬着搬着还会遇到"队尾到头、前面全空"的假溢出(这个坑很多人踩过)。

这篇文章就从这个痛点出发，先把普通数组队列的毛病捋清楚，再用取模把数组掰成一个环，最后补上链式队列和几个真实应用。看完你一定能手写一个循环队列，面试被问到也不虚。

### 队列的规矩

> 队列是一种**运算受限**的线性表，只允许在**队头**删除，在**队尾**插入。

简单的说，队列就像一条隧道：人从队尾进，从队头出，谁先来谁先走。**先进先出(FIFO)**四个字就是它的全部脾气。

食堂打饭、奶茶店取号、打印机排队，都是队列。它和栈正好凑成一对：栈喜新厌旧，队列大公无私(后来的老老实实排后面)。

我们先把规矩定死：**front 指向队头元素，rear 指向下一个可以放元素的位置**。这个约定很关键，后面判空判满全靠它。

队列的 ADT 有四个核心操作：`enqueue` 队尾入队、`dequeue` 队头出队、`peek` 看一眼队头、`isEmpty` 判空，外加一个 `size()` 方便计数。接口如下：

```java
interface Queue<T> {
    boolean enqueue(T value);   //队尾入队
    T dequeue();                //队头出队
    T peek();                   //看一眼队头，不出队
    boolean isEmpty();
    int size();
}
```

### 数组队列：出队就搬家

数组天生适合排队：队尾在后面，入队往 `data[rear]` 一放，O(1)，很舒服。

可出队就难受了。队头在最前面，你把 `data[0]` 拿走，后面的人怎么办？**只能整体往前挪一格**，不然队头就空出一个洞：

![图1 普通数组队列的出队搬移与假溢出](images/fig1.png)

看上半部分：出队 1 之后，2 到 5 每个元素都要向左挪一格。**挪一次是 O(n)，连续出队 n 次就是 O(n²)**，数据一多，时间全耗在搬凳子上了(数组：我招谁惹谁了)。

那我干脆不搬，出队只把 front 往后挪一格行不行？

别急，这只解决了一半。front 和 rear 一路向右跑，跑到数组末尾就顶墙了。这时候前面的格子明明空着，新元素却进不来，这就是**假溢出**。

看图1下半部分：front 在 4，rear 已经走到 6，0 到 3 号格全空着，可 rear 已经站到数组外面了。**明明有空间，却告诉你满了**，气人不？

所以普通数组队列不行，得让 rear 走到头之后能绕回来。

### 循环队列：把数组首尾接起来

怎么绕？你可以把数组想象成一个环，最后一格的下一个就是第 0 格。代码里不用真的画环，一个取模就够了：

`rear = (rear + 1) % capacity;`

当 rear 在最后一格时，加一取模正好回到 0。**取模就是循环队列的方向盘**，具体看这张环形图：

![图2 循环队列环形结构](images/fig2.png)

上图外圈是 0 到 5 号格，内圈表示它们在逻辑上首尾相连。front 是红箭头，指向下标 2(值是 3)；rear 是蓝箭头，指向下标 5(一个空位)。有效元素在下标 2、3、4，也就是值 3、4、5。

rear 此时正好站在 5 号格，再走一步就是 0。它在图里小声嘀咕："我到头了，绕回去接着排！"

入队和出队也很对称：
(1) 入队：先写 `data[rear] = value`，再 `rear = (rear + 1) % capacity`；
(2) 出队：先取 `data[front]`，再 `front = (front + 1) % capacity`。

**两个指针都只加不减，靠取模在环上转圈**，再也不会撞墙。

### 队空和队满，怎么就撞脸了？

新的问题马上来了：front 和 rear 都在环上跑，什么时候算空，什么时候算满？

你可能会问：`front == rear` 不就是空吗？

对，但**如果不做任何处理，满的时候它俩也会相等**。想象一个 6 格的环，塞进 6 个元素，rear 绕一圈回来正好又追上 front。光看这两个指针，空和满长得一模一样。

常见的解法有三种：加 `size` 计数、加 `flag` 标记、**牺牲一个格子**。我们选第三种，最省事，也不用额外变量，具体状态看这张图：

![图3 队空与队满的判定](images/fig3.png)

看图3上半部分：front 和 rear 都指向 0，队列为空。下半部分：队列里是 3、4、5、6、7，front 在 2，rear 在 1，`(1+1)%6==2`，正好判满。**rear 指向的 1 号格就是被牺牲的空位，此刻空着**。

为什么要牺牲它？只要留一个空位，rear 就永远追不上 front，两者相等就只能表示空。**用一格空间，换来判空判满的干净利落**，这笔买卖很划算。代码里构造时传 5，内部 `capacity` 会变成 6，多出来的那一格就是牺牲位。

如果你用 size 计数法，就不用牺牲格子：对外容量 5 就开 5 格，判空 `size==0`、判满 `size==5`，代价是多维护一个变量。两种写法没有对错，面试说清取舍就行。

### 让指针跑一圈

纸上谈兵没意思，我们让指针真跑一圈。容量 5，内部数组 6 格，依次入队 1 到 4，出队两个，再入队 5、6：

![图4 循环队列入队出队与 rear 绕圈](images/fig4.png)

(1) 入队 1 到 4：front=0，rear 从 1 走到 4，队列是 [1,2,3,4]；
(2) 出队两次：front 从 0 走到 2，队列剩 [3,4]；
(3) 入队 5：写在 4 号格，rear 变成 5；
(4) 入队 6：写在 5 号格，rear 执行 `(5+1)%6`，**从 5 绕回 0**。

看图4中间那一步，rear 从 5 跳到 0，队列内容变成 [3,4,5,6]。**rear 绕圈了，front 还稳稳待在 2**，这就是循环队列最迷人的一下。

关键代码就两行，顺序别写反：

```java
data[rear] = value;             //先放
rear = (rear + 1) % capacity;   //再走
```

先走后放，新元素就丢到下一个格子里去了(这种 bug 排查起来很抓狂)。

### 链式队列：head 出，tail 进

数组的环绕明白了，链表呢？链表本来就没有"到头"这回事，新节点随用随建，更省心。

链式队列的规矩是：**head 管出队，tail 管入队**。head 指向第一个节点，tail 指向最后一个节点，就像这样：

![图5 链式队列的 head 与 tail](images/fig5.png)

入队时，把新节点接在 tail 后面，再让 tail 指向它；出队时，head 往后挪一格，原来的头节点就出局了。**两头各干各的，都是 O(1)**，不用取模，也不用搬元素。

有一个坑**需要注意**：出队后如果 head 变成 null，说明队列空了，tail 也必须置空。不然 tail 还指着那个已经出队的"幽灵"，队列明明空了，它却还"有人"，之后依赖 tail 的操作就可能读到脏数据。

具体代码：

```java
// 入队
tail.next = node;
tail = node;

// 出队
head = head.next;
if (head == null) {
    tail = null;   //最后一个元素走了，尾指针也要归零
}
```

链式队列没有假溢出，容量也不固定；代价是每个节点多一个 next 指针，内存不连续，缓存友好性不如数组。怎么选？**容量稳定、追求性能用循环数组，频繁扩缩、不想预估容量用链表**。

### 双端队列：两头通吃

最后加个餐：双端队列(Deque)，两头都能进、两头都能出。它既是队列也是栈，Java 里的 `ArrayDeque` 就是代表。

只用概念记它：**队头队尾都开口**。滑动窗口求最大值、浏览器的前进后退、工作窃取线程池，背后都有它的影子。实现就是在循环队列上多写两个方向，这里不展开，知道它"两头通吃"就够了。

### 队列都去哪儿了

队列在工程里出现的频率，比很多人想象的高：

- **BFS**：从起点一层层往外扩散，靠队列保证"先发现的先处理"；
- **二叉树层序遍历**：根先入队，出队一个就把它的孩子入队，天然按层走；
- **任务调度**：打印机、线程池、订单处理，先到先服务；
- **消息队列**：生产者把消息丢进队列，消费者慢慢取，起到削峰和解耦的作用。

![图6 队列的典型应用](images/fig6.png)

看图6左边，BFS 和层序遍历都是"出队一个，把它的孩子入队"，顺序天然一层一层。右边是任务排队，先来的先被消费者处理，高峰期的请求先在队列里待着，系统就不会被瞬间打垮。

你会发现，**队列的价值不只是"先进先出"，更是把生产和消费解耦**，让两边速度不一致时也有个缓冲。

### 复杂度

循环队列的入队、出队、peek 都是 O(1)：只改两个下标，不搬任何元素。判空判满也是 O(1)，一次取模而已。

对比普通数组队列：出队 O(n)，n 次出队 O(n²)。**从 O(n) 到 O(1)，靠的就是取模把直线掰成了环**。

### 完整代码

完整代码包含 `Queue` 接口、`CircularQueue`、`LinkedQueue` 和一个测试 `main`，需要的自取：

```java
import java.util.StringJoiner;

/**
 * @author bigsai
 */
interface Queue<T> {
    boolean enqueue(T value);   //队尾入队
    T dequeue();                //队头出队
    T peek();                   //看一眼队头，不出队
    boolean isEmpty();
    int size();
}

class CircularQueue<T> implements Queue<T> {
    private final Object[] data;
    private final int capacity;     //真实数组长度，比对外容量多 1
    private int front;              //队头，指向第一个元素
    private int rear;               //队尾，指向下一个空位
    //不存 size 计数，判空判满全靠两个指针

    public CircularQueue(int maxSize) {
        this.capacity = maxSize + 1;    //牺牲一格，专门区分空和满
        this.data = new Object[capacity];
    }

    @Override
    public boolean enqueue(T value) {
        if (isFull()) {
            return false;
        }
        data[rear] = value;                 //先放
        rear = (rear + 1) % capacity;       //再走，到尾就绕回 0
        return true;
    }

    @Override
    public T dequeue() {
        if (isEmpty()) {
            return null;
        }
        T value = (T) data[front];
        data[front] = null;                 //清掉引用，方便 GC
        front = (front + 1) % capacity;     //队头后移
        return value;
    }

    @Override
    public T peek() {
        return isEmpty() ? null : (T) data[front];
    }

    @Override
    public boolean isEmpty() {
        return front == rear;               //撞在一起就是空
    }

    public boolean isFull() {
        return (rear + 1) % capacity == front;   //留一格，rear 追不上 front
    }

    @Override
    public int size() {
        return (rear - front + capacity) % capacity;
    }

    public int frontIndex() {
        return front;
    }

    public int rearIndex() {
        return rear;
    }

    @Override
    public String toString() {
        StringJoiner joiner = new StringJoiner(", ", "[", "]");
        int count = size();
        for (int i = 0; i < count; i++) {
            joiner.add(String.valueOf(data[(front + i) % capacity]));
        }
        return joiner.toString();
    }
}

class LinkedQueue<T> implements Queue<T> {
    private static class Node<T> {
        T data;
        Node<T> next;

        Node(T data) {
            this.data = data;
        }
    }

    private Node<T> head;   //队头，出队从这里摘
    private Node<T> tail;   //队尾，入队从这里接
    private int size;

    @Override
    public boolean enqueue(T value) {
        Node<T> node = new Node<>(value);
        if (isEmpty()) {
            head = node;            //空队列，头尾都指它
        } else {
            tail.next = node;       //先接上
        }
        tail = node;                //再让尾指针后移
        size++;
        return true;
    }

    @Override
    public T dequeue() {
        if (isEmpty()) {
            return null;
        }
        T value = head.data;
        head = head.next;           //队头后移，旧节点交给 GC
        if (head == null) {
            tail = null;            //最后一个元素走了，尾指针也要清空
        }
        size--;
        return value;
    }

    @Override
    public T peek() {
        return isEmpty() ? null : head.data;
    }

    @Override
    public boolean isEmpty() {
        return size == 0;
    }

    @Override
    public int size() {
        return size;
    }

    @Override
    public String toString() {
        StringJoiner joiner = new StringJoiner(" -> ", "[", "]");
        for (Node<T> team = head; team != null; team = team.next) {
            joiner.add(String.valueOf(team.data));
        }
        return joiner.toString();
    }
}

public class QueueDemo {
    public static void main(String[] args) {
        CircularQueue<Integer> queue = new CircularQueue<>(5);   //对外容量 5，内部 6 格
        for (int i = 1; i <= 4; i++) {
            queue.enqueue(i);
            print("入队 " + i, queue);
        }
        System.out.println("出队 " + queue.dequeue() + " -> front=" + queue.frontIndex()
                + " rear=" + queue.rearIndex() + " " + queue);
        System.out.println("出队 " + queue.dequeue() + " -> front=" + queue.frontIndex()
                + " rear=" + queue.rearIndex() + " " + queue);
        queue.enqueue(5);
        print("入队 5", queue);
        queue.enqueue(6);
        print("入队 6", queue);      //rear 从 5 绕回 0
        queue.enqueue(7);
        print("入队 7", queue);      //队满
        System.out.println("再入队 8：" + (queue.enqueue(8) ? "成功" : "失败，队满了"));
        System.out.println("peek=" + queue.peek() + ", size=" + queue.size());

        System.out.println("---- 链式队列 ----");
        LinkedQueue<String> tasks = new LinkedQueue<>();
        tasks.enqueue("任务A");
        tasks.enqueue("任务B");
        tasks.enqueue("任务C");
        System.out.println("入队三个任务：" + tasks);
        System.out.println("出队 " + tasks.dequeue() + "，队头变成 " + tasks.peek() + " " + tasks);
        System.out.println("出队 " + tasks.dequeue() + " " + tasks);
        System.out.println("出队 " + tasks.dequeue() + "，isEmpty=" + tasks.isEmpty());
    }

    private static void print(String action, CircularQueue<Integer> queue) {
        System.out.println(action + " -> front=" + queue.frontIndex()
                + " rear=" + queue.rearIndex() + " " + queue);
    }
}
```

写个类测试一下看看：

> 入队 1 -> front=0 rear=1 [1]
> 入队 2 -> front=0 rear=2 [1, 2]
> 入队 3 -> front=0 rear=3 [1, 2, 3]
> 入队 4 -> front=0 rear=4 [1, 2, 3, 4]
> 出队 1 -> front=1 rear=4 [2, 3, 4]
> 出队 2 -> front=2 rear=4 [3, 4]
> 入队 5 -> front=2 rear=5 [3, 4, 5]
> 入队 6 -> front=2 rear=0 [3, 4, 5, 6]
> 入队 7 -> front=2 rear=1 [3, 4, 5, 6, 7]
> 再入队 8：失败，队满了
> peek=3, size=5
> ---- 链式队列 ----
> 入队三个任务：[任务A -> 任务B -> 任务C]
> 出队 任务A，队头变成 任务B [任务B -> 任务C]
> 出队 任务B [任务C]
> 出队 任务C，isEmpty=true

重点看 `入队 6` 那一行：rear 从 5 变成 0，队列内容仍是 3、4、5、6，**绕圈成功**。再入队 7 之后队列满了，8 被拒绝；此时 front=2、rear=1，`(1+1)%6==2`，和图3的队满状态一模一样。

链式队列那边，三个任务依次出队，最后 isEmpty 为 true，head 和 tail 都被清空了。

### 结语

到这里，队列与循环队列就介绍完了。我们从"出队搬家"的痛点出发，看到了假溢出，再用取模把数组接成环，用牺牲一格换来干净的判空判满，最后补上链式队列和几个应用。

相信你现在能手写一个循环队列，也能在面试里把"为什么牺牲一格""front 和 rear 怎么走"讲明白。代码不长，最容易翻车的却是那几个取模和判空条件，写完拿 1 到 6 手动跑一圈，比盯着看半天管用。
