# 数据结构与算法—循环链表与静态链表

循环链表补的是"走到头没路"，静态链表补的是"没有指针"。

单链表从头往后走很顺，可一到尾节点，`next` 就是 `null`，路断了。想回到开头再走一遍？只能重新从 `head` 出发(像单行道走到头，迎面一堵墙)。

假如一群人围成圈报数，数到谁谁出列，再从下一个人接着数。放到单链表上，每次数到队尾都得手动绕回第一个，代码里全是特判。**循环链表就是来修这条断头路的**。通过本文，一定能轻轻松松搞定循环单链表、循环双链表和静态链表。

### 循环单链表：把尾巴接回头

思路很朴素：让**尾节点的 next 指回头结点**，整条链首尾相连，变成一个环：

![图1 循环单链表闭环](images/fig1.png)

上图里 head 是头结点(不存数据，相当于班主任)，A、B、C 是真正存数据的节点。C 的 `next` 不再指向 null，而是绕回去指向 head，红色那条回边就是闭环的关键。**整条链没有 null，只有下一站**。你可以把这条环想象成操场跑道：没有终点，只有下一圈。

**判空**：`head.next == head`。空表时没有数据节点，头结点只好自己指自己。

**遍历**：从 `head.next` 出发，走 `size` 步就停。循环链表里**没有 null 可判**，终止条件是回到起点或走够步数。如果你还写 `while (team != null)`，它会一圈一圈转到天荒地老(死循环本环了)。所以遍历模板是"先取第一个，再数着步数走"，不是"走到空为止"。

判 `team != head` 不行吗？行，但要先处理空表，而且从 head 出发和从 head.next 出发容易绕晕。工程里更稳的是**记 size，走 size 步**，简单又不死循环。

约瑟夫环就是它的天然舞台：n 个人围成环，计数器沿 `next` 走 k-1 步，删掉下一个节点，再从它的下一个继续。**环不断，报数就不停**，压根不用处理"走到尾巴"的边界。比如 n=5、k=3，出列顺序就是 3、1、5、2、4，环每删一个节点就缩短一格。这里只看循环链表怎么转，递推公式不展开。

往尾部加节点也有个小坑：新节点的 `next` 先指回 head，再让原尾节点指向新节点，最后后移 tail。前两步谁先谁后都行，但 **`tail = node` 必须放在最后**——要是先把 tail 挪到新节点，再回头改 `tail.next`，改的就是新节点自己了。空表时 tail 就是 head，这两步照样成立，不用特判。

### 判空与遍历：别找 null

空表的 `head.next` 指向自己，画出来就是一个小圈，非空表从 `head.next` 出发，走完 size 步正好回到 head：

![图2 判空与遍历终止条件](images/fig2.png)

看左边的空表，head 自己指自己，一步都不用走。右边非空表 size=3，从 A 开始数三步：A、B、C，再一步就回 head，所以**走满 size 步必须停**。这也是循环链表和单链表在代码上最不一样的地方：条件写成判 null，程序就永远停不下来。

### 循环双链表：前后都能绕

循环单链表只能单向转，想倒着走就没办法了。那就把 `pre` 也接上：**头结点的 pre 指向尾节点，尾节点的 next 指向头结点**，前后都成环：

![图3 循环双链表](images/fig3.png)

上图用了 head 和 tail 两个哨兵。往右走：`head.next` 一路到 tail；往左走：`tail.pre` 一路回 head。**判空看 `head.next == tail`**，此时 tail.pre 也等于 head。遍历时正向以 tail 为终点，反向以 head 为终点，不用判 null，也不怕绕圈。

双向的好处是删除节点时不用再找前驱。插入时先让新节点接住前后两个邻居，再让邻居反过来认它，顺序反了同样会断链。四步同双链表，首尾插入多维护两条边：

```java
node.pre = p;  node.next = p.next;   //1.新节点先接前后
p.next.pre = node;                    //2.后邻居认新节点
p.next = node;                        //3.前邻居放新节点
//首尾插入时补：head.pre = tail; tail.next = head;
```

LRU 缓存里把节点挪到表头、浏览器前进后退，用的都是这套"前后都能绕"的结构。

### 静态链表：没有指针，就用下标当指针

