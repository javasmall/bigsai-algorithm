# 数据结构与算法—堆与优先队列(上浮、下沉、建堆、堆排序、Top-K)

急诊分诊台前永远不缺人，可真要按"先来先看"排队，刚推进来的重症就得排在感冒后面(这画面想想都离谱)。普通队列只认先进先出，栈只认后进先出，它们都不认"谁更急"。

那每次来人就重新排一遍序？能算，可排序一次 O(nlogn)，来一个排一次，数据一多直接原地爆炸。我们需要一个只盯"最值"的结构：**插入 O(logn)，取最值 O(1)，删最值 O(logn)**。这就是堆，也是优先队列的底层。

**堆就像急诊分诊台**：不看你几点来，只看你病得多重；普通队列是排队买票，堆是救命优先。通过本文，你一定能手写一个能上浮、能下沉的堆，顺手把堆排序和 Top-K 也拿下。

### 堆：完全二叉树 + 父子规矩

> 堆是一棵完全二叉树：小根堆里每个节点的值都不大于它的孩子节点，大根堆里每个节点的值都不小于它的孩子节点。

"完全二叉树"这几个字很关键：除了最后一层，上面每层都塞满；最后一层必须从左往右挨着排，中间不能留空。**完全二叉树没有"歪脖子"的形态**，这也是它能直接塞进数组的底气。

按父子大小分两种：**父节点都 ≤ 孩子，叫小根堆**，堆顶最小；**父节点都 ≥ 孩子，叫大根堆**，堆顶最大。本文默认拿小根堆举例，大根堆就是把比较符号翻个面。

这里有个新手最容易误会的地方：**堆只保证父子的关系，不管兄弟谁大谁小**。比如小根堆里左孩子 7、右孩子 5 完全合法，甚至整棵树的中序遍历也不一定有序。它不负责全员排好队，只负责把"最急的那个"按在门口。

堆在内存里怎么存？不用 left/right 指针，直接一个数组。因为完全二叉树一层挨一层，中间不会留空位，按层序编号正好对应数组下标：

![图1 完全二叉树与数组的双向映射](images/fig1.png)

上图七个节点按层序放进数组，节点里的值是蓝字，旁边的小牌子是下标。树上的父子关系，在数组里就是几条算术公式：

- 下标 i 的父节点：`(i-1)/2`
- 下标 i 的左孩子：`2*i+1`
- 下标 i 的右孩子：`2*i+2`

**0-based 存储，父节点一定是 `(i-1)/2`，不是 `i/2`**。这行公式后面要反复用，写错一次，整个上浮就全乱套。比如下标 2 的父节点是 0，用 `2/2` 会认成 1，直接差辈了。

看一个具体的小根堆：

![图2 小根堆样例与父子下标公式](images/fig2.png)

上图数组是 `[1,3,2,7,5,4,8]`，根 1 最小；3 的孩子 7、5 都比它大，2 的孩子 4、8 也比它大，每一对父子都守规矩。但你看兄弟 3 和 2 是反着的，7 和 5 也是反着的——**堆允许局部乱，绝不允许父子乱**。

### 插入：siftUp 一路上浮

新元素来了，放哪儿？**先放到数组末尾**，也就是完全二叉树的最后一个位置。这样树的形状不会被破坏，顶多父子大小不合，再让它往上找位置。

上浮 siftUp 的规则就三步：

(1) 新元素放在末尾，下标记为 index；
(2) 如果 index > 0，算出父节点 `(index-1)/2`，**新元素比父节点小就交换**；
(3) 交换后 index 变成父节点下标，继续第 (2) 步；直到到根，或者父节点已经不比它大。

比如在小根堆 `[1,3,2,7,5,4,8]` 里插入 0：

![图3 插入 0 后的三步上浮](images/fig3.png)

第一步，0 放在下标 7，父节点是 `(7-1)/2=3`，值是 7，0 更小，交换；第二步，0 到了下标 3，父节点 `(3-1)/2=1`，值是 3，再换；第三步，0 到了下标 1，父节点下标是 0，值是 1，还换，0 登顶。三步走完，数组变成 `[0,1,2,3,5,4,8,7]`，依然是小根堆。

