### 面向对象的数据安全问题

##### 1.private关键字

是一个权限修饰符,可以修饰成员变量和成员方法

特点:一旦被private修饰,只有在本类中才能访问,外界无法访问



第一步:私有化成员变量

第二步:都要有get/set方法



例:

public class Dog{

&#x09;private int age;

&#x09;

&#x09;//set赋值

&#x09;public **void** setAge(int num){

&#x09;	判断num是否满足要求

&#x09;}



&#x09;//get获取

&#x09;public **int** getAge(int num){----------------void要改为与之匹配的数据类型

&#x09;	return age;

&#x09;}

}



调用:

d.setName("小白");

d,setAge(2);

##### 2.this关键字(可以区分成员变量和局部变量)

就近原则:

&#x09;在方法中直接使用变量查找顺序:

&#x09;先找局部变量,再找成员变量.



System.out.println(age);//触发就近原则

System.out.println(this.age);//使用成员变量



例:

public void setAge(int age){

&#x09;this.age = age;

}





### 构造方法

作用:在创建对象的时候给成员变量进行初始化

特点:

1)方法名与类名相同,大小也要一致

2)没有返回值类型,连void都没有

3)没有具体的返回值(不能由return带回结果数据)



执行时机:

1)创建对象的时候由虚拟机调用,不能手动调用构造方法

2)每创建一次对象,就会调用一次构造方法



例:

public class Student{

&#x09;private String name;

&#x09;private int age;



&#x09;public Student(){-----------空参

&#x09;}



&#x09;public Student(String name,int age){---------带全部参数

&#x09;	this.name = name;

&#x09;	this.age = age;

&#x09;}

&#x09;

&#x09;public void setName(String name){

&#x09;	this.name = name;

&#x09;}

&#x09;public String getName(){

&#x09;	return name;

&#x09;}

&#x09;

&#x09;public void setAge(int age){

&#x09;	this.age = age;

&#x09;}

&#x09;public int getAge(){

&#x09;	return age;

&#x09;}

}



调用:

Student s = new Student();

System.out.println(s.getName());

System.out.println(s.getAge());



Student ss = new Student("张三",89);

System.out.println(ss.getName());

System.out.println(ss.getAge());



习惯:无论是否使用,都手动书写无参数构造方法,和带全部参数的构造方法

