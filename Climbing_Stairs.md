# Climbing Stairs

You are climbing a staircase. It takes n steps to reach the top.

Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

### Brute Force Recursive Solution

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if(n == 1) return 1;
        if(n == 2) return 2;
        return climbStairs(n-1) + climbStairs(n-2);
    }
};
```

### Memoization Solution

```cpp
class Solution {
private:
    int solve(int n, vector<int> &dp){
        if(dp[n] != -1) return dp[n];
        if(n == 1) return 1;
        if(n == 2) return 2;

        return dp[n] = solve(n-1, dp) + solve(n-2, dp);
    }

public:
    int climbStairs(int n) {
        vector<int> dp(n+1, -1);

        return solve(n, dp);
    }
};
```

### Tabulation Solution with array

```cpp
class Solution {
public:
    int climbStairs(int n) {
        vector<int> dp(n + 1, -1);
        dp[1] = 1;
        dp[2] = 2;
        if (n < 3)
            return dp[n];
        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
};
```

### Tabulation Solution with variables

```cpp
class Solution {
public:
    int climbStairs(int n) {

        int prev = 2;
        int prev2 = 1;
        if (n == 1) return prev2;
        if (n == 2) return prev;
        int ans = 0;
        for (int i = 3; i <= n; i++) {
            ans = prev + prev2;
            prev2 = prev;
            prev = ans;
        }
        return ans;
    }
};
```


