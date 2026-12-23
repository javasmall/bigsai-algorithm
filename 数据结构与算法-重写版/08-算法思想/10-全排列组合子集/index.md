# 数据结构与算法—全排列、组合、子集(一套骨架，三种问法)

全排列、组合、子集这三类题长得实在太像：都是从数组里挑数，都能用回溯写，代码摆在一起像三胞胎。可一遇到重复元素，去重条件一加，很多人当场就懵了(不少人都卡在这一步)。

其实它们不是三套算法，而是**一套回溯骨架的三个变种**。读完这篇，你一定能分清什么时候用 `used`、什么时候用 `start`，去重也不用再死记。

### 先看一张地图：2×3 六个格子

排列、组合、子集到底差在哪？先把结论摆出来：

- **排列**：n 个元素全要，**顺序不同算不同**，`[1,2]` 和 `[2,1]` 是两个答案；
- **组合**：只要 k 个，**顺序不同算同一个**，`[1,2]` 和 `[2,1]` 只留一个；
- **子集**：k 从 0 到 n 全都要，本质是“所有组合的合集”。

再叠上“有没有重复元素”这一列，就是六个格子：

![图1 排列/组合/子集 × 有无重复的 2×3 矩阵](images/fig1.png)

这张图建议先存下来。左列无重复是骨架题，右列有重复才是面试官爱追问的地方。**六个格子，其实只有三套骨架**，右边三格只是多了一句剪枝。

打个比方：排列就像给全班排队照相，谁站前谁站后都算新照片；组合就像从班里点 k 个人去搬书，只看点了谁，不看谁先出门；子集就像挨个问“你去不去”，每个人点头或摇头，最后凑出来的一队就是一个子集。(这么一说，三者的关系是不是清楚多了？)

### 全排列：给每个位置挑一个没站过的人

先看无重复的力扣46。长度为 n 的数组，全排列一共 `n!` 种：第一个位置有 n 种选法，第二个剩 n-1 种……乘起来就是 `n × (n-1) × … × 1`。

回溯的思路很直白：**从左往右填每个位置，每次从还没用过的人里挑一个**。于是需要一个 `used[]` 数组，站进队伍的人打勾，回来时再擦掉。

以 `[1,2,3]` 为例，整棵决策树长这样：

![图2 1,2,3 的全排列决策树](images/fig2.png)

根节点是空路径，每往下一层就多选一个数，第三层凑满 3 个就是叶子。6 个叶子，正好对应 `3! = 6`。红色那条是当前正在走的路：先选 1，再选 2，最后 3 被迫补上，得到 `[1,2,3]`。

为什么最后一层没得选？因为前两个位置定了，剩下的元素不用挑，只能它上(典型的“被安排”)。

换个角度看 `used` 的变化更直观：

![图3 used 数组一路打勾与回溯](images/fig3.png)

例如上图走到 `path=[1,2]` 时，`used=[✓,✓,✗]`，只有 3 号位还能选；补上 3 之后 `used` 全勾，把 `path` 收进结果；接着**回溯**，把 3 的勾擦掉，退回 `[1,2]`，再去试别的路。

这里**需要注意**：`path.remove` 和 `used[i]=false` 必须成对出现，少一个，后面的分支就带着脏状态跑，答案要么少要么错。

先把排列的骨架写出来：

```java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    backtrackPermute(nums, new boolean[nums.length], new ArrayList<>(), res);
    return res;
}

private void backtrackPermute(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == nums.length) {          // 站满了，收一张照片
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = 0; i < nums.length; i++) {    // 每个位置都从 0 开始试
        if (used[i]) {
            continue;                          // 已经站进队伍的，跳过
        }
        used[i] = true;
        path.add(nums[i]);
        backtrackPermute(nums, used, path, res);
        path.remove(path.size() - 1);          // 回溯：擦掉勾、退出队伍
        used[i] = false;
    }
}
```

复杂度是 **O(n × n!)**：一共 `n!` 个答案，每个答案复制进结果要 O(n)。别嫌 n 小，n=10 就是三百六十多万个排列，面试时先问清数据范围。

