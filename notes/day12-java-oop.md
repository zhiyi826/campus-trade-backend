#### 1\.静态只能调用静态,非静态可以调用所有,静态方法无this.(static表示静态)

&#x09;原因:先创建对象,才会有非静态的成员变量

&#x09;静态随着类的加载而加载,优先与对象

&#x09;非静态跟对象有关

例:

文档1:

&#x20;       Student stu = new Student();

&#x20;       stu.show();



文档2:

&#x20;   String name;

&#x20;   static String teacherName;



&#x20;   //静态只能调用静态

&#x20;   public **static** void static练习(){

&#x20;       System.out.println(**name** + "..." + teacherName);	//name为非静态

&#x20;   }

&#x20;   public void show(){

&#x20;       System.out.println(name + "..." + teacherName);

&#x20;   }





#### 2\.重新认识main方法

public:被JVM调用,访问权限最大;

static:被JVM调用,类名访问

&#x09;	测试类中其他方法也是静态的

void:不需要给JVM返回值

main:固定的名字,被JVM识别

String\[] args:用于接收运行的参数,目前不用





#### 3.final关键字

final 修饰变量,此时叫做常量

&#x09;特点1:只能被赋值一次,一旦赋值,无法再次修改

&#x09;特点2:常量名大写,多个单词之间用下划线隔开



细节:

&#x09;基本数据类型:

&#x09;	byte short int long float double char boolean

&#x09;	变量里面纪录的是真实的数据

&#x09;	final int a = 10; 此时变量里面记录的数据无法发生改变



&#x09;引用数据类型:

&#x09;	除了上类四类八钟,其他的所有数据类型都是引用类型

&#x09;	int\[] Student Teacher...

&#x09;	    stu里面的记录对象的内存地址,不可改变的是stu记录的内存地址

&#x09;	而对象里面的属性值,是可以发生改变

&#x09;	final Student stu = new Student();



&#x09;	综上所述:

&#x09;		final修饰哪个变量,这个变量里面的记录的内容就无法再次发生改变



例:

文档1:

&#x20;//1.定义一个常量

&#x20;       //final int NUMBER = 100;



&#x20;       //2.使用常量

&#x20;       //System.out.println(NUMBER + 100);





&#x20;       //定义一个引用数据类型的变量

&#x20;       /\*final Student STU = new Student("zhangsan",23);

&#x20;       //STU = new Student();



&#x20;       Stu.setName("lisi");

&#x20;       STU.setAge(23);



&#x20;       System.out.println(STU.getName());

&#x20;       System.out.println(STU.getAge());\*/

&#x20;       final Student STU = new Student();

&#x20;       System.out.println(STU.getName());



文档2:

&#x20; private final String name = "zhangsan";

&#x20;   private final int age = 23;



&#x20;   public Student(){

&#x20;   }





&#x20;   public String getName(){

&#x20;       return name;

&#x20;   }



&#x20;   public int getAge(){

&#x20;       return age;





#### 4\.枚举

:特殊的JavaBean类,这个类的对象是有限个

使用场景:订单的状态,月份,星期...



注意事项:

&#x09;每一个枚举项,都是该枚举类的对象

&#x09;枚举项在底层其实就是常量,默认用public static final修饰

&#x09;枚举类的第一行必需是枚举项 枚举项用逗号隔开,以分号作为结尾

&#x09;枚举类的构造方法必需是private修饰,不让外界创建本类的对象

&#x09;编译器会给枚举类新增两个默认存在的方法:value(),valueOf()

