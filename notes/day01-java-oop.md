### 8一.面向对象笔记

\#今天学到什么6.8

#### 

#### *1*.类和对象

(1)**类**是用来描述对象

比如名字,年龄等(名字,年龄也称对象)

String name;

int age;



描述一类事物的类叫做**JavaBean类,**

可以写属性和行为(行为不加static,调用时:t.eat();)

public void eat(){

&#x09;System.out.println("小狗正在吃饭")

}

调用

t.eat();



(2)**创建**一个**对象**调用并赋值(可多个赋值)

&#x20;  Dog d1 = new Dog();

&#x20;  d1.name = "小白"

&#x20;  d1.age = 3;

&#x20;  System.out.println(d1.name)

&#x20;   Dog d2 = new Dog();

...



带有mian方法的类叫做**测试类**



#### 2\.**private关键字**(私有化成员变量)

特点:一旦被修饰,只能在本类中才能访问,外界无法访问



###### **set赋值:**

赋值时需要在括号加(数据类型  变量)

public void setName(String name){

&#x20;      this.name = name;

}



###### **get获取:**

获取时不加 void 加 数据类型(如int,double等)

public String getName(){

&#x20;     return name;

}



调用

d1.setName("小白");

System.out.println(getName)



在原有的年龄加5

int newAge2 = s.getAge() + 5;



###### **this关键字:**

区分成员变量和局部变量,this前缀是直接使用成员变量,否则使用就近原则





#### 3\.**构造方法**:

快捷使用构造方法(Alt + Insert)找Constructor

Ctrl + A:构造全部参数



快捷创建私有化成员变量提供set/get方法

选择:Getter and Setter



在创造对象的时候给成员变量进行初始化

特点:

(1)方法名与类名相同,大小写也要一致

(2)没有返回值,连void都没有

(3)没有具体的返回值(不能return带回结果数据)



执行时机:

(1)创建对象的时候由虚拟机调用不能手动调用构造方法

(2)每创建一次对象,就会调用一次构造方法



测试类:

Student s1 = new Student();

Student s2 = new Student("张三",17);



JavaBean类:

private String name;

private int age;



public Student(){

&#x09;...空参构造方法

}

在测试类打印为null 0



public Student(String name,int age){

&#x09;this.name = name;

&#x09;this.age = age;

}

在测试类中打印为赋值进去的值(带全部参数构造方法)



public void setName(String name){

&#x09;this.name = name;

}

public String getName(){

&#x09;return name

}

...age



##### 构造方法注意事项

(1)如果没有定义构造方法,系统将给出一个默认的无参数构造方法

(2)如果自己写了任意构造方法,系统将不再提供默认的构造方法

(3)带参和不带参数构造方法,两者方法名相同,但是参数不同,这叫**参数的重载**

(4)**习惯**,无论是否使用,都手动书写无参构造方法,和带全部参数的构造方法

