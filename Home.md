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
len()可以获得list元素的个数，也可以用索引来访问每一个位置的元素，索引是从0开始的：classmates[0],classmates[1]...，当超出索引范围时，会报IndexError错误，索引-1表示最后一个元素，依此类推可以得到倒数第2个倒数第3个        删除末尾元素用pop()方法，删除指定位置元素用pop(i)，i是索引位置，追加到末尾用append(),插入到指定位置用insert()    list中元素的数据类型也是可以不同，list中的元素也可以是另一个list

tuple：元组，tuple一旦初始化就不能修改
tuple规定只有1个元素的时候，必须加上一个逗号，来消除歧义

条件判断语句：(elif是else if的缩写，“：”冒号不能少)
if <条件判断1>:
    <执行1>
elif <条件判断2>:
    <执行2>
elif <条件判断3>:
    <执行3>
else:
    <执行4>

python中有两种循环，一种是for...in循环，依次将list或tuple中的每个元素迭代出来
names = ['Michael', 'Bob', 'Tracy']
for name in names:
    print(name)
range(100)函数用于生成0-100的整数序列
第二种循环用while循环，条件满足就不断循环

dict:字典（键值对存储）
如果key值不存在，dict就会报错，避免key不存在的错误，可以通过in判断key是否存在，如果在就返回true,不在就返回false。通过get()方法，如果key不存在，可以返回None，或者自己指定的value。
d = {'Michael': 95, 'Bob': 75, 'Tracy': 85}
print('Thomas' in d)    output:False
print(d.get('Thomas'))   output:None
print(d.get('Thomas', -1))     output:-1
dict相对于list的特点：
1.查找和插入的速度很快，不会随着key的增加而变慢；
2.需要占用大量的内存，内存浪费多
dict是用空间换取时间的一种方法

set：与dict类似，也是一组key的集合，但不存储value，set中key不重复。
函数的类型检查用内置函数isinstance()实现：
if not isinstance(x,(int,float)):
    raise TypeError('bad operand type')
判断x的类型是否是int和float类型，若不是则抛出错误bad operand type

定义可变参数的函数，在参数之前加上一个*号，在函数内部内部，参数numbers接受到的是一个tuple。（可以接受任意个参数，包括0个参数）
def calc(*numbers):
    sum = 0
    for n in numbers:
        sum = sum + n * n
    return sum
也可在list和tuple前面加上一个*号，把list和tuple的元素变成可变参数传进去nums=[1,2,3] calc(*nums)   output:14

关键字参数：允许你传入0个或任意个含参数名的参数，这些关键字参数在函数内部自动组装为一个dict
def person(name, age, **kw):
    print('name:', name, 'age:', age, 'other:', kw)
>>> extra = {'city': 'Beijing', 'job': 'Engineer'}
>>> person('Jack', 24, **extra)
name: Jack age: 24 other: {'city': 'Beijing', 'job': 'Engineer'}
**extra表示把extra这个dict的所有key-value用关键字参数传入到函数的**kw参数，kw将获得一个dict,注意kw获得的dict是extra的一份拷贝，对kw的改动不会影响到函数外的extra.

切片：>>> L = ['Michael', 'Sarah', 'Tracy', 'Bob', 'Jack']
需要取前三个元素L[0:3](表示从索引0开始，直到索引3为止，但是不包括索引3，即索引0,1,2)若第一个索引是0，还可以省略L[:3]，同理也支持倒切片L[-2:]  output:['Bob','Jack']
>>> L = list(range(100)) >>>L[:10:2](前十个数，每两个取一个)   output:[0,2,4,6,8]    >>>L[::5](所有数，每五个取一个)

dict可以用于迭代：(在dict中默认迭代的都是key值，若想迭代value，则用for value in d.values()，若想同时迭代key和value，可以用for k,v in d.items())
>>> d = {'a': 1, 'b': 2, 'c': 3}
>>> for key in d: 
>>>     print(key)    output: a  b  c

凡是可用于for循环的对象都是Iterable类型，凡是可用于next()函数的对象都是Iterator类型，表示一个惰性计算的序列，集合数据类型如list、dict、str等是Iterable但不是Iterator,可以通过iter()函数获得一个Iterator对象。
可以用isinstance()函数判断模块是否可以迭代(from collections import Iterable)
>>> isinstance('abc', Iterable) # str是否可迭代
True
>>> isinstance([1,2,3], Iterable) # list是否可迭代
True
>>> isinstance(123, Iterable) # 整数是否可迭代
False

map(fn,L):将L的每个元素进行一下fn函数
reduce(fn,L):将L的每个元素与上个fn函数作用结果再运行fn

lambda函数：lambda函数表示匿名函数，冒号前面的x表示函数参数
lambda函数只能有一个表达式，不用写return,返回值就是该表达式的结果
def sum(x,y):  return x+y  等同于  lambda x, y: x+y

装饰器：在代码运行期间动态增加功能的方式

__slot__变量能够限制该class实例能够添加的属性
class Student(object):
    __slot__ = ('name', 'age') #用一个tuple来定义允许绑定的属性名称

list1 = [32,23,9,5,4,2,1,0]
在列表中的两种拷贝方式list2 = list1[:]  list3 = list1
当将list1进行排序时 list1.sort() 此时list1 = [0,1,2,4,5,9,23,32]  list2 = [32,23,9,5,4,2,1,0] list3 = [0,1,2,4,5,9,23,32]
这样进行拷贝的话，等于将list1的副本重新拷贝给了list2，但是list3的话就类似于指向于list1相同的对象，因此当list1进行变化时，list3也同时变化了，但是list2不会变化







