# 数据结构与算法—双链表(能进能退的链表)

单链表和双链表只差一个 pre，脾气却相反：一个只能往前赶，一个随时能回头。

学过单链表的同学，大概都体验过：想找某个节点的前驱，只能从头再走一遍。就像坐上一趟只往前开的扶梯，想回头看看刚才路过谁，得先下到一楼重新上来。

单链表只能单向走，这是它天生的限制。那有没有一种链表，既能往前走，也能往后退？当然有，它就是双链表。

通过本文，一定能把双链表的增删查捋清楚，尤其是最容易写错的插入顺序。

### 单链表走不回来，咋办？

单链表的节点只有两格：`data` 和 `next`。你站在节点 3 上，知道下一个是 4，但想知道上一个是谁？没记。

想删掉节点 3，得先找到前驱节点 2，而找前驱只能从 head 重新遍历，O(n)。面试官特别爱拿"删除当前节点"来试探你是不是真懂指针。

那我遍历的时候顺手记一下前一个节点不就行了？

可以，但这只在你"正好从头走过来"时管用。如果别人甩给你一个中间节点，让你删掉它，你手里没有前驱，还是得从头找。**问题的根源不是算法不够聪明，而是节点本身没存前驱信息**。

既然缺的是信息，那就补上：给每个节点再加一个指针，指向前一个节点。这就是双链表的由来：

![图1 双链表节点三格结构](images/fig1.png)

### 三格节点：多一个 pre 就多一条退路

> 双链表(Doubly Linked List)：每个节点除数据域外，还设两个指针域，分别指向其直接前驱和直接后继。

简单的说，双链表的节点是 `pre | data | next` 三格：中间青色的 `data` 存值，左边粉色的 `pre` 指向前驱，右边粉色的 `next` 指向后继。

如果把单链表比作一张单程票，那双链表就是往返票：去的时候看 `next`，回来的时候看 `pre`。**多一个 pre，就多一条退路**。

为什么多一个指针就能"进能退"？站在任意节点上，你手里同时握着两个方向的门牌号：想往前顺着 `next` 走，想回头顺着 `pre` 走。单链表只有一张"下一站"的票，双链表两张都有。

上图下半部分是一条带头结点的双链表：head 哨兵站在最前面，tail 指着最后一个真实节点，节点之间上面一条 `next` 箭头向右，下面一条 `pre` 箭头向左。**两条箭头方向相反，这就是"能进能退"的全部秘密**。

### 结构设计：哨兵站岗，尾巴带路

先说清楚本文的版本：**带头结点 + 带尾指针**。

头结点 `head` 是一个不存数据的哨兵，永远站在最前面。它的 `next` 指向第一个真实节点，`pre` 是 null。别小看这个空节点，有了它，在第一个位置插入或删除时，前面永远有一个"人"可以牵手，不用特判。

尾指针 `tail` 指向最后一个真实节点。没有它，尾插得从头走到尾，O(n)；有了它，尾插就是 O(1)。

空链表时，`head.next`、`tail` 都是 null，`size` 是 0。三样必须同时成立，后面所有边界判断都靠它。

头结点又不存数据，白占一个节点不浪费吗？

一个节点换掉一堆 if，太划算了。你可以把 head 想成班主任：班里怎么换座位，只要班主任站在门口，谁坐第一排都不用改门牌。

结构骨架如下，接口单独抽出来，实现类叫 `DoubleLinkedList`：

```java
/**
 * 线性表接口：顺序表、双链表都能实现它
 * @author bigsai
 */
interface LinearList<T> {
    void addFirst(T value);
    void addLast(T value);
    void add(int index, T value);
    T remove(int index);
    T get(int index);
    int size();
    String forwardToString();
    String backwardToString();
}

/**
 * 带头结点、带尾指针的双链表
 * @author bigsai
 */
public class DoubleLinkedList<T> implements LinearList<T> {

    private static class Node<T> {
        T data;
        Node<T> pre;    //指向前驱
        Node<T> next;   //指向后继
        Node(T data) {
            this.data = data;
        }
    }

    private final Node<T> head;   //头结点，不存数据，永远站在最前面
    private Node<T> tail;         //尾指针，指向最后一个真实节点
    private int size;

    public DoubleLinkedList() {
        head = new Node<>(null);  //哨兵上岗
        tail = null;
        size = 0;
    }
}
```

**这里有一点需要注意**：接口平时单独一个文件、带 public；为了复制就能跑，本文把接口和实现放在同一个文件里，接口不加 public。

