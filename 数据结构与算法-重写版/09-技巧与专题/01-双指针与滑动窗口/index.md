# 数据结构与算法—双指针与滑动窗口(对撞、快慢、窗口套路)

十万个数据，两层循环枚举所有区间，五十亿次操作摆在那儿——这不是算法题，是给 CPU 上强度。

很多人刷区间、子串、数组题，第一反应就是两层循环。代码好写，小数据能过，可数据一上来，O(n²) 立马现原形。

其实这类题藏着一个朴素的愿望：**能不能让指针各走各的路，谁也不回头**。这一篇就把对撞指针、快慢指针、滑动窗口这三板斧捋清楚，下次看到"最长""最小覆盖""两数之和"，能条件反射地想到 O(n) 的写法。

### 两层循环，亏在哪

最直白的写法是枚举左右端点：i 从 0 到 n-1，j 从 i 到 n-1，区间一网打尽。

长度为 n 的数组有 n(n+1)/2 个区间。n=10万时差不多 50 亿个，每个再判断一次，时间炸穿。

**痛点就在重复**：外层每换一个 i，内层都把后面重看一遍，昨天的风景今天再看一遍(内存里还没存照片)。可很多题不需要"所有区间"，只需要**沿着一个方向一路淘汰**。

那是不是所有区间题都得老老实实 O(n²)？未必。

关键洞察是：**指针每动一步，都要扔掉一批不可能的候选**。扔得越干脆，走得越少。这就是双指针和滑动窗口共同的底气。

### 对撞指针：两头往中间找

先看有序数组的两数之和：数组升序，找两个数加起来等于 target，返回下标。

最笨的办法还是两层循环。但数组有序不能浪费：**固定一头，另一头的位置被和的大小推着走**。

设 low 在左端，high 在右端，看 `a[low] + a[high]`：

(1) 和等于 target，直接返回；
(2) 和小于 target，说明 a[low] 配谁都小了，low 右移；
(3) 和大于 target，说明 a[high] 配谁都大了，high 左移。

为什么 low 可以整批扔掉？数组有序，high 再往左只会更小，a[low] 配谁都凑不到 target。high 那边同理。

先拿 a=[1,3,4,6,8,11]、target=10 走一遍：

![图1 对撞指针：low 和 high 向中间夹](images/fig1.png)

上图依次是：1+11=12 偏大，high 左移；1+8=9 偏小，low 右移；3+8=11 偏大；3+6=9 偏小；4+6=10 命中，返回下标 2 和 3。五次比较，指针只动了 4 次。

就像两个人从走廊两头往中间找钥匙，每问一间房就排除一排，碰头前总有一间是对的。

具体实现代码为：

```java
public static int[] twoSumSorted(int[] a, int target) {
    int low = 0, high = a.length - 1;
    while (low < high) {
        int sum = a[low] + a[high];
        if (sum == target) {
            return new int[]{low, high};
        }
        if (sum < target) {
            low++;              //和太小，换个大点的左端
        } else {
            high--;             //和太大，换个小点的右端
        }
    }
    return new int[]{-1, -1};
}
```

两个指针各自最多走 n 步，合计 **O(n)**，空间 O(1)。前提是**数组有序**；无序先排序，就变成 O(nlogn)。

"两数之和"里指针的方向由和决定，那如果题目不求和，只求面积呢？

### 盛最多水的容器：矮的一边先走

力扣 11 题：一排柱子，挑两根围成水槽，问最多装多少水。

面积公式很简单：`min(height[low], height[high]) * (high - low)`。宽度越远越好，高度却被矮的那根卡死。

枚举所有柱子对还是 O(n²)。用对撞指针，关键是**每一步该移动哪一边**。

两边都试一下呢？那又退化成枚举了。正确做法是**只移动矮的那一边**。

原因一句话：移动高的那边，宽度变小，高度仍被原地不动的矮柱卡着，面积不会变大。所以移动高的纯属白忙活，**矮的那边才藏着变高的希望**。

