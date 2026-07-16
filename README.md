# Codex Model Matrix

Codex Model Matrix 是一个面向 [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus) 的单文件用户脚本。它把 Codex 原生模型菜单整理成紧凑的模型矩阵，并提供可拖动、自动吸附的推理强度滑块。

在 Codex 中打开原生模型选择菜单后，脚本会读取当前菜单提供的模型与推理强度状态，并在原位置挂载矩阵控件：

![Codex Model Matrix 在 Codex++ 中的完整效果](assets/codex-model-matrix-overview.png)

Sol、Terra、Luna 以标签页分组显示；可直接点击档位，也可以拖动滑块并在释放时吸附到最近的有效档位：

<p align="center">
  <img src="assets/sol-high.png" alt="Sol High 推理强度" width="360">
  <img src="assets/sol-ultra.png" alt="Sol Ultra 推理强度" width="360">
</p>

![Codex Model Matrix 的 Terra Ultra 效果](assets/terra-ultra-overview.png)

## 功能范围

- 使用 Codex 原生 `models`、`onSelectModel` 与 `onSelectReasoningEffort` 桥接切换状态，不伪造模型列表。
- 按模型家族展示变体，并提供完整模型目录；Sol、Terra、Luna 和旧版模型使用独立强调色。
- 支持 `Low / Mid / High / XHigh / Max`，其中 GPT-5.6 Sol 与 Terra 额外支持 `Ultra`，Luna 不提交 Ultra。
- 滑块支持任意位置拖动、最近档位吸附、取消恢复，以及方向键、PageUp、PageDown、Home、End 键盘操作。
- 模型切换后自动复核原生状态，避免模型已经改变而滑块仍停留在旧档位。
- 适配 Codex 明暗主题、减少动画偏好与系统高对比度模式。
- 采用按帧合并拖动更新、局部 DOM 扫描和可回收监听器，减少持续运行开销。

## 安装

原始下载地址：

`https://raw.githubusercontent.com/Xiazhixuan119748/Codex-Model-Matrix/main/codex-model-matrix.js`

### Windows

安装路径：`%APPDATA%\Codex++\user_scripts\codex-model-matrix.js`

```powershell
$target = "$env:APPDATA\Codex++\user_scripts\codex-model-matrix.js"
New-Item -ItemType Directory -Force (Split-Path $target) | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/Xiazhixuan119748/Codex-Model-Matrix/main/codex-model-matrix.js" -OutFile $target
```

### macOS / Linux

安装路径：`~/.config/Codex++/user_scripts/codex-model-matrix.js`

```bash
mkdir -p "$HOME/.config/Codex++/user_scripts"
curl -fL 'https://raw.githubusercontent.com/Xiazhixuan119748/Codex-Model-Matrix/main/codex-model-matrix.js' \
  -o "$HOME/.config/Codex++/user_scripts/codex-model-matrix.js"
```

文件放好后，在 Codex++ 的“本地脚本”或“脚本市场”页面刷新本地清单，启用 `codex-model-matrix.js`，再执行“重新加载用户脚本”。如果菜单没有立即变化，请重新打开模型菜单或重启 Codex++。

## 模型规则

| 模型 | 支持的推理强度 |
|---|---|
| GPT-5.6 Sol | Low / Mid / High / XHigh / Max / Ultra |
| GPT-5.6 Terra | Low / Mid / High / XHigh / Max / Ultra |
| GPT-5.6 Luna | Low / Mid / High / XHigh / Max |
| GPT-5.5 及更早 GPT 模型 | Low / Mid / High / XHigh |

脚本也会展示 Codex 实际返回的其他模型，并在没有已知官方规则时按原生能力列表收敛可选档位。

## 兼容性说明

当前版本为 `1.0.0`，针对 Codex++ 中现行的 Codex 模型菜单实现。脚本需要从 React 组件中找到 `models + onSelectModel + onSelectReasoningEffort` 桥接；如果 Codex 大版本重构了菜单或 React 私有结构，脚本可能需要同步更新。

脚本不会解锁账户本身不可用的模型，也不会绕过服务端权限。截图中的模型与档位取决于当前账户和 Codex 返回的能力。

## 项目结构

```text
assets/                       README 效果图
codex-model-matrix.js         可直接安装的 1.0.0 单文件用户脚本
LICENSE                       MIT 许可证
```

## 调试

脚本加载后可在开发者工具中检查当前桥接状态：

```js
window.__codexModelMatrixSelector.debug()
```

重新加载脚本前也可以手动卸载：

```js
window.__codexModelMatrixSelector.dispose()
```

## 许可证

[MIT](LICENSE) © 2026 Xiazhixuan119748
