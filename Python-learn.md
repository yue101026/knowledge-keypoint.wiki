* python 运行的原理：代码在python解释器中运行。.py结尾 先将源代码编译成字节码的形式，可移植，效率高。发送到python虚拟机执行。通常没有build,make,速度介于解释和编译语言之间。

高效率的高层数据结构，简单而有效地实现面向对象编程。Python简洁的语法和对动态输入的支持，再加上解释性语言的本质

正则表达式、文档生成、单元测试、线程、数据库、网页浏览器、CGI、FTP、电子邮件、XML、XML-RPC、HTML、WAV文件、密码系统、GUI（图形用户界面）、Tk和其他与系统有关的操作

##查看当前版本
$ python -V

##字面意义上的常量
4种类型的数——整数、长整数、浮点数和复数
Python假定每个 物理行 对应一个 逻辑行 。
在逻辑行首的空白（空格和制表符）用来决定逻辑行的缩进层次，从而用来决定语句的分组



转义
'What\'s your name?'
在一个字符串中，行末的单独一个反斜杠表示字符串在下一行继续，而不是开始一个新的行
"This is the first sentence.\
This is the second sentence."

* 运行程序
python script0.py

*常见的一些的代码
title="hjbkdjg"
m=[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
* set集合
set(sum(row) for row in m)
* list列表，只有列表解析，没有集合解析
[sum(row) for row in m]

import math
#print(math.pi)
s='hello,world'
print s.replace('hello','Hi')

import re
match =re.match('Hello[ \t]*(.*)world','Hello,hgkhgworld')
print match.group(1)
print match.group(1).split(',')[1]

##list
L=[123,'geg',1.3]
L[0]
L=L+[3,4,5]


L.append("gegge")
L.pop(2)
L.sort()
L.reverse()
diag=[m[i][i] for i in [0,1,2]]


##like apply in R
print list(map(sum,m))
print range(3)
##it could work in python 3
##print {x for x in 'happy'}

print [x for x in 'happy']


##字典
d={'food':'Spam','quantity':4,'color':'pink'}
print d['food']
##自加
d['quantity']+=1

##另外一种常见的创建字典的方法，可以与循环结合
d={}
d['name']='bob'
d['job']='dev'

高效率的高层数据结构，简单而有效地实现面向对象编程。Python简洁的语法和对动态输入的支持，再加上解释性语言的本质

##字典里面常用的嵌套
rec= {'name':{'first':'bob','last':'smith'},
'job':['dev','mgr'],
'age':40}
##key是唯一的
print rec['name']['first']
print rec['job'][1]
##下面是不支持的
d={x:ord(x) for x in 'spam'}
##字典可以很好地用来做循环
##主要是键的排序
d={1:'h',2:'a',3:'p'}
ks =list(d.keys())
ks.reverse()

for key in list(d.keys()):
	print (key,'=>',d[key])
for key in sorted(d):
	print (key,'==',d[key])

##简单的while循环
x=4
while x>0:
	print 'spar'*x
	x-=1
##迭代协议
列表的解析，next函数。
很多情况下map，filter运行的效率都更加高。

squares=[]
for i in range(4):
	squares.append(i**2)
print squares
squares=[x**2 for x in range(4)]

##破坏了代码的灵活性，用来检测对象的类型
if isinstance(x,list):
	print('yes')
else:
	print('false')
print x

##文件
f=open('region2.txt').read()
data=f.split('\n')
d=[]
for i in range(len(data)):
	d.append(data[i].replace(' ','').replace(',','|'))
	print(d[i])

f=open('data.txt','w')
f.write('hello\n')
f.close()

##查看当前路径
import os
print os.getcwd()

##集合，不是映射，也不是序列，唯一的不可变的对象的无需集合。
x=set('spam')
y={'h','a','m'}

x&y
x | y
x-y
{x**2 for x in [1,2,3,4]}

fraction(2,3)

if isinstance(x,set):
    print('yes')

x=set('spam')
y={'h','a','m'}
z=x.intersection(y)
print z
z.add('spam')
print z
z.remove('spam')
print z

集合只能包含不可变的对象类型，可散列的。

##用户定义的类

class work:
	def __init__(self,name,pay):
		self.name=name
		self.pay=pay
	def lastname(self):
		return self.name.split()[-1]
	def giveraise(self,percent):
		self.pay*=(1+percent)
		return self.pay


bob=work('bob smith',50000)
print bob.lastname()
print bob.giveraise(0.5)

x = [1,2,3]
y=[1,2,'bfg']
x and y   [1, 2, 'bfg']
x[1] in y
not x
x is y
x is not y
x or y [1,2,3]
x[0:1:2]  [1]分片
repr(x)
集合也可以有解析。

##集合可以和列表相互转化

#######动态类型：python灵活的根源
变量的类型是在运行过程中自动决定的。

类型属于对象，而不是变量。
垃圾收集机制。
共享引用和在原处修改
l1=[1,2,3]
l2=l1
l2[0]=3
l1

需要完全拷贝：
l3=l1[:]
l3[0]=13
l1