那为什么只跟父节点比，不用管兄弟？因为换上去之后，**新元素只会影响它到根这一条路径**，其他子树原来合法，现在也没被动过。上浮最多走树高，也就是 logn 步。

push 和 siftUp 的代码如下：

```java
public void push(int value) {
    if (size == data.length) {
        data = Arrays.copyOf(data, data.length * 2);   //容量翻倍，均摊O(1)
    }
    data[size] = value;   //先放到完全二叉树的最后一个位置
    siftUp(size);         //再一路上浮找自己的位置
    size++;
}

private void siftUp(int index) {
    while (index > 0) {
        int parent = (index - 1) / 2;   //0-based 的父节点，不是 index/2！
        if (data[index] >= data[parent]) {
            break;
        }
        swap(index, parent);
        index = parent;
    }
}
```

所以 push 的复杂度是 **O(logn)**，这里的 log 是树高，不是玄学。

### 删除堆顶：siftDown 末尾补位

pop 要删的是堆顶，也就是最小值。可堆顶一删，根就空了，怎么办？

当然不能把整棵树往上平移(那得搬到天荒地老)。做法很巧：**把数组末尾的元素拎到堆顶**，元素个数减一，然后让这个"临时顶班"的家伙一路往下沉，直到父子重新合法。

下沉 siftDown 的规则：

(1) 先判断堆空不空，空堆直接抛异常，**绝不能让 size 减成 -1**；
(2) 记下堆顶，把末尾元素放到下标 0，size 减一；
(3) 当前节点和左右孩子比，**挑更小的那个孩子交换**；
(4) 换到新位置后继续往下，直到没有孩子，或者自己比两个孩子都小。

拿 `[1,2,3,4,5,6,7,8,9,10]` 删堆顶走一遍：

![图4 删除堆顶后末尾补位并下沉](images/fig4.png)

取出 1，末尾的 10 补到堆顶；10 比两个孩子 2、3 都大，跟更小的 2 换；到了下标 1，又比 4、5 大，跟 4 换；再到下标 3，比 8、9 大，跟 8 换；到叶子，停。**10 从根一路沉到底，正好三次交换**，数组变成 `[2,4,3,8,5,6,7,10,9]`。被换到叶子上的 10 心里想：“我刚从末尾补上来，怎么又要往下走？”

pop 和 siftDown 也一样直白：

```java
public int pop() {
    if (isEmpty()) {
        throw new NoSuchElementException("堆为空，pop 失败");
    }
    int top = data[0];        //堆顶就是最小值，先存下来
    size--;
    data[0] = data[size];     //末尾元素补到堆顶
    siftDown(0);              //再一路下沉，把堆修好
    return top;
}

private void siftDown(int index) {
    while (true) {
        int left = index * 2 + 1;
        if (left >= size) {
            break;                  //没有孩子，到底了
        }
        int smaller = left;
        int right = left + 1;
        if (right < size && data[right] < data[left]) {
            smaller = right;        //右孩子更小，跟右孩子换
        }
        if (data[index] <= data[smaller]) {
            break;                  //比两个孩子都小，位置稳了
        }
        swap(index, smaller);
        index = smaller;
    }
}
```

pop 也是走一条根到叶的路径，复杂度 **O(logn)**；peek 只看 `data[0]`，**O(1)**。

### 建堆：从 n/2-1 开始，整体 O(n)

给一个乱序数组，怎么把它变成堆？

叶子节点自己一个人，天然就是合法的堆，不用管。真正要调整的是**最后一个非叶子节点及其前面的人**。0-based 下最后一个非叶子下标是 `n/2-1`，从这个位置往前，逐个 siftDown。

那从根开始往下调整行不行？行不通。根换下去之后，下面的子树自己还没理顺，换了也白换。**必须从下往上**，这样每次沉一个节点时，它的左右子树已经是合法的堆，沉下去才有意义。**从下往上建堆，就像包工头验收楼房**：先让最底层的班组自查，再一层层往上验收，轮到楼上时，楼下早就合格了。

拿 `[7,3,8,1,9,2,4]` 建小根堆，n=7，从 `7/2-1=2` 开始：

