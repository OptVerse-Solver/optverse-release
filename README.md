# Huawei OptVerse Solver Standard Edition

华为天筹求解器标准版 / Huawei OptVerse Solver Standard Edition

**3.9.1** · **LP / MILP / QP / SOCP / NLP / CP**<br>
**SDK**：C++ · Python（CPython 3.10–3.13）<br>
**Utilities**：IIS · Feas-Relax · Callbacks · Sensitivity analysis · Multi-objective · General constraints

适用范围见 API 文档。 / Availability varies by problem type.

## 下载 / Download

| 平台 / Platform | 安装包 / Package |
| --- | --- |
| Linux x86_64 | [tar.gz](https://github.com/OptVerse-Solver/optverse-release/releases/download/v3.9.1/optverse.3.9.1-141185951.linux.x86_64.tar.gz) |
| Linux ARM64 (aarch64) | [tar.gz](https://github.com/OptVerse-Solver/optverse-release/releases/download/v3.9.1/optverse.3.9.1-141185951.linux.aarch64.tar.gz) |
| Windows x86_64（预览 / Preview） | [zip](https://github.com/OptVerse-Solver/optverse-release/releases/download/v3.9.1/optverse.3.9.1.windows.zip) |

[最新版本 / Latest release](https://github.com/OptVerse-Solver/optverse-release/releases/latest) · [本版 SHA-256 / Checksums](https://github.com/OptVerse-Solver/optverse-release/releases/tag/v3.9.1#sha256)

参考手册 / Reference manuals：[中文](https://optverse-user-manual.readthedocs.io/zh-cn/latest/) · [English](https://optverse-user-manual.readthedocs.io/en/latest/)

3.9.3 在线安装指南（与本页 3.9.1 安装包版本不同） / Online installation guide for 3.9.3 (different from the 3.9.1 packages on this page) · [中文](https://optverse-user-manual.readthedocs.io/zh-cn/latest/manual_text/installation.html) · [English](https://optverse-user-manual.readthedocs.io/en/latest/manual_text/installation.html)

## 安装 / Installation

如需指定许可证文件，请将示例路径替换为实际路径；否则跳过设置 `OPTV_LICENSE_FILE` 的命令。

If you use a license file, replace the example path with its actual location. Otherwise, skip the `OPTV_LICENSE_FILE` line.

Linux x86_64；ARM64 请将包名中的 `x86_64` 替换为 `aarch64`。 / On Linux x86_64; use `aarch64` for ARM64.

```bash
tar -xzf optverse.3.9.1-141185951.linux.x86_64.tar.gz
export LD_LIBRARY_PATH="$PWD/optverse/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export OPTV_LICENSE_FILE="/absolute/path/Optverse.lic"

# Verify installation
./optverse/bin/optverse --help
./optverse/bin/optverse ./optverse/examples/data/lp-example.lp
```

Windows 操作系统安装流程。 / On Windows.

```powershell
Expand-Archive -Path .\optverse.3.9.1.windows.zip -DestinationPath .\optverse
$env:PATH = "$((Resolve-Path .\optverse\bin).Path);$env:PATH"
$env:OPTV_LICENSE_FILE = "C:\licenses\Optverse.lic"

# Verify installation
.\optverse\bin\optverse.exe --help
.\optverse\bin\optverse.exe .\optverse\examples\data\lp-example.lp
```

### Python SDK

使用随包 wheel 和 [uv](https://docs.astral.sh/uv/) 安装。以下示例为 CPython 3.12；其他版本请同时修改 Python 版本和 wheel 标签，ARM64 请将 `x86_64` 改为 `aarch64`。

Install the bundled wheel with uv. These examples use CPython 3.12; update the Python version and wheel tags for other versions, and use `aarch64` for ARM64.

Linux：

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python ./optverse/dist/optvpy-3.9.1-cp312-cp312-manylinux_2_27_x86_64.whl
.venv/bin/python ./optverse/examples/python/lp1.py
```

Windows PowerShell：

```powershell
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe .\optverse\dist\optvpy-3.9.1-cp312-cp312-win_amd64.whl
.\.venv\Scripts\python.exe .\optverse\examples\python\lp1.py
```

也可从正式 PyPI 安装 / Alternatively, install from [PyPI](https://pypi.org/project/optvpy/3.9.1/)：

```bash
uv pip install --index-url https://pypi.org/simple "optvpy==3.9.1"
```

## 使用许可 / Licensing

求解器与 SDK 的使用范围以本版最终用户许可协议和适用授权为准。如有疑问，请联系 [optverse@huawei.com](mailto:optverse@huawei.com)。

Use of the solver and SDKs is governed by the EULA for this version and your applicable license. Contact the team for licensing questions.

- **求解器与 SDK / Solver & SDKs**：[EULA 中文](licenses/3.9.1/optv-eula_cn.pdf) · [English](licenses/3.9.1/optv-eula_en.pdf)
- **公开文档 / Public documentation**：[Apache 2.0](docs/LICENSE)，不含求解器、SDK、EULA 和另有许可的第三方内容。 / Excludes the solver, SDKs, EULA, and separately licensed third-party content.
