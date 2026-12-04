---
layout: post
title: "Conda初始化"
date: 2024-01-17 17:39:00 +0800
permalink: /notes/conda-init/
categories: ["Linux 与环境"]
tags: ["Linux"]
---

Do you wish to update your shell profile to automatically initialize conda?
This will activate conda on startup and change the command prompt when activated.
If you'd prefer that conda's base environment not be activated on startup,
run the following command when conda is activated:

<aside>
💡 conda config --set auto_activate_base false

</aside>

You can undo this by running `conda init --reverse $SHELL`?

conda配置

source ~/.bashrc
