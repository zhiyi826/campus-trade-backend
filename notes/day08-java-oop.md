##### Java的运行机制

1.Java程序运行的过程

Java文件--->class--->结果



2.Java是运行在虚拟机里面,表示运行在操作系统里面



3\.虚拟机的好处是可以实现跨平台



4\.为什么要跨平台?----写一套代码,可以在任意的操作系统中运行



##### 内存及内存地址

1\.内存:软件在运行时,用来临时储存数据的



2\.内存地址:内存中每个小格子的编号

&#x09;作用:快速的管理内存空间

&#x09;64位系统:以64位的二进制表示

&#x09;阅读弊端:二进制太长,转为16进制



##### Java的内存分配

1\.栈内存:方法(比如main



2\.堆内存:new关键字



3\.方法区:字节码信息



4\.本地方法栈



5\.程序计数器



###### 栈及方法区

public class Memory {

&#x09;public static void main(String\[] args){

&#x09;	int a = 10;

&#x09;	int b = 20;

&#x09;	sout (a,b);

&#x09;	change(a,b);

&#x09;	sout(a,b);

&#x09;}

&#x09;public static void change(int a,int b){

&#x09;	int temp = a;

&#x09;	a = b;

&#x09;	b = temp;

&#x09;}

}

\-----------------最后a,b和原来的一样,基本数据类型在内存中的情况,基本数据类型特点:记录的是真实的数据,传递的也是真实的数据



###### 数组在内存中的情况(栈.堆)

public class Memory{

&#x09;public static void main(String\[] args){

&#x09;	int\[] arr = {1,2,3};

&#x09;	sout(arr\[0]);

&#x09;	arr\[1] = 100;

&#x09;	sout(arr);

&#x09;}

}



int a = 10;----------------基本数据类型:

int\[] arr = 0x0011;------引用数据类型



数组(栈,堆,方法区)

public class Memory{

&#x09;public static void main(String\[] args){

&#x09;	int\[] arr = {1,2,3};

&#x09;	sout(arr\[0],arr\[1],arr\[2]);

&#x09;	change(arr);

&#x09;	sout(arr\[0],arr\[1],arr\[2]);

&#x09;}

&#x09;public static void change(int\[] arr){

&#x09;	int temp = arr\[0];

&#x09;	arr\[0] = arr\[2];

&#x09;	arr\[2] = temp;

&#x09;}

}

\---------最后结果为3,2,1--和基本数据类型不同,引用数据类型特点:记录的是地址值,传递的也是地址值





### 面向对象

对象:把相关的数据和方法组织为一个整体来看待

面向对象:利用对象进行软件开发



##### 类和对象

定义一个**类**描述一类事物

public class Dog{

&#x09;String name;

&#x09;int age;

&#x09;double weight;

&#x09;String color;

}



创建**对象**,记录单独个体的所有信息

类名 对象名 = new 类名();

Dog d = new Dog();

d.name = "小白";

d.age = 2;

d.weight = 5.5;

d.color = "白色";



描述一类事物的类叫做JavaBean类



带有main方法的类叫做测试类



JavaBean类可以写属性和行为(不加static)

public class Techer{

&#x09;String name;----属性

&#x09;int age;



&#x09;public void teach(){

&#x09;	System.out.println("老师在授课");----	行为

&#x09;}

&#x09;public void eat(){

&#x09;	System.out.println("吃饭");

&#x09;}

}



输出:

System.out.println(t.name);

System.out.println(t.age);

t.teach();

t.eat();











