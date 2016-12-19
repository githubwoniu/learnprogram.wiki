# LeetCode#13 - Roman To Integer

## 解法

目前大家使用的方法：

### 从左向右

#### 1. 大小判断法

> 从左向右判断，若后者小于或等于当前值则相加，否则相减。

该方法效率高，内容简单，但是需要一定的推导才能想到此方法。

*但是此法对非法输入如CIXL等考虑欠缺。*

#### 2. LL(1)分析法

> 从左向右判断，LL1递归下降分析。

通过研究罗马数字的组成规律，推导出罗马数字的文法，从而实现LL(1)分析。由于是手动的词法分析，因此可以识别非法输入。

### 从右向左

#### 3. 大小判断法

是方法1的逆过程，用此方法的人较多。解略。

## 题目分析

### 算法类型

#### 遍历加减型

这是普遍采用的一样方法，简单高效。

注意点：

- 空值检查。就算for循环或iterator循环能够处理空值，这个空值判断也是**必要的**，告诉他人**我注意到并正确处理了非法输入**。
- 非法输入检查。如果用户输入了ABCDE？那程序就变得不稳定、不可控了，会出现异常的行为，后果很可怕。如果用map或数组来查表，那么**必须检查非法输入**。对于map来说，如果查找的值不存在，它会新建一个值，这里是0，你会说不影响结果啊，但这里需要**让他人知道你意识到了这一问题**；对于数组来说，它必须包含char类型的所有值，否则会出现数组越界的问题。
- 迭代器使用问题。如end的使用，*的使用等等，以及迭代器能否复制，数组改变了之后迭代器是否仍然有效？
- 查表方法。在这里switch方法是最高效的。
- 识别合法的罗马数字。如IIIII和CIXL能否识别为非法的？IIIII应该写作V，CIXL应该识别成CIX或CXLI，大家需要意识到这一问题。应对非法的罗马数字有几种方法，可以直接报错，也可以忽略后面的多余字符。

#### 词法分析型

这种方法有难度，需要一定的编译原理基础。

首先需要推导罗马数字组成的词法规则，其次需要根据规则写出LL(1)自顶向下的代码。

LL(1)的好处：全程手写，灵活可调整，人性化的出错提示；不需要回溯，稳定的效率；程序扩展性高、通用性强，若罗马数字规则改变了，程序只需要调整一小部分，而*遍历加减法*则可能无法应对新的问题。

改进：根据LL(1)的预测分析表来进行词法分析。

## 作业

| 作者                                       | 解法   | 查表方法                     | 非法输入                     | 建议                   |
| :--------------------------------------- | :--- | :----------------------- | :----------------------- | -------------------- |
| [ShayneYeorg](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_ShayneYeorg.md) | 1    | switch                   | 未识别CIXL；忽略非法字符           |                      |
| [Subenle](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_Subenle.md) | 3    | std::map                 | 未识别CIXL；未检查非法字符          | 检查非法输入；使用switch      |
| [Superllb](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_Superllb.md) | 1    | switch                   | 未识别CIXL；忽略非法字符           |                      |
| [Yac836](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_Yac836.md) | 3    | switch                   | 未识别CIXL；忽略非法字符；未检查空串     | 检查空串                 |
| [ZgblKylin](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_ZgblKylin.md) | 3    | std::unordered_map；int[] | 未识别CIXL；未检查非法字符；未检查空串    | 检查非法输入；使用switch；检查空串 |
| [cormen](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_cormen.md) | 1    | switch                   | 未识别CIXL；忽略非法字符；未检查空串     | 检查空串                 |
| [acwa](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_acwa.md) | 3    | std::map                 | 未识别CIXL；未检查非法字符；未检查空串    | 检查非法输入；检查空串          |
| [bajdcc](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_bajdcc.md) | 2    | LL(1)                    | 识别CIXL为CIX，丢弃后面的串；忽略非法字符 | 将递归改写成非递归；常用值缓存      |
| [ilittlesun](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_ilittlesun.md) | 1    | std::map                 | 未识别CIXL；未检查非法字符；未检查空串    | 检查非法输入；使用switch；检查空串 |
| [leakey](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_leakey.md) | 3    | std::unordered_map       | 未识别CIXL；未检查非法字符；未检查空串    | 检查非法输入；使用switch；检查空串 |
| [sdeng](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_sdeng.md) | 2    | LL(1)                    | 未识别IIII；识别非法字符；未检查空串     | 完善词法分析；检查空串          |
| [wanghonglu](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_wanghonglu.md) | 1    | struct[]                 | 未识别CIXL；未检查非法字符；未检查空串    | **代码有语法错误；代码格式不美观**  |
| [whjpji](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/note_whjpji.md) | 1    | switch                   | 未识别CIXL；忽略非法字符；未检查空串     | 检查空串                 |
| [blh](https://github.com/githubwoniu/learnprogram/blob/master/leetcode/13/leetcode_13.md) | 1    | std::map                 | 未识别CIXL；未检查非法字符；未检查空串    | 检查非法输入；使用switch；检查空串 |