顺便提一句，无重复版本的方法名是 `permute`，有重复才是 `permuteUnique`，别写串了，面试手写时方法签名也是印象分。

### 有重复全排列：排序之后，相同的只走一条路

无重复写完只是热身，有重复才是面试官爱追问的地方。

力扣47 把数组换成了可能带重复的版本，比如 `[1,1,2]`。如果还按上面的写法，两个 1 会被当成不同的人，`[1,1,2]` 会输出两遍。

很多人的第一反应是用 `HashSet` 把结果包一层去重。当然可以，但这是**事后补救**，白白跑了一堆重复分支。

真正的问题是：两个 1 明明一模一样，凭什么一个先站、一个后站？所以我们约定：**相同的元素，必须按它们在排序后数组里的先后顺序使用**。先排序，让相同的挨在一起，然后加一句剪枝：

```java
if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) continue;
```

这句话翻译成人话：当前这个数和前一个相等，而前一个还没被用，说明“轮不到你”，直接跳过。

![图4 重复排列的剪枝决策树](images/fig4.png)

看图上 `[1,1,2]`：第一层两个 1，只允许第一个 1 往下走，第二个 1 的分支被灰虚线剪掉；等到第一个 1 已经用掉，第二个 1 才能接着用。这样 `[1,1,2]` 只出现一次，整棵树只剩 3 个叶子。

图上第二个 1 被剪掉时，估计要抗议：“我俩明明一样，凭什么先走的是它？”答案很简单：**总得定个规矩，不然同一张照片要拍两遍**。

去掉前面的 `!`，写成 `used[i-1]` 行不行？不行，那就反了，会漏掉合法答案。记住一句：**前一个相同元素没用过，当前这个就不能用**。

具体代码核心只比上面多两处：排序和剪枝，完整方法如下：

```java
public List<List<Integer>> permuteUnique(int[] nums) {
    Arrays.sort(nums);                          // 先排序，相同的挨在一起
    List<List<Integer>> res = new ArrayList<>();
    backtrackUnique(nums, new boolean[nums.length], new ArrayList<>(), res);
    return res;
}

private void backtrackUnique(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == nums.length) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) {
            continue;
        }
        if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) {
            continue;                           // 前一个相同的还没用，轮不到我
        }
        used[i] = true;
        path.add(nums[i]);
        backtrackUnique(nums, used, path, res);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

复杂度仍是 O(n × n!)，但重复越多，剪掉的分支越多。这里也能看出 `used` 的另一个作用：它不只记录“谁用过”，还记录了“相同元素用到了第几个”。

### 组合：从 start 往后选，顺序天然不重复

组合就换个问法：从 `1..n` 里选 k 个，不看顺序。如果还让每层从 0 开始，`[1,2]` 和 `[2,1]` 都会被选出来。

怎么办？加一个 `start`，**每一层只从 start 往后挑**。选完 1 之后，下一层只能从 2 开始，`[2,1]` 这种“回头路”根本走不出来。

以 `[1,2,3,4]` 选 2 个为例：

![图5 组合决策树：4 选 2](images/fig5.png)

从图里可以看到，第一层选 1 之后，第二层只往 2、3、4 走；第一层选 2，第二层只剩 3、4。**每个组合只会在“下标递增”的那条路上出现一次**，这就是 `start` 的去重原理，压根不需要 `used[]`。

终止条件也简单：`path` 里攒够 k 个就收。注意这里和排列不同——排列是“填满所有位置”才收，组合是“够数就收”，收完还得继续试别的分支。

组合的代码：

```java
public List<List<Integer>> combine(int n, int k) {
    List<List<Integer>> res = new ArrayList<>();
    backtrackCombine(1, n, k, new ArrayList<>(), res);
    return res;
}

