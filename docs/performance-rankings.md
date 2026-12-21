# 质数算法性能排行榜

> 最后更新：2026-12-21 00:33 UTC
> 基准测试：获取不超过 1,000,000 的所有质数（中位数耗时，单位 ms）

| 排名 | 算法名称 | 中位耗时 (ms) |
| ---- | -------- | ------------- |
| 🥇 #1 | 210-轮位压缩筛 (Wheel-210 Bitwise Sieve) | 11.97 |
| 🥈 #2 | 位压缩筛法 (Bitwise Sieve) | 13.43 |
| 🥉 #3 | 扎基亚质数筛法 (Sieve of Zakiya, SoZ7) | 13.89 |
|    #4 | 孙德兰筛法 (Sieve of Sundaram) | 14.79 |
|    #5 | 位压缩分段筛法 (Bitwise Segmented Sieve) | 15.38 |
|    #6 | 增强轮筛法 (Enhanced Wheel Sieve, 30030-Wheel) | 16.24 |
|    #7 | 普里查德筛法 (Sieve of Pritchard) | 20.02 |
|    #8 | 30-轮分段筛法 (Wheel-30 Segmented Sieve) | 23.47 |
|    #9 | 阿特金筛法 (Sieve of Atkin) | 24.71 |
|    #10 | 分段筛法 (Segmented Sieve) | 27.02 |
|    #11 | 欧拉线性分段筛法 (Euler Linear Segmented Sieve) | 30.50 |
|    #12 | 欧拉线性筛 (Linear Sieve) | 38.11 |
|    #13 | 并行分段筛法 (Parallel Segmented Sieve) | 85.48 |
|    #14 | 轮式因式分解法 (Wheel Factorization, Wheel-30) | 164.99 |
|    #15 | 埃拉托色尼筛法 (Sieve of Eratosthenes) | 228.43 |
|    #16 | Baillie-PSW 素性测试 | 292.08 |
|    #17 | 试除法 (Trial Division) | 295.64 |
|    #18 | 米勒-拉宾素性测试 (Miller-Rabin) | 456.10 |
|    #19 | 费马素性测试 (Fermat Primality Test) | 490.02 |
|    #20 | 索洛维-斯特拉森素性测试 (Solovay-Strassen) | 506.80 |
|    #21 | 二次弗罗贝尼乌斯测试 (Quadratic Frobenius Test) | 721.36 |

---

## 说明

- 排名在每次 PR 提交的 CI 验证时及每周一（UTC 00:00）自动更新。
- 仅性能进入前 10 的算法可合并至主分支。
- 超出第 30 名的算法将在下次定期清理时被移除。