![图5 从 n/2-1 开始逐个下沉建堆](images/fig5.png)

i=2 是 8，孩子 2、4，跟更小的 2 换；i=1 是 3，孩子 1、9，跟 1 换；i=0 是 7，孩子 1、2，先跟 1 换，到了下标 1 又跟 3 换。最后得到 `[1,3,2,7,9,8,4]`，每个父节点都不大于孩子。

那建堆到底要多少时间？每个节点下沉最多走树高，乍一看像 O(nlogn)，但**大部分节点都在最底层，根本沉不了几步**：

![图6 建堆 O(n) 的代价直觉](images/fig6.png)

数一下：高度为 h 的节点最多有 `n/2^(h+1)` 个，每个最多沉 h 步，总代价是

`T(n) ≤ Σ h·n/2^(h+1) = (n/2)·Σ h/2^h`

而 `Σ h/2^h` 收敛到 2，所以 `T(n) < n`，**建堆是 O(n)**。上图 15 个节点的满二叉树，底层 8 个一步不用沉，顶层 1 个沉 3 步，加起来才 11 步，比 n 还小(人多的地方活儿少，很合理)。

### 堆排序：把堆顶一个个请到末尾

有了堆，排序就顺了：**建大根堆，堆顶就是全场最大**；把堆顶和末尾交换，最大值就归位到数组尾部；然后把堆的范围减一，对新堆顶 siftDown；重复到只剩一个元素。

为什么用大根堆？因为我们要从小到大排，最大值应该去末尾。如果用小根堆，最小值待在堆顶，换到末尾反而把小的扔到最后了(方向反了，白忙活)。

看 `[4,6,8,5,9]` 的堆排序：

![图7 堆排序交换堆顶与末尾并缩小范围](images/fig7.png)

先建大根堆，得到 `[9,6,8,5,4]`；9 和末尾 4 交换，9 归位，范围缩到前 4 个，4 下沉后变成 `[8,6,4,5,9]`；再换 8 和 5，8 归位，范围缩到前 3 个……一直换到只剩一个，数组就是 `[4,5,6,8,9]`。

这里**必须原地**。有的写法会开一个 O(n) 的辅助数组，把堆顶依次抄进去，最后再复制回来，那空间就是 O(n)，不能再说 O(1)。本版全程只用一个 `team` 临时变量做交换，**额外空间 O(1)**。

建堆 O(n)，之后 n-1 次交换下沉，每次 O(logn)，总复杂度 **O(nlogn)**。堆排序不稳定，相同值的相对顺序可能被打乱，这点面试常问。

### Top-K：求最大的 k 个，为什么反而用小根堆？

最后一个实战问题：数组里求最大的 k 个元素。

最容易想到的是排序后取后 k 个，O(nlogn)；或者建一个大根堆，把所有元素都塞进去，再 pop k 次，O(n+klogn)，但空间要 O(n)。数据上亿的时候，这两种都挺难受。

更好的做法是：**维护一个大小为 k 的小根堆**。堆里存"目前见过的前 k 大"，堆顶是这 k 个里**最小、最弱**的那个，**就像门卫**，专门负责守门。新元素来了，只要比堆顶大，就挤掉堆顶进去；比堆顶小，连门都进不了。

那求最大的，为什么反而不用大根堆？因为大根堆的堆顶是这 k 个里最大的，你拿新元素跟它比，赢了也说明不了什么；**小根堆的堆顶才是"前 k 大的门槛"**，比门槛高才配进来。

拿 `[3,2,1,5,6,4]`，k=2 走一遍：

![图8 小根堆维护前 k 大](images/fig8.png)

先收下 3、2，堆是 `[2,3]`；1 比堆顶 2 小，跳过；5 比 2 大，踢掉 2，堆变 `[3,5]`；6 比 3 大，踢掉 3，堆变 `[5,6]`；4 比 5 小，跳过。最后堆里就是 5、6，倒着 pop 出来得到 `[6,5]`。

每个元素最多进堆、出堆各一次，堆大小是 k，所以时间 **O(nlogk)**，空间 **O(k)**。当 k 远小于 n 时，这比 O(nlogn) 和 O(n) 空间都划算得多。

