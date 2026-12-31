<p><a href="https://github.com/Leaflet/Leaflet/pull/10827"><img src="fix.svg" width="816" alt="修复前拖动地图后标签伸出画面，修复后标签换到另一侧"></a></p>

# Leaflet：拖动地图后，标签留在画面里

[English](README.en.md) · [上游仓库](https://github.com/Leaflet/Leaflet) · [上游说明](../README.md) · [PR #10827](https://github.com/Leaflet/Leaflet/pull/10827)

> Leaflet is a widely used web map library. This is my fork, kept for one change: a permanent label could run off the edge of the map after a pan.

Leaflet 是很常用的网页地图工具。这是我的分支，只为改一个地方：地图上一直显示的标签，拖动地图后会伸到画面外，看不全。

- **上游状态**：第一版 [#10827](https://github.com/Leaflet/Leaflet/pull/10827) 没有被采纳，已关闭。这里是按维护者意见改的第二版，没有再提交
- **改了哪里**：[`src/layer/Tooltip.js`](../src/layer/Tooltip.js)，另加 4 项测试 · [看差异](https://github.com/SteinsGatee/Leaflet/commit/9eb260a862eb8196529807c77b6245e10246f4e1)
- **影响**：方向设为自动（默认）、并且一直开着的标签
- **测试**：全部 1615 项测试通过，代码规范和类型检查也通过

## 为什么会出错

标签默认自动选边：标记在画面左半边就朝右开，在右半边就朝左开。但只在打开和缩放时选一次，拖动地图后不会再选，标记被拖到边上，标签就伸出去了。

## 修复前后

在 400 像素宽的地图上实测，标签宽 66 像素。

| 拖动方式 | 上游原版 | 第一版 | 第二版 |
| :-- | :-- | :-- | :-- |
| 把标记拖到离左边 20 像素 | 标签被挡住 52 像素 | 完整 | 完整 |
| 在中间来回小幅拖 5 次 | 不跳 | 跳 5 次 | 不跳 |

## 怎么改的

拖动结束后检查一次：标签在当前这一侧还放得下，就不动；伸出画面，而且另一侧空间更大，才换边。只有可能要换边时，才去测量标签大小。

### 第一版为什么没被采纳

第一版更简单，每次拖动结束都重新选边。维护者的意见是：

> Labels near the center would jump sides after every small pan.

说得对。标记在画面中间时，往左、往右各拖一点，标签就会来回跳。第二版专门避开了这个问题，并加了测试：在中间来回小幅拖动 5 次，标签一次也不跳。

## 自己试一下

需要 Node.js。

```sh
git clone --depth 1 https://github.com/SteinsGatee/Leaflet
cd Leaflet
npm install --ignore-scripts
npx playwright install chromium
npx vitest run spec/suites/layer/TooltipSpec.js
```

## 这个仓库的分支

| 分支 | 内容 |
| :-- | :-- |
| `akuya` | 第二版加上这页说明，默认显示 |
| `tooltip-keep-in-view` | 第二版 |
| `fix-tooltip-direction-after-pan` | 第一版，已关闭的 PR |
| `main` | 上游原版 |

## 我给其他项目的修复

| 项目 | 修复 |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | 用 `--write-bytes` 输出字节时，进度条不再报错 |
| [dayjs](https://github.com/SteinsGatee/dayjs) | 严格模式判为无效的日期，换算后仍然无效 |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | 对话保存再读取，工具调用的附加信息不再丢失 |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | 固定长度的列表，流式输出时不再提前报错 |
| [voltagent](https://github.com/SteinsGatee/voltagent) | 网页注释里的内容不再混进知识库 |

代码版权归 [Leaflet/Leaflet](https://github.com/Leaflet/Leaflet) 的作者所有，按[原许可证](../LICENSE)发布。更多我做的东西在[我的主页](https://github.com/SteinsGatee)。
