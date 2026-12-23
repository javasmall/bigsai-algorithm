# 数据结构与算法—约瑟夫环(链表模拟、取余优化与递推公式)

为什么规则三岁小孩都能复述的约瑟夫环，真写起来总有人卡在"删完之后从谁开始数"？

不少人第一反应是开个循环链表一顿转，交上去直接超时。约瑟夫环就妙在这儿：**规则简单到不用解释，解法却能从 O(nm) 一路优化到 O(n)**。这一篇把三种解法一层层捋清楚，面试被问到时还能顺手讲讲递推是怎么来的。

### 约瑟夫环到底在问什么

先把题面钉死：

> n 个人围成一圈，编号 1 到 n。从 1 号开始报数，**报到 m 的人出列**；下一位重新从 1 报，直到只剩一个人。求完整出列顺序和最后剩下的人。

简单的说，这就像小时候在院子里玩的报数游戏(总有那么几个人每次都数错，然后被大家集体围观)。

拿 n=5、m=3 走一遍：1 号报 1，2 号报 2，3 号报 3，3 号出列；圈子没断，4 号接着报 1。

![图1 5 个人围成一圈，红色箭头为报数方向](images/fig1.png)

通过上图可以看到，5 号的下一位又回到 1 号。**这个"没有队尾"的结构，天生就是一条循环链表**，方法一就从这儿出发。

### 方法一：循环链表，最直接的模拟

思路没有弯弯绕：把 1 到 n 串成一个环，游标 `cur` 沿着 `next` 一路走，嘴里数 1、2、3……数到 m 就把它摘掉。

成环本身也简单：先按顺序串好，再把尾节点的 `next` 指回头节点，一句 `team.next = head` 就闭合了。

有个细节**需要注意**：单链表删除节点得先拿到前驱。所以光有 `cur` 不够，还要让 `pre` 一直跟在它屁股后面，删除时游标**少走一步**，让 `pre` 停在待删节点的前一个。

![图2 报到 3 的 3 号出列](images/fig2.png)

对着上图走第一轮：1 号报 1，2 号报 2，3 号报 3。数到 m 时，`pre` 正好停在 2 号，一句 `pre.next = cur.next` 就把 3 号跨了过去。

3 号临走还挺客气："到我了，我先走一步。"它一走，接力棒交给 4 号，计数清零。

![图3 出列后从 4 号重新报 1](images/fig3.png)

这一步最容易写错：很多人删完节点，顺手让计数器接着往下加，结果整条出列顺序全乱。**删人之后必须把 count 重置成 1**。

核心代码就这几行：

```java
while (cur.next != cur) {          //圈里还剩不止一个人
    if (count == m) {
        out.add(cur.val);          //报到 m，记录并出列
        pre.next = cur.next;       //跨过 cur，把它请出圈
        cur = pre.next;            //下一位接手
        count = 1;                 //重新从 1 报
    } else {
        pre = cur;
        cur = cur.next;
        count++;
    }
}
```

代码短，复杂度却不太客气：每出列一个人，游标最多走 m 步，一共 n-1 次出列，**总步数是 O(nm)**。

n=1e5、m=1e9 时就是 1e14 步。当然不可以这么硬转，OJ 会用一片红色提醒你超时。

### 方法二：List 模拟 + 取余，别真的转圈

瓶颈很清楚：m 比圈里人数大得多时，游标在空转。可转圈这件事，数学上不就是取余吗？

好比把一根弹簧拉直：圈里剩 4 个人、m=9，要前进 `m-1=8` 步；8 转两整圈正好回到原地，等价于 `8 % 4 = 0` 步。**先假装队伍是无限长的直线，算出位置，再对人数取模折回圈里**。

设当前从下标 `index` 开始数，下一个出列的人就在：

```java
index = (index + m - 1) % circle.size();
```

为什么是 `m-1`？因为 `index` 这个人自己就报 1，从他数到 m 只要再走 m-1 步。这个 `-1` 是全文最容易漏的字符(漏了答案整体偏一位，还特别难查)。

用 ArrayList 写完是这样：

```java
while (circle.size() > 1) {
    index = (int) ((index + (long) m - 1) % circle.size());
    out.add(circle.remove(index));
}
```

还有个隐藏福利：删掉的正好是最后一个元素时，`index` 会等于新长度，下一轮的取模会自动把它绕回 0，**不用写任何特判**。

跑完 n=5、m=3，出列顺序如下：

![图4 n=5、m=3 的完整出列顺序](images/fig4.png)

3、1、5、2 依次出列，最后剩下 4，和链表模拟的结果一模一样。