### 头插与尾插：两端开工

先看头插。以在 `[2, 3, 4]` 头部插入 `1` 为例，四步：
(1) `node.next = first`，新节点先牵住原来的第一个节点；
(2) `node.pre = head`，新节点回头认头结点；
(3) `head.next = node`，头结点改牵新节点；
(4) `first.pre = node`，原来的第一个节点回头认新节点。

其中 `first` 是插入前的 `head.next`，要提前存好。空链表时 `first` 是 null，第(4)步跳过，但 **tail 也要指向新节点**，不然尾指针就丢了。

具体可以看这张图：
![图2 头插法前后对比](images/fig2.png)

例如上图，插入前是 head、2、3、4，插入 1 之后，2 的 pre 也从 head 改成了 1。四步里第(4)步最容易漏，漏了会怎样？从 tail 往前遍历时，走到 head 就停了，1 这个节点在反向遍历里直接"消失"。

头插和尾插的代码为：

```java
    @Override
    public void addFirst(T value) {
        Node<T> first = head.next;
        Node<T> node = new Node<>(value);
        node.next = first;       //step1 新节点先牵住原来的第一个
        node.pre = head;         //step2 新节点回头认头结点
        head.next = node;        //step3 头结点改牵新节点
        if (first == null) {
            tail = node;         //原来是空链表，新节点就是尾巴
        } else {
            first.pre = node;    //step4 原来的第一个回头认新节点
        }
        size++;
    }

    @Override
    public void addLast(T value) {
        Node<T> node = new Node<>(value);
        node.pre = tail;         //step1 新节点回头认尾巴
        if (tail == null) {
            head.next = node;    //空链表：头结点直接牵它
        } else {
            tail.next = node;    //step2 尾巴向前牵新节点
        }
        tail = node;             //step3 tail 跟到新节点
        size++;
    }
```

尾插更简单，因为 tail 就在终点等着。在 `[1, 2]` 后面插入 `3`：
(1) `node.pre = tail`，新节点回头认尾巴；
(2) `tail.next = node`，尾巴向前牵新节点；
(3) `tail = node`，尾指针后移到新节点。
同样有边界：链表为空时没有 tail，要让 `head.next = node`，再让 tail 指过去。具体看这张图：

![图3 尾插法(带 tail)](images/fig3.png)

例如上图，插入前 tail 停在 2，插入后 tail 挪到了 3。**tail 永远指向最后一个真实节点，这个约定不能破**，否则下一次尾插就会接错地方。

### 按位插入：先连后断，四步不能乱

按位插入 `add(int index, T value)` 是把新节点放到下标 `index` 的位置。下标范围是 `[0, size]`，`index == 0` 走头插，`index == size` 走尾插，中间的情况才是重头戏。

中间插入的关键是找到两个邻居：前驱 `preNode = getNode(index - 1)`，后驱 `nextNode = preNode.next`。然后把新节点 `node` 塞进去，四步：
(1) `node.next = nextNode`；
(2) `node.pre = preNode`；
(3) `preNode.next = node`；
(4) `nextNode.pre = node`。

具体可以看这张图：
![图4 按位插入四步指针](images/fig4.png)

例如上图，在 `[0, 1, 2, 3]` 的 index=2 处插入 99：preNode 是 1，nextNode 是 2。第一步让 99 的 next 牵住 2，第二步让 99 的 pre 牵住 1，第三步让 1 的 next 改牵 99，第四步让 2 的 pre 回头认 99。四步走完，99 才算真正"入编"。

这里**需要注意**了：这四步的顺序有陷阱。第(3)步一旦执行，`preNode.next` 就从 `nextNode` 变成了 `node`，再想通过它找后驱，读到的是新节点自己。所以要么先把 `nextNode` 存进变量，要么老老实实先做第(1)步。这就是口诀"**先连后断**"的来历。

插入说白了就是插队：新来的 99 得先跟后面的人拉上手(`node.next`)，再让前面的人松开旧手来拉你(`preNode.next`)。顺序反了，后面那队人当场失联。

那是不是随便找个顺序把指针改完就行？不行，有一种很常见的错法，写成这样：

```java
    Node<T> preNode = getNode(index - 1);
    Node<T> node = new Node<>(value);
    node.next = preNode;         //错！next 指回了前驱，后驱丢了
    preNode.next.pre = node;     //后驱的 pre 被改，但没人从前面指向它
    preNode.next = node;         //前驱改牵新节点
    node.pre = preNode;
```