**JDK 里的 PriorityQueue**

Java 里不用每次手写，`java.util.PriorityQueue` 就是现成的堆。**它默认是小根堆**，`offer` 入队、`poll` 出队、`peek` 看队头，复杂度同样是 O(logn)、O(logn)、O(1)。

想要大根堆，传个比较器：

```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b, a));
PriorityQueue<Integer> maxHeap2 = new PriorityQueue<>(Collections.reverseOrder());
```

别写成 `(a, b) -> b - a`，两个 int 相减可能溢出，`Integer.compare` 稳一点。另外 PriorityQueue 不是线程安全的，多线程场景用 `PriorityBlockingQueue`。

面试里堆的出现频率很高：Top-K、合并 K 个有序链表、Dijkstra 的最短路径、任务调度、求中位数用两个堆对顶，背后都是这一套上浮下沉。**能手写 siftUp/siftDown，比背 API 有用得多**。

### 完整代码

把上面的片段拼起来，就是下面这个 `MinHeap`，附带原地堆排序和 Top-K。main 里把三道测试都跑了一遍：

```java
import java.util.Arrays;
import java.util.NoSuchElementException;

/**
 * @author bigsai
 */
public class MinHeap {
    private int[] data;   //数组就是完全二叉树，省掉左右指针
    private int size;     //堆里真实元素个数

    public MinHeap() {
        this(10);
    }

    public MinHeap(int capacity) {
        data = new int[Math.max(capacity, 1)];
    }

    public int size() {
        return size;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public void push(int value) {
        if (size == data.length) {
            data = Arrays.copyOf(data, data.length * 2);   //容量翻倍，均摊O(1)
        }
        data[size] = value;   //先放到完全二叉树的最后一个位置
        siftUp(size);         //再一路上浮找自己的位置
        size++;
    }

    public int pop() {
        if (isEmpty()) {
            throw new NoSuchElementException("堆为空，pop 失败");
        }
        int top = data[0];        //堆顶就是最小值，先存下来
        size--;
        data[0] = data[size];     //末尾元素补到堆顶
        siftDown(0);              //再一路下沉，把堆修好
        return top;
    }

    public int peek() {
        if (isEmpty()) {
            throw new NoSuchElementException("堆为空，peek 失败");
        }
        return data[0];
    }

    //上浮：新元素比父节点小，就和父节点换位置
    private void siftUp(int index) {
        while (index > 0) {
            int parent = (index - 1) / 2;   //0-based 的父节点，不是 index/2！
            if (data[index] >= data[parent]) {
                break;
            }
            swap(index, parent);
            index = parent;
        }
    }

    //下沉：当前节点比孩子大，就和更小的那个孩子换位置
    private void siftDown(int index) {
        while (true) {
            int left = index * 2 + 1;
            if (left >= size) {
                break;                  //没有孩子，到底了
            }
            int smaller = left;
            int right = left + 1;
            if (right < size && data[right] < data[left]) {
                smaller = right;        //右孩子更小，跟右孩子换
            }
            if (data[index] <= data[smaller]) {
                break;                  //比两个孩子都小，位置稳了
            }
            swap(index, smaller);
            index = smaller;
        }
    }

    private void swap(int i, int j) {
        int team = data[i];
        data[i] = data[j];
        data[j] = team;
    }

    @Override
    public String toString() {
        return Arrays.toString(Arrays.copyOf(data, size));
    }

    //原地堆排序：先建大根堆，再把堆顶换到末尾
    public static void heapSort(int[] arr) {
        int n = arr.length;
        for (int i = n / 2 - 1; i >= 0; i--) {
            siftDown(arr, i, n);
        }
        for (int end = n - 1; end > 0; end--) {
            swap(arr, 0, end);          //最大的堆顶归位到末尾
            siftDown(arr, 0, end);      //剩下的范围重新下沉
        }
    }

    private static void siftDown(int[] arr, int index, int heapSize) {
        while (true) {
            int left = index * 2 + 1;
            if (left >= heapSize) {
                break;
            }
            int larger = left;
            int right = left + 1;
            if (right < heapSize && arr[right] > arr[left]) {
                larger = right;
            }
            if (arr[index] >= arr[larger]) {
                break;
            }
            swap(arr, index, larger);
            index = larger;
        }
    }

    private static void swap(int[] arr, int i, int j) {
        int team = arr[i];
        arr[i] = arr[j];
        arr[j] = team;
    }

    //求前 k 大：小根堆的堆顶是这 k 个里最弱的，专门负责守门
    public static int[] topK(int[] arr, int k) {
        if (k <= 0 || arr.length == 0) {
            return new int[0];
        }
        k = Math.min(k, arr.length);
        MinHeap heap = new MinHeap(k);
        for (int value : arr) {
            if (heap.size() < k) {
                heap.push(value);
            } else if (value > heap.peek()) {
                heap.pop();
                heap.push(value);
            }
        }
        int[] result = new int[k];
        for (int i = k - 1; i >= 0; i--) {
            result[i] = heap.pop();     //pop 从小到大，倒着放就是从大到小
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println("== ① 小根堆 push 5,3,8,1,9,2 ==");
        MinHeap heap = new MinHeap();
        for (int value : new int[]{5, 3, 8, 1, 9, 2}) {
            heap.push(value);
            System.out.println("push " + value + " 后，堆数组=" + heap + "，peek=" + heap.peek());
        }
        System.out.print("连续 pop：");
        while (!heap.isEmpty()) {
            System.out.print(heap.pop() + " ");
        }
        System.out.println();

        try {
            new MinHeap().pop();
        } catch (NoSuchElementException e) {
            System.out.println("空堆保护：" + e.getMessage());
        }

        System.out.println();
        System.out.println("== ② 堆排序 [4,6,8,5,9] ==");
        int[] arr = {4, 6, 8, 5, 9};
        System.out.println("排序前：" + Arrays.toString(arr));
        heapSort(arr);
        System.out.println("排序后：" + Arrays.toString(arr));

        System.out.println();
        System.out.println("== ③ Top-2 最大 [3,2,1,5,6,4] ==");
        int[] nums = {3, 2, 1, 5, 6, 4};
        System.out.println("结果：" + Arrays.toString(topK(nums, 2)));
    }
}
```

