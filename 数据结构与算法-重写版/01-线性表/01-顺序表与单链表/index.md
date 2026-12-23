# 数据结构与算法—顺序表与单链表(同一接口，两种实现)

假如面试官现在让你手写一个链表，只给你 index 和 value，你能保证改完指针后整条链还连着吗？

数组和链表的区别，很多人背过八股：数组查询快、链表插入删除快。可面试官只要追问一句"为什么"，不少人就卡壳了(这几乎是所有人的第一道坎)。更别说现场手写链表插入，指针一改，后半段直接失联。

面试官爱问这题，是因为它一层能问出三层：会不会用、懂不懂内存布局、能不能现场手写。

其实这俩东西一点都不玄乎，**它们只是同一张"线性表"答卷的两种写法**。通过本文，我们把接口、顺序表、单链表从头捋一遍，最后你一定能手写出这两套实现。

### 先定接口：线性表到底规定了啥？

> 线性表是由 n(n≥0)个数据元素组成的有限序列，元素之间是一对一的线性关系。

简单的说，线性表只关心"谁在谁前面"，不关心数据在内存里怎么摆。这就像去餐馆点菜，你只看菜单，不关心后厨用几口锅。

在 Java 里，这份"菜单"就是接口，也就是抽象数据类型(ADT)的思路：先约定能做哪些操作，再谈底层怎么存。我们先定义一个 `MyList<T>`，把增删改查的规矩立好：

```java
public interface MyList<T> {
    void add(T value);            //尾部追加
    void add(int index, T value); //指定位置插入
    T get(int index);             //按位查询
    T set(int index, T value);    //按位修改
    T remove(int index);          //按位删除
    int size();                   //元素个数
}
```

接口只规定"能做什么"，**顺序表和链表负责"怎么做"**。同样是 `add(1, 15)`，一个要搬一排元素，一个只改两根指针，这就是物理存储的差别。

### 顺序表：一队坐在板凳上的人

顺序表用数组实现，所有元素**挤在一块连续的内存**里，一个挨一个。具体可以看这张图：

![图1 顺序表的内存连续布局](images/fig1.png)

上图里 `data` 指向内存起点 1000，假设每个元素占 4 字节，所以下标 i 的地址就是 `1000 + i*4`。想拿 `data[2]`？直接算到 1008，一步到位。

这就是**随机访问 O(1)** 的来源：不是"找得快"，而是"根本不用找"，地址是算出来的。像电影院找座位，票上写着 5 排 8 座，你直接走过去就行，不用从第一排问起。

顺序表还需要两个变量：`data` 数组和 `size` 有效长度。注意 `size` 和 `data.length` 不是一回事，后者是容量，前者是真正装了几个(别写混了，面试真有人混)。

**尾部追加**最省事，直接 `data[size++] = value`。可数组容量有限，装满了怎么办？

那就报错呗？当然不可以。顺序表的做法是**扩容**：申请一块更大的数组，一般直接翻倍，把老元素整体搬过去，再让 `data` 指向新家。

单次扩容是 O(n)，但每翻一倍才搬一次，把账摊到前面那些 O(1) 的插入上，**追加的均摊复杂度还是 O(1)**。这跟宿舍住满了搬新楼一个道理：搬家那天很累，但平均到每一天就还好。

**中间插入**就没这么轻松了。假设现在有 `[10, 20, 30, 40]`，要在下标 1 插入 15，得先把 20、30、40 统统往后挪一格：

![图2 顺序表中间插入的元素搬移](images/fig2.png)

例如上图插入 15：第一步把 40 移到下标 4，第二步把 30 移到下标 3，第三步把 20 移到下标 2，腾出下标 1 后再放下 15。**注意要从后往前搬**，反过来先把 20 搬到下标 2，30 就被覆盖了，接着 40 也会被覆盖，最后变成 `[10,15,20,20,20]`，丢的是 30、40 两个(哭都来不及)。

为什么要搬？因为内存是连续的，下标 1 和下标 2 之间**没有缝**，不把后面的人挤开，15 根本没地方站。这也是"朴素方案"绕不过去的瓶颈。

这队坐板凳的人里，谁被挪动都要吐槽一句："我又要挪窝了！"最坏情况在下标 0 插入，后面 n 个元素全体起立，复杂度 **O(n)**。

删除同理：删掉中间某个元素，后面的元素要依次前移一格补位，复杂度也是 **O(n)**。查询 O(1)、中间插删 O(n)，顺序表的性格就这么鲜明。

