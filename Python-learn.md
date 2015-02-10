python 运行的原理：代码在python解释器中运行。.py结尾 先将源代码编译成字节码的形式，可移植，效率高。发送到python虚拟机执行。通常没有build,make,速度介于解释和编译语言之间。

python script0.py

###常见的一些的代码
title="hjbkdjg"
m=[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
##set集合
set(sum(row) for row in m)
##list列表，只有列表解析，没有集合解析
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
print len(L)
L[0]
L=L+[3,4,5]
print L

L.append("gegge")
print L
L.pop(2)

print L

L.sort()
print L
L.reverse()
diag=[m[i][i] for i in [0,1,2]]
print diag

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
print d

##另外一种常见的创建字典的方法
d={}
d['name']='bob'
d['job']='dev'
print d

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
print d 
ks =list(d.keys())
print ks

ks.reverse()
print ks
print d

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
print squares
