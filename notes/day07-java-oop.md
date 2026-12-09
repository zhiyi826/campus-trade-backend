### 一.方法

定义:程序中的独立功能,也是最小的执行单元

使用场景:经常使用的代码打包,放在方法当中

好处:提高了程序的复用性和可维护性



1.方法的格式

public static 返回值类型 方法名(参数1,参数2....){

&#x09;方法体;

&#x09;return 返回值;

}



例:求两个数的和

思路:接收数据;计算结果;返回结果

public static int getSum (int a, int b){            -------------------int代表结果是什么,getSum代表作用,小括号代表需要什么.

&#x09;int sum = a + b;

&#x09;return sum;                                              --------------------return结束方法运行及把结果返回给方法的调用处

}



例:去除重复的数:获得10个1-100的随机数,数据唯一

public static void main(String\[] args){

&#x09;int\[] arr = new int\[10];

&#x09;Random r = new Random();

&#x09;for(int i = 0; i < arr.length; ){

&#x09;int num = r.nextInt(bound:100) + 1;

&#x09;boolean flag = contains(num,arr);

&#x09;if(!flag){

&#x09;	arr\[i] = num;

&#x09;	i++;

&#x09;	}

&#x09;}

&#x09;for(int i = 0; i < arr.lemgth; i++){

&#x09;	System.out.print(arr\[i] + " ");

&#x09;}

&#x09;System.out.println();

}



public static boolean contains(int num,int\[] arr){

&#x09;for(int i = 0; i < arr.length; i++){

&#x09;	if(arr\[i] == num){

&#x09;		return true;

&#x09;	}

&#x09;}

&#x09;return true;

}





2.定义方法的小诀窍

(1)观察大段的代码中,反复使用的功能是什么?   ----------反复使用+独立功能--如求长方形的面积

(2)这个独立功能需要什么才能完成?                      ----------形参--长和宽

(3)方法的调用除,是否需要这个独立功能的结果继续做其他事情?==必需把面积返回



3.方法的重载

定义:同一个类,方法名相同,参数不同的方法,无需看返回值(参数不同:个数不同,类型不同,顺序不同

&#x09;

