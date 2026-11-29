# Amphion live VLA

展示名称：Amphion live VLA。底层模型：FlexiSLM-7B＋UniVLA。

2026-11-27。展示网页仓库：`AlvieWang/amphion-live-vla-demo`。

- 展示网址：[Amphion live VLA](https://alviewang.github.io/amphion-live-vla-demo/)
- 项目仓库：[AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive)

## 本地打开

```bash
cd amphion-live-vla-demo
python3 serve.py --port 8770
```

浏览器访问 http://127.0.0.1:8770/ 。服务只监听本机。端口被占用时退出，不终止其他进程。

## 本版可用功能

- 右上角支持“中文 / English”切换：首次默认中文，记住语言选择；支持 `?lang=zh` 和 `?lang=en` 分享链接。切换时保留任务、回放帧、音轨与控件状态。原始录音和报告不随界面语言改变。

- 首页以真实机械臂画面为中心，默认选择“打开上层抽屉并放入碗”。
- 两段原仓库操作记录：先播放对应任务录音，录音结束后自动播放机械臂操作。支持暂停录音/回放、重置、逐帧拖动、回放倍率、首末帧对照、画面放大、下载报告。回放倍率只影响画面，不变速语音。
- “操作与问答 / 停止介入”两幕展示脚本，明确区分脚本与模型输出。
- 现场交互入口：真实后端未连接时不显示旧录像、假时钟、问答或取消事件。
- 浏览器按住录音、松开结束，可本地试听与下载；最长10秒。录音只留在浏览器，不上传、不识别、不控制机器人。失焦或切换模式停止并丢弃正在录制的内容。
- 原站的完整评测与研究内容保留在 `research/`；首页导航与技术详情均不提供跳转入口。无重跑、无删除历史结果。

## 能力边界

这是一版可操作的静态展示页面，**不是已连通的实时机器人控制 Demo**。没有连接 GPU3、训练或运行仿真。原有 expanded300 与旧实验工作区未修改。GitHub Pages 只发布网页和历史展示素材，不运行模型后端。

素材来自仓库中 2026-11-03 的两次真实操作记录。GIF 每动作块保存一帧；`assets/frames/` 仅提取已有帧，不插值、不补帧。`assets/playback.json` 保留原 GIF SHA256 和原报告。回放速度不是模型推理速度，逐帧时间戳缺失，不能换算实际仿真或墙钟时间。在线 VQA 与停止事件未附在这些记录中。

前置音频复用本地 v2 归档中的 ELLSA 同任务录音（`t000_native.wav` 2.44 秒，`t003_native.wav` 3.08 秒）；文件SHA256已与v2计划核对。`assets/audio/provenance.json`记录官方资产路径、哈希、对应任务及来源。历史操作报告没有保存音频哈希，因此标注为“同任务指令录音”，不宣称与当次轨迹原始音频完全一致，也不宣称原始同步录制。没有生成TTS、没有运行ASR。

首版现场路线使用原始音频 → FlexiSLM 内部表示 → UniVLA 动作；不引入外置ASR。后续真实后端需要单独接通。当前 `GET /api/runtime/status` 明确返回 `runtime_connected:false`；模型和执行类请求返回503，不接受客户端伪造为已连接。麦克风没有被当作这个接口已经接通的证据。

## 文件位置

- 仓库根目录：`amphion-live-vla-demo/`。
- 首页：`index.html`、`style.css`、`app.js`。
- 播放状态：`player.mjs`。
- 本地服务：`serve.py`，Python标准库，无需安装依赖。
- 原站归档：`research/`；原始资产：`assets/`。
- 素材再生成：`python3 scripts/extract_frames.py`，此开发操作需要 Pillow；浏览页面无需 Pillow。
- 软件检查：`node --test tests/*.test.mjs`。

## 发布与回滚

沿用本仓库现有 GitHub Pages 配置，从 `main` 发布根目录页面。无需前端构建；`.nojekyll` 保留。原网页归档在 `research/`。线上静态页没有 `/api/runtime/status` 服务；“现场交互”保持后端未连接状态。

回滚通过 `git revert` 撤销网页更新提交后推送，保留完整提交历史，不强制覆盖远端分支。

## 下一步接入顺序

真实联合动作后端和执行历史提交 → 当前仿真画面 → 当前帧问答 → FlexiSLM停止意图和执行取消 → 连续现场录屏。

保持原权重，后端未接通的功能不以模板答案代替。上层抽屉与已有底层抽屉问答数据不同，离线成绩不直接继承。GPU3现有任务不停止，本地版本不会连接、轮询或自动排队占用GPU。
