# 数据结构与算法—哈夫曼树与哈夫曼编码(构造、WPL 证明与压缩实现)

四个字符、一共出现 10 次，定长编码要 80 位，变长编码 19 位就装下了——差的不是算法，是给每个字符分配位数的思路。

存文本时，一个字符按字节存，固定占 8 位。省事是省事，可也真浪费：e 可能出现几万次，z 也许一次没露面，它们却住着一样大的格子(就像给全班发同样大的饭盒)。能不能让高频字符用短码、低频字符用长码？

能。这套办法 1952 年就有了，叫**哈夫曼编码**。通过本文，你一定能搞懂 WPL、构造、最优性证明，还能手写一份能编码能解码的 Java 实现。

### 先看差距：80 位和 19 位

假设一段文本只有 A、B、C、D，分别出现 1、2、3、4 次，共 10 个字符。

定长 8 位要 80 位；如果配成 A=000、B=001、C=01、D=1，总位数是 1×3 + 2×3 + 3×2 + 4×1 = 19 位：

![图1 定长编码与变长编码的位数对比](images/fig1.png)

左边齐刷刷，右边长短不一。出现 4 次的 D 只花 1 位，只出现 1 次的 A 花 3 位，位数花在刀刃上，80 位压到 19 位。

有人会说：只有 4 种字符，定长 2 位不就够了？没错，2 位定长只要 20 位，这里只省 1 位。但真实文件有 256 种字节，定长就是 8 位，**字符集越大、频率越悬殊，变长编码越划算**。

可长短不一会带来新麻烦：`001` 是 `0`、`0`、`1`，还是 `0`、`01`？切法一多，解码器就傻眼了。那随便定一套码行不行？**当然不可以**，得保证**任何一个码都不是另一个码的前缀**。这条规矩怎么保证？先放一放，先算清楚一套码的总长度。

### WPL：给一棵树算总运费

把字符放到二叉树的叶子上，频次就是叶子的**权值**，编码长度就是叶子到根的**深度**，根记第 0 层。整棵树的总代价叫**带权路径长度**，简称 WPL：

> WPL = Σ(叶子的权值 × 叶子的深度)

换成白话，WPL 就是**所有叶子“权值 × 深度”的总和**。

WPL 好比一趟快递的总运费：叶子是客户，权值是包裹数，深度是配送距离(路上要走几段)，总运费就是包裹数乘距离。包裹多的客户，当然该住得离仓库近一点。

先把这棵树的账摆出来看：

![图2 一棵深度不均的树的 WPL 计算](images/fig2.png)

图中四个叶子的深度是 1、2、3、4，WPL = 1×1 + 2×2 + 3×3 + 4×4 = 30。树合法，可最重的 4 住得最远，运费自然贵。

那为什么只算叶子？因为字符只放叶子，内部节点只是路口，不产生编码。

同一组叶子能长出很多棵树，**WPL 最小的二叉树就叫哈夫曼树**，也叫最优二叉树。下面看怎么把它造出来。

### 构造：每次挑最轻的两个合并

哈夫曼的构造很贪心：

(1) 取出**权值最小的两个**节点；
(2) 合并成新节点，**权值等于两者之和**；
(3) 把新节点**放回集合**；
(4) 重复到只剩一个节点，它就是根。

拿 1、2、3、4 走一遍：

![图3 权值 1、2、3、4 的哈夫曼树构造过程](images/fig3.png)

初始 {1, 2, 3, 4}。第一步取 1、2 合并出 3，集合变成 {3, 3, 4}；第二步取两个 3，一个新节点、一个原叶子，合并出 6，集合变成 {4, 6}；第三步取 4、6 合并出 10，集合只剩根。

图上叶子 1 喊：“我最轻，先被合并！”这不是卖萌，正是规则：**越轻的节点越早合并，通常也住得越深**。高频字符往往最后才合并，住得近，码就短。

**注意**：第二步的两个 3 权值相同、身份不同，一个是矩形，一个是圆。权值相同的节点谁先谁后，会影响树的形状；不过**形状可能不唯一，WPL 一样**。

合并的代码就三行：

```java
while (pq.size() > 1) {
    HuffmanNode first = pq.poll();          //最轻的
    HuffmanNode second = pq.poll();         //第二轻的
    pq.add(new HuffmanNode(first, second)); //合并后放回集合
}
```

