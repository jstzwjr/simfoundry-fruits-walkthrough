# SimFoundry A 重建教程 · Fruits

用一段桌面视频，逐步看懂抽帧、深度估计、物体网格、物理准备和仿真组装。初次学习可以先看第 1b、2、3、5、7、10、14 阶段，再回来看坐标和物理细节。阶段页面大多来自 Fruits 的实际运行，补充说明页会标注跳过的阶段和替代流程。

## 从视频到仿真的关键画面

| [1b · 从视频抽帧](stages/01-frames/index.html) | [2 · 估计深度](stages/02-depth/index.html) |
|---|---|
| ![参考画面，桌面上有四种水果和两个托盘](stages/02-depth/preview/11-rgb.png) | ![同一画面的 DA3 深度图，紫色近，黄色远](stages/02-depth/preview/11-depth.png) |
| 这张画面对应 15 张输入帧中的第 11 个索引，后续被选为参考帧。 | 同一视角的深度图，用颜色表示各像素离相机的远近。 |
| **[3 · 圈出桌面](stages/03-reference/index.html)** | **[5 · 移除物体并补画桌面](stages/05-decomposition/index.html)** |
| ![SAM3 在参考帧上的桌面遮罩叠加图](stages/03-reference/mask-review/overlays/idx11_frame_0331_desk_m01_cover76.30pct_conf0.8203_pass.png) | ![FLUX 补画后的桌面，水果和托盘已移除](stages/05-decomposition/flux-stage5/06-after.png) |
| 彩色叠加显示 SAM3 圈出的桌面区域。 | 移除六件物体后，FLUX 在遮罩内补上木纹。 |

### 从照片生成物体网格

![第 7 阶段查看器，从左到右是梨的透明照片、灰色几何网格和带纹理网格](readme-assets/mesh-preview.png)

从左到右是用于建模的透明照片、只显示形状的灰模，以及带颜色和材质的三维网格。[查看第 7 阶段交互模型](stages/07-meshes/index.html)

| [14 · 在 Isaac Sim 6.1 中组装](stages/14-simulation/index.html) | [2 · DA3 高斯对照](stages/14-simulation/index.html#da3-gaussian) |
|---|---|
| ![Isaac Sim 6.1 俯视图，六件独立资产和 Panda 机械臂放在支撑面上](stages/14-simulation/isaac61/03_overhead.png) | ![DA3 高斯在参考相机视角下的渲染，保留了原来的桌面和物体](stages/14-simulation/gaussian/gaussian_same_view.png) |
| 仿真场景用独立资产摆放六件物体，图中使用临时支撑面。 | 高斯保留了原画面中的桌面和六件物体，供观察换视角后的外观。 |

## 打开方式

下载或克隆后进入本目录，直接打开 [展示目录](index.html)。也可以用 Python 启动本地静态服务。

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

打开浏览器里的 `http://127.0.0.1:8000/`。图片、视频和浏览器查看器都在本目录内，无需安装 SimFoundry 或下载模型。若在 GitHub 仓库文件列表点击 HTML，只会显示文件内容。要在线查看，可以将本目录作为静态网站根目录。

## 阶段索引

| 阶段 | 展示页 | 可以看到什么 | 上游代码 |
|---|---|---|---|
| 1b | [抽取视频帧](stages/01-frames/index.html) | 原始视频和送给 DA3 的 15 张图 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/1b_process_raw_video.py) |
| 2 | [估计深度和相机](stages/02-depth/index.html) | 逐帧对照 RGB、深度、置信度，查看高斯旁路 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/2_run_depth.py) |
| 3 | [找桌面和选参考帧](stages/03-reference/index.html) | 四张候选、全部 SAM3 遮罩、桌面拟合数据 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/3_segment_ground_plane.py) |
| 4 | [建立桌面坐标系](stages/04-world-frame/index.html) | 交互对比坐标变换前后的点云 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/4_unify_world_frame.py) |
| 5 | [把物体与背景分开](stages/05-decomposition/index.html) | 逐轮移除六件物体，比较 RGB 补画和深度补洞 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/5_decompose_scene.py) |
| 6 | [准备物体图像](stages/06-object-images/index.html) | 前景图、透明遮罩、补边与超分辨率结果 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/6_upsample_object_images.py) |
| 7 | [生成三维网格](stages/07-meshes/index.html) | 比较几何和带纹理的模型，查看材质贴图 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/7_generate_object_meshes.py) |
| 8 | [恢复物体位姿](stages/08-poses/index.html) | 比较观测点云、规范模型、粗配准和精配准 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/8_match_object_poses.py) |
| 9 | [识别可动部件](stages/09-articulation/index.html) | 可选阶段说明，Fruits 未执行 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/9_articulate_objects.py) |
| 10 | [组装场景](stages/10-assembly/index.html) | 六件物体、观测点云和剩余背景 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/10_compile_scene.py) |
| 11 | [赋予物理属性](stages/11-physics-assets/index.html) | 质量、摩擦、碰撞网格与 URDF | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/11_make_objects_sim_ready.py) |
| 12 | [让物体落稳](stages/12-stabilization/index.html) | 播放模拟，比较初始与落稳位姿 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/12_stabilize_physics.py) |
| 13 | [导出仿真资产](stages/13-usd/index.html) | 六件 Isaac Sim 6.1 原生 USD 的结构与外观 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/13_import_usd.py) |
| 14 | [在模拟器里组装](stages/14-simulation/index.html) | Isaac Sim 6.1 原生场景与 DA3 高斯对照 | [脚本](https://github.com/NVlabs/SimFoundry/blob/main/scripts/pipeline/A_reconstruction/stages/14_create_og_scene.py) |

## 阅读时容易混淆的地方

- 阶段 5 是单张参考帧上的物体移除和补洞。页面保留了本次 FLUX、GPT Image 与深度补洞的对照。
- 阶段 9 需要可动部件识别的可选环境，Fruits 没有执行。视频入口使用 1b，因此 1a 双目采图也不属于这次运行。
- 阶段 14 的实际渲染来自 Isaac Sim 6.1 原生替代场景。原版 OmniGibson 在准备兼容物体 USD 时受 Isaac Sim 5.1 RTX 崩溃阻塞，所以此示例没有原版第 14 阶段场景 JSON。
- 第 14 阶段页面底部的 DA3 高斯对照来自第 2 阶段的可选导出，输入是原始 15 帧，六件物体仍在高斯画面里。独立的第 2c 阶段和自动背景流程均未运行。
- 阶段 7 的 OBJ 原始网格采用 `.obj.gz`，解压后可用于网格工具。页面中的交互预览可以直接打开。

## 上传到 Git

请用 Git 客户端提交整个目录，以保留 HTML 和资源之间的相对路径。目录约 715 MiB，最大单文件约 37 MiB。GitHub 网页上传的单文件限制是 25 MiB。以普通 Git 推送时，本包内的单个文件无需 Git LFS。[GitHub 文件大小说明](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)

## 来源

示例视频来自 [NVIDIA SimFoundry 的 Fruits.mp4](https://github.com/NVlabs/SimFoundry/blob/main/docs/assets/example_videos/Fruits.mp4)。浏览器三维预览用到了 Three.js 和 Plotly.js，相关版权信息见查看器脚本和 [第三方许可说明](THIRD_PARTY_NOTICES.md)。阶段 14 的 Panda 外观来自 [BEHAVIOR-1K 公开机器人资产](https://huggingface.co/datasets/behavior-1k/zipped-datasets)。该页保存预览资源，完整 Panda 仿真资产仍从原发布方获取。
