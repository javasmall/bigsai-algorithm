# 数据结构与算法—大数运算(字符串模拟竖式，加减乘除)

假如面试官在白板上写下两行数字，每行一百位，问你加起来是多少。你下意识想开个 long，可 long 最大才 9223372036854775807，十九位就到顶了，剩下八十多位连门都进不去。

面试官要的，其实就是让你手写一个 BigInteger。大数运算听着唬人，核心却朴素得可爱：**把数字当字符串，一位一位地模拟小学竖式**。

这一篇带你手写加、减、乘，还能把除法的思路讲得明明白白。

### long 为什么不够用

> Java 的 long 是 64 位有符号整数，范围是 -2^63 到 2^63-1，也就是 -9223372036854775808 到 9223372036854775807。

简单的说，64 个二进制格，最多装下 19 位十进制数。而一个 100 位的大数，光二进制就要 333 位左右，是 long 的五倍多。

![图1 long 的 64 位 vs 100 位大数](images/fig1.png)

上图左边是 long 的 64 个格子，右边是一个 100 位大数，一位一个字符。你看，**不是精度不够，是连装都装不下**。100 位乘 100 位，结果最多 200 位，long 更是想都别想。

那把两个数都转成 double 呢？当然不可以。double 只有 53 位有效精度，十进制也就十五六位，再往后全是四舍五入出来的，看着像那么回事，其实早就是猜的了。

所以只能自己动手：**用字符串存数，用数组存中间结果，把竖式搬进代码里**。

### 竖式：一张草稿纸走天下

小学列竖式，老师反复强调三句话：右对齐、从低位算起、满十进一。这三句话，就是大数运算的全部骨架。

我习惯把进位 carry 想象成一个**没座位的小孩**：这一排坐满了、满 10 了，他就往前一排挤一个位置。这个画面会陪着我们走完加法和乘法(减法那边换了个叫 borrow 的亲戚)。

加法从最低位开始，两个数对应位相加，再加上上一位送来的 carry；减法是反着来，不够减就向高位借；乘法最像铺格子，每一对数字的乘积都有自己的"门牌号"。

**核心就一句话：计算机不会竖式，那我们就替它把竖式写成循环。**

### 大数加法

先从最简单的加法开刀。

> 给定两个字符串形式的非负整数 a 和 b，返回它们的和，结果也用字符串表示。

思路就三步：

(1) 用指针 i、j 分别指向 a、b 的最低位，也就是字符串末尾；
(2) 每一位取数字相加，再加上 carry，**本位留 sum % 10，进位给 sum / 10**；
(3) 指针一起左移，哪个数先用完就补 0，最后如果 carry 还是 1，再补一位。

拿 991 + 11 走一遍：

![图2 991 + 11 的竖式与逐位进位表](images/fig2.png)

个位 1+1=2，carry 0；十位 9+1=10，本位 0，进位 1；百位 9+0+1=10，本位 0，进位 1；三个数位都走完了，carry 还捏着 1，只能再开一位，结果 1002。图上那个红色的小 1 探出头来："我进一位，你别忘了我！"

循环条件写 `i >= 0 || j >= 0` 不就行了，为什么还要加 `carry != 0`？因为最后那次进位没有对应的数位，不加这个条件，1002 就会变成 002。**进位也是结果的一部分，别忘了它**。

具体实现代码为：

```java
public static String add(String a, String b) {
    StringBuilder sb = new StringBuilder();
    int i = a.length() - 1, j = b.length() - 1;
    int carry = 0;                         //进位，满 10 进 1
    while (i >= 0 || j >= 0 || carry != 0) {
        int x = i >= 0 ? a.charAt(i--) - '0' : 0;
        int y = j >= 0 ? b.charAt(j--) - '0' : 0;
        int sum = x + y + carry;
        carry = sum / 10;
        sb.append(sum % 10);               //先存低位，最后整体反转
    }
    return sb.reverse().toString();
}
```

