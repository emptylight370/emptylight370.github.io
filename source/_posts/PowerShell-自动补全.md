---
title: PowerShell自动补全
date: '2027-01-02T19:20:22+08:00'
updated: '2027-01-02T20:30:57+08:00'
tags:
  - Windows
  - PowerShell
permalink: /post/2027/01/powershell-autocompletion-ju96t.html
comments: true
toc: true
---



PowerShell其实是有自动补全的，只是需要自己启用。并且启用有两种方法，下文列出。

## 原生补全注册

工具使用​`Register-ArgumentCompleter`​可以注册补全，一般能够用​`--help`​输出帮助列表，从中找到​`completion`​、​`completions`等子命令，一般会在这里给出补全，比如mise、pnpm等。

```powershell
mise completion pwsh --install
mise completions pwsh --install
pnpm completion pwsh
```

具体帮助文档可以查询：

```powershell
mise completion --help
pnpm completion --help
```

这种方法一般要求程序自身提供补全脚本，安装方法视程序自身说明而定，可能需要写入​`$profile`​或执行类似操作。默认触发补全的按键可用​<kbd>CTRL</kbd>​+​<kbd>SPACE</kbd>​或​<kbd>TAB</kbd>，前者会显示选择面板，后者会直接上屏补全结果。

## PowerShell模块

[PSCompletions](https://pscompletions.abgox.com/ "PSCompletions")模块能够提供补全，安装方法见[https://pscompletions.abgox.com/docs/shells](https://pscompletions.abgox.com/docs/shells)。安装之后需要打开​`$profile`写入加载命令。

默认触发补全的按键是​<kbd>TAB</kbd>​，替换自带的​<kbd>TAB</kbd>​按键功能。模块自身无帮助菜单，命令提示需要对​`psc`​使用​<kbd>TAB</kbd>补全查看。

使用​`psc add`​可以添加补全，可用列表可见[completions.zh-CN.md · abgox/PSCompletions - Gitee.com](https://gitee.com/abgox/PSCompletions/blob/index/completions.zh-CN.md)（[补全库 - PSCompletions](https://pscompletions.abgox.com/docs/completion-library)）。此外，已安装的原生补全也会接入补全列表，注意不要重复配置。

使用​`psc list`可以查看已经安装的补全列表。
