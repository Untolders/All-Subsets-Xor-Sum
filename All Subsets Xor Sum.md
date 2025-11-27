Given an array arr[], return the sum of the XOR of all elements for every possible subset of the array. Subsets with the same elements should be counted multiple times.

An array a is a subset of an array b if a can be obtained from b by deleting some (possibly zero) elements of b.

Note: The answer is guaranteed to fit within a 32-bit integer.

Examples:
```
Input: arr[] = [7, 2]
Output: 14
Explanation: Subsets are: [[], [7], [2], [7, 2]]
Sum of all XOR's = 7 + 2 + (7 ^ 2) = 14.
```
```
Input: arr[] = [1, 2, 3]
Output: 12
Explanation: Subsets are: [[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]]
Sum of all XOR's = 1 + 2 + 3 + (1 ^ 2)  + (1 ^ 3) + (2 ^ 3) + (1 ^ 2 ^ 3) = 12.
```
Constraints:
1 ≤ arr.size() ≤ 30
1 ≤ arr[i] ≤ 103

```cpp
class Solution {
  public:
    int solve(vector<int> &arr, int Xor, int i,vector<vector<int>> &dp)
    {
        if(i == arr.size())
        {
            return Xor;
        }
        if(dp[i][Xor] != -1)
            return dp[i][Xor];
        int take    = solve(arr,Xor^arr[i],i+1, dp);
        int notTake = solve(arr,Xor,i+1, dp);
        return dp[i][Xor] = take + notTake;
    }
    
    int subsetXORSum(vector<int>& arr) 
    {
        int n = arr.size();
        vector<vector<int>> dp(n+1, vector<int>(2e3+1, -1));
        return solve(arr,0,0,dp);
    }
};
```
