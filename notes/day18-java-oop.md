# 接口新特性40min+30min

##### JDK8以后接口中新增的方法

##### 一.默认方法

1\.允许在接口中定义默认方法,需要使用关键字default修饰

&#x09;作用:为了接口升级时,代码不报错



2\.接口中默认方法的定义格式

&#x09;格式:public default 返回值类型 方法名(参数列表){ }

&#x09;范例:public default void show(){ }



3\.接口默认方法的注意事项:

&#x09;默认方法不是抽象方法,所以不强制重写.但是如果被重写,重写的时候去掉default关键字

&#x20;     public 可以省略,default不能省略.

&#x09;如果实现了多个接口,多个接口中存在相同名字的默认方法,子类就必需对该方法进行重写



例:com.duanh.oopinterfacetest4





##### 二.静态方法

1\.允许在接口中定义静态方法,需要修饰static修饰



2\.接口静态方法的定义格式:

&#x09;格式:public default 返回值类型 方法名(参数列表){ }

&#x09;范例:public default void show(){ }



3\.接口中静态方法的注意事项:

&#x09;静态方法只能通过接口名调用,不能通过**实现类名**或者**对象名调用**

&#x20;      public 可以省略,static不能省略	





#### JDK9新增的私有方法

为了抽取默认方法和静态方法中重复代码而出现的



&#x09;格式1:private 返回值类型 方法名(参数列表){ }

&#x09;  范例1:private  void show(){ }



&#x09;格式2:private static 返回值类型 方法名(参数列表){ }

&#x09;范例2:private static void method(){ }



&#x09;注意:私有方法中和上面的静态方法的注意事项是同理的



例:com.duanh.oopinterfacetest5







