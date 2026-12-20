# 5 分钟写第一个 MC1271 程序（0.3）

1. 安装 .NET 10 Desktop Runtime x64 后打开 MC1271 Studio。新建文档或打开 `examples/tutorial.mc1271`。
2. 第一行写 `mc1271`，不加点。文件保存为 UTF-8，例如 `tutorial.mc1271`。
3. 先导入模块。这里 `io` 用来打印，`test` 用来断言预期结果。导入要写在声明和其他指令之前。
4. 用 `const` 定义不可重新赋值的值，用 `let` 定义可修改的变量。新语法 `+=` 会把右边的值加到现有值中。
5. 按 **F5**，正确结果是 `Score: 24`。在底部输入 `test`，可以比较优化前后输出。

```text
mc1271
import io;
import test;

const rounds = 5;
let score = 0;

for (let i = 1; i <= rounds; i += 1) {
    if (i == 3) { continue; }
    score += i * 2;
}

test.eq(score, 24);
io.print("Score: " + score);
```

- `for (初始化; 条件; 更新)`：初始化一次；每轮先判断条件；每轮结束后更新。这里 `continue` 跳过第 3 轮剩余代码，但仍会执行更新。
- `repeat (8) { … }`：最多重复 8 次。次数进循环前求值一次，必须是非负整数。循环中可以写 `break;` 提前退出。
- `if (…) { … } else if (…) { … } else { … }`：按顺序检查，只执行第一个匹配分支。
- 把 `continue` 换成 `break` 会怎样？提示：只剩前两轮，得到 6。把 `test.eq(score, 24)` 改成 `test.eq(score, 6)` 后再跑。
- 终端运行：`./mc1271.exe run ./examples/tutorial.mc1271`。
- 想看 3D？打开 `examples/scene.mc1271`，编辑器底部输入 `3d`。