拿 height=[1,8,6,2,5,4,8,3,7] 走一遍：

![图2 盛水容器：移动矮边的决策](images/fig2.png)

上图左边 low=0、high=8，高度 1 和 7，面积 1×8=8，矮的是 low，low 右移；右边 low=1、high=8，高度 8 和 7，面积 7×7=49，这次矮的是 high，high 左移。**谁矮谁走，这是不会错过最优解的方向**。

具体实现代码为：

```java
public static int maxArea(int[] height) {
    int low = 0, high = height.length - 1;
    int ans = 0;
    while (low < high) {
        int h = Math.min(height[low], height[high]);
        ans = Math.max(ans, h * (high - low));   //先结算当前面积
        if (height[low] < height[high]) {
            low++;                               //矮的在左边，左指针走
        } else {
            high--;                              //矮的在右边，右指针走
        }
    }
    return ans;
}
```

依旧是 O(n)，两个指针一共走 n-1 步。每次移动矮边，等于宣布"这根矮柱子和当前另一边的组合，已经不可能更好了"。

### 快慢指针：龟兔赛跑

对撞指针一左一右往中间夹，还有一类指针同向，速度不同：**慢指针一步，快指针两步**。

链表找中点就是它：slow 每次走 1 步，fast 每次走 2 步。fast 走到链表尾巴时，slow 正好在中间。

```java
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;          //龟一步
    fast = fast.next.next;     //兔两步
}
return slow;                   //偶数个节点时，停在偏右的中间
```

判断环更经典，也就是 Floyd 龟兔算法，像龟兔赛跑，兔子先冲进环里等乌龟。没环，fast 一定先撞到 null；有环，两只都进环以后，fast 每步比 slow 多走一格，**它俩的距离每次减 1，早晚变成 0**。

看 1→2→3→4→5→6 再绕回 4 这张图：

![图3 快慢指针：龟兔在环上相遇](images/fig3.png)

上图这一瞬间，slow 从 3 走到 4，fast 从 5 经 6 走到 4，正好在 4 号节点碰头。之后只要速度差还是 1，绕多少圈都会再相遇。

你可能会好奇：兔步长取 3 行不行？不一定行。相对速度变成 2，遇到偶数长度的环，可能每次都从 slow 旁边跨过去，永远踩不中(兔：我跳太远了)。取 2 是为了让相对速度刚好是 1。

### 滑动窗口：右扩左缩

对撞和快慢管两端或一条链，滑动窗口管的是一个**连续区间**。

你可以把它想成一节火车车窗：right 往前开，新风景从右边进来；窗户太长或不合规，left 就往前挪，旧风景从左边出去。**窗口永远是 [left, right]，两个指针都只向右走，谁也不回头**。

具体机制就两步：

(1) right 右移，把新元素加入窗口；
(2) 当窗口需要收缩时，left 右移，把旧元素移出窗口。

数组 [4,2,7,3,1,6] 的窗口变化如下：

![图4 滑动窗口：right 扩张、left 收缩](images/fig4.png)

上图第一行 right 从 3 到 4，窗口从 [1,3] 变成 [1,4]，元素 1 进窗；第二行窗口要收缩，left 从 1 到 2，元素 2 出窗，窗口变成 [2,4]。一进一出，整体右移。

通用模板可以背下来：

```java
int left = 0;
for (int right = 0; right < n; right++) {
    // 1. 把 s[right] 加进窗口
    while (窗口需要收缩) {
        // 2. 在这里更新答案(求最短时)
        // 3. 把 s[left] 移出窗口
        left++;
    }
    // 4. 在这里更新答案(求最长时)
}
```

两个"更新答案"的位置不一样：**求最长，窗口合法时更新；求最短，窗口合法时先更新再收缩**。位置放错，答案就会差一截。

那怎么判断能不能用滑动窗口？看一个性质：**固定 right 时，窗口的合法性随 left 右移单调变化**。left 右移，要么"合法变不合法"，要么"不合法变合法"，不会来回横跳。满足这条，收缩才有方向；不满足，left 就不知道该停在哪。