但这份快的代价在后头：ArrayList 的 `remove` 要把后面元素整体前挪，一次 O(n)，n 次就是 O(n²)；换成 LinkedList，按下标找人又是 O(n)。n 上十万，照样吃力。

### 方法三：递推公式，把大圈拆成小圈

模拟是从头演一遍，递推是**直接找前后两轮答案的关系**。关键洞察只有一句：**删掉一个人之后，剩下的圈子还是同一个游戏**。

还是 n=5、m=3，换成程序员顺手的 0 到 4 编号。第一轮删掉下标 2(也就是 3 号)，从 4 号接着数。把圈拉直，重新从 0 编号：

![图5 删掉 3 号后的重新编号](images/fig5.png)

你会发现，人一个没变，只是**每个人的编号整体挪了 m=3 位**：新编号 0 对应老下标 3，新编号 2 绕回老下标 0……而且新圈从 0 号开始报 1，和 `f(n-1,m)` 的起跑线一模一样，所以能直接套用。

凭什么挪 m 位，而不是 m-1 位？因为删掉的是第 m 个人，下一位从它后面开始报 1，所以新圈的 0 号正好落在老下标 `m % n` 上，相邻编号的**差值是一个常数 m**。

于是，只要知道 n-1 个人时幸存者的新编号 `f(n-1,m)`，加回 m 再对 n 取模，就是老圈里的下标：

```
f(n,m) = (f(n-1,m) + m) % n
f(1,m) = 0
```

这就是那个著名的递推式。**它没有模拟任何一次报数，只是把"答案的编号"一层层映射回去**。

顺着推：f(1)=0，f(2)=(0+3)%2=1，f(3)=(1+3)%3=1，f(4)=(1+3)%4=0，f(5)=(0+3)%5=3。0 起算的 3 就是 4 号，又对上了。

顺带一提，力扣剑指 Offer 62 的编号是 0 到 n-1，直接返回 `f(n,m)` 就行，不用再加 1。

写成代码，一个循环就够：

```java
long index = 0;
for (int size = 2; size <= n; size++) {
    index = (index + m) % size;
}
return (int) index + 1;      //换回 1 开始的编号
```

时间 O(n)，空间 O(1)。**从 O(nm) 到 O(n)，靠的不是更快的机器，而是换了个看问题的角度**。

### 变体一：第 k 个出列的是谁

有时题目不问最后那个，而问"第 k 个被淘汰的人"。这时把递推反过来用：第 k 个出列，等价于在只有 n-k+1 个人的圈里第一个出列，再一层层映射回大圈。

说白了就是先把前 k-1 次删除"预支"掉，让问题缩到 n-k+1 个人，找到那个圈里第一个出列的人，再把这 k-1 次编号变化补回来。

```java
int index = (m - 1) % (n - k + 1);          //小圈里第一个出列的人
for (int size = n - k + 2; size <= n; size++) {
    index = (index + m) % size;             //一圈圈映射回去
}
return index + 1;
```

比如 n=5、m=3、k=3，算出来是 5 号，和图4 里第三个出列的完全一致。复杂度 O(k)，比整套模拟便宜太多。

你可能会问：k=n 时这公式还灵吗？把 n-k+1=1 代进去，小圈只剩一个人，正好退化成求最后一个，结果一样。

### 变体二：m 特别大怎么办

两个小地方要留意：

(1) 取余要趁早。`(index + m - 1) % size` 先把 m 折进圈子大小，别真的转 m 圈；
(2) 防溢出。m 接近 `Integer.MAX_VALUE` 时，`index + m` 会翻成负数，先转 `long` 再取模。代码里的 `(long) m` 就是干这个的。

还有个边界：m=1 时人人报完 1 就出列，最后剩下的必然是 n 号。代码不特判也能跑对，但心里有这个结论，测边界时一眼就能看出结果靠不靠谱。

### 三种方法怎么选

一张表就够：

![图6 三种方法的时间、空间与适用场景对比](images/fig6.png)

**要过程就用模拟，只要答案就用递推**。面试时先写链表模拟证明你懂规则，再补一句递推公式，基本就稳了；如果还能把"删一个人、重新编号、映射回去"讲清楚，面试官多半会多看你两眼。

还有两个反直觉的点值得记一下。第一，m 很小时(比如 m=3)，O(nm) 其实只有 3n，链表模拟反而比 O(n²) 的 List 版快，**大 O 只比量级，m 的真实大小得看场景**。第二，**递推只能算出最后是谁，给不出完整出列顺序**；题目要顺序时，还是得老老实实模拟。

### 完整代码与运行结果

三种写法和两个变体拼在一起，需要的自取：