跑一遍你就知道厉害了：`node.next` 是 preNode，`preNode.next` 是 node，两个人你指我、我指你，成了一个小环；而原来的 nextNode 及它后面的所有节点，只有 `nextNode.pre` 指着 node，却没有任何 `next` 指向 nextNode，**后面半条链彻底失联**。

这段错代码没执行 `size++`，size 不会变，补上才虚报一个；问题是 nextNode 后半条链丢了。

正确的实现代码为：

```java
    @Override
    public void add(int index, T value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("index=" + index + ", size=" + size);
        }
        if (index == 0) {
            addFirst(value);
            return;
        }
        if (index == size) {
            addLast(value);
            return;
        }
        Node<T> preNode = getNode(index - 1);
        Node<T> nextNode = preNode.next;   //先把后驱记下来
        Node<T> node = new Node<>(value);
        node.next = nextNode;      //step1 新节点牵住后驱
        node.pre = preNode;        //step2 新节点回头认前驱
        preNode.next = node;       //step3 前驱改牵新节点
        nextNode.pre = node;       //step4 后驱回头认新节点
        size++;
    }
```

### 按位删除：两边都要松手

删除比插入少一步，但两边都得照顾到。删除下标 `index` 的节点，先 `getNode(index)` 拿到 `node`，再记住前驱 `preNode = node.pre` 和后继 `nextNode = node.next`。

(1) `preNode.next = nextNode`，前驱直接牵后驱；
(2) `nextNode.pre = preNode`，后驱回头认前驱。

具体可以看这张图：
![图5 按位删除](images/fig5.png)

例如上图，从 `[1, 99, 2, 3]` 里删掉 99：1 的 next 改成 2，2 的 pre 改成 1，99 被架空，两边的指针都不再理它。最后把被删节点的 `pre`、`next` 置空，让它安安心心被 GC 收走。

这里**需要注意**两个边界。第一，**删的如果是尾节点，nextNode 是 null**，第(2)步做不了，得把 `tail` 退回 `preNode`，不然 tail 会指向一个已经摘掉的节点；删到最后一个节点时，tail 要置 null，不能指回头结点。第二，**删头为什么不用特判**？因为 head 是头结点，被删的第一个节点的 pre 就是 head，`preNode` 永远不为 null，第(1)步照常执行。

删除和插入不一样：两边改的是不同节点的指针，先后顺序没那么讲究，但**两边都不能漏**。只改一边，正向和反向遍历就会给出两个不同的答案。

删除的代码为：

```java
    @Override
    public T remove(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("index=" + index + ", size=" + size);
        }
        Node<T> node = getNode(index);
        Node<T> preNode = node.pre;
        Node<T> nextNode = node.next;
        preNode.next = nextNode;   //step1 前驱直接牵后驱
        if (nextNode == null) {
            tail = (preNode == head) ? null : preNode;   //删光时 tail 归 null
        } else {
            nextNode.pre = preNode;   //step2 后驱回头认前驱
        }
        node.pre = null;           //被删节点断开，交给GC
        node.next = null;
        size--;
        return node.data;
    }
```

### 按位查找与完整代码

双链表的查找还是 O(n)，但可以少走一半：下标小于 `size/2` 就从头往后找，否则从 tail 往前找。**能进能退，连查找都能抄近路**。

单链表只能从头找，双链表可以从两头找，最坏还是 O(n)，但平均步数差不多砍半。这是第二个红利(省一半)。

代码在下面的 `getNode` 里，靠哪头近就从哪头出发。把上面的片段拼起来，就是完整的双链表。接口、实现、测试都在一个文件里，复制就能跑：