有些场景没有指针：早期的 BASIC、Fortran 没有指针类型；有的嵌入式环境不让随便申请内存；还有些题就要求你在数组上模拟链表。怎么办？

**用数组存节点，用下标代替指针**。两个数组并排：`data[i]` 存值，`next[i]` 存下一个节点的下标，-1 表示结束。这就是**静态链表**。next 用 -1 收尾，是因为下标从 0 开始，-1 天然不可能是合法位置；用 0 收尾也行，但 0 号位就不能存数据了：

![图4 静态链表数组结构](images/fig4.png)

上图数组下标 0 到 4，链表是 10→30→20：10 在 0 号位，next 写 1；30 在 1 号位，next 写 2；20 在 2 号位，next 写 -1，到头了。3、4 号位空闲。**下标就是指针，-1 就是 null**，节点在数组里可以乱放，靠 next 串起来。空闲格子也不是散着的，它们被一条备用链表串起来，插入时从表头摘一个，删除时再挂回去。

你可能会问：都什么年代了，谁还这么写？固定容量的内存池、不允许动态分配的场景，都会用数组加下标，**省掉指针和频繁 new 的开销**。面试手写静态链表，就是考你懂不懂链式存储。静态链表还有个特点：位置固定，但删除后槽位会复用，下标不能当稳定 ID 用。

### 静态链表的插入与删除

静态链表最舒服的一点：**插入删除只改 next 下标，数据一个都不搬**。数组插入要挪一排元素，这里不用：

![图5 静态链表插入删除前后对比](images/fig5.png)

看上图，在 10 后面插入 15，就三步：
(1) 从备用链表摘一个空闲下标 3；
(2) 把 15 写进 `data[3]`；
(3) 让 `next[3]=1` 接住原来的后继，再改 `next[0]=3` 让前驱认它。
删除 20 更简单：让 `next[1]=-1`，把 2 号位挂回备用链表。整个过程中，10、30、20 的数据格纹丝不动，旁边传来一句小小的抗议："我根本没动。"

20 的数据还留在数组里，算删掉了吗？算。链表只看**从 head 能不能走到**，没人指向它，它就已经出局了；下次插入时这个格子会被重新覆盖。

### 三种结构怎么选

| 结构 | 连接方式 | 判空 | 典型场景 |
|---|---|---|---|
| 循环单链表 | next 单向成环 | `head.next == head` | 约瑟夫环、轮询调度 |
| 循环双链表 | pre/next 双向成环 | `head.next == tail` | LRU、前进后退 |
| 静态链表 | 数组下标当指针 | `head == -1` | 内存池、固定容量、无指针环境 |

选型其实就看三件事：要不要倒着走、容量是否固定、能不能动态申请内存。**要倒着走选循环双链表，容量固定又没指针就选静态链表**，只是转圈报数，循环单链表足够。数组按下标访问是 O(1)，静态链表找第 k 个还得顺着 next 走，本质仍是链表。面试被问到这三种结构，先答判空和遍历条件，再补一句适用场景，就稳了。

### 完整代码

循环链表的遍历核心就这几行，**走 size 步**是防死循环的关键。先看遍历，再看两个类的完整实现：

```java
public void print() {
    Node<T> team = head.next;
    for (int step = 0; step < size; step++) {   //走 size 步，绝不原地打转
        System.out.print(team.data + (step == size - 1 ? "" : " -> "));
        team = team.next;
    }
    System.out.println();
}
```

两个类加上测试的完整代码，需要的自取：

