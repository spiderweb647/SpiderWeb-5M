# SpiderWeb 5M

SpiderWeb 5M 是一个支持中文对话、摘要、改写和阅读实验的本地模型，共有 4,970,414 个可训练参数。轻量版包含 BF16 权重、16,384 项词表、推理程序、模型卡和使用说明。可以使用 CPU 离线运行。

## 快速开始

下载并解压 [SpiderWeb_5M_轻量版.zip](./SpiderWeb_5M_轻量版.zip)。在解压后的 `SpiderWeb_5M` 目录中打开 PowerShell，使用 Python 3.12 执行以下命令。首次安装依赖需要联网。

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-inference.txt
.\.venv\Scripts\python.exe -B -X utf8 console.py --base --mode chat --question "你好"
~~~

如需图形界面，在同一目录中执行以下命令。程序会启动本地服务并打开浏览器。

~~~powershell
.\.venv\Scripts\python.exe -B -X utf8 app.py
~~~

## 文件校验

| 文件 | SHA-256 |
| --- | --- |
| SpiderWeb_5M_轻量版.zip | `599e806b7151bf9ed6ca327da9376eea4eda39189de2d0124420c1587979f410` |
| results/spiderweb.safetensors | `9b39ecd89e3f76435e677e73ad8d57a53a5019385ede59565ef24d8cd47ba7db` |
| data/lexicon.json | `57658a0b98a5bbb1f1464a18791540b8e86f23434c9318161bff8c9281e7229a` |

解压后的 manifest.json 列出了 31 个文件的大小和 SHA-256。请保留原目录结构和文件字节，启动时程序会校验模型、词表和核心代码。

## 使用范围

轻量版未附带 Windows 运行环境、本机百科库或训练归档。模型为研究实验版，生成的信息可能有误，请核对输出。性能、评测方法和使用限制详见包内的《模型卡》和《使用说明》。请在核实训练及评测材料的许可和归属要求前保持仓库私有。
