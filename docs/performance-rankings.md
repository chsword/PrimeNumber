# 质数算法性能排行榜

> 最后更新：2026-12-07 00:32 UTC
> 基准测试：获取不超过 1,000,000 的所有质数（中位数耗时，单位 ms）

| 排名 | 算法名称 | 中位耗时 (ms) |
| ---- | -------- | ------------- |
| 🥇 #1 | 210-轮位压缩筛 (Wheel-210 Bitwise Sieve) | 7.53 |
| 🥈 #2 | 扎基亚质数筛法 (Sieve of Zakiya, SoZ7) | 8.73 |
| 🥉 #3 | 增强轮筛法 (Enhanced Wheel Sieve, 30030-Wheel) | 9.09 |
|    #4 | 位压缩分段筛法 (Bitwise Segmented Sieve) | 9.84 |
|    #5 | 位压缩筛法 (Bitwise Sieve) | 10.95 |
|    #6 | 普里查德筛法 (Sieve of Pritchard) | 11.19 |
|    #7 | 孙德兰筛法 (Sieve of Sundaram) | 12.23 |
|    #8 | 30-轮分段筛法 (Wheel-30 Segmented Sieve) | 12.93 |
|    #9 | 欧拉线性分段筛法 (Euler Linear Segmented Sieve) | 16.71 |
|    #10 | 阿特金筛法 (Sieve of Atkin) | 20.00 |
|    #11 | 欧拉线性筛 (Linear Sieve) | 20.59 |
|    #12 | 分段筛法 (Segmented Sieve) | 21.28 |
|    #13 | 并行分段筛法 (Parallel Segmented Sieve) | 55.33 |
|    #14 | 埃拉托色尼筛法 (Sieve of Eratosthenes) | 142.21 |
|    #15 | 轮式因式分解法 (Wheel Factorization, Wheel-30) | 168.79 |
|    #16 | 试除法 (Trial Division) | 179.84 |
|    #17 | Baillie-PSW 素性测试 | 257.98 |
|    #18 | 费马素性测试 (Fermat Primality Test) | 342.61 |
|    #19 | 索洛维-斯特拉森素性测试 (Solovay-Strassen) | 351.58 |
|    #20 | 米勒-拉宾素性测试 (Miller-Rabin) | 412.78 |
|    #21 | 二次弗罗贝尼乌斯测试 (Quadratic Frobenius Test) | 497.13 |

---

## 说明

- 排名在每次 PR 提交的 CI 验证时及每周一（UTC 00:00）自动更新。
- 仅性能进入前 10 的算法可合并至主分支。
- 超出第 30 名的算法将在下次定期清理时被移除。