每个元素最多进窗一次、出窗一次，所以窗口类算法是 O(n)。

### 最长无重复子串：重复了就跳

力扣 3 题：找不含重复字符的最长子串长度。

窗口的合法性很好定义：**窗口内没有重复字符**。right 进来的字符没出现过，窗口继续变长；出现过，left 就跳到它上次出现的位置后面。

拿 s="abcabcbb" 走一遍：

![图5 最长无重复子串：重复字符出现，left 跳转](images/fig5.png)

上图 right 扫到下标 3 的 a，窗口 [0,2] 里的 a 重复了。旧 a 被请出窗口，嘟囔一句"我重复了，我先出去"，left 从 0 跳到 1，窗口变成 bca，长度 3。两个 a 用黄色标出，黄色只负责报警，不负责留人。

这里**需要注意**：left 只能往右跳。上次出现的位置若在窗口外，它早就出窗了，不用管。所以代码判断 `last[c] >= left`。

具体实现代码为：

```java
public static int lengthOfLongestSubstring(String s) {
    int[] last = new int[128];
    Arrays.fill(last, -1);                 //每个字符上次出现的位置
    int left = 0, ans = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (last[c] >= left) {             //重复字符还在窗口里
            left = last[c] + 1;            //left 跳到它后面
        }
        last[c] = right;
        ans = Math.max(ans, right - left + 1);
    }
    return ans;
}
```

每个字符最多进窗、出窗一次，所以是 O(n)。用数组代替 HashMap，是因为 ASCII 范围就 128 个，下标直接当 key，快得很。

### 最小覆盖子串：够了才收

力扣 76 题：在 s 里找最短的一段连续子串，让它包含 t 的所有字符，重复次数也要对上。比如 s="ADOBECODEBANC"，t="ABC"，答案是 "BANC"。

这题和上一题相反：上一题是"不合法才收缩"，这一题是"**合法了才收缩**"。

流程分两步：

(1) right 一路右移，把字符加进窗口，直到窗口把 t 全覆盖；
(2) 窗口一旦覆盖，left 就右移，每移一次都更新最短答案，直到窗口不再覆盖。

你可能会问：覆盖了为什么不直接停？当前窗口可能很长，**左边还挂着一堆多余的字符**，不收缩就找不到"最小"。

具体可以看这张图：

![图6 最小覆盖：窗口满足条件后收缩到最小](images/fig6.png)

上图第一行窗口 [0,5] 是 ADOBEC，A、B、C 齐了，长度 6；right 继续扩到 12，left 收到 9，窗口变成 BANC，长度 4；再扔 B 就成 ANC，缺 B，只能停。所以最小值是 BANC。

实现上需要一张欠账表：`need[c]` 记录字符 c 还差几个，`count` 记录总共还差多少个字符。新字符进来时，如果它确实还被欠着，count 减一；left 移出字符时，如果补回了一个欠账，count 加一。`count == 0` 就说明窗口合法。

具体实现代码为：

```java
public static String minWindow(String s, String t) {
    if (s == null || t == null || s.length() < t.length()) {
        return "";
    }
    int[] need = new int[128];
    for (char c : t.toCharArray()) {
        need[c]++;
    }
    int left = 0, count = t.length();       //count 是还欠多少个字符
    int minLen = Integer.MAX_VALUE, start = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (need[c] > 0) {                  //这个字符确实被欠着
            count--;
        }
        need[c]--;                          //欠账减一，负数表示多给了
        while (count == 0) {                //窗口已经覆盖 t
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                start = left;
            }
            char d = s.charAt(left);
            need[d]++;                      //左边的人要走了，先还账
            if (need[d] > 0) {              //还完发现又欠了，窗口不合法
                count++;
            }
            left++;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
}
```

这里**最容易写错的是更新答案的时机**：一定要在移出 left 之前更新，移出后窗口可能就不合法了。长度是 `right - left + 1`，别写成 `right - left`。

### 完整代码与测试

