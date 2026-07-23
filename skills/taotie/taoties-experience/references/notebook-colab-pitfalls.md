# Notebook / Colab 部署注意事项

## JSON 弯引号陷阱

`.ipynb` 文件本质是 JSON。中文弯引号 `""` 在 JSON 字符串中会被解析器误认为是字符串结束符，导致 `SyntaxError: Expected ',' or ']' after array element`。

**错误示例**（Colab 拖拽上传报错）：
```json
"source": ["!memo-repository mamo add \"Python 的 asyncio 库...\""]
```
这里的 `"` 和 `"` 是 Unicode 字符，但在 JSON 中与 `"`（字符串定界符）冲突。

**修复方案**：用 Python `subprocess` 替代 `!` 魔法命令，彻底避免 shell 引号嵌套：

```python
import subprocess, json

def mamo(*args):
    cmd = ['memo-repository', 'mamo'] + list(args)
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode != 0:
        print(f'ERROR: {r.stderr.strip()}')
        return None
    return r.stdout.strip()

# 安全调用，无需担心引号
mamo('add', '包含任意""中文的内容', '--tag', 'python')
```

**验证**：写完后运行 `python3 -c "import json; json.load(open('xxx.ipynb')); print('JSON OK')"`。

## Colab 不支持 Gitee

Colab 的 "File → Open notebook → GitHub" 只支持 GitHub，不支持 Gitee。

**绕过方案**：
1. 将仓库同步到 GitHub（`git remote add github ... && git push github main`）
2. 用户在 Colab 中用 GitHub URL 直接打开

**pip install 不受影响**：Colab 可以用 `!pip install git+https://gitee.com/...` 安装公开仓库，因为 pip 直接走 git clone。

## Notebook 中 pip install 从 Gitee

```python
# 公开仓库可直接安装
!pip install -q git+https://gitee.com/zhaoxuefeng199508/memo-repository.git
```

只要 Gitee 仓库是公开的，Colab 环境可以无认证 clone。