```java
/**
 * @author bigsai
 */
class CircularLinkedList<T> {
    private static class Node<T> {
        T data;
        Node<T> next;
        Node(T data) { this.data = data; }
    }

    private final Node<T> head;
    private Node<T> tail;
    private int size;

    public CircularLinkedList() {
        head = new Node<>(null);
        head.next = head;       //空表：头结点自己指自己
        tail = head;
    }

    public void add(T value) {
        Node<T> node = new Node<>(value);
        node.next = head;       //新节点先接回头结点
        tail.next = node;       //原来尾巴再牵住新节点
        tail = node;            //尾指针后移
        size++;
    }

    public int size() {
        return size;
    }

    public void print() {
        Node<T> team = head.next;
        for (int step = 0; step < size; step++) {   //走 size 步，防死循环
            System.out.print(team.data + (step == size - 1 ? "" : " -> "));
            team = team.next;
        }
        System.out.println();
    }
}

class StaticLinkedList {
    private final int[] data;
    private final int[] next;   //存的是下标，不是地址
    private int head;           //第一个数据节点的下标，-1 表示空表
    private int freeHead;       //备用链表头，空闲格子串成一条链
    private int size;

    public StaticLinkedList(int capacity) {
        data = new int[capacity];
        next = new int[capacity];
        head = -1;
        size = 0;
        freeHead = 0;
        for (int i = 0; i < capacity - 1; i++) {
            next[i] = i + 1;    //空闲格子：0 -> 1 -> 2 ...
        }
        next[capacity - 1] = -1;
    }

    private int takeFree() {
        if (freeHead == -1) {
            throw new IllegalStateException("静态链表满了");
        }
        int slot = freeHead;
        freeHead = next[slot];  //备用链表头后移
        return slot;
    }

    private void giveBack(int slot) {
        next[slot] = freeHead;  //回收的格子重新挂回备用链表
        freeHead = slot;
    }

    public void insert(int value) {
        insert(value, size);    //默认追加到末尾
    }

    public void insert(int value, int pos) {
        if (pos < 0 || pos > size) {
            throw new IndexOutOfBoundsException("插入位置越界: " + pos);
        }
        int slot = takeFree();
        data[slot] = value;
        if (pos == 0) {
            next[slot] = head;
            head = slot;
        } else {
            int prev = head;
            for (int i = 0; i < pos - 1; i++) {
                prev = next[prev];
            }
            next[slot] = next[prev];   //先接后：新节点指向原来后面的节点
            next[prev] = slot;         //再断前：前一个节点改指新节点
        }
        size++;
    }

    public boolean remove(int value) {
        int prev = -1;
        int team = head;
        while (team != -1 && data[team] != value) {
            prev = team;
            team = next[team];
        }
        if (team == -1) {
            return false;              //没找到
        }
        if (prev == -1) {
            head = next[team];         //删的是第一个节点
        } else {
            next[prev] = next[team];   //前一个节点越过被删节点
        }
        giveBack(team);                //数据留在原地，格子回收
        size--;
        return true;
    }

    public void print() {
        int team = head;
        while (team != -1) {
            System.out.print(data[team] + " -> ");
            team = next[team];
        }
        System.out.println("-1");
    }
}

public class CircularStaticDemo {
    public static void main(String[] args) {
        CircularLinkedList<String> circle = new CircularLinkedList<>();
        circle.add("A");
        circle.add("B");
        circle.add("C");
        System.out.print("循环链表遍历：");
        circle.print();
        System.out.println("size = " + circle.size());

        StaticLinkedList list = new StaticLinkedList(5);
        list.insert(10);
        list.insert(30);
        list.insert(20);          //先搭出 10 -> 30 -> 20，和图4一致
        System.out.print("静态链表初始：");
        list.print();
        list.insert(15, 1);       //在 10 后面插入 15
        list.remove(20);          //删除 20
        System.out.print("插入15、删除20后：");
        list.print();
    }
}
```

写个类测试一下看看：

> 循环链表遍历：A -> B -> C
> size = 3
> 静态链表初始：10 -> 30 -> 20 -> -1
> 插入15、删除20后：10 -> 15 -> 30 -> -1

两个结果都对上了：循环链表走三步正好停在 C，静态链表删掉 20 后，30 的 next 直接变成了 -1。**改的全是 next，数据一个没挪**。

### 结语

到这里，循环链表与静态链表的介绍就结束了。循环单链表负责转圈，循环双链表负责来回，静态链表负责在没有指针的地方把链式结构搭起来。循环结构用"多接一条边"换来了转圈的便利，静态链表用"下标"换来了无指针环境下的链式操作，**本质都是拿规则换便利**。

想检验自己有没有真懂，拿 n=5、k=3 的约瑟夫环手推一遍出列顺序，再对着代码数一遍 `next` 走了几步；推得顺，判空和终止条件就不会再写错。
