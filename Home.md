# 快速上手
## 我的类的特点
几乎所有类都有ToString()函数,这是将数值结果使用std::string 的表达方式.
构造一个我写的类的一个对象时最好的方式是传递一个string
如
``` C++ 
Fraction a("1");
if(a==Fraction("1")) 
{...}//好吧这段代码好像没什么意义
``` 

## Fraction 类
Fraction 类是分数类 ,当初为了编写它花了不少功夫,其间我找到了大量bug,现在我做了大量的测试,应该比较安全. <br />
好吧让我们开始吧
Fraction类使用之前需要包含"fraction.h"这个头文件.Fraction类输入名称空间Htto.<br />
###构造
Fraction类我一般这样构造下面我们看一段代码