```java
/**
 * 线性表接口：顺序表、双链表都能实现它
 * @author bigsai
 */
interface LinearList<T> {
    void addFirst(T value);
    void addLast(T value);
    void add(int index, T value);
    T remove(int index);
    T get(int index);
    int size();
    String forwardToString();
    String backwardToString();
}

/**
 * 带头结点、带尾指针的双链表
 * @author bigsai
 */
public class DoubleLinkedList<T> implements LinearList<T> {

    private static class Node<T> {
        T data;
        Node<T> pre;
        Node<T> next;

        Node(T data) {
            this.data = data;
        }
    }

    private final Node<T> head;   //头结点，不存数据，永远站在最前面
    private Node<T> tail;         //尾指针，指向最后一个真实节点
    private int size;

    public DoubleLinkedList() {
        head = new Node<>(null);
        tail = null;
        size = 0;
    }

    @Override
    public void addFirst(T value) {
        Node<T> first = head.next;
        Node<T> node = new Node<>(value);
        node.next = first;       //step1 新节点先牵住原来的第一个
        node.pre = head;         //step2 新节点回头认头结点
        head.next = node;        //step3 头结点改牵新节点
        if (first == null) {
            tail = node;         //原来是空链表，新节点就是尾巴
        } else {
            first.pre = node;    //step4 原来的第一个回头认新节点
        }
        size++;
    }

    @Override
    public void addLast(T value) {
        Node<T> node = new Node<>(value);
        node.pre = tail;         //step1 新节点回头认尾巴
        if (tail == null) {
            head.next = node;    //空链表：头结点直接牵它
        } else {
            tail.next = node;    //step2 尾巴向前牵新节点
        }
        tail = node;             //step3 tail 跟到新节点
        size++;
    }

    @Override
    public void add(int index, T value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("index=" + index + ", size=" + size);
        }
        if (index == 0) {
            addFirst(value);
            return;
        }
        if (index == size) {
            addLast(value);
            return;
        }
        Node<T> preNode = getNode(index - 1);
        Node<T> nextNode = preNode.next;   //先把后驱记下来
        Node<T> node = new Node<>(value);
        node.next = nextNode;      //step1 新节点牵住后驱
        node.pre = preNode;        //step2 新节点回头认前驱
        preNode.next = node;       //step3 前驱改牵新节点
        nextNode.pre = node;       //step4 后驱回头认新节点
        size++;
    }

    @Override
    public T remove(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("index=" + index + ", size=" + size);
        }
        Node<T> node = getNode(index);
        Node<T> preNode = node.pre;
        Node<T> nextNode = node.next;
        preNode.next = nextNode;   //step1 前驱直接牵后驱
        if (nextNode == null) {
            tail = (preNode == head) ? null : preNode;   //删光时 tail 归 null
        } else {
            nextNode.pre = preNode;   //step2 后驱回头认前驱
        }
        node.pre = null;           //被删节点断开，交给GC
        node.next = null;
        size--;
        return node.data;
    }

    @Override
    public T get(int index) {
        return getNode(index).data;
    }

    private Node<T> getNode(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("index=" + index + ", size=" + size);
        }
        if (index < size / 2) {          //靠头近，从前往后走
            Node<T> team = head.next;
            for (int i = 0; i < index; i++) {
                team = team.next;
            }
            return team;
        } else {                         //靠尾近，从后往前走
            Node<T> team = tail;
            for (int i = size - 1; i > index; i--) {
                team = team.pre;
            }
            return team;
        }
    }

    @Override
    public int size() {
        return size;
    }

    @Override
    public String forwardToString() {
        StringBuilder sb = new StringBuilder();
        Node<T> team = head.next;
        int count = 0;
        while (team != null && count <= size) {   //count 是防环的安全带
            sb.append(team.data);
            if (team.next != null) {
                sb.append(" <-> ");
            }
            team = team.next;
            count++;
        }
        return sb.toString();
    }

    @Override
    public String backwardToString() {
        StringBuilder sb = new StringBuilder();
        Node<T> team = tail;
        int count = 0;
        while (team != null && team != head && count <= size) {
            sb.append(team.data);
            team = team.pre;
            if (team != null && team != head) {
                sb.append(" <-> ");
            }
            count++;
        }
        return sb.toString();
    }

    /**
     * 前后各数一遍，再和 size 对账，顺便看看有没有环
     */
    public String checkIntegrity() {
        int forward = 0;
        Node<T> last = null;
        Node<T> team = head.next;
        while (team != null && forward <= size) {
            last = team;
            team = team.next;
            forward++;
        }

        int backward = 0;
        team = tail;
        while (team != null && team != head && backward <= size) {
            team = team.pre;
            backward++;
        }

        boolean linkOk = true;
        Node<T> prev = head;
        team = head.next;
        int guard = 0;
        while (team != null && guard <= size) {
            if (team.pre != prev) {
                linkOk = false;
                break;
            }
            prev = team;
            team = team.next;
            guard++;
        }

        String cycle = (forward > size || backward > size) ? "有" : "无";
        return "正向节点数=" + forward + " 反向节点数=" + backward + " size=" + size
                + " tail正确=" + (last == tail) + " pre互指=" + linkOk + " 环=" + cycle;
    }

    public static void main(String[] args) {
        DoubleLinkedList<Integer> list = new DoubleLinkedList<>();
        list.addLast(1);
        list.addLast(2);
        list.addLast(3);
        list.addFirst(0);
        list.add(2, 99);
        list.addLast(4);

        System.out.println("插入后 正向: " + list.forwardToString());
        System.out.println("插入后 反向: " + list.backwardToString());
        System.out.println("插入后 " + list.checkIntegrity());

        System.out.println("remove(0) 删除: " + list.remove(0));
        System.out.println("remove(size-1) 删除: " + list.remove(list.size() - 1));
        System.out.println("remove(1) 删除: " + list.remove(1));

        System.out.println("删除后 正向: " + list.forwardToString());
        System.out.println("删除后 反向: " + list.backwardToString());
        System.out.println("删除后 " + list.checkIntegrity());
        System.out.println("get(1) = " + list.get(1));

        list.remove(0);
        list.remove(0);
        list.remove(0);
        System.out.println("清空后 " + list.checkIntegrity());
    }
}
```

