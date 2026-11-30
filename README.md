# Yu

I build open-source research tools and work with teams on AI applications across the frontend and backend. For Xunji Meian, I led the system design and AI backend for a 3D conversational avatar, working with the team to connect the browser interface to dialogue and speech services. My research focuses on deep learning for video understanding.

我开发开源科研工具，也参与 AI 应用的前后端开发。在「寻迹梅庵」项目中，我主导三维数字人的系统设计和 AI 后端，与团队一起把问答和语音服务接入网页端。科研上，我关注深度学习如何理解视频中的变化。

[完整中文版 · Chinese edition](README.zh-CN.md)

## Featured projects · 精选项目

### Scientific Figure Design · 科研绘图与审图

A Codex skill and CLI for drawing and reviewing research figures. Generate editable SVG and PDF from a shared figure definition, or try native Visio export on Windows (preview).

面向科研绘图和审图的 Codex Skill 与命令行工具。使用同一份图稿定义生成可编辑的 SVG 和 PDF，也可在 Windows 上试用原生 Visio 导出（预览功能）。

[Repository / 仓库](https://github.com/a0984076234-byte/scientific-figure-design) · [v0.1.0 Release / 发行版](https://github.com/a0984076234-byte/scientific-figure-design/releases/tag/v0.1.0)

### Meian Avatar · 寻迹梅庵

A 3D conversational avatar system with swappable characters, first used in the Xunji Meian campus heritage project. The Vue and Three.js frontend renders and animates the character. The Django backend retrieves reference material and connects to a language model and speech synthesis. Users can open the references alongside an answer.

可更换角色的三维对话数字人系统，最初用于「寻迹梅庵」校园历史项目。前端用 Vue 和 Three.js 渲染三维角色与面部动画；Django 后端负责资料检索，并接入语言模型和语音合成服务。用户可以在回答旁打开参考资料，核对内容出处。

[Repository / 仓库](https://github.com/a0984076234-byte/meian-avatar) · [Demo recording / 演示录像](https://github.com/a0984076234-byte/meian-avatar/releases/tag/v0.1.0)

### LapTune

An open-source tuning lab for camera-guided race cars. Replay runs, compare controller settings on new test runs, and explore closed-loop steering in a browser sandbox.

面向视觉循迹竞赛智能车的开源调参实验室。可以回放行驶记录，在独立复测中比较控制参数，也可以在浏览器沙盒里观察闭环转向。

[Repository / 仓库](https://github.com/a0984076234-byte/laptune) · [Online sandbox / 在线沙盒](https://a0984076234-byte.github.io/laptune/)

### Yincheng Bid Review · 银城物业标书工作台

A bid review demo that connects tender requirements to response sections and lets reviewers check the links before export.

投标文件审校演示，将招标要求与响应章节关联起来，便于在导出前逐条人工核对。

[Repository / 仓库](https://github.com/a0984076234-byte/yincheng-bid-demo)

### Codex Boot Animation

A Windows and macOS launcher that adds themed startup animations to Codex.

为 Codex 提供主题启动动画，支持 Windows 和 macOS。

[Repository / 仓库](https://github.com/a0984076234-byte/Codex-boot-animation)

### Treehole Echo · 树洞回声

A web-based prop for the short film *Treehole Echo*.

为微电影《树洞回声》制作的虚拟道具网页。

[Repository / 仓库](https://github.com/a0984076234-byte/treehole-echo-props)

## Research interests · 研究兴趣

My work focuses on video segmentation and point tracking. I study how models trace an object's boundaries and match points across frames when the camera moves or parts of the object disappear from view. In a student research project on surgical navigation, I explore how to keep preoperative 3D information aligned with the live view.

我的研究聚焦视频分割和点追踪。我想弄清，当相机移动或目标局部被遮挡时，模型怎样找准目标的边界，又怎样把不同画面里的同一个点对应起来。手术导航是其中一个应用，我在学生科研项目中探索如何让术前三维信息与实时术中画面保持对齐。
