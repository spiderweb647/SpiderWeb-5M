# SpiderWeb 10M Integrated

**[下载 10M 完整运行包](https://github.com/spiderweb647/Spiderweb/raw/refs/heads/main/SpiderWeb_10M_Integrated/SpiderWeb_10M_Integrated.zip)** · [校验清单](./SHA256SUMS.txt) · [返回仓库首页](../)

这款中文模型有 **10,000,000 个可训练参数**，支持 CPU 离线对话和长文本阅读。下载文件大小为 17.96 MiB，权重、词表、推理代码和说明文档均已打包。

## 下载与校验

将 `SpiderWeb_10M_Integrated.zip` 和 `SHA256SUMS.txt` 保存到同一目录。在 PowerShell 中运行以下命令，结果为 `True` 表示校验通过。

~~~powershell
$expected = ((Get-Content .\SHA256SUMS.txt -TotalCount 1) -split '\s+')[0]
(Get-FileHash .\SpiderWeb_10M_Integrated.zip -Algorithm SHA256).Hash -eq $expected
~~~

## 安装与启动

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

## 使用范围

运行包不含完整训练语料或优化器状态。模型用于本地推理与研究，请保留随包提供的来源和许可说明。