把 main 跑起来，控制台输出如下：

> == ① 小根堆 push 5,3,8,1,9,2 ==
> push 5 后，堆数组=[5]，peek=5
> push 3 后，堆数组=[3, 5]，peek=3
> push 8 后，堆数组=[3, 5, 8]，peek=3
> push 1 后，堆数组=[1, 3, 8, 5]，peek=1
> push 9 后，堆数组=[1, 3, 8, 5, 9]，peek=1
> push 2 后，堆数组=[1, 3, 2, 5, 9, 8]，peek=1
> 连续 pop：1 2 3 5 8 9
> 空堆保护：堆为空，pop 失败
>
> == ② 堆排序 [4,6,8,5,9] ==
> 排序前：[4, 6, 8, 5, 9]
> 排序后：[4, 5, 6, 8, 9]
>
> == ③ Top-2 最大 [3,2,1,5,6,4] ==
> 结果：[6, 5]

输出和手算对得上：小根堆连续 pop 是 1 2 3 5 8 9，堆排序把 `[4,6,8,5,9]` 排成 `[4,5,6,8,9]`，Top-2 是 `[6,5]`；空堆 pop 也被异常拦住了，size 不会变成 -1。

### 结语

到这里，堆的几块拼图就齐了：数组里的父子下标、siftUp 与 siftDown、O(n) 建堆、原地堆排序，还有用小根堆守门的 Top-K。真正值得记住的是那句"只维护最值，不维护全序"，公式忘了都能靠它推回来。

练习建议：拿 `[7,3,8,1,9,2,4]` 在纸上把建堆的每一步写出来，再去刷力扣 215(数组中的第 K 个最大元素)，看能不能不用排序、只靠一个大小为 k 的小根堆通过。

两个堆求动态中位数、堆优化 Dijkstra，都是这套上浮下沉的延伸，等你刷到再回头看，会发现骨架没变。