private void backtrackCombine(int start, int n, int k, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == k) {                    // 够 k 个，收
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = start; i <= n; i++) {         // 只从 start 往后选
        path.add(i);
        backtrackCombine(i + 1, n, k, path, res);   // 下一层从 i+1 开始
        path.remove(path.size() - 1);
    }
}
```

还能加一句剪枝：`i <= n - (k - path.size()) + 1`，剩下的数不够凑 k 个就直接不试。复杂度是 **O(C(n,k) × k)**，答案有 `C(n,k)` 个，每个复制要 k 步。

### 子集：每个元素问一句“选不选”

子集是组合的“全家桶”：k 从 0 到 n 都要。所以最简单的想法是**对每个元素做一次二选一**：选它，或者不选它，走完 n 层就得到一个子集。

`[1,2,3]` 的决策树是一棵满二叉树：

![图6 子集的二叉选择树](images/fig6.png)

每层只问一个问题，左分支“选”，右分支“不选”，第三层走完正好 8 个叶子，也就是 `2^3 = 8` 个子集。红色路径是“选1、不选2、选3”，落到 `[1,3]`。

子集个数是 **O(2^n)**，每个答案复制进结果要 O(n)，总时间是 **O(n × 2^n)**。

用代码写，其实连 for 循环都可以不要：

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    dfsSubsets(nums, 0, new ArrayList<>(), res);
    return res;
}

private void dfsSubsets(int[] nums, int index, List<Integer> path, List<List<Integer>> res) {
    if (index == nums.length) {                // 每个元素都问过了
        res.add(new ArrayList<>(path));
        return;
    }
    path.add(nums[index]);                     // 选
    dfsSubsets(nums, index + 1, path, res);
    path.remove(path.size() - 1);              // 撤销，再试不选
    dfsSubsets(nums, index + 1, path, res);    // 不选
}
```

当然，用 `start` 那套组合骨架也能写子集：每进一层就把当前 `path` 收一次，循环从 `start` 往后。两种写法等价，**二叉选择树更好理解，start 骨架更好统一**。

那有重复的子集呢(力扣90)？比如 `[1,2,2]`。按老规矩先排序，然后在**同一层**跳过相同的数：

```java
if (i > start && nums[i] == nums[i-1]) continue;
```

注意这里没用 `used`。因为在组合/子集的 start 体系里，同一层重复选取才是重复的来源，而“跨层”使用相同元素是合法的(比如 `[2,2]` 要把两个 2 都选上)。

你可能会问：那全排列为什么用 `!used[i-1]`？因为排列每层都从 0 扫，没有 start 挡着，只能靠 `used` 判断“前一个相同元素是不是刚用过”。

两句话总结这层窗户纸：

- **排列**：每层从 0 扫，用 `used` 管“人有没有站进队伍”；
- **组合/子集**：每层从 `start` 扫，用 `start` 管“只准往后走”。

去重的底层逻辑是同一个：**排序后，相同元素只允许按固定顺序使用**。

### 三套骨架摆一起看

把三类题的骨架拆成三个空：循环从哪开始、要不要 `used`、什么时候收答案。

![图7 三类题代码骨架对比](images/fig7.png)

对着表再看一遍：

- 排列的循环从 0 开始，因为每个位置都可以站任何人，所以要 `used` 防重复；`path` 长度等于 n 才收。
- 组合的循环从 `start` 开始，天然不回头，不需要 `used`；`path` 够 k 个就收。
- 子集的循环也从 `start` 开始，但**每进一层都收**，因为空集、单元素、全选都是子集。

有重复时，三者的去重写法看着不一样，其实都在做同一件事：**让相同的元素只按一个固定顺序被使用**。排列用 `!used[i-1]` 保证“前面的没用，后面的不许用”；组合和子集用 `i > start && nums[i] == nums[i-1]` 保证“同一层只取第一个”。

### 完整代码与运行结果

把五个方法收进一个类，`main` 里各跑一遍：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * @author bigsai
 */
public class PermutationDemo {