### 单链表：一人一张写着下家的纸条

既然连续存储躲不开搬家，那能不能**让元素分开住，各自记住下一个是谁**？能，这就是链表。

链表的每个节点分两格：`data` 存值，`next` 存下一个节点的地址。具体长这样：

![图3 单链表节点结构](images/fig3.png)

`data` 是青格，`next` 是粉格。节点在内存里可以东一个西一个，**靠 `next` 这根线串成一条链**。这就像唐僧师徒，四个人本来各走各的，凭着"悟空记得师父"这层关系，才连成了取经队伍。

链表里有个 `head` 指针，它指向链表的第一个节点。注意，`head` 本身不是节点，它只是"起点在哪"的记录。

**头指针 vs 头结点**，这是面试的高频送分题，也是高频送命题。看下图：

![图4 带头结点与不带头结点对比](images/fig4.png)

不带头结点时，`head` 直接指向第一个有效节点。想在 0 号位插入？新节点变成第一个，**`head` 的指向必须改**；删除 0 号位也一样，`head` 要往后挪。

带头结点时，`head` 指向一个**不存有效数据的哨兵节点**，真正的第一个元素在 `head.next`。好处是：所有位置的插入删除都变成"改前驱的 next"，**`head` 永远不用动**。

哨兵就像班主任，站在队伍最前面，谁插队、谁离队，只要跟班主任打声招呼，队伍头头的位置不会乱。所以实际写代码，我更推荐**带头结点**，能省掉一堆 `if (index == 0)` 的特判。

### 头插法与尾插法

**头插法**是往链表最前面塞节点，两步就够了。具体可以看这张图：

![图5 头插法前后对比](images/fig5.png)

例如上图把 5 插到最前面：第一步 `node.next = head.next`，让新节点先拉住原来的第一个节点 10；第二步 `head.next = node`，再让 head 认下新节点。

**这两步顺序不能反**。如果先执行 `head.next = node`，原来 10 的位置就丢了，`node.next` 再也找不到它，后面整条链直接失联。

头插法写起来最爽，但有个副作用：**新节点永远排在最前面**。按 10、20、30 的顺序依次头插，最后得到的是 30→20→10。想保持顺序，就得用尾插法。

**尾插法**是把新节点接到链表末尾。最朴素的做法是从 head 一路走到最后一个节点，再接上去。可每插一个都要走一遍，插 n 个就是 O(n²)，数据一多直接拉胯。

优化的办法很简单：**再加一个 `tail` 指针，永远记住尾巴在哪**。具体可以看这张图：

![图6 带尾指针的尾插法](images/fig6.png)

例如上图插入 40：第一步 `tail.next = node`，让原来的尾巴 30 拉住新节点；第二步 `tail = node`，把尾指针挪到新尾巴上。**两步都是 O(1)**，再也不用从头找人。

当然，tail 也不是万能的：想删除尾节点，还是得从头找到它的前驱，因为单链表**没有往回指的指针**，这个问题后面交给双链表解决。

### 按位查找、插入、删除

链表没有下标地址可算，想找第 index 个节点，只能从 `head` 出发，一步一步数过去，这就是**按位查找 O(n)**。

链表不是有 `next` 吗，怎么还慢？`next` 只告诉你"下一个在哪"，没告诉你"第 5 个在哪"。就像找人接力传话，你只能一个个问过去，没法跳过中间的人。

**按位插入**分四步，我们以 `[10, 20, 30, 40]` 在下标 1 插入 15 为例：

![图7 单链表按位插入四步](images/fig7.png)

(1) 从 `head` 出发走 index 步，停在**下标 index-1 的节点**，记为 `pre`。上图 index=1，走一步停在 10。

(2) `node.next = pre.next`，让新节点 15 先牵住 20(先连)。

(3) `pre.next = node`，再让 10 牵住 15(后断)。

(4) `size++`，插入完成。此时链是 10→15→20→30→40。

还是那句：**先连后断**。第(2)步和第(3)步一旦调换，20 及后面所有节点就找不回来了。

**按位删除**更简单，找到 `pre` 之后一句 `pre.next = pre.next.next` 就完事，被删节点没人引用，交给 GC 处理。找 `pre` 要 O(n)，改指针只要 O(1)。

### 为什么快？到底选谁？

把两种结构放一起看，答案就一句话：**数组的快，快在"算地址"；链表的快，快在"改关系"**。

数组元素挨着住，第 i 个的地址能用公式直接算，所以查得快；也正因为挨着住，中间插一个就得给后来者腾位置，所以插得慢。

