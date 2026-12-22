# ysp-cctv-source

央视频插件源 + 央视直播源工程。仓库于 2026-12-22 重建。

## 订阅地址

| 源 | 地址 |
|---|---|
| 插件源（FongMi / 影视TV） | `https://raw.githubusercontent.com/Tomy898/ysp-cctv-source/main/ysp.json` |
| 央视直连直播 | `https://raw.githubusercontent.com/Tomy898/ysp-cctv-source/main/ysp-cctv.m3u` |

## 计划结构

| 路径 | 用途 |
|---|---|
| `ysp.json` | 订阅入口，含插件源与直播源条目 |
| `ysp-fongmi.py` | 央视频插件脚本（点播站点方式 `type:3`，`ext` 填 `{"port":8899}`） |
| `ysp-cctv.m3u` | 央视直连清单，由脚本生成，勿手改 |
| `scripts/update_source.py` | 每日刷新：体检插件 → 重写 `ysp.json` 与 m3u |
| `.github/workflows/update-source.yml` | 每日北京时间 06:00 自动刷新 |
| `live.txt` / `live.m3u` / `live_1080p.txt` | 直播源清单（可选） |

## 当前状态

- 仓库重建完成，当前仅含本说明文件。
- 工程文件尚未推送，上述订阅地址暂不可用。

## 说明

- `ysp.json`、`ysp-cctv.m3u` 由 `scripts/update_source.py` 每日整体重写，要改条目请改脚本，不要手改生成物。
- 插件源播放地址为 `127.0.0.1`，只能在 FongMi / 影视TV App 内使用，无法在浏览器播放。
- 播放器需能访问 `raw.githubusercontent.com`；第三方直连服务失效时直播条目会同时失效。