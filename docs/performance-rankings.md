# 质数算法性能排行榜

> 最后更新：2026-11-30 00:34 UTC
> 基准测试：获取不超过 1,000,000 的所有质数（中位数耗时，单位 ms）

| 排名 | 算法名称 | 中位耗时 (ms) |
| ---- | -------- | ------------- |
| 🥇 #1 | 扎基亚质数筛法 (Sieve of Zakiya, SoZ7) | 11.29 |
| 🥈 #2 | 210-轮位压缩筛 (Wheel-210 Bitwise Sieve) | 11.35 |
| 🥉 #3 | 位压缩分段筛法 (Bitwise Segmented Sieve) | 12.03 |
|    #4 | 增强轮筛法 (Enhanced Wheel Sieve, 30030-Wheel) | 12.17 |
|    #5 | 30-轮分段筛法 (Wheel-30 Segmented Sieve) | 17.39 |
|    #6 | 普里查德筛法 (Sieve of Pritchard) | 21.91 |
|    #7 | 孙德兰筛法 (Sieve of Sundaram) | 22.86 |
|    #8 | 位压缩筛法 (Bitwise Sieve) | 24.76 |
|    #9 | 并行分段筛法 (Parallel Segmented Sieve) | 29.00 |
|    #10 | 阿特金筛法 (Sieve of Atkin) | 32.14 |
|    #11 | 欧拉线性筛 (Linear Sieve) | 33.20 |
|    #12 | 欧拉线性分段筛法 (Euler Linear Segmented Sieve) | 34.72 |
|    #13 | 分段筛法 (Segmented Sieve) | 67.78 |
|    #14 | 埃拉托色尼筛法 (Sieve of Eratosthenes) | 93.59 |
|    #15 | 试除法 (Trial Division) | 212.57 |
|    #16 | 轮式因式分解法 (Wheel Factorization, Wheel-30) | 221.87 |
|    #17 | 费马素性测试 (Fermat Primality Test) | 400.98 |
|    #18 | 米勒-拉宾素性测试 (Miller-Rabin) | 485.33 |
|    #19 | Baillie-PSW 素性测试 | 500.85 |
|    #20 | 二次弗罗贝尼乌斯测试 (Quadratic Frobenius Test) | 606.17 |
|    #21 | 索洛维-斯特拉森素性测试 (Solovay-Strassen) | 717.86 |

---

## 说明

- 排名在每次 PR 提交的 CI 验证时及每周一（UTC 00:00）自动更新。
- 仅性能进入前 10 的算法可合并至主分支。
- 超出第 30 名的算法将在下次定期清理时被移除。