你可能会嘀咕：只顾眼前最小的两个，这么鼠目寸光，凭什么全局最省？下面证明。

### 为什么它一定最省？

先约定最优树是“满”的：要是有谁只带一个孩子，把这个节点去掉，WPL 只会更小。满二叉树里，**最深的叶子一定有兄弟**。取一片最深的叶子，它的父节点有两个孩子；另一个孩子若还有后代，那后代比“最深”还深，矛盾。

设最深的一对兄弟是 a、b，深度都是 D。如果最小权值 x、y 已经在这对兄弟里，那正好；否则依次把 x、y 换进来。先看 x 和 a 交换，设 x 原来的深度是 dx，WPL 的变化是：

> D·wx + dx·wa − (D·wa + dx·wx) = (D − dx)(wx − wa) ≤ 0

因为 D ≥ dx，wx ≤ wa。也就是说，**把更轻的叶子往深处挪，WPL 只会变小或不变**。y 也照同样办法换到 b 的位置。

如果原树已经最优，WPL 不可能再小，只能相等。于是**一定存在一棵最优树，让最小两个权值待在最深的那对兄弟位置上**。

再把这对兄弟“捏”成一个叶子，权值为 wx+wy，叶子少一个。原来的 x、y 比新叶子多走一层，所以：

> 原树 WPL = 新树 WPL + (wx + wy)

差值固定，“对新问题最优”和“对原问题最优”就等价了。写成递推更清楚：设 OPT(n) 是 n 个叶子的最小 WPL，则 OPT(n) = OPT(n-1) + wx + wy。哈夫曼的 WPL 满足同一个递推，边界 n=2 时两片叶子深度都是 1，WPL = wx+wy，正好相等。归纳下去，每一步都最优。

如果真有一棵树比哈夫曼更省，它也能被改造成“最小两个在最深处”再合并，规模缩小后继续对齐，最后只能和哈夫曼一样，**矛盾**。

这就是交换论证：不是“看起来合理”，而是“更优会推出矛盾”。面试被问“为什么每次合并最小的”，讲这段比背结论管用。

### 编码：左 0 右 1，字符只住叶子

树建好，编码就顺手了：从根出发，**左走记 0，右走记 1**，到叶子把路径连起来，就是该字符的编码。

编码直接长在树上，看图最直观：

![图4 构造完成的哈夫曼树与编码表](images/fig4.png)

图中 D 在根右边，码是 1；C 走“左、右”，码是 01；A 是 000，B 是 001。WPL = 1×3 + 2×3 + 3×2 + 4×1 = 19，比刚才那棵省了 11 位。

**图 4 按频次 1、2、3、4 画，代码主测试按 2、3、4、5**；左右子树可以互换，所以码表不唯一——图 4 和代码输出的 0/1 方向可能正好相反，但两套都是最优的，别以为代码写错了。

**WPL 不只是抽象指标，它正好等于这 10 个字符编码后的总位数**。最小化 WPL，就是最小化压缩后的体积。

那字符为什么只能放叶子？先不管权值，只看形状：

![图5 字符放内部节点会破坏前缀性质](images/fig5.png)

看左边反例：A 放内部节点，A=0、B=00、C=01、D=1。此时 `001` 有两种切法：A+C(0+01)，或 B+D(00+1)。解码器只有 0/1，没有“该切哪儿”的说明书。

右边字符全在叶子上：A=000、B=001、C=01、D=1。**叶子没有后代，任何码都不会成为另一个码的前缀**，`001` 只能走到 B。

内部节点只能摊手：“我只是个路口，别在我这儿下结论。”

### 编解码：一个查表，一个走树

编码很直接：拆字符，逐个查表，把 0/1 拼起来。解码相反：从根出发，读一位走一步，**到叶子就输出，然后回根**。整个流程如图：

![图6 编码与解码的完整流程](images/fig6.png)

拿 `ABAC` 走一遍。A=000、B=001、C=01，编码是 `000 001 000 01`，拼起来 `00000100001`，共 11 位。

解码：前三位 `000` 到 A，输出并回根；`001` 到 B；`000` 到 A；`01` 到 C。原串回来了。

那解码时怎么知道一个字符到哪儿结束？**根本不用知道长度**。前缀性质保证走到叶子不会“走过头”；如果读完还停在内部节点，说明这串 0/1 不完整，报错即可。解码的关键就这一句：

```java
if (team.isLeaf()) {
    sb.append(team.ch);
    team = root;   //输出完一个字符，回到根等下一位
}
```

