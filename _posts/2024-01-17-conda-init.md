---
layout: post
title: "Conda 初始化后如何关闭自动进入 base"
description: "让终端保留 conda 命令，同时避免每次启动都进入 base 环境。"
date: 2024-01-17 17:39:00 +0800
permalink: /notes/conda-init/
categories: ["Linux 与环境"]
tags: ["Linux"]
---

安装 Conda 后，如果希望新终端能直接运行 `conda activate`，先按使用的 Shell 初始化，例如 Bash：

```bash
conda init bash
```

重新打开终端后，如果提示符每次都带 `(base)`，可关闭自动激活：

```bash
conda config --set auto_activate_base false
```

重新打开终端，再运行 `conda activate 环境名` 就能手动切换。如果当前会话已进入 `base`，可以先执行 `conda deactivate`。
