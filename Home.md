Welcome to the bingxie wiki!


## 插件功能使用
> 本地安装
1. 打开一个shell
2. 进入“扩展功能”
3. 选择左下方的“本地安装”，找到插件压缩包

## 插件压缩包内容
![插件压缩包内容](https://github.com/dbgee/bingxie/blob/master/images/plugin_dir.png)

### plugin.config 配置文件内容

```
# 插件编写说明
# 必须包含namd、version、entryFIle 字段，icon 建议包含，否则插件展示很难看
name=demo_scan
version=v1.0
entryFile=index.html
icon=icon.jpg
scriptType=php
isGetShell=0
type=php
author=dbgee
link=https://github.com/dbgee/bingxie
qrcode=12345678
comment=This a NB scan plugin,for php(Just For Demo)

```