把四个方法放进一个类，`main` 里各跑一组数据：

```java
import java.util.Arrays;

/**
 * @author bigsai
 */
public class TwoPointerWindow {

    //有序数组两数之和：对撞指针
    public static int[] twoSumSorted(int[] a, int target) {
        int low = 0, high = a.length - 1;
        while (low < high) {
            int sum = a[low] + a[high];
            if (sum == target) {
                return new int[]{low, high};
            }
            if (sum < target) {
                low++;              //和太小，换个大点的左端
            } else {
                high--;             //和太大，换个小点的右端
            }
        }
        return new int[]{-1, -1};
    }

    //盛最多水的容器：移动矮边
    public static int maxArea(int[] height) {
        int low = 0, high = height.length - 1;
        int ans = 0;
        while (low < high) {
            int h = Math.min(height[low], height[high]);
            ans = Math.max(ans, h * (high - low));   //先结算当前面积
            if (height[low] < height[high]) {
                low++;                               //矮的在左边，左指针走
            } else {
                high--;                              //矮的在右边，右指针走
            }
        }
        return ans;
    }

    //最长无重复子串：重复就跳 left
    public static int lengthOfLongestSubstring(String s) {
        int[] last = new int[128];
        Arrays.fill(last, -1);                 //每个字符上次出现的位置
        int left = 0, ans = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (last[c] >= left) {             //重复字符还在窗口里
                left = last[c] + 1;            //left 跳到它后面
            }
            last[c] = right;
            ans = Math.max(ans, right - left + 1);
        }
        return ans;
    }

    //最小覆盖子串：合法才收缩
    public static String minWindow(String s, String t) {
        if (s == null || t == null || s.length() < t.length()) {
            return "";
        }
        int[] need = new int[128];
        for (char c : t.toCharArray()) {
            need[c]++;
        }
        int left = 0, count = t.length();       //count 是还欠多少个字符
        int minLen = Integer.MAX_VALUE, start = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (need[c] > 0) {                  //这个字符确实被欠着
                count--;
            }
            need[c]--;                          //欠账减一，负数表示多给了
            while (count == 0) {                //窗口已经覆盖 t
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    start = left;
                }
                char d = s.charAt(left);
                need[d]++;                      //左边的人要走了，先还账
                if (need[d] > 0) {              //还完发现又欠了，窗口不合法
                    count++;
                }
                left++;
            }
        }
        return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
    }

    public static void main(String[] args) {
        int[] a = {1, 3, 4, 6, 8, 11};
        System.out.println("twoSumSorted([1,3,4,6,8,11], 10) = " + Arrays.toString(twoSumSorted(a, 10)));

        int[] height = {1, 8, 6, 2, 5, 4, 8, 3, 7};
        System.out.println("maxArea([1,8,6,2,5,4,8,3,7]) = " + maxArea(height));

        System.out.println("lengthOfLongestSubstring(\"abcabcbb\") = " + lengthOfLongestSubstring("abcabcbb"));
        System.out.println("minWindow(\"ADOBECODEBANC\", \"ABC\") = " + minWindow("ADOBECODEBANC", "ABC"));
    }
}
```

写个类测试一下看看：

> twoSumSorted([1,3,4,6,8,11], 10) = [2, 3]
> maxArea([1,8,6,2,5,4,8,3,7]) = 49
> lengthOfLongestSubstring("abcabcbb") = 3
> minWindow("ADOBECODEBANC", "ABC") = BANC

输出和手算一致。

### 结语

到这里，双指针和滑动窗口就讲完了。对撞指针借有序性两头夹，盛水容器只移矮边，龟兔在环上碰头，窗口右扩左缩，最后都落到同一句话：**用单调性把不可能的候选整批删掉，指针只进不退**。

再往前走一步：如果把"两数之和"换成"三数之和"，或者要求把所有满足条件的区间都找出来，这套只进不退的走法还够用吗？面试里遇到区间题，先别急着写两层循环，先问指针能不能只往一个方向走。
