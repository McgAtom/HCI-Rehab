# 复记 · 从网页试交互到手机原生版

2026-12-29　v0.2 设计记录。先用一个本地网页回答“镜头漏记时，人能否不用补做就修正记录”。暂定第一款移动产品面向 iPhone。网页只验证操作顺序，正式应用沿用已验证的状态、文案和用例，用 Swift 重建，不嵌入网页。

## 本轮做了什么

- 居家记录可以切换腕和踝。模拟正常记录、画面中断、误听继续，另可手记。两部位用同一套记录规则与不同插图，没有运行 AI。镜头观察与本人确认独立保留，总数还可以标为不确定。
- 床旁只保留一个查房问题。根据 B0 的自查，去掉默认选择，求助提示保留到放大页，写明无法发送。网页刷新会清空，不声称已写入设备或联系到医院。
- 首稿把演练步骤放在操作区下方。390 × 844 视口中首屏看不见下一步。调整后窄屏只显示当前可点的一步，桌面仍能看全流程。这是布局自查，没有证据证明节省了患者时间。
- 用桌面 Chrome 进行浏览器走查。窄视口模拟脚踝记到 2 次、中断、改为 3 次并保存，再改为不确定。走查了旁人说“继续”后保持暂停、床旁选题与放大。宽视口走通手腕暂停、预览、继续和核对。全是虚构情境。未做手机真机、可用性或临床测试。引导按钮直接提示答案，正式评估时须撤掉，避免污染任务结果。

## 为什么先做 iPhone

一个人开发且目标先放在苹果设备上。最需要尽早确认的是相机能不能稳定看到指定部位、口令漏听时人能不能停，以及关镜头后记录会不会丢。选择 Swift 和 [SwiftUI](https://developer.apple.com/documentation/swiftui/) 便于先在一个原生工程里验证界面、权限和中断处理。若明确首发就要覆盖 Android，再比较跨平台 UI 与两端相机和语音适配的工作量。当前不维护两套移动端。

| 先后 | 方案 | 检查后再继续 |
|---|---|---|
| 1 | SwiftUI 画记录、核对和床旁卡。把当前状态和允许的操作集中在一个 Swift 状态模型。用 [SwiftData](https://developer.apple.com/documentation/swiftdata) 存本机草稿与本人确认结果 | 模拟输入即可。核对退出恢复、重复保存、未知次数。无需账户、服务器或手表 |
| 2 | [AVFoundation](https://developer.apple.com/documentation/avfoundation/avcapturesession) 提供相机帧。先试一个腕部项目，用 [Vision](https://developer.apple.com/videos/play/wwdc2020/10653/) 评估手掌和前臂点是否同时可见 | 用授权素材及真机评估。测平移误计、遮挡漏计、错误侧别、暂停后是否停止采集。看不清就保留手记 |
| 3 | [Speech](https://developer.apple.com/documentation/speech/sfspeechrecognizer/supportsondevicerecognition) 先做中文“暂停”，检查设备和语言支持并[强制仅在设备端识别](https://developer.apple.com/documentation/speech/sfspeechrecognitionrequest/requiresondevicerecognition) | 无本地能力就关语音，保留可触及的大按钮。真机测噪声、试停、误听和回执。无独立退路则不用远距控制 |
| 4 | 踝部单独试 [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/ios) 的膝、踝、足跟和前足点 | 若局部取景或覆盖物影响点位，保持手记。不要把腕部规则照搬到脚部。Apple Watch 仅在用户确需独立暂停方式时再评估 |

网页演示只跨越“准备、开始、暂停或中断、核对、保存”。真实采集前的权限确认、专业安排核对、试停、重新授权及计时关闭尚未实现。摄像头和语音不参与床旁备忘。当前没有动作准确率数据，不将计数解释为康复效果。
