# 打砖块 · kaula-game-breakout

纯 **Kaula** 编写的终端 TUI 打砖块，作为 [`kaulac arcade`](https://github.com/kaula-universe/Kaula_language_compiler/blob/master/docs/tools/arcade.md)
游戏包分发：编译超过 10 秒时，可以在等待期间玩一局，编译在后台继续。

```
  BREAKOUT  score=120  best=450  lives=3   A/D move  SPACE launch  Q quit
  +--------------------------------+
  |  ####    ####    ####    ####  |
  |  ####    ####    ####    ####  |
  |                                |
  |               O                |
  |             =====              |
  +--------------------------------+
```

## 安装

```bash
kaulac arcade install breakout

# 或直接安装本仓库
kaulac pkg add https://github.com/kaula-universe/kaula-game-breakout.git --name kaula-game-breakout
```

## 游玩

```bash
kaulac --arcade main.kl                  # 超过 10s 按 g
kaulac --arcade-game breakout main.kl    # 到阈值直接开始
kaulac arcade play breakout              # 立即开玩
```

操作：`A`/`D`（或 `h`/`l`）移动挡板，`SPACE` 发球，`R` 重开，`Q` 退出。
每块砖 10 分，清空砖墙胜利；3 条命用完结束。

## 实现（现代 Kaula 语法，v1.1.0）

- `class Breakout` 封装砖墙数组、挡板/球状态、生命与渲染；
- `interface Scorer` 统一计分接口；
- `enum Phase` + `match`（状态文本、按键分派）；
- lambda：捕获停止文件路径、发球随机方向；
- 字符串方法链：`raw.trim().to_upper()`；
- `range` 遍历砖墙与画布。

## 存档与统计

- 进度：`~/.kaula/arcade/saves/breakout.save`（最高分）
- 统计：`score` / `best` / `status`（`gameover` / `cleared` / `quit`）
- 编译结束或收到 `KAULA_ARCADE_STOP` 时自动存档退出

## 构建

```bash
kaulac breakout.kl       # 需要 kaulac >= 1.1.0
```

游戏包标识见 `kaula-game.json`（`kind = "kaula-game"`）。许可证：Apache-2.0。
