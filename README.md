# Spiderweb 中文模型

**[下载 SpiderWeb 10M Integrated](https://github.com/spiderweb647/Spiderweb/raw/refs/heads/main/SpiderWeb_10M_Integrated/SpiderWeb_10M_Integrated.zip)** · [下载 5M 轻量版](https://github.com/spiderweb647/Spiderweb/raw/refs/heads/main/SpiderWeb_5M_%E8%BD%BB%E9%87%8F%E7%89%88.zip) · [校验文件](./SHA256SUMS.txt)

两个版本都包含权重、词表、Python 推理代码和本机网页界面，可以在 CPU 上离线运行。首次试用建议下载 **10M Integrated**。需要复现早期 5M 实验时，使用原版轻量包。

| 版本 | 可训练参数 | 权重格式 | 词表大小 | 下载大小 |
| --- | ---: | --- | ---: | ---: |
| [10M Integrated](./SpiderWeb_10M_Integrated/) | 10,000,000 | FP16 · PyTorch | 32,768 | 17.96 MiB |
| [5M 轻量版](./SpiderWeb_5M_轻量版.zip) | 4,970,414 | BF16 · Safetensors | 16,384 | 9.49 MiB |

请分别解压，在各自目录中安装依赖。两版的词表、权重和启动脚本不能混用。

## 10M Integrated

[打开 10M 目录](./SpiderWeb_10M_Integrated/) · [安装与运行](./SpiderWeb_10M_Integrated/README.md) · [10M 校验文件](./SpiderWeb_10M_Integrated/SHA256SUMS.txt)

下载目录中的 `SpiderWeb_10M_Integrated.zip` 即可获得完整运行包，包含权重、词表、本机对话程序和训练说明。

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

[仓库校验清单](./SHA256SUMS.txt) 使用相对于仓库根目录的路径。单独下载压缩包时，可以在 PowerShell 中运行以下命令，再将结果与清单中对应的 SHA-256 对比。

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\SpiderWeb_10M_Integrated.zip
~~~

两个下载包都用于本地推理与研究，未附完整训练语料或优化器状态。请保留随包的来源与许可说明。第三方材料的许可仅适用于相应材料。