代码里 i、j、carry 三个变量，和图上的标注一一对应。`a.charAt(i--) - '0'` 是把字符转成数字，写两遍就顺手了。

加法的时间复杂度是 **O(max(n, m))**，n、m 分别是两个数的位数，每个数位只扫一次；空间上要开一个结果串，也是 O(max(n, m))。

### 大数减法

加法会了，减法是不是把加号改成减号就行？坑才刚开头。加法怕忘进位，减法怕忘借位，而且借位还会"传染"：本位不够减，向高位借 1 当 10；高位自己也是 0，就得先向更高位借。更麻烦的是，小的减大的，结果是个负数。

所以第一步不是算，是**比大小**：先比长度，长度一样再逐位比字典序，保证永远是大减小，符号最后补。核心函数长这样：

```java
public static int compare(String a, String b) {
    if (a.length() != b.length()) {
        return a.length() > b.length() ? 1 : -1;
    }
    return Integer.signum(a.compareTo(b));
}
```

这里默认输入是规范的非负整数、不带前导零，否则"先比长度"这一招会被多出来的 0 骗过去。

第二步才是竖式。拿 503 - 278 走一遍：

![图3 503 - 278：连续借位](images/fig3.png)

个位 3 减 8 不够，向十位借；十位是 0，自己都揭不开锅，只好先向百位借 1 当 10，百位 5 变 4，十位变 10；十位再借 1 给个位，自己剩 9，个位变 13。于是 13-8=5，9-7=2，4-2=2，结果 225。

图里那条红色箭头，就是借位走过的路。**借位不是一次，而是一串**，写代码时 borrow 要跟着每一位走，处理完立刻清零。

具体实现代码为：

```java
public static String subtract(String a, String b) {
    if (compare(a, b) < 0) {
        return "-" + subtract(b, a);       //保证大减小，负号最后补
    }
    StringBuilder sb = new StringBuilder();
    int i = a.length() - 1, j = b.length() - 1;
    int borrow = 0;
    while (i >= 0) {
        int x = a.charAt(i--) - '0' - borrow;
        int y = j >= 0 ? b.charAt(j--) - '0' : 0;
        int diff = x - y;
        if (diff < 0) {
            diff += 10;
            borrow = 1;                    //向高位借 1 当 10
        } else {
            borrow = 0;                    //别忘了清零
        }
        sb.append(diff);
    }
    while (sb.length() > 1 && sb.charAt(sb.length() - 1) == '0') {
        sb.deleteCharAt(sb.length() - 1);  //去掉高位的 0，至少留一位
    }
    return sb.reverse().toString();
}
```

这里有个**需要注意**的坑：结果前面可能挂着前导零。比如 10123 - 10000 = 00123，直接返回就成了"零零一二三"。前导零的问题先记着，乘法讲完我们专门收拾它。

### 大数乘法

乘法乍一看最吓人：每一位都要和另一位乘一遍，进位还不一定是 1。

但换个角度就清楚了。多位数乘多位数，其实就是**一堆"一位乘一位"的乘积，各自落到该去的位置，最后统一进位**。就像快递按门牌号投递，每个乘积都有自己的 res 下标。

下标怎么定？把两个数都从右往左编号，a 的第 i 位乘 b 的第 j 位，乘积就落在 **res[i + j]**。翻译成代码，就是 `res[i+j] += a[i] * b[j]`。

![图4 123 × 45：每个乘积按 i+j 落位](images/fig4.png)

以 123 × 45 为例，a 从右往左是 3、2、1，b 从右往左是 5、4。3×5=15 落 res[0]，2×5=10 落 res[1]，1×5=5 落 res[2]；换成 4 这一行，3×4=12 也落 res[1]，和刚才的 10 挤在同一格。图上红虚线连着的两格，下标都是 1，所以要**累加**，不是覆盖。

你可能会问：这个 res 数组到底开多大？**n + m 就够了**。两个 n 位和 m 位的数相乘，结果最多 n+m 位，比如 99×99=9801，2+2 正好 4 位。开 n+m 个格子，最坏情况也装得下。