    // 力扣46：无重复全排列
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        backtrackPermute(nums, new boolean[nums.length], new ArrayList<>(), res);
        return res;
    }

    private void backtrackPermute(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == nums.length) {          // 站满了，收一张照片
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {    // 每个位置都从 0 开始试
            if (used[i]) {
                continue;                          // 已经站进队伍的，跳过
            }
            used[i] = true;
            path.add(nums[i]);
            backtrackPermute(nums, used, path, res);
            path.remove(path.size() - 1);          // 回溯：擦掉勾、退出队伍
            used[i] = false;
        }
    }

    // 力扣47：有重复全排列
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);                          // 先排序，相同的挨在一起
        List<List<Integer>> res = new ArrayList<>();
        backtrackUnique(nums, new boolean[nums.length], new ArrayList<>(), res);
        return res;
    }

    private void backtrackUnique(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == nums.length) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue;
            }
            if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) {
                continue;                           // 前一个相同的还没用，轮不到我
            }
            used[i] = true;
            path.add(nums[i]);
            backtrackUnique(nums, used, path, res);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }

    // 力扣77：组合
    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> res = new ArrayList<>();
        backtrackCombine(1, n, k, new ArrayList<>(), res);
        return res;
    }

    private void backtrackCombine(int start, int n, int k, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == k) {                    // 够 k 个，收
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = start; i <= n; i++) {         // 只从 start 往后选
            path.add(i);
            backtrackCombine(i + 1, n, k, path, res);   // 下一层从 i+1 开始
            path.remove(path.size() - 1);
        }
    }

    // 力扣78：无重复子集
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        dfsSubsets(nums, 0, new ArrayList<>(), res);
        return res;
    }

    private void dfsSubsets(int[] nums, int index, List<Integer> path, List<List<Integer>> res) {
        if (index == nums.length) {                // 每个元素都问过了
            res.add(new ArrayList<>(path));
            return;
        }
        path.add(nums[index]);                     // 选
        dfsSubsets(nums, index + 1, path, res);
        path.remove(path.size() - 1);              // 撤销，再试不选
        dfsSubsets(nums, index + 1, path, res);    // 不选
    }

    // 力扣90：有重复子集
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);                          // 先排序，相同的挨在一起
        List<List<Integer>> res = new ArrayList<>();
        backtrackSubsets(0, nums, new ArrayList<>(), res);
        return res;
    }

    private void backtrackSubsets(int start, int[] nums, List<Integer> path, List<List<Integer>> res) {
        res.add(new ArrayList<>(path));            // 每进一层都是一个子集
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i-1]) {
                continue;                          // 同一层相同的数，只取第一个
            }
            path.add(nums[i]);
            backtrackSubsets(i + 1, nums, path, res);
            path.remove(path.size() - 1);
        }
    }

    public static void main(String[] args) {
        PermutationDemo demo = new PermutationDemo();
        System.out.println("46 全排列：" + demo.permute(new int[]{1, 2, 3}));
        System.out.println("47 有重复全排列：" + demo.permuteUnique(new int[]{1, 1, 2}));
        System.out.println("77 组合：" + demo.combine(4, 2));
        System.out.println("78 子集：" + demo.subsets(new int[]{1, 2, 3}));
        System.out.println("90 有重复子集：" + demo.subsetsWithDup(new int[]{1, 2, 2}));
    }
}
```

跑完 main，五组结果都在下面：

> 46 全排列：[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
> 47 有重复全排列：[[1, 1, 2], [1, 2, 1], [2, 1, 1]]
> 77 组合：[[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
> 78 子集：[[1, 2, 3], [1, 2], [1, 3], [1], [2, 3], [2], [3], []]
> 90 有重复子集：[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]

可以看到 46 题输出 6 个排列，47 题只有 3 个；组合 6 个；子集 8 个，有重复子集 6 个。**数字对上了，说明骨架和剪枝都写对了**。

### 结语

全排列、组合、子集讲到这里，三胞胎总算认清了。我们从一个 2×3 的矩阵出发，把三类题的骨架拆成“循环起点、used、终止条件”三个空，又把去重统一成一句话：排序后相同元素按固定顺序使用。

回溯的题目远不止这些，N 皇后、组合总和、分割回文串都是这套骨架的亲戚，换个终止条件和剪枝就能上手。这篇要是有哪里没讲透，欢迎留言指出来。