写个类测试一下看看，正向、反向、size 三样一起校验：

> 插入后 正向: 0 <-> 1 <-> 99 <-> 2 <-> 3 <-> 4
> 插入后 反向: 4 <-> 3 <-> 2 <-> 99 <-> 1 <-> 0
> 插入后 正向节点数=6 反向节点数=6 size=6 tail正确=true pre互指=true 环=无
> remove(0) 删除: 0
> remove(size-1) 删除: 4
> remove(1) 删除: 99
> 删除后 正向: 1 <-> 2 <-> 3
> 删除后 反向: 3 <-> 2 <-> 1
> 删除后 正向节点数=3 反向节点数=3 size=3 tail正确=true pre互指=true 环=无
> get(1) = 2
> 清空后 正向节点数=0 反向节点数=0 size=0 tail正确=true pre互指=true 环=无

先看插入后的结果：正向 6 个、反向 6 个、size 也是 6，tail 正确、pre 互指一致、环为无。**三个数字对上，说明既没丢节点，也没成环**。

删除后同样三项对齐，`get(1)` 拿到 2，下标没算错。正向数一遍、反向数一遍、再和 size 对一下，这是检查链表有没有写坏的最快办法。清空后三项归零，tail 也变回 null。

丢了节点，正向数出来会比 size 小；成了环，遍历会停不下来。我在遍历里加了 `count <= size` 的安全带，真写坏了也能停下来报信。

### 双链表 vs 单链表：多花的指针值不值？

先看代价：每个节点多一个 `pre` 指针。64 位 JVM 上一个引用最多占 8 字节，一百万个节点就是 8MB 左右(还没算对象头，实际更多)。

再看收益，一张图就能说明白：
![图6 双链表 vs 单链表](images/fig6.png)

单链表想回头，只能从头再来，O(n)；双链表顺着 pre 一步到位，O(1)。单链表删除当前节点，得先找前驱，O(n)；双链表手里 pre、next 都有，O(1)。**这就是典型的空间换时间**。

所以选型很简单：只需要从头到尾扫一遍，用单链表，省内存；需要双向遍历、频繁删除给定节点，用双链表。JDK 的 `LinkedList`、LRU 缓存里的双向链表，都是后者的主场。

### 结语

看到这里，双链表的家底基本掏干净了：三格节点、头结点和 tail 的配合、头插尾插、四步插入、两侧删除，还有"先连后断"这条铁律。

最后再看一眼插入现场，节点 99 自己都把秘诀喊出来了：
![图7 插入时节点的心声](images/fig7.png)

“前后两位，我都打过招呼了！”话糙理不糙：插入就是让新节点和前驱、后驱都握上手，一个都不能少。

双链表真正的高光，在工程里。比如 LRU 缓存：把节点挂在双向链表上，最近用过的挪到头部，容量满了就从尾部淘汰，删除任意节点都是 O(1)。配合哈希表定位节点，就是面试里那道经典的"手写 LRU"。这部分我们放到后面的工程篇再细聊。

到这里，本文对双链表的介绍就结束了，相信你可以手写一个能进能退的双链表，也能一眼看出插入代码里的顺序问题！**指针会骗人，遍历不会**：写完插入，正向、反向各走一遍，再和 size 对个账，问题基本藏不住。
