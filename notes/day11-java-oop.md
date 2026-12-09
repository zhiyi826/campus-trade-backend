## 面向对象进阶

#### 1.static(静态)修饰成员变量

(1)静态变量,被当前所有的对象**共享(不属于对象,属于类)**

&#x09;共享:

&#x09;	赋值只要赋值一次

&#x09;     只要有一个对象修改了静态变量,其他对象再次访问是时候就是修改之后的结果

(2)调用方式

&#x09;方式一:类名调用(推荐)	Teacher.studentName = "";

&#x09;  方式二:对象名调用		tea1.studentName = "";



例:

文档1:

public static void main(String\[] args){

&#x20;       Teacher.studentName = "小明";

&#x20;       Teacher tea1 = new Teacher();

&#x20;       tea1.name = "小龙老师";

&#x20;       tea1.age = 35;

&#x20;       tea1.studentName = "小明";

&#x20;       Teacher tea2 = new Teacher();

&#x20;       tea2.name = "小华老师";

&#x20;       tea2.age = 34;

&#x20;       //tea2.student = "小花"

&#x20;       System.out.println(tea1.name + "," + tea1.age + "," + tea1.studentName);

&#x20;       System.out.println(tea2.name + "," + tea2.age + "," + tea2.studentName);

&#x20;   }

文档2:

public class Teacher {

&#x20;   String name;

&#x20;   int age;

&#x20;   **static** String studentName;

}





#### 2.static修饰成员方法

也叫做静态方法,该方法多用在测试类和工具类中,JavaBean类很小使用,调用方式同上



**工具类:不是用来描述一类事物的,也没有main方法,而是帮我们做一些事情的类**

**书写方式:**

&#x09;**1)类名见名知意**

&#x09;**2)私有化构造方法	目的:不让外界创建对象**

&#x09;**3)方法定义为静态**



