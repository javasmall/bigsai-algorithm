# 数据结构与算法—字典树与01-Trie(前缀查询、最大异或)

上一篇我们给字符串算了指纹，这一篇换个思路：把公共前缀合并成一条路。

再看一个场景：你在搜索框敲了 `ca`，下面立马冒出 cat、car 一堆候选词。有没有想过，这一堆词是怎么瞬间捞出来的？

假如面试官问：给你一百万个单词，怎么快速判断"有没有以 ab 开头的"？很多人第一反应是 HashMap。查完整的 "ab" 确实快，但"以 ab 开头"它真不会——哈希表摊摊手："整张脸我才认，半张脸别找我。"(它也很委屈，哈希只认整个 key)

硬扫一遍呢？一百万个单词从头比，搜索框每敲一个键扫一次，用户字还没打完，服务器先累哭了。**字典树就是专门治"前缀"这毛病的数据结构**：把公共前缀合并成一条路，查前缀就是走一条路，走得到就有。通过本文，你能手写 Trie，搞懂数组版和 HashMap 版怎么选，还能用 01-Trie 拿下最大异或对。

### 字典树长啥样？

> 字典树(Trie)，又称前缀树，是一种多叉树结构。根节点不存字符，除根外每个节点对应一个字符；从根到某节点的路径拼起来，就是该节点代表的字符串。

简单的说，**它就是一本按字母逐层分叉的字典**。查 cat，先翻到 c，再翻 a，再翻 t，一层层往下，不用把整本字典从头翻到尾。这就像手机通讯录按拼音首字母分组，先找 C，再找 a，范围越缩越小。

(通讯录里每个名字是整条存的，Trie 更狠，把每个字符拆成一层，所以才能在前缀上做文章。)

它有三个关键性质：
- 根节点不装字符，只是为了兜住所有单词；
- 每条边是一个字符，从根走到某节点，路径拼起来就是它的前缀；
- 每个节点有个 isEnd，标记"这里是不是某个单词的结尾"。

插入 cat、car、dog 之后，树长这样：
![图1 插入 cat/car/dog 后的字典树](images/fig1.png)

对着图看：cat 和 car 的前两个字符都是 ca，所以共用 c→a 这条链，到第三个字符才分叉成 t 和 r；dog 走 d→o→g。**公共前缀只存一份，这就是 Trie 的看家本领**。红圈节点 isEnd=true，表示单词在这里结束。

节点上为什么不直接存整个单词？其实也很容易，每个节点都存整串，cat 和 car 还是得各存一份 "ca"，前缀又重复了；拆成一个字符一层，**重复的前缀天然合并**，查询也能一个字符一个字符地停。

### 插入：没有就建，有就复用

插入就是牵着单词从根往下走：
(1) 取当前字符，在节点的孩子里找；
(2) **有就复用，没有就新建**一个节点接上；
(3) 字符走完，把最后一个节点的 isEnd 置为 true。

以插入 cat 为例，树一开始只有一个根节点，具体过程如图：
![图2 插入 cat 的逐字符过程](images/fig2.png)

上图三步：第一步读到 c，根下没有，新建；第二步读到 a，c 下没有，新建；第三步读到 t，新建 t，并把 isEnd 置为 true。红色就是本步新建的节点。

具体实现代码为：

```java
public void insert(String word) {
    TrieNode node = root;
    for (int i = 0; i < word.length(); i++) {
        char ch = word.charAt(i);
        if (!node.children.containsKey(ch)) {
            node.children.put(ch, new TrieNode());   //没有就新建
        }
        node = node.children.get(ch);                //有就复用，继续往下
    }
    node.isEnd = true;   //最后一个节点打上"单词结束"标记
}
```

如果先插 cat 再插 car，走到 c、a 时节点都已存在，直接复用，只在 r 处新建——这就是图1里 ca 只存一份的原因。

再补一个容易忽略的细节：先插 do 再插 dog，do 的 isEnd 已经是 true，dog 继续往下建 g，互不影响。**一个节点可以既是单词结尾，又是更长单词的中间站**。

### 查询：走得到，不等于是个词

查询分两种，很多人第一次写就栽在这里。

**查完整单词**：从根往下走，字符缺一个就 false；全程走通还不算完，最后要看 isEnd。**查前缀**：同样往下走，走得通就 true，**压根不看 isEnd**。

具体看这张图，左边查 car，右边查 ca：
![图3 查询 car 与 ca](images/fig3.png)

左边 c→a→r 一路都有，r 的 isEnd=true，返回 true。右边 c→a 也走得通，但 a 的 isEnd=false(它只是 cat、car 的半截)，所以 **search("ca") 是 false，startsWith("ca") 才是 true**。