**注意**：输出完必须把 team 拨回 root；忘了这一步，下一个字符就会拿叶子当起点，直接空指针。

### 完整代码与真实输出

把节点、构造、编码、解码、WPL 串起来，拿 `AABBBCCCCDDDDD` 测一遍，整份代码贴在下面：

```java
import java.util.*;

/**
 * @author bigsai
 */
public class HuffmanCoding {
    private static class HuffmanNode {
        char ch;              //叶子存字符，内部节点用 '\0'
        int weight;           //叶子存频次，内部节点存左右之和
        HuffmanNode left;
        HuffmanNode right;

        HuffmanNode(char ch, int weight) {
            this.ch = ch;
            this.weight = weight;
        }

        HuffmanNode(HuffmanNode left, HuffmanNode right) {
            this.ch = '\0';
            this.weight = left.weight + right.weight;
            this.left = left;
            this.right = right;
        }

        boolean isLeaf() {
            return left == null && right == null;
        }
    }

    private HuffmanNode root;
    private Map<Character, String> codes = new HashMap<>();

    public void buildTree(Map<Character, Integer> freq) {
        PriorityQueue<HuffmanNode> pq = new PriorityQueue<>(
                (a, b) -> a.weight != b.weight ? Integer.compare(a.weight, b.weight)
                                               : Character.compare(a.ch, b.ch)); //权值相同按字符排，结果可复现
        for (Map.Entry<Character, Integer> e : freq.entrySet()) {
            pq.add(new HuffmanNode(e.getKey(), e.getValue()));
        }
        while (pq.size() > 1) {
            HuffmanNode first = pq.poll();          //最轻的
            HuffmanNode second = pq.poll();         //第二轻的
            pq.add(new HuffmanNode(first, second)); //合并后放回集合
        }
        root = pq.poll();
        codes = buildCodes(root);
    }

    public Map<Character, String> buildCodes(HuffmanNode root) {
        Map<Character, String> result = new HashMap<>();
        buildCodes(root, "", result);
        return result;
    }

    private void buildCodes(HuffmanNode node, String path, Map<Character, String> result) {
        if (node == null) {
            return;
        }
        if (node.isLeaf()) {
            result.put(node.ch, path.isEmpty() ? "0" : path); //只有一个字符时兜底
            return;
        }
        buildCodes(node.left, path + "0", result);   //左 0
        buildCodes(node.right, path + "1", result);  //右 1
    }

    public String encode(String s, Map<Character, String> codes) {
        StringBuilder sb = new StringBuilder();
        for (char c : s.toCharArray()) {
            String code = codes.get(c);
            if (code == null) {
                throw new IllegalArgumentException("字符 " + c + " 不在编码表里");
            }
            sb.append(code);
        }
        return sb.toString();
    }

    public String decode(String bits, HuffmanNode root) {
        if (root.isLeaf()) {   //只有一个字符时，0 的个数就是字符个数
            StringBuilder sb = new StringBuilder();
            for (char bit : bits.toCharArray()) {
                if (bit != '0') {
                    throw new IllegalArgumentException("非法二进制位: " + bit);
                }
                sb.append(root.ch);
            }
            return sb.toString();
        }
        StringBuilder sb = new StringBuilder();
        HuffmanNode team = root;
        for (char bit : bits.toCharArray()) {
            if (bit == '0') {
                team = team.left;
            } else if (bit == '1') {
                team = team.right;
            } else {
                throw new IllegalArgumentException("非法二进制位: " + bit);
            }
            if (team.isLeaf()) {
                sb.append(team.ch);
                team = root;   //输出完一个字符，回到根等下一位
            }
        }
        if (team != root) {
            throw new IllegalArgumentException("编码不完整，尾巴多出几位");
        }
        return sb.toString();
    }

    public int wpl() {
        return wpl(root, 0);
    }

    private int wpl(HuffmanNode node, int depth) {
        if (node == null) {
            return 0;
        }
        if (node.isLeaf()) {
            return node.weight * depth;   //叶子：权值 × 深度
        }
        return wpl(node.left, depth + 1) + wpl(node.right, depth + 1);
    }

    public boolean checkPrefixFree() {
        List<String> list = new ArrayList<>(codes.values());
        for (int i = 0; i < list.size(); i++) {
            for (int j = 0; j < list.size(); j++) {
                if (i != j && list.get(j).startsWith(list.get(i))) {
                    return false;
                }
            }
        }
        return true;
    }

    public HuffmanNode root() {
        return root;
    }

    public Map<Character, String> getCodes() {
        return codes;
    }

    public static void main(String[] args) {
        String text = "AABBBCCCCDDDDD";
        Map<Character, Integer> freq = new TreeMap<>();
        for (char c : text.toCharArray()) {
            freq.merge(c, 1, Integer::sum);
        }
        System.out.println("原串: " + text + "，长度 " + text.length());
        System.out.println("频率: " + freq);

        HuffmanCoding huffman = new HuffmanCoding();
        huffman.buildTree(freq);
        Map<Character, String> codeMap = new TreeMap<>(huffman.getCodes());
        System.out.println("编码表: " + codeMap);

        System.out.println();
        int sum = 0;
        for (Map.Entry<Character, Integer> e : freq.entrySet()) {
            String code = codeMap.get(e.getKey());
            int part = e.getValue() * code.length();
            sum += part;
            System.out.println(e.getKey() + " 频次" + e.getValue() + " 编码" + code
                    + " 码长" + code.length() + " 贡献" + part);
        }
        System.out.println("WPL 合计: " + sum + "（与 wpl() 一致: " + (huffman.wpl() == sum) + "）");

        System.out.println();
        String bits = huffman.encode(text, codeMap);
        System.out.println("编码: " + bits + "，共 " + bits.length() + " 位");
        String back = huffman.decode(bits, huffman.root());
        System.out.println("解码: " + back);
        System.out.println("还原成功: " + back.equals(text));
        System.out.println("前缀无歧义: " + huffman.checkPrefixFree());

        int asciiBits = text.length() * 8;
        System.out.println("按 ASCII 8 位存储需 " + asciiBits + " 位，压缩率 "
                + String.format("%.1f%%", 100.0 * bits.length() / asciiBits)
                + "，省下 " + String.format("%.1f%%", 100.0 * (asciiBits - bits.length()) / asciiBits));
    }
}
```

