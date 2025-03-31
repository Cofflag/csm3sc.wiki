# CSM3SC

这是一个简单的铸剑物语三脚本汇编器和反汇编器

## 使用方法

`disasm.py <in.bin> <opcodes.yaml> <tbl.txt> <out.txt>`
其中 `in.bin` 是需要反汇编的二进制脚本文件，`out.txt`是反汇编输出。

`asm.py <in.txt> <opcodes.yaml> <tbl.txt> <out.bin>`
其中 `in.txt` 是需要汇编的脚本文本, `out.bin`是汇编输出。

`opcodes.yaml` 和`tbl.txt` 在本仓库中已经给出，它们的内容还需要完善

`unlzsc974.bin` ,`974.bin` 和 `974.txt` 是三个示例文件.

## op.yaml

这个文件中记录的铸剑物语三脚本的操作码和参数信息，其中名字为`unkxxxx`的脚本操作码是目前还不知道功能的操作码。

如果你研究出了这些未知操作码的功能，请fork本仓库、修改yaml文件并向本仓库发起pull request，谢谢。

## tbl.txt

这是铸剑物语三汉化版的码表。

如果你想反汇编或汇编日版rom，直接将这个文件替换为shift-jis码表就行。

目前，这个码表文件还不完善，因为我没有来得及逆向汉化版的显示程序。当前这个码表是我经过观察，发现汉化版使用了魔改sjis后，手工修复了一部分码值的结果。

如果你发现目前的这个码表当中有错字，或者你录制了汉化版的码表，请向本仓库发起pull request。

## in.bin

这个文件是你从游戏rom里提取的脚本的二进制文件。
铸剑物语3的脚本都经过了lzss压缩，其在rom中通过基址+偏移表的方式读取指针，然后通过bios swi调用解压到02006000这个内存缓冲区。

你可以使用如下python脚本取得铸剑物语3的rom中各脚本所在的地址：

```
baseAddr = 0x09718ffc
fileName = 'base3.gba'
arraySize = 0xc00
with open(fileName, "rb") as f:
	offs = baseAddr - 0x08000000
	f.seek(offs)
	i = 0x0
	while i < arraySize:
		f.seek(offs + i * 8 + 8)
		lzof = f.read(4)
		i = i + 1
		print(hex(int.from_bytes(lzof, byteorder='little', signed = False) * 16 + offs))
```

有了这些地址后，你可以用一些lzss解压工具解压它们。

### 为什么本仓库不包括解压和压缩程序?

我想让这个仓库专注于反汇编和汇编工作。你可以自己在网上找一些处理gba游戏通用压缩和解压的工具，例如[dkcomp](https://github.com/Kingizor/dkcomp)或CT2来干这个工作，或者你也可以自己写工具进行压缩和解压。你可以在no$gba的帮助文档（又叫GBATEK）里找到解压算法的伪代码。

## 依赖

本工具依赖于pyyaml这个python的第三方包。你可以执行 `pip install pyyaml`来安装它。
