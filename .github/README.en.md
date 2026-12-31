<p><a href="https://github.com/Leaflet/Leaflet/pull/10827"><img src="fix.svg" width="816" alt="Before the change a label runs off the map after a pan; after it, the label moves to the other side"></a></p>

# Leaflet: labels stay on the map after a pan

[中文](README.md) · [Upstream repository](https://github.com/Leaflet/Leaflet) · [Upstream README](../README.md) · [PR #10827](https://github.com/Leaflet/Leaflet/pull/10827)

Leaflet is a widely used web map library. This is my fork, kept for one change: a permanent label could run off the edge of the map after a pan.

- **Upstream status**: My first version, [#10827](https://github.com/Leaflet/Leaflet/pull/10827), was not accepted and is closed. This is a second version that follows the maintainer's comment; I have not submitted it
- **What changed**: [`src/layer/Tooltip.js`](../src/layer/Tooltip.js) plus 4 tests · [See the diff](https://github.com/SteinsGatee/Leaflet/commit/9eb260a862eb8196529807c77b6245e10246f4e1)
- **Effect**: Permanent labels with an automatic direction, which is the default
- **Tests**: All 1,615 tests pass, and so do lint and type checks

## Why it failed

By default a label picks its own side: right when the marker is in the left half of the map, left when it is in the right half. It only chose when it opened and when the map zoomed. After a pan it kept its side, so a marker near the edge pushed its label off the map.

## Before and after

Measured on a map 400 pixels wide with a label 66 pixels wide.

| Pan | Original | First version | Second version |
| :-- | :-- | :-- | :-- |
| Marker moved to 20 pixels from the left edge | 52 pixels of the label are cut off | Fully visible | Fully visible |
| 5 small pans back and forth in the middle | Never jumps | Jumps 5 times | Never jumps |

## The fix

After each pan the label is checked once. If it still fits on its side, it stays. It changes sides only when it runs off the map and the other side has more room. The label is measured only when a change is possible.

### Why the first version was not accepted

The first version was simpler and picked a side again after every pan. The maintainer replied:

> Labels near the center would jump sides after every small pan.

That is right. With a marker in the middle, a little pan to the left and one to the right made the label jump back and forth. The second version avoids this and has a test for it: 5 small pans around the center, and the label never jumps.

## Try it

You need Node.js.

```sh
git clone --depth 1 https://github.com/SteinsGatee/Leaflet
cd Leaflet
npm install --ignore-scripts
npx playwright install chromium
npx vitest run spec/suites/layer/TooltipSpec.js
```

## Branches in this fork

| Branch | Contents |
| :-- | :-- |
| `akuya` | The second version plus this page, shown by default |
| `tooltip-keep-in-view` | The second version |
| `fix-tooltip-direction-after-pan` | The first version, the closed PR |
| `main` | The original code |

## My fixes to other projects

| Project | Fix |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | The progress bar no longer crashes with `--write-bytes` |
| [dayjs](https://github.com/SteinsGatee/dayjs) | A date rejected by strict parsing stays invalid afterwards |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | Tool call metadata survives saving and loading a conversation |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | Fixed-length lists no longer fail early while streaming |
| [voltagent](https://github.com/SteinsGatee/voltagent) | HTML comments no longer leak into the knowledge base |

The code belongs to the authors of [Leaflet/Leaflet](https://github.com/Leaflet/Leaflet) and keeps its [original licence](../LICENSE). More of my work is on [my profile](https://github.com/SteinsGatee).