所有乘积落完位，res 里可能是一堆大于 10 的数，比如 [15, 22, 13, 4, 0]。接下来从低位往高位扫一遍，把每个格子"拍平"：

![图5 乘法进位：从低位把 res 拍平](images/fig5.png)

res[0]=15，留 5，进 1 给 res[1]，res[1] 变 23；res[1]=23，留 3，进 2 给 res[2]，res[2] 变 15；res[2]=15，留 5，进 1 给 res[3]，res[3] 变 5；res[3]=5，不用再进。最高位 res[4] 是 0，跳过。从高往低读出来就是 5535。

具体实现为：

```java
public static String multiply(String a, String b) {
    if ("0".equals(a) || "0".equals(b)) {
        return "0";                        //不判的话后面会拼出空串
    }
    int n = a.length(), m = b.length();
    int[] res = new int[n + m];            //结果最多 n+m 位
    for (int i = 0; i < n; i++) {
        int x = a.charAt(n - 1 - i) - '0'; //i 从右往左数
        for (int j = 0; j < m; j++) {
            int y = b.charAt(m - 1 - j) - '0';
            res[i + j] += x * y;           //落位：i+j
        }
    }
    for (int k = 0; k < res.length - 1; k++) {
        res[k + 1] += res[k] / 10;
        res[k] %= 10;
    }
    int top = res.length - 1;
    while (top > 0 && res[top] == 0) {
        top--;                             //最高位可能是空的
    }
    StringBuilder sb = new StringBuilder();
    for (int k = top; k >= 0; k--) {
        sb.append(res[k]);
    }
    return sb.toString();
}
```

两层循环把乘积落位，一趟循环处理进位，最后从最高位往下拼字符串。时间复杂度 **O(nm)**：每一对数字都要乘一次；空间 O(n+m)。

### 前导零，别把 00123 当答案

加法的结果不会多零，减法和乘法却会。

减法是因为按较长的位数算，高位可能一路减成 0；乘法是因为 res 开了 n+m 位，最高位常常空着。两者最后都得做同一件事：**把高位没用的 0 剪掉**。

![图6 前导零清理：00123 只留 123](images/fig6.png)

拿 10123 - 10000 来说，逐位减完是 00123，两个 0 挂在高位，不剪掉就闹笑话了。代码里从高位往下找第一个非 0，把它和后面的数字留下来即可。

但有个边界：**全是 0 的时候至少留一位**。1100 - 1100 = 0000，答案应该是 "0"，不是空串。所以循环条件里带一个 `len > 1`，这是全篇最容易漏的一个字符(漏了就会返回空气)。

### 大数除法：试商而不是硬减

加减乘都能老老实实模拟竖式，除法是不是也一样？

思想一样，但姿势要换。a ÷ b 的竖式是这么走的：从高位开始，每次"落"下一位，凑成当前的余数 r，然后找一个最大的 q，使得 b×q ≤ r，把 q 写进商，r 减去 b×q，再落下一位。

**除法的核心不是减，而是试商**：q 只可能是 0 到 9，挨个试也就十次，试中了就写下来。

那能不能把除法变成减法，从 a 里不断减 b，减到不够减为止？可以，但 a 很大时商可能有几亿，一次减一个 b，程序能跑到天荒地老。

想加速也容易：给 b 后面补 0，补一个 0 相当于一次减掉十个 b。从最大的 10 的倍数开始减，减不动了再退一位，减的次数立刻少一个数量级。这也是一种经典写法，只不过要记住：**减的一直是 b，不是别的什么数**。

还有种写法是二分试商：在当前余数范围内二分找 q，一次定位。思路都对，代码量也不小，但核心就是下面这十几行：

