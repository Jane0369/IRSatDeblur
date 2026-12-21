# IRSatDeblur

[English](README.md) · [下载](#下载) · [数据来源](#数据来源) · [适用实验](#适用实验) · [相关论文](#相关论文)

**IRSatDeblur** 面向卫星短波红外图像的单幅盲运动去模糊研究。数据集覆盖 **48 个场景**，包含 **3,072 张参考图像和 12,288 张合成模糊图像**。每张参考图对应四档模糊程度，便于在相同场景、相同位置观察模型对弱对比度边缘和细小纹理的恢复能力。

## 下载

| 文件 | 下载入口 | 提取码 | 大小 |
|:---|:---|:---:|---:|
| `IRSatDeblur.zip` | **[Hugging Face](https://huggingface.co/datasets/Why0369/IRSatDeblur/resolve/main/IRSatDeblur.zip?download=true)** | — | 5.38 GB |
| `IRSatDeblur.zip` | **[百度网盘下载](https://pan.baidu.com/s/1QmPmqv3NMhMh-GytF36dwQ?pwd=vpit)** | **`vpit`** | 5.38 GB |

训练集、验证集和测试集都在同一个压缩包内。上方两个入口提供相同的文件，任选其一即可。也可在 [Hugging Face 数据集主页](https://huggingface.co/datasets/Why0369/IRSatDeblur) 查看配对清单。GitHub 的 **Download ZIP** 仅包含说明文档、配对清单和校验值。

1. 下载后可核对 [SHA256SUMS](SHA256SUMS) 中的 SHA-256 校验值。完整文件大小为 5,382,412,657 字节。
2. 新建 `IRSatDeblur` 文件夹并将压缩包解压至其中，解压后可直接看到 `train`、`val`、`test` 三个目录。
3. 点击下表第一列可查看对应的模糊图与参考图配对清单。

## 数据划分

每个场景选取 64 张参考帧，图像均为 1024 × 1024 的 8 位单通道灰度 PNG。合成模糊前按场景划分数据，三个集合之间没有重复场景。同一参考帧及其四张模糊图始终位于同一个集合。

| 集合与配对清单 | 场景数 | 参考图数量 | 模糊图数量 | 每档图像对数 |
|:---|---:|---:|---:|---:|
| [训练集](splits/train.csv) | 32 | 2,048 | 8,192 | 2,048 |
| [验证集](splits/val.csv) | 8 | 512 | 2,048 | 512 |
| [测试集](splits/test.csv) | 8 | 512 | 2,048 | 512 |
| **合计** | **48** | **3,072** | **12,288** | **3,072** |

### 文件结构与配对

```text
IRSatDeblur/
├── train/
│   ├── blur/
│   │   ├── 000071_000430_b01.png
│   │   ├── 000071_000430_b02.png
│   │   ├── 000071_000430_b03.png
│   │   └── 000071_000430_b04.png
│   └── sharp/
│       └── 000071_000430.png
├── val/
│   ├── blur/
│   └── sharp/
└── test/
    ├── blur/
    └── sharp/
```

上例中，`000071` 是场景编号，`000430` 是帧编号。后缀 `b01`、`b02`、`b03`、`b04` 分别表示轻度、中度、重度和极重度模糊。这四张模糊图共用一张参考图 `000071_000430.png`。清单中的 `blur` 和 `sharp` 两列均为相对于解压目录的路径。英文首页提供了 [Python 读取示例](README.md#file-layout)。

## 数据来源

1. **原始卫星背景。** [IRSatVideo-LEO](https://github.com/XinyiYing/IRSatVideo) 使用 Landsat 8/9 的短波红外影像作为真实背景，并在此基础上模拟平台运动和目标，构建用于红外小目标检测的视频序列。
2. **参考帧。** 我们从 [Science Data Bank V2](https://www.scidb.cn/en/detail?dataSetId=66dcdb23a0fe41c4af7132b71124ab41&version=V2) 公开的 [SatVideoIRSDT](https://github.com/TinaLRJ/SatVideoIRSDT) 数据中选取 IRSatVideo-LEO 部分的 48 个场景，沿时间轴抽取参考帧。构建过程只使用图像，不使用检测标注。
3. **合成运动模糊。** 对参考帧进行平移和相机旋转变换，在模拟曝光时间内对多个视图积分，产生随空间位置变化的运动模糊。`sharp` 保存额外施加模糊前的参考帧，`blur` 保存合成结果。

## 适用实验

| 研究问题 | 推荐做法 |
|:---|:---|
| 单幅红外图像盲去模糊 | 使用成对图像训练，在验证集选择权重，在测试集的 8 个独立场景上评估。 |
| 模型对不同模糊程度的适应性 | 在相同的 512 张测试参考图上，分别统计四档模糊的恢复指标。 |
| 边缘和纹理恢复 | 在输入、各模型输出和参考图上截取同一位置，统一灰度范围后对比局部细节。 |
| 跨数据集迁移 | 使用其他数据集上训练的权重直接推理，将结果与在 IRSatDeblur 上训练或微调的结果分开报告。 |

### 评测方法

盲去模糊推理时，模型只接收模糊图像。参考图用于计算指标，模糊档位用于分组统计。压缩包不含逐图运动参数、模糊核或生成脚本。

如需与 FDGNet 论文的结果对比，请对全部 2,048 对测试图像进行原分辨率评测。先将输出裁剪至有效灰度范围并四舍五入为 8 位灰度图，再计算 PSNR、SSIM 和 MAE。PSNR 的峰值取 255，SSIM 使用 11 × 11 的高斯窗口，标准差为 1.5。MAE 在 [0, 1] 灰度范围内计算。各项指标先逐图计算，再对图像取平均。

## 相关论文

**FDGNet: Fine-detail-guided gating for blind motion deblurring of satellite shortwave infrared images**

论文正在准备中。预印本公开后，将在此补充 arXiv 链接及引用信息。

## 引用与使用说明

使用本数据集时，请注明 IRSatDeblur 并引用上游数据资源。

- Li 等，红外视频卫星空中动目标检测数据集，Science Data Bank V2，2025 年。[数据集 DOI](https://doi.org/10.57760/sciencedb.j00240.00077) · [SatVideoIRSDT 论文](https://doi.org/10.11834/jig.250536)
- Ying 等，*Infrared Small Target Detection in Satellite Videos: A New Dataset and a Novel Recurrent Feature Refinement Framework*，IEEE Transactions on Geoscience and Remote Sensing，2025 年。[IRSatVideo 论文](https://doi.org/10.1109/TGRS.2025.3542368)

[原始数据集记录](https://api.datacite.org/dois/10.57760/sciencedb.j00240.00077) 标注的许可为 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh-hans)。IRSatDeblur 作者已另行获得公开分发所选参考帧及其合成模糊图的授权，该授权不自动延伸至其他使用者的再次分发。