你可能会问：ca 明明走得到，凭什么不算查到？其实也很容易，"路径存在"只说明有这么个前缀，**"是不是一个词"得由 isEnd 说了算**。就像通讯录里有个分组叫 ca，不代表真有个联系人叫 ca(分组和联系人能是一回事嘛)。

代码：

```java
public boolean search(String word) {
    TrieNode node = root;
    for (int i = 0; i < word.length(); i++) {
        node = node.children.get(word.charAt(i));
        if (node == null) {
            return false;
        }
    }
    return node.isEnd;   //走到底还不够，必须是单词结尾
}

public boolean startsWith(String prefix) {
    TrieNode node = root;
    for (int i = 0; i < prefix.length(); i++) {
        node = node.children.get(prefix.charAt(i));
        if (node == null) {
            return false;
        }
    }
    return true;   //前缀走得通就算存在
}
```

两段只差最后一行，语义却差了一个 isEnd。**面试手写 Trie，八成就在这里挖坑**。复杂度也顺手说了：插入、查询都是 O(L)，L 是单词长度，和词典里有多少单词没关系。一百万单词的词典，查一个 5 个字母的词，最多走 5 步。

### 数组版 vs HashMap 版：快与省的取舍

上面用的是 HashMap。其实孩子表有两种常见写法。

**数组版 children[26]**：每个节点固定开 26 个格子，'a' 放 0 号，'b' 放 1 号……查孩子一次下标访问，快得没话说。可每个节点都背 26 个格子，哪怕只有一个孩子，剩下 25 个也空着(典型的买一栋楼只住一间)。

**HashMap 版**：只存真实出现的字符，空的压根不占位，字符集再大也不怕；代价是找孩子要算哈希，常数比数组大一点。

空间上，节点总数**不超过所有单词长度之和 + 1**：公共前缀只存一份，所以通常比总长还少，cat、car 就共用一个 ca。数组版每个节点再乘 26 个引用，HashMap 版只乘真实分支，差距一眼可见。

两种结构对比：
![图4 children 数组与 HashMap 实现对比](images/fig4.png)

左边 26 个槽只用了 c 一个，右边只挂 c 这一条真边，空位一个没有。

怎么选？给你一个简单的判断：
- 字符集小且固定，比如小写字母、数字、0/1，用数组，**拿空间换速度**；
- 字符集大，比如汉字、ASCII 全集、URL，或者节点很稀疏，用 HashMap，**拿一点速度换空间**；
- 刷题追求极限速度，26 个字母就老老实实数组。

有没有两全其美的办法？其实也有，比如按需扩容的孩子表、有序数组加二分，但那是工程优化，先把这两种吃透，面试足够用。

### 01-Trie：把整数变成 0/1 的路

字典树存字符，如果"字符"只有 0 和 1 呢？这就是 **01-Trie**：把整数按二进制位从高到低拆开，建一棵每个节点最多两条边的树。它最经典的用途是**最大异或对**：给一个数组，任选两个数，让异或值最大。

暴力是两层循环两两异或，O(n²)。n=10^5 就是约五十亿对，肯定过不了。

异或的脾气是**相同为 0，不同为 1**。想让异或值大，就要**从高位开始尽量让这一位不一样**——高位的一个 1，比低位全加起来还值钱(2^30 比低 30 位全加起来还大)。

比如 [3,10,5,25,2,8]，按二进制建树：
![图5 数组的 01-Trie](images/fig5.png)

3=00011，10=01010，5=00101，25=11001，2=00010，8=01000。从根开始，按 0、1 两条边一位一位往下挂。**高位相同的数会挤在同一条路上，直到某一位才分家**。(图里只画 bit4~bit0，更高的位大家都是 0，省略不影响理解)

查一个数 x 的最佳搭档也很简单：从根往下，每一位都**优先走与 x 当前位相反的那条边**；相反边走不通，才走相同的边。整个走位过程如图：
![图6 最大异或对的贪心走位](images/fig6.png)

以 x=5(00101) 为例：bit4 想走 1，有；bit3 想走 1，有；bit2 想走 0，有，累计已经 28；bit1 想走 1，没有，只能走 0；bit0 想走 0，也没有，只能走 1。最后搭档是 25(11001)，5 ^ 25 = 11100 = 28。

**贪心的道理就一句话：高位能拿 1 就先拿 1，后面低位再怎么凑，也补不回高位的一个 1**。Trie 保证"这一位有没有相反的边走"一眼就能看出来，所以查一次只要 O(位数)，30 多位当常数看，n 个数整体就是 O(n×位数)。

### 完整代码与运行结果

把 Trie 和 01-Trie 放一起，完整代码，需要的自取：

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

/**
 * @author bigsai
 */
class Trie {
    private static class TrieNode {
        Map<Character, TrieNode> children = new HashMap<>();
        boolean isEnd;   //是不是某个单词的结尾
    }