```java
public static String divide(String a, String b) {
    if ("0".equals(b)) {
        throw new ArithmeticException("除数不能为 0");
    }
    StringBuilder ans = new StringBuilder();
    String r = "0";                        //当前余数
    for (int i = 0; i < a.length(); i++) {
        r = r.equals("0") ? String.valueOf(a.charAt(i)) : r + a.charAt(i);  //落一位
        int q = 0;
        while (compare(r, b) >= 0) {       //试商：一位最多减 9 次
            r = subtract(r, b);
            q++;
        }
        ans.append(q);                     //这一位的商
    }
    String res = ans.toString().replaceFirst("^0+(?!$)", "");  //去掉商的前导零
    return res.isEmpty() ? "0" : res;
}
```

商的首个非 0 之前直接记 0，最后统一剪掉前导零；`r` 始终小于 `b`，所以一位最多试 9 次。你只要记住：**除法 = 逐位落下 + 试商 + 乘回去减掉**，加法、减法、乘法三块拼起来就是它。

复杂度按位算：n 位除以 m 位，商最多 n 位，每一位试商常数次，每次回代要 O(m)，合起来 O(nm) 量级。

### 番外：链表上的两数相加

字符串存大数是主流，但有些题偏偏用链表存。力扣 2 就是：每个节点存一位，**低位在表头**，正好和竖式从低位算起对上了。

![图7 力扣 2：两条链表 + 进位](images/fig7.png)

342 + 465：个位 2+5=7，十位 4+6=10 写 0 进 1，百位 3+4+1=8，结果 807，链表是 7→0→8。

第一次写这题，很多人会在"结果链表的第一个节点"上写一堆 if/else。一个能跑但啰嗦的初版是这样的：

```java
//ListNode 就是力扣的节点定义：val + next
public static ListNode addTwoNumbersVerbose(ListNode l1, ListNode l2) {
    ListNode head = null, tail = null;
    int carry = 0;
    while (l1 != null || l2 != null) {
        int sum = carry;
        if (l1 != null) { sum += l1.val; l1 = l1.next; }
        if (l2 != null) { sum += l2.val; l2 = l2.next; }
        carry = sum / 10;
        ListNode node = new ListNode(sum % 10);
        if (head == null) {
            head = node;                   //第一个节点没地方挂
        } else {
            tail.next = node;
        }
        tail = node;
    }
    if (carry != 0) {
        tail.next = new ListNode(carry);   //最后的进位别丢
    }
    return head;
}
```

能跑，但头结点要单独判空，尾巴也要单独接，稍不留神就空指针。加个**哨兵头结点**就不一样了：所有节点统一往尾插，最后返回 dummy.next，世界清净了。

```java
public static ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0), tail = dummy;
    int carry = 0;
    while (l1 != null || l2 != null || carry != 0) {
        int sum = carry;
        if (l1 != null) { sum += l1.val; l1 = l1.next; }
        if (l2 != null) { sum += l2.val; l2 = l2.next; }
        carry = sum / 10;
        tail.next = new ListNode(sum % 10);
        tail = tail.next;
    }
    return dummy.next;
}
```

力扣 445 是把高位放在表头，方向正好反过来：单链表没法从尾巴往前走，那就先压栈，或者先反转再按 2 的做法算。

### 复杂度小结

把四个运算放一起看：

| 运算 | 时间 | 空间 | 关键动作 |
|---|---|---|---|
| 加法 | O(max(n, m)) | O(max(n, m)) | 逐位加，carry |
| 减法 | O(max(n, m)) | O(max(n, m)) | 逐位减，borrow |
| 乘法 | O(nm) | O(n + m) | res[i+j] 累加 |
| 除法 | O(nm) | O(n + m) | 逐位试商 |

平方级的乘法在 100 位这个量级完全够用；真到了几万位，才需要 Karatsuba 那类分治算法，这里就不展开了。

### 完整代码与测试

把上面的方法装进一个类，main 里挑两组 20 位数、几组小数字，再用 BigInteger 对一遍答案：

