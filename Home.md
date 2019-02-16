以下是在学习python时记录的一些觉得需要记录的东西

print()在括号中加上字符串，就可以向屏幕上输出指定的文字，print('hello,world')
在print中，多个字符串之间用","隔开，显示在屏幕上面就是一个空格
print('wefang','cool')    output:wefang cool

python提供了一个input()，让用户可以输入字符串并放到一个变量里
name = input() 
print(name)
input:wefang
output:wefang

字符串内部既包含‘又包含“，需要用转移字符\来标识
\n表示换行，\t表示制表符，字符\本身也要转义，所以\\表示的字符就是\
python中可以使用r''表示''中的字符串默认不转义

以为python的源代码也是一个文本文件，所以当源代码中包含中文的时候在保存源代码时，就需要务必保存为UTF-8编码，当python解释器读取源代码时，为了让他以UTF-8编码读取，我们通常在文件开头协商这两行：
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

占位符            替换内容
  %d               整数
  %f              浮点数
  %s              字符串
  %x            十六进制整数