    private final TrieNode root = new TrieNode();   //根节点不装字符

    public void insert(String word) {
        TrieNode node = root;
        for (int i = 0; i < word.length(); i++) {
            char ch = word.charAt(i);
            if (!node.children.containsKey(ch)) {
                node.children.put(ch, new TrieNode());   //没有就新建
            }
            node = node.children.get(ch);                //有就复用
        }
        node.isEnd = true;   //最后一个节点打上结束标记
    }

    public boolean search(String word) {
        TrieNode node = root;
        for (int i = 0; i < word.length(); i++) {
            node = node.children.get(word.charAt(i));
            if (node == null) {
                return false;
            }
        }
        return node.isEnd;   //走到底还不够，必须是单词结尾
    }

    public boolean startsWith(String prefix) {
        TrieNode node = root;
        for (int i = 0; i < prefix.length(); i++) {
            node = node.children.get(prefix.charAt(i));
            if (node == null) {
                return false;
            }
        }
        return true;   //前缀走得通就算存在
    }
}

/** 01-Trie：每条边只有 0 和 1 */
class XorTrie {
    private static class Node {
        Node[] next = new Node[2];
    }

    private static final int HIGH = 30;   //int 非负范围最高位到 30 位
    private final Node root = new Node();

    public void insert(int num) {
        Node node = root;
        for (int bit = HIGH; bit >= 0; bit--) {
            int b = (num >> bit) & 1;
            if (node.next[b] == null) {
                node.next[b] = new Node();
            }
            node = node.next[b];
        }
    }

    public int maxXor(int num) {
        Node node = root;
        int ans = 0;
        for (int bit = HIGH; bit >= 0; bit--) {
            int b = (num >> bit) & 1;
            int want = b ^ 1;   //贪心：优先走相反的位
            if (node.next[want] != null) {
                ans |= 1 << bit;
                node = node.next[want];
            } else {
                node = node.next[b];   //反的没有，只能顺着走
            }
        }
        return ans;
    }
}

class MaxXor {
    public static int findMaximumXOR(int[] nums) {
        XorTrie trie = new XorTrie();
        int best = 0;
        for (int num : nums) {
            trie.insert(num);
            best = Math.max(best, trie.maxXor(num));   //边插边问，省一趟
        }
        return best;
    }
}

public class TrieDemo {
    public static void main(String[] args) {
        Trie trie = new Trie();
        trie.insert("cat");
        trie.insert("car");
        trie.insert("dog");
        System.out.println("search(\"car\")     = " + trie.search("car"));
        System.out.println("search(\"ca\")      = " + trie.search("ca"));
        System.out.println("search(\"do\")      = " + trie.search("do"));
        System.out.println("startsWith(\"ca\")  = " + trie.startsWith("ca"));
        System.out.println("startsWith(\"do\")  = " + trie.startsWith("do"));

        int[] nums = {3, 10, 5, 25, 2, 8};
        System.out.println("数组 " + Arrays.toString(nums) + " 的最大异或对 = " + MaxXor.findMaximumXOR(nums));
    }
}
```

写个类测试一下看看：

> search("car")     = true
> search("ca")      = false
> search("do")      = false
> startsWith("ca")  = true
> startsWith("do")  = true
> 数组 [3, 10, 5, 25, 2, 8] 的最大异或对 = 28

search("ca") 是 false、startsWith("ca") 是 true，正好对应"走得到 ≠ 是个词"；最大异或对是 28，搭档就是 25。

### 字典树还能干啥？

- **搜索框自动补全**：沿树走到前缀末尾，底下挂的整棵子树都是候选词；
- **敏感词过滤**：敏感词建树，扫文本时从每个位置沿树匹配，撞到 isEnd 就处理；
- **IP 路由的最长前缀匹配**：路由前缀建树，目的 IP 沿着 0/1 走，记下路上最后一次命中的路由；
- **最大异或**：01-Trie 的看家本领，还能做区间最大异或、树上异或路径等变体。

那字典树是不是所有字符串问题都该上？未必。**如果字符串之间几乎没公共前缀，Trie 的节点一个都省不下来，内存反而更重**；查询是 O(L)，也不一定比哈希表快。工具是好工具，得看场景。

### 结语

到这里，字典树和 01-Trie 就讲完了。我们从"哈希表查不了前缀"出发，搞懂了根节点为空、边是字符、isEnd 收尾的结构，走了一遍插入和两种查询，对比了数组版和 HashMap 版，最后用 01-Trie 的贪心走位拿下最大异或对。相信下次面试官让你手写 Trie，你能稳稳写出来！

想练手，先拿 cat、car、dog 在纸上画一遍树，再去做力扣 208 和 421 这两道题；208 练 Trie 的插入与查询，421 练 01-Trie 的最大异或，两题都过了，这套结构才算真正装进脑子里。