链表节点散着住，找第 i 个只能顺着 `next` 数，所以查得慢；但也因为散着住，插入时只要改两根指针，不用打扰任何人，所以插得快。

不过这里有个**反转**：链表插入删除是 O(1)，前提是"已经站在前驱节点上"。如果连位置都还没找到，找位置本身就要 O(n)。所以"链表插删一定比数组快"是句半截话，**脱离场景谈复杂度都是耍流氓**。

还有个现实因素：数组内存连续，CPU 缓存命中率高；链表节点东一块西一块，缓存经常扑空。所以小数据量下，`ArrayList` 往往比 `LinkedList` 还快(没想到吧)。

![图8 数组与链表对比及适用场景](images/fig8.png)

- **读多写少、频繁按下标访问**：选顺序表。查询 O(1) 的优势太难拒绝。
- **频繁在头部插入删除、元素个数变化大**：选单链表。改指针就能完成，不用整体搬家。
- **只在尾部追加**：顺序表均摊 O(1)，还不用额外存指针，通常更划算。
- **需要频繁删除尾部**：单链表要 O(n) 找前驱，得换双链表。

Java 里的 `ArrayList` 和 `LinkedList` 就是这两套思路的代表。日常业务里 `ArrayList` 出场率高得多，但面试让你手写链表时，你可不能只会 `new` 一个。

### 完整代码：接口 + 两套实现

思路捋清了，直接开撸。先看顺序表的关键方法：

```java
public void add(int index, T value) {
    if (index < 0 || index > size) {
        throw new IndexOutOfBoundsException("下标越界: " + index);
    }
    if (size == data.length) {
        grow();                      //装不下就先扩容
    }
    for (int i = size; i > index; i--) {
        data[i] = data[i - 1];       //从后往前搬，别搬反了
    }
    data[index] = value;
    size++;
}

private void grow() {
    Object[] bigger = new Object[data.length * 2];   //容量翻倍
    for (int i = 0; i < size; i++) {
        bigger[i] = data[i];
    }
    data = bigger;
}
```

链表的关键方法，带头结点加尾指针：

```java
public void addFirst(T value) {
    Node<T> node = new Node<>(value);
    node.next = head.next;   //先连：新人拉住原来的第一个
    head.next = node;        //后断：head 认下新人
    if (size == 0) {
        tail = node;         //空表插入，尾巴也是它
    }
    size++;
}

public void addLast(T value) {
    Node<T> node = new Node<>(value);
    tail.next = node;        //原来的尾巴拉住新人
    tail = node;             //尾指针后移
    size++;
}

public void add(int index, T value) {
    if (index == size) {
        addLast(value);
        return;
    }
    Node<T> pre = head;
    for (int i = 0; i < index; i++) {
        pre = pre.next;
    }
    Node<T> node = new Node<>(value);
    node.next = pre.next;    //先连后断，顺序反了就失联
    pre.next = node;
    size++;
}
```

完整代码贴出来，需要的自取。一个文件里只能有一个 public 类，所以除了 `Main`，其余类都没加 public。把下面整段存成 `Main.java` 就能跑：

