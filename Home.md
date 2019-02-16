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
(# -*- coding: utf-8 -*-)（因为这行单独显示的时候会有问题，因此加上一个括号）

占位符            替换内容
  %d               整数
  %f              浮点数
  %s              字符串
  %x            十六进制整数
如果你不确定应该用什么，%s永远去作用，它会将所有的数据类型转换成字符串

list：内置的一种数据类型的列表，是一种有序的集合，可以随时添加和删除
classmates = ['Michael', 'Bob', 'Tracy']
print(classmates)       output：['Michael', 'Bob', 'Tracy']
len()可以获得list元素的个数，也可以用索引来访问每一个位置的元素，索引是从0开始的：classmates[0],classmates[1]...，当超出索引范围时，会报IndexError错误，索引-1表示最后一个元素，依此类推可以得到倒数第2个倒数第3个
















