# SpiderWeb 中文模型

**[下载 SpiderWeb 10M Integrated](https://github.com/spiderweb647/SpiderWeb-5M/raw/refs/heads/main/SpiderWeb_10M_Integrated.zip)** · [下载 5M 轻量版](https://github.com/spiderweb647/SpiderWeb-5M/raw/refs/heads/main/SpiderWeb_5M_%E8%BD%BB%E9%87%8F%E7%89%88.zip) · [校验文件](./SHA256SUMS.txt)

两个版本都包含权重、词表、Python 推理代码和本机网页界面，可以在 CPU 上离线运行。首次试用建议下载 **10M Integrated**。需要复现早期 5M 实验时，使用原版轻量包。

| 版本 | 可训练参数 | 权重格式 | 词表大小 | 下载大小 |
| --- | ---: | --- | ---: | ---: |
| [10M Integrated](./SpiderWeb_10M_Integrated.zip) | 10,000,000 | FP16 · PyTorch | 32,768 | 17.96 MiB |
| [5M 轻量版](./SpiderWeb_5M_轻量版.zip) | 4,970,414 | BF16 · Safetensors | 16,384 | 9.49 MiB |

请分别解压，在各自目录中安装依赖。两版的词表、权重和启动脚本不能混用。

## 启动 10M Integrated

完整解压 `SpiderWeb_10M_Integrated.zip`，进入有 `requirements.txt` 的同名文件夹。以下命令在 Windows PowerShell 中执行。首次安装依赖需要联网。

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -B -X utf8 serve.py
~~~

浏览器会打开本机对话页。左下角应显示训练步数 **81,620**。退出时点击页面中的「退出」，或在终端按 Ctrl+C。

如需直接在命令行对话，在同一目录执行以下命令。

~~~powershell
.\.venv\Scripts\python.exe -B -X utf8 chat.py --context 8192
~~~

输入 `/load 文本文件路径` 读取 UTF-8 材料，`/clear` 清空对话，`/quit` 退出。命令行默认离线。网页端启用联网检索或在命令行使用 `/web` 时，检索词会发送给资料站点，请勿输入敏感信息。

### 10M 包内文件

| 文件 | 用途 |
| --- | --- |
| `checkpoints/final.half.pt` | 最终权重，以 FP16 保存，在 CPU 上按 FP32 计算 |
| `data/vocab.json` | 与权重配套的分词器 |
| `docs/本机使用.md` | 对话、附件、长文本与检索操作 |
| `docs/训练记录.html` | 离线查看各阶段的训练步数和数据量 |
| `docs/参数扩容.md`、`docs/本轮问题注意力.md` | 查看模型结构与阅读机制 |
| `CHECKSUMS.sha256` | 核对包内文件 |

10M 模型从 5,000,000 参数的初始状态扩容，累计训练 81,620 步。它有 32 层，在第 8、20、32 层额外处理本轮问题。上下文上限为 32,768 个词元，历史、材料、当前问题和生成内容共用这份预算。长文本处理可能较慢，模型也可能漏读信息或生成错误答案，请对照原文核实。

<details>
<summary><strong>启动 5M 轻量版</strong></summary>

解压 `SpiderWeb_5M_轻量版.zip`，进入 `SpiderWeb_5M` 文件夹。使用 Python 3.12 创建独立环境。

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-inference.txt
.\.venv\Scripts\python.exe -B -X utf8 app.py
~~~

命令行单次测试可运行以下命令。

~~~powershell
.\.venv\Scripts\python.exe -B -X utf8 console.py --base --mode chat --question "你好"
~~~

轻量版不含本机百科库和 Python 运行环境。模型卡、使用说明和文件清单 `manifest.json` 随包提供。

</details>

## 下载校验与使用范围

在压缩包所在目录运行以下命令，将结果与 [SHA256SUMS.txt](./SHA256SUMS.txt) 中对应的值比对。

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\SpiderWeb_10M_Integrated.zip
~~~

两个下载包都用于本地推理与研究，未附完整训练语料或优化器状态。请保留随包的来源与许可说明。第三方材料的许可仅适用于相应材料。
