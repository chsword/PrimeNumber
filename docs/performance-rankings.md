# 质数算法性能排行榜

> 最后更新：2026-12-14 00:38 UTC
> 基准测试：获取不超过 1,000,000 的所有质数（中位数耗时，单位 ms）

| 排名 | 算法名称 | 中位耗时 (ms) |
| ---- | -------- | ------------- |
| 🥇 #1 | 210-轮位压缩筛 (Wheel-210 Bitwise Sieve) | 6.68 |
| 🥈 #2 | 扎基亚质数筛法 (Sieve of Zakiya, SoZ7) | 6.93 |
| 🥉 #3 | 增强轮筛法 (Enhanced Wheel Sieve, 30030-Wheel) | 7.54 |
|    #4 | 位压缩分段筛法 (Bitwise Segmented Sieve) | 7.60 |
|    #5 | 普里查德筛法 (Sieve of Pritchard) | 9.51 |
|    #6 | 30-轮分段筛法 (Wheel-30 Segmented Sieve) | 10.49 |
|    #7 | 并行分段筛法 (Parallel Segmented Sieve) | 13.13 |
|    #8 | 欧拉线性分段筛法 (Euler Linear Segmented Sieve) | 13.16 |
|    #9 | 位压缩筛法 (Bitwise Sieve) | 15.87 |
|    #10 | 分段筛法 (Segmented Sieve) | 20.64 |
|    #11 | 欧拉线性筛 (Linear Sieve) | 21.28 |
|    #12 | 孙德兰筛法 (Sieve of Sundaram) | 22.81 |
|    #13 | 阿特金筛法 (Sieve of Atkin) | 39.86 |
|    #14 | 埃拉托色尼筛法 (Sieve of Eratosthenes) | 43.10 |
|    #15 | 轮式因式分解法 (Wheel Factorization, Wheel-30) | 186.24 |
|    #16 | Baillie-PSW 素性测试 | 237.29 |
|    #17 | 试除法 (Trial Division) | 258.01 |
|    #18 | 费马素性测试 (Fermat Primality Test) | 299.23 |
|    #19 | 二次弗罗贝尼乌斯测试 (Quadratic Frobenius Test) | 336.92 |
|    #20 | 索洛维-斯特拉森素性测试 (Solovay-Strassen) | 412.46 |
|    #21 | 米勒-拉宾素性测试 (Miller-Rabin) | 531.60 |

---

## 说明

- 排名在每次 PR 提交的 CI 验证时及每周一（UTC 00:00）自动更新。
- 仅性能进入前 10 的算法可合并至主分支。
- 超出第 30 名的算法将在下次定期清理时被移除。