```java
import java.util.ArrayList;
import java.util.List;

/**
 * @author bigsai
 */
public class Josephus {

    /** 循环链表的节点 */
    private static class Node {
        int val;
        Node next;

        Node(int val) {
            this.val = val;
        }
    }

    /**
     * 方法一：循环链表模拟，打印出列顺序，返回最后剩下的人
     */
    public static int josephusSimulate(int n, int m) {
        Node head = new Node(1);
        Node team = head;
        for (int i = 2; i <= n; i++) {
            team.next = new Node(i);
            team = team.next;
        }
        team.next = head;             //首尾一拉，围成环

        List<Integer> out = new ArrayList<>();
        Node pre = team;              //pre 永远站在待出列节点的前一个
        Node cur = head;
        int count = 1;                //cur 正在报 1
        while (cur.next != cur) {     //圈里还剩不止一个人
            if (count == m) {
                out.add(cur.val);
                pre.next = cur.next;  //跨过 cur，把它请出圈
                cur = pre.next;
                count = 1;            //下一位重新从 1 报
            } else {
                pre = cur;
                cur = cur.next;
                count++;
            }
        }
        System.out.println("出列顺序：" + join(out));
        return cur.val;
    }

    /**
     * 方法二：List 模拟 + 取余，避免真的转圈，返回出列顺序
     */
    public static List<Integer> josephusList(int n, int m) {
        List<Integer> circle = new ArrayList<>();
        for (int i = 1; i <= n; i++) {
            circle.add(i);
        }
        List<Integer> out = new ArrayList<>();
        int index = 0;
        while (circle.size() > 1) {
            //index 自己报 1，再走 m-1 步；先转 long，防止 m 很大时加法溢出
            index = (int) ((index + (long) m - 1) % circle.size());
            out.add(circle.remove(index));
        }
        return out;
    }

    /**
     * 方法三：递推公式，返回最后剩下的人(1 开始的编号)
     */
    public static int josephusRecur(int n, int m) {
        long index = 0;               //0 编号下，只剩一个人时幸存者就是 0 号
        for (int size = 2; size <= n; size++) {
            index = (index + m) % size;   //圈子每扩一圈，编号整体往后挪 m 位
        }
        return (int) index + 1;       //换回 1 开始的编号
    }

    /**
     * 变体：返回第 k 个出列的人(1 开始的编号)
     */
    public static int kthOut(int n, int m, int k) {
        if (k < 1 || k > n) {
            throw new IllegalArgumentException("k 必须在 1 到 n 之间");
        }
        long index = (m - 1L) % (n - k + 1);   //缩到 n-k+1 人的圈，先出列的那个
        for (int size = n - k + 2; size <= n; size++) {
            index = (index + m) % size;        //一圈圈映射回原来的圈子
        }
        return (int) index + 1;
    }

    /** 把出列顺序拼成 "3 1 5 2" 的样子 */
    private static String join(List<Integer> list) {
        StringBuilder sb = new StringBuilder();
        for (int value : list) {
            sb.append(value).append(' ');
        }
        return sb.toString().trim();
    }

    public static void main(String[] args) {
        int n = 5, m = 3;
        int last = josephusSimulate(n, m);
        System.out.println("最后剩下：" + last);
        System.out.println("List 模拟出列顺序：" + join(josephusList(n, m)));
        System.out.println("递推得到：" + josephusRecur(n, m));
        System.out.println("第 3 个出列：" + kthOut(n, m, 3));
        System.out.println("m=1 时最后剩下：" + josephusRecur(n, 1));
        System.out.println("m=10 亿时 List 出列顺序：" + join(josephusList(n, 1000000000)));
        System.out.println("n=10 万、m=10 亿时递推结果：" + josephusRecur(100000, 1000000000));
    }
}
```

写个类测试一下看看：

> 出列顺序：3 1 5 2
> 最后剩下：4
> List 模拟出列顺序：3 1 5 2
> 递推得到：4
> 第 3 个出列：5
> m=1 时最后剩下：5
> m=10 亿时 List 出列顺序：5 4 1 3
> n=10 万、m=10 亿时递推结果：79266

前两行就是题目要的答案，后面几行把变体和边界都验了一遍。**m 到十亿，List 版也没转圈，眨眼就出结果**。

### 结语

到这里，约瑟夫环就讲完了。循环链表让你看清游戏怎么跑，取余模拟把空转砍掉，**公式递推才是最有学习价值的地方**，它把"演一遍"变成"算一下"，三种思路各有各的用场。

那如果报数规则改成"报到 m 的人留下、其余出列"，或者每次的 m 都在变，这套递推还成立吗？先把不变的那部分找出来，答案就离你不远了。
