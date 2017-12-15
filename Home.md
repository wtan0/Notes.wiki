Notes

## Bitwise
* set bit i: n |= 1 << i;
* unset bit i: n &= ~(1 << i);
* toggle bit i: n ^= 1 << i;
* test bit i is 1: isOne = (n >> i) & 1 == 1;
* test bit i is 0: isZero = (n >> i) & 1 == 0;
* is 2^n ?: isPower = (n & (n- 1)) == 0;
* keep only the 1st bit of 1: n - (n & (n - 1));

## Review question & Solution
* http://lintcode.com/en/problem/best-time-to-buy-and-sell-stock-iv/
* https://www.jiuzhang.com/solution/best-time-to-buy-and-sell-stock-iv/
*
* Condition for exiting recursion: http://lintcode.com/en/problem/word-search-ii/
*
* 3D DP: k sum. f[i][j][k]: from first i elements, pick j of them, sum up to k or not. http://lintcode.com/en/problem/k-sum/
* If asking for all the combinations: dfs http://lintcode.com/en/problem/k-sum-ii/
*
* When DFSing, make sure to dedup for each iteration, applies to all subset related problems. 3sum, 4sum

## 排列组合模版
* 适用所有搜素问题
* 什么条件输出
* 什么情况跳过