```java
public class Main {
    public static void main(String[] args) {
        MyList<Integer> seq = new SeqList<>();
        MyList<Integer> link = new LinkedList<>();
        int[] data = {10, 20, 30, 40};
        for (int value : data) {
            seq.add(value);
            link.add(value);
        }
        seq.add(1, 15);
        link.add(1, 15);
        System.out.println("插入 15 后：");
        System.out.println("顺序表: " + seq);
        System.out.println("单链表: " + link);

        seq.remove(2);
        link.remove(2);
        System.out.println("删除下标 2 后：");
        System.out.println("顺序表: " + seq);
        System.out.println("单链表: " + link);
    }
}

interface MyList<T> {
    void add(T value);
    void add(int index, T value);
    T get(int index);
    T set(int index, T value);
    T remove(int index);
    int size();
}

class SeqList<T> implements MyList<T> {
    private Object[] data;
    private int size;

    public SeqList() {
        data = new Object[10];
    }

    @Override
    public void add(T value) {
        if (size == data.length) {
            grow();
        }
        data[size++] = value;
    }

    @Override
    public void add(int index, T value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("下标越界: " + index);
        }
        if (size == data.length) {
            grow();
        }
        for (int i = size; i > index; i--) {
            data[i] = data[i - 1];
        }
        data[index] = value;
        size++;
    }

    @Override
    @SuppressWarnings("unchecked")
    public T get(int index) {
        checkIndex(index);
        return (T) data[index];
    }

    @Override
    @SuppressWarnings("unchecked")
    public T set(int index, T value) {
        checkIndex(index);
        T old = (T) data[index];
        data[index] = value;
        return old;
    }

    @Override
    @SuppressWarnings("unchecked")
    public T remove(int index) {
        checkIndex(index);
        T old = (T) data[index];
        for (int i = index; i < size - 1; i++) {
            data[i] = data[i + 1];
        }
        data[--size] = null;
        return old;
    }

    @Override
    public int size() {
        return size;
    }

    private void checkIndex(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("下标越界: " + index);
        }
    }

    private void grow() {
        Object[] bigger = new Object[data.length * 2];
        for (int i = 0; i < size; i++) {
            bigger[i] = data[i];
        }
        data = bigger;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < size; i++) {
            if (i > 0) {
                sb.append(", ");
            }
            sb.append(data[i]);
        }
        return sb.append("]").toString();
    }
}

class LinkedList<T> implements MyList<T> {
    private static class Node<T> {
        T data;
        Node<T> next;

        Node(T data) {
            this.data = data;
        }
    }

    private Node<T> head;
    private Node<T> tail;
    private int size;

    public LinkedList() {
        head = new Node<>(null);   //头结点，不存有效数据
        tail = head;
    }

    @Override
    public void add(T value) {
        addLast(value);
    }

    public void addFirst(T value) {
        Node<T> node = new Node<>(value);
        node.next = head.next;     //先连：新人拉住原来的第一个
        head.next = node;          //后断：head 认下新人
        if (size == 0) {
            tail = node;
        }
        size++;
    }

    public void addLast(T value) {
        Node<T> node = new Node<>(value);
        tail.next = node;          //原来的尾巴拉住新人
        tail = node;               //尾指针后移
        size++;
    }

    @Override
    public void add(int index, T value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("下标越界: " + index);
        }
        if (index == size) {
            addLast(value);
            return;
        }
        if (index == 0) {
            addFirst(value);
            return;
        }
        Node<T> pre = head;
        for (int i = 0; i < index; i++) {
            pre = pre.next;
        }
        Node<T> node = new Node<>(value);
        node.next = pre.next;      //先连后断，顺序反了就失联
        pre.next = node;
        size++;
    }

    @Override
    public T get(int index) {
        return nodeAt(index).data;
    }

    @Override
    public T set(int index, T value) {
        Node<T> node = nodeAt(index);
        T old = node.data;
        node.data = value;
        return old;
    }

    @Override
    public T remove(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("下标越界: " + index);
        }
        Node<T> pre = head;
        for (int i = 0; i < index; i++) {
            pre = pre.next;
        }
        Node<T> del = pre.next;
        pre.next = del.next;
        if (del == tail) {
            tail = pre;            //删的是尾巴，tail 往回退
        }
        size--;
        if (size == 0) {
            tail = head;
        }
        return del.data;
    }

    @Override
    public int size() {
        return size;
    }

    private Node<T> nodeAt(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("下标越界: " + index);
        }
        Node<T> team = head.next;
        for (int i = 0; i < index; i++) {
            team = team.next;
        }
        return team;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder("[");
        Node<T> team = head.next;
        while (team != null) {
            sb.append(team.data);
            if (team.next != null) {
                sb.append(", ");
            }
            team = team.next;
        }
        return sb.append("]").toString();
    }
}
```

写个类测试一下看看：

> 插入 15 后：
> 顺序表: [10, 15, 20, 30, 40]
> 单链表: [10, 15, 20, 30, 40]
> 删除下标 2 后：
> 顺序表: [10, 15, 30, 40]
> 单链表: [10, 15, 30, 40]

### 结语

到这里，顺序表和单链表就讲完了。我们从 `MyList` 接口出发，看了顺序表怎么靠连续内存做到 O(1) 查询、又怎么因为搬家付出 O(n) 的插入代价；也看了链表怎么用 `data|next` 把散落的节点串起来，用头插、尾插、按位插删把"改指针"玩明白。相信现在的你，已经能手写顺序表和单链表了！

面试里再问"数组和链表有啥区别"，你可以先答"一个算地址，一个改关系"，再补一句"还得看场景"(稳了)。这两套代码真正的难点不在逻辑，而在指针顺序：写的时候慢半拍，把先后关系在纸上画清楚，比调试半天划算。
