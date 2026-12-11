# sparse-array-eval

稀布阵（稀疏阵列）工程评估 Skill —— 给定阵元数、法向波束宽度、扫描范围、频段、
最小间距、扫描面、副瓣目标，自动完成「快档判边界 → quick 多方案排序 → full 交付口径」
逐级评估，输出同口径对比、达标结论与四张交付图（布局 / 法向切面 / 扫描切面 /
口径-旁瓣前沿）。内置加速后端不改变评估口径，PSL 读数与原实现逐位一致。

## 安装

1. 下载 `sparse-array-eval.zip` 并解压，得到 `sparse-array-eval/` 目录
   （内含 `SKILL.md`、`references/`、`scripts/`、`vendor/`）。
2. 复制到技能目录：
   - 用户级：`~/.workbuddy/skills/sparse-array-eval/`
     （Windows：`C:\Users\<用户名>\.workbuddy\skills\sparse-array-eval\`）
   - 项目级：`<项目根>/.workbuddy/skills/sparse-array-eval/`
3. 依赖：Python 3.10+ 与 `numpy`。内置 `vendor/sparse_array` 工具包 0.3.0，
   解压即用，无需配置任何外部路径。
4. 自检：

   ```bash
   cd vendor && python -m sparse_array selftest
   ```

## 用法

必给参数（无默认值）：阵元数、法向波束宽度、扫描范围、频段、最小间距、扫描面、副瓣目标。

```bash
python scripts/fast_eval.py --n 16 --hpbw-target 8 --scan-max 45 \
    --freq 23.5,24.25,25.0 --pitch 6.2 --planes 0,45 --psl-target -10 --out ./快档_16元

python scripts/run_schemes.py --n 16 --psl-target -13 --hpbw-target 8 \
    --freq 23.5,24.25,25.0 --pitch 6.2 --scan-max 45 --planes 0,45 \
    --budget quick --out ./多方案对比_16元
```

每个方案都会标注属于三类结构中的哪一类：抽稀阵 / 非均匀间距阵 / 子阵级稀布。

## 评估报告示例

`稀布阵评估报告_16元波束宽度压窄.pdf` —— 16 元（4×4 基线）、24 GHz 频段下把法向
波束宽度从 25.3° 压窄的完整过程，含 26 工况对比、四类结构对照与达标判定。

## 说明

本工具基于阵因子直接求和，用于天线阵列方案初算与 T/R 通道数 / 口径权衡，
不做互耦与全波效应修正，交付前须用 HFSS/CST 复核。
