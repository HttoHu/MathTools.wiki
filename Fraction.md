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
有关代码风格:很抱歉,这群幼稚的代码在不同时期写成的.以前我的代码风格是 goodBoy现在我改了 good_boy所以风格可能不同.我还在统一中...
## Fraction 类
Fraction 类是分数类 ,当初为了编写它花了不少功夫,其间我找到了大量bug,现在我做了大量的测试,应该比较安全. <br />
好吧让我们开始吧
Fraction类使用之前需要包含"fraction.h"这个头文件.Fraction类输入名称空间Htto
### 构造
下面我们看一段代码
``` C++
void Htto::Show::FractionInit()
{
	Htto::Fraction fra("1");//构造了一个1.
	Htto::Fraction fra2(1.2);//其实没必要一定是分数形式,也可以使用一个float初始化;
	Htto::Fraction fra3("3/4");//但是也没说不可以
	Htto::Fraction fra4("3@3+1/4@2+@3");//这里@相当于根号,当然注意它只作用于一个数字也就是说@2+1是根号2加一而不是根号3
	std::cout << (fra4 + fra + fra3 + fra2).ToString()<<std::endl;
	std::cout << (fra4 + fra + fra3 + fra2).get_float_value();//get_float_value()将一个Fraction以浮点数形式输出.
/* 结果:
(119@3+236@2+20/20@3+80@2)
3.78857
卡西欧计算器fx-991cn 结果:3.788575185我想float精度够用了吧,后来我添加一个GetDoubleValue();
*/
//根号惨不忍睹,好吧化简函数能力有限
}
```
### 其他操作
Fraction有一些基本的操作:<br />
fraction为Fraction创造的一个对象.
* fraction.get_sqrt_value();get_sqrt_value();返回自身的平方根;
* fraction.numsqrt(); 把自己变成自己的平方根
* fraction.get_numsqrt(); 获得自己的平方根,不改变自己的值.
* fraction.reciprocal();自己变成倒数
* fraction.get_reciprocal();返回倒数.
* fraction.simplification();自身化简一下(目前只能处理简单情况,带根号后化简可能会失效)
* fraction.get_float_value();返回一个浮点数,浮点数是fraction的值.
* +-*/不要说的了吧