跑一遍，输出是这样的：

> 原串: AABBBCCCCDDDDD，长度 14
> 频率: {A=2, B=3, C=4, D=5}
> 编码表: {A=110, B=111, C=10, D=0}
>
> A 频次2 编码110 码长3 贡献6
> B 频次3 编码111 码长3 贡献9
> C 频次4 编码10 码长2 贡献8
> D 频次5 编码0 码长1 贡献5
> WPL 合计: 28（与 wpl() 一致: true）
>
> 编码: 1101101111111111010101000000，共 28 位
> 解码: AABBBCCCCDDDDD
> 还原成功: true
> 前缀无歧义: true
> 按 ASCII 8 位存储需 112 位，压缩率 25.0%，省下 75.0%

输出里几个关键点：编码表是 A=110、B=111、C=10、D=0；WPL 是 28，编码结果也正好 28 位；解码还原成功；前缀检查 true。

你可能会发现：28 位和 2 位定长一模一样。没错，这组频率 2、3、4、5 太接近，长短码一平均，正好还是 2 位。**哈夫曼不保证“逢编码必变短”，它保证的是“这组频率下 WPL 最小”**；频率越悬殊，短码越占便宜。

文件压缩说穿了就是把每个字符换成码写进去，读的时候再沿树走回来。压缩率 = 编码后位数 / 原始位数，这里 28 / 112 = 25%，省下 75%。

ZIP、JPEG、HTTP/2 的头部压缩里都有哈夫曼的身影，不过实际压缩还要存码表或树，小文件可能倒贴(工程上的取舍)。

复杂度：n 个节点入堆、n-1 次合并，每次 O(logn)，构造 O(nlogn)；编码 O(m)，m 是文本长度；解码 O(位数)。空间 O(n)。n 上了百万，logn 也就二十来次，堆的开销压得住。

### 结语

到这里，哈夫曼这条线就走通了：WPL 定标准，贪心构造出树，交换论证兜住最优性，左 0 右 1 换来前缀码，最后编解码跑通。

面试里遇到"哈夫曼为什么不会歧义"以及"为什么每次合并最小的"这类问题，从叶子、深度、WPL 一路讲下来就行，比背结论稳。

再往深还有自适应哈夫曼、算术编码、范诺编码这些变体，思路各不相同，这里先不展开，等你真要做压缩时再回头翻。