```java
import java.math.BigInteger;

/**
 * @author bigsai
 */
public class BigNumber {

    //比较两个非负整数字符串：a>b 返回 1，相等 0，a<b 返回 -1
    public static int compare(String a, String b) {
        if (a.length() != b.length()) {
            return a.length() > b.length() ? 1 : -1;
        }
        return Integer.signum(a.compareTo(b));
    }

    public static String add(String a, String b) {
        StringBuilder sb = new StringBuilder();
        int i = a.length() - 1, j = b.length() - 1;
        int carry = 0;                         //进位，满 10 进 1
        while (i >= 0 || j >= 0 || carry != 0) {
            int x = i >= 0 ? a.charAt(i--) - '0' : 0;
            int y = j >= 0 ? b.charAt(j--) - '0' : 0;
            int sum = x + y + carry;
            carry = sum / 10;
            sb.append(sum % 10);               //先存低位，最后整体反转
        }
        return sb.reverse().toString();
    }

    //约定 a >= b；若 a < b，交换后给结果补个负号
    public static String subtract(String a, String b) {
        if (compare(a, b) < 0) {
            return "-" + subtract(b, a);
        }
        StringBuilder sb = new StringBuilder();
        int i = a.length() - 1, j = b.length() - 1;
        int borrow = 0;
        while (i >= 0) {
            int x = a.charAt(i--) - '0' - borrow;
            int y = j >= 0 ? b.charAt(j--) - '0' : 0;
            int diff = x - y;
            if (diff < 0) {
                diff += 10;
                borrow = 1;                    //向高位借 1 当 10
            } else {
                borrow = 0;                    //别忘了清零
            }
            sb.append(diff);
        }
        while (sb.length() > 1 && sb.charAt(sb.length() - 1) == '0') {
            sb.deleteCharAt(sb.length() - 1);  //去掉高位的 0，至少留一位
        }
        return sb.reverse().toString();
    }

    public static String multiply(String a, String b) {
        if ("0".equals(a) || "0".equals(b)) {
            return "0";
        }
        int n = a.length(), m = b.length();
        int[] res = new int[n + m];            //结果最多 n+m 位
        for (int i = 0; i < n; i++) {
            int x = a.charAt(n - 1 - i) - '0'; //i 从右往左数
            for (int j = 0; j < m; j++) {
                int y = b.charAt(m - 1 - j) - '0';
                res[i + j] += x * y;           //落位：i+j
            }
        }
        for (int k = 0; k < res.length - 1; k++) {
            res[k + 1] += res[k] / 10;
            res[k] %= 10;
        }
        int top = res.length - 1;
        while (top > 0 && res[top] == 0) {
            top--;                             //最高位可能是空的
        }
        StringBuilder sb = new StringBuilder();
        for (int k = top; k >= 0; k--) {
            sb.append(res[k]);
        }
        return sb.toString();
    }

    //除法：逐位落下，试商 0..9，乘回去再减
    public static String divide(String a, String b) {
        if ("0".equals(b)) {
            throw new ArithmeticException("除数不能为 0");
        }
        StringBuilder ans = new StringBuilder();
        String r = "0";
        for (int i = 0; i < a.length(); i++) {
            r = r.equals("0") ? String.valueOf(a.charAt(i)) : r + a.charAt(i);
            int q = 0;
            while (compare(r, b) >= 0) {
                r = subtract(r, b);
                q++;
            }
            ans.append(q);
        }
        String res = ans.toString().replaceFirst("^0+(?!$)", "");
        return res.isEmpty() ? "0" : res;
    }

    static class ListNode {
        int val;
        ListNode next;
        ListNode(int val) { this.val = val; }
    }

    //第一次写：第一个节点要特殊照顾，啰嗦但能跑
    public static ListNode addTwoNumbersVerbose(ListNode l1, ListNode l2) {
        ListNode head = null, tail = null;
        int carry = 0;
        while (l1 != null || l2 != null) {
            int sum = carry;
            if (l1 != null) { sum += l1.val; l1 = l1.next; }
            if (l2 != null) { sum += l2.val; l2 = l2.next; }
            carry = sum / 10;
            ListNode node = new ListNode(sum % 10);
            if (head == null) {
                head = node;                   //第一个节点没地方挂
            } else {
                tail.next = node;
            }
            tail = node;
        }
        if (carry != 0) {
            tail.next = new ListNode(carry);   //最后的进位别丢
        }
        return head;
    }

    //优化：哨兵头结点，if/else 全省了
    public static ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0), tail = dummy;
        int carry = 0;
        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry;
            if (l1 != null) { sum += l1.val; l1 = l1.next; }
            if (l2 != null) { sum += l2.val; l2 = l2.next; }
            carry = sum / 10;
            tail.next = new ListNode(sum % 10);
            tail = tail.next;
        }
        return dummy.next;
    }

    public static String print(ListNode head) {
        StringBuilder sb = new StringBuilder();
        while (head != null) {
            sb.append(head.val);
            if (head.next != null) {
                sb.append(" -> ");
            }
            head = head.next;
        }
        return sb.toString();
    }

    public static ListNode build(int... vals) {
        ListNode dummy = new ListNode(0), tail = dummy;
        for (int v : vals) {
            tail.next = new ListNode(v);
            tail = tail.next;
        }
        return dummy.next;
    }

    public static void main(String[] args) {
        String a = "12345678901234567890";
        String b = "98765432109876543210";
        System.out.println("a + b = " + add(a, b));
        System.out.println("b - a = " + subtract(b, a));
        System.out.println("a - b = " + subtract(a, b));
        System.out.println("a * b = " + multiply(a, b));
        System.out.println("位数：" + add(a, b).length() + " / " + multiply(a, b).length());
        System.out.println("991 + 11 = " + add("991", "11"));
        System.out.println("503 - 278 = " + subtract("503", "278"));
        System.out.println("123 * 45 = " + multiply("123", "45"));
        System.out.println("1100 - 1000 = " + subtract("1100", "1000"));
        System.out.println("1100 - 1100 = " + subtract("1100", "1100"));
        System.out.println("0 * 999 = " + multiply("0", "999"));
        System.out.println("b / a = " + divide(b, a));
        System.out.println("123456789 / 123 = " + divide("123456789", "123"));

        BigInteger x = new BigInteger(a);
        BigInteger y = new BigInteger(b);
        boolean ok = x.add(y).toString().equals(add(a, b))
                && x.subtract(y).toString().equals(subtract(a, b))
                && x.multiply(y).toString().equals(multiply(a, b))
                && y.divide(x).toString().equals(divide(b, a));
        System.out.println("BigInteger 校验：" + ok);

        System.out.println("链表 342 + 465 = " + print(addTwoNumbers(build(2, 4, 3), build(5, 6, 4))));
        System.out.println("啰嗦版结果：" + print(addTwoNumbersVerbose(build(2, 4, 3), build(5, 6, 4))));
    }
}
```

写个类测试一下看看：

> a + b = 111111111011111111100
> b - a = 86419753208641975320
> a - b = -86419753208641975320
> a * b = 1219326311370217952237463801111263526900
> 位数：21 / 40
> 991 + 11 = 1002
> 503 - 278 = 225
> 123 * 45 = 5535
> 1100 - 1000 = 100
> 1100 - 1100 = 0
> 0 * 999 = 0
> b / a = 8
> 123456789 / 123 = 1003713
> BigInteger 校验：true
> 链表 342 + 465 = 7 -> 0 -> 8
> 啰嗦版结果：7 -> 0 -> 8

对照一下：两个 20 位数相加得 21 位，最高位多出来的 1 就是最后那次进位；相乘得 40 位，正好是 20+20；b-a 和 a-b 一正一负，符号和绝对值都对得上。

### 结语

到这里，大数运算就讲完了。long 装不下的数，就交给字符串和 int 数组：加法管好 carry，减法管好 borrow 和前导零，乘法记住 `res[i+j]`，除法学会逐位试商。

竖式这东西，小学就会，搬进代码里却处处是坑——进位、借位、前导零、哨兵，一个都不能少。面试里再遇到两个一百位数，至少不用先去找 BigInteger 了(笑)。
