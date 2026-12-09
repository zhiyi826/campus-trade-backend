### 一.if,switch

1.if语句
格式:if(关系表达式){

&#x09;		语句体A;

&#x09;	}else if{

&#x09;		语句体B;

&#x09;	}else{

&#x09;		语句体;

&#x09;	}





2.switch

格式:int num = 7;

&#x09;  sweitch(num){

&#x09;		case 1:

&#x09;			System.out.println(...);

&#x09;			break;

&#x09;		......

&#x09;		case n:

&#x09;			System.out.println(...);

&#x09;			break;

&#x09;		default:

&#x09;			System.out.println(...);

&#x09;			break;



(1)default的位置和省略

位置:可以是任意位置,一般放后面是为方便观赏

省略:可以省略,如果case都不匹配,则没有任何结果



(2)case穿透

在我们的代码中,如果break没有写,就会触发case穿透



(3)switch新特性

(i)箭头标签及case后面可以写多个值

例(sop为System.out.println):

int num = 9;

switch(num){

&#x09;case 1,2,3 -> {                            语句体只有单行的话:case 1,2,3 -> sop;

&#x09;	sop;

&#x09;}

&#x09;...

&#x09;default -> {

&#x09;	sop;

&#x09;}



(ii)switch可以有运行结果及yield关键字

例:

int num = 7;

String name = switch(num){

&#x09;case 1,2,3,4,5 -> {                        语句体只有一行:case 1,2,3,4,5 -> "一";

&#x09;	yield "一";

&#x09;}

&#x09;case 6,7 ->{

&#x09;	sop;

&#x09;}

&#x09;default -> {

&#x09;	sop;

&#x09;}



(4)细节:

(i)表达式:结果(字符/整数byte short int/枚举/字符串)

(ii)case:被匹配的值,只能是真实的数据

(iii)case:值不允许重复

(iv)bresk:表示中断,结束的意思,结束switch语句

