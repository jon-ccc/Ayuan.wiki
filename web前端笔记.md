# ### web前端笔记









## ### jquery



* 事件与元素节点操作



* jQuery元素操作
$('#abc').removeattr('class')
	删除属性
 $('#div1').html();	取出或设置html内容
$('#div1').text();	取出或设置text内容
$('#img1').attr('src'); 获取img图片地址	取出或设置某个属性的值
$("#div1").addClass(“all”) 	为id为div1的对象追加样式all
$("#div1").removeClass(“all”)  	移除id为div1的对象的class名为all的样式
$("#div").removeClass(“a b”)	移除多个样式
$("#div1").toggleClass(“all”) 	重复切换all样式



	// 获取div的样式
	$("div").css("width");
	$("div").css("color");

	//设置div的样式
	$("div").css("width","30px");
	$("div").css("height","30px");
	$("div").css({fontSize:"30px",color:"red"});

选择器获取的多个元素，获取信息获取的是第一个，比如：$("div").css("width")，获取的是第一个div的width。

$('div').prev('p');	选择div元素前面的第一个p元素

$('div').next('p');  	选择div元素后面的第一个p元素
$('div').children();  		选择div的所有子元素
$('div').siblings();  		选择div的同级元素
$('div').parent(); 		选择div的父元素
$('#abc').parents(); 		选择id为abc的所有的先辈元素
$('div').find('.myClass'); 		选择div内的class等于myClass的元素
$('div').find('.myClass');	选择div内的class等于myClass的元素
	
$('input[name=username]')
	选择name属性等于username的input元素
$('div').has('p'); 	选择包含p元素的div元素
cursor: pointer;   指向	/*设置鼠标光标的形态*/
$('div').has('p');	选择包含p元素的div元素
$('div').not('.myClass');	选择class不等于myClass的div元素
$('div').filter('.myClass');	选择class等于myClass的div元素
$('div').eq(5);	选择第6个div元素
$('#ul1 li:odd') 	选择id为ul1元素下的li的奇数行

$('div').first(); 	选择第1个div元素
confirm	
$('#small').offset();	元素相对于文档的偏移量
$('#small').position().top;	高
$('#small').position().left;	当前元素相对于父级元素的偏移量 宽
$(window).height();	获取可视区域的高
$(window).width();	获取可视区域的宽
$('#big').height();	元素的高度
$('#big').width();	元素的宽度
$(window).scrollTop()	文档滚动距离 高
$(window).scrollLeft();	文档滚动 距离 宽
$(document).height();	文档的高度
$(document).width();	文档的宽度


JavaScript

* js正则
	正则表达式使用单个字符串来描述、匹配一系列符合某个句法规则的字符串,
	正则表达式通常被用来检索、替换那些符合某个模式的文本
var res = reg.test(str);	返回布尔类型的值,存在true 不存在就false
var res1 = reg.exec(str);	返回值 如果匹配到返回数组,如果不存在 返回 null
var reg = /a$/	$ 限制结尾
var reg = /^\$/;	^ 限制开始
var reg = /abc|def|123/;	|  或
var reg = /\d+(\w+)\w+/;	 () 子组
var reg = /[a-z_A-Z0-9]+/;	 [] 字符范围
var reg = /\w{5,12}/;	{ 5, 12 }限制匹配5到12次
var reg = /\w{5}/;	 { 5 } 限制匹配的次数
var reg = /\w+?/;	 ? 禁止贪婪 
var reg = /z+/;	 + 匹配至少1次或多次
var reg = /z*/;	 * 匹配0次或多次
var reg = /./;	 . 除了换行外的其它任意字符
var reg = /\w/;	单个的字母数字下划线
var reg = /\W/;	单个的非字母数字下划线
var reg = /\d/;	单个数字字符
var reg = /\D/;	单个非数字字符
var reg = /\s/;	单个空白字符
var reg = /\S/;	单个的非空白字符

* js数组
	
aList.splice(2,1,7,8,9);	从第2个元素开始，删除1个元素，然后在此位置增加'7,8,9'三个元素
splice() ;	数组中增加或删除成员
aList.shift();	从数组前面删除成员
aList.unshift(5);	从数组前面增加成员
aList.pop();	从数组最后删除成员
aList.push(5);	从数组最后增加成员
List.length;	获取数组的长度：
	多维数组
	var aList = [[1,2,3],['a','b','c']];

* js数学对象Math

	获取m到n 的随机数

	function rand(m,n){
   	 return Math.floor(Math.random()*(n-m+1))+m;
	}


var res = Math.random();	random 获取一个随机数 返回0-1之间的随机小数 有可能到0 ,但是不会取到1
var res = Math.sqrt(9);	开方运算 返回一个数的平方根
var res = Math.pow(2,3);	幂运算 用来获取x的y次方 2的3次方
var res = Math.ceil(1.1);
	进一取整
var res = Math.floor(1.9);	退一取整
var res = Math.abs(-100);	获取绝对值
var res = Math.min(12312,324,32,42,3,23,412,4332,21,3,-1);
	获取最小值
var res = Math.max(10,23,523,43,65,46,32,32);	获取最大值
var res = Math.round(5.921);	四舍五入

* js对象
typeof()	global对象的其中一个方法
对象.constructor	查看当前对象的构造函数是谁
this关键字	在对象的方法中使用,代表着当前这个对象
 var 对象名 = {属性名1：属性值，属性名2：属性值2，…….}	直接创建自定义对象
* 定时器
	
var t1 = setInterval(要执行代码,毫秒);	多次定时器
clearInterval(t1);	清除定时器
var t2 = setTimeout(要执行代码,毫秒);	单次定时器
clearTimeout(t2);	清除定时器
* 元素的获取及操作


var i = document.getElementById('b')	获取id为i的元素;document 文档对象  get获取 element元素(节点) By通过  Id id属性
i.innerHTML = '哈哈';	对标签文本的操作
i.style.color='#fff';	给id为i的元素设置字体颜色
i.style.textAlign='center';	给id为i的元素设置文本水平居中,   在js中使用style方式设置元素的样式时,所有的双拼词,把横杠去掉,后面单词首字母大写
标签对象.style.css属性名="值" 	改变标签对象的样式
标签对象.value=”值“；	设置标签对象的value值
* js变量 数据类型转换 运算符 流程控制 循环 
	 数据类型:
	 布尔类型  字符串  数字  对象(对象,数组,null)  函数  undefined
	for 循环
	for(var i = 0; i <= 10; i++){		
		if (i == 5){
			continue;//跳过本次循环,继续执行下一次
		}
		if (i == 8){
			break;//结束,跳出循环
		}
		console.log(i)
	}
	迭代的是数组的下标	
	var b = [11,22,33,44,55]
	for(i in b){
		document.write(b[i])
	}
	if判断 注意 else if 中间必须有空格:
	var a = '2';
	if(a == 1){
		alert('哎哟');
	}else if(a == 2){
		alert('不错哦');
	}else{
		alert('其他');
	}
	多分支  case判断时 ===  数据和类型都要一致:
	var a = ‘1’;
	switch(a){
		case 1:
			alert('周一');
			break;
		case 2:
			alert('周2');
			break;
		default:
			alert('你是火星的来的码');
			break;
	}
	
	
	
continue;	跳过,继续执行下面的代码
break;	结束,跳出
false '' 0   0.0  NaN  null  undefined	Boolean布尔值为假
parseFloat()	转整型和浮点 无法转换时 返回NaN 
parseInt()	转成整型,如果首字母是数字则继续往后找到非数字时,把前面的数字返回  无法转换时 返回NaN 
Number()	强转一个数值(包含整数和浮点数)。 如果包含任何非数字,返回NaN
var b = undefined;	 undefined - 如果变量是 Undefined 类型的
function b({alert('风继续吹')}	function声明一个函数    调用函数b()
 var b = NaN;	数字类型  number NaN
var b = null;	对象object null
var b = new Array();	对象.空数组 A大写      object []
var b = new Object();      	对象.空对象O大写  object {}
var b='风再起时\                                   张国荣'	\字符串换行
true   false	boolean布尔类型  全部小写
typeof(love);	检测数据类型
var a = 1;	变量a     用var声明一个变量





* JavaScript嵌入页面的方式
	
	行间事件  主要用于事件的绑定
	<button onclick="alert('烟花易冷')">等</button>
	
	页面script标签嵌入
	<script type="text/javascript">
		console.log(123456)
	</script>

	引入js文件 注意,在含有src属性的script标签内不能在书写js
	<script type="text/javascript" src="1.js"></script>
onclick="alert('烟花易冷')"	点击事件
alert('如我在等')	alert 是弹出一个提示信息框,会阻断代码的执行
console.log(123456)	打印123456 功能和print一样,在浏览器调试console里能看到
document.write(100);	向页面中输出文档流,不推荐用
"use strict";	严格模式
//      /**/	注释
		js中一个语句的结尾用分号结束 ;
		如果不使用分号,那么默认以换行作为一个语句的结尾




CSS
	html引入css
	<link rel="stylesheet" href="public/css/index.css">

* 定位position

	static 默认值，没有定位，元素出现在正常的文档流中，相当于取消定位属性或者不设置定位属性
	定位元素层级
	定位元素是浮动的正常的文档流之上的，可以用z-index属性来设置元素的层级

position:relative;	相对定位,不脱离文档流,定位时相对的零零点 是当前这个元素本身的位置
position: absolute;	绝对定位,元素脱离文档流,定位时相对于已经定位的父级,	如果没有父级或者父级没有定位,相对于文档进行定位
position: fixed;	固定定位,脱离文档流,定位时参考浏览器的窗口





* 浮动

	文档流，是指盒子按照html标签编写的顺序依次从上到下，从左到右排列，块元素占一行，行内元素在一行之内从左到右排列，先写的先排列，后写的排在后面，每个盒子都占据自己的位置。

float:left; |right;	左浮动left,和右浮动right
	
清除浮动

父级上增加属性overflow:hidden;
在最后一个子元素的后面加一个空的div，给它样式属性 clear:both（不推荐）

.clearfix:after,.clearfix:before{ content: "";display: table;}
.clearfix:after{ clear:both;}
.clearfix{zoom:1;}

* 盒子
	
	把元素叫做盒子，设置对应的样式分别为：盒子的边框(border)、盒子内的内容和边框之间的间距	    (padding)、盒子与盒子之间的间距(margin)。
￼


margin-left:-1px;	去掉元素合并后的边框
box-sizing:border-box;	增大内容和边框的距离，不改变盒子显示的尺寸
border-top:1px solid red;	'left'就是设置左边，换成'right'就是设置右边，换成'bottom'就是设置底边。
padding：20px 40px 50px 30px; 	四个值按照顺时针方向，分别设置的是 上 右 下 左
 margin:x auto;	设置盒子自动左右居中
line-height:50px;	元素内的内容上下居中
text-align:center;	文字水平居中
margin-top 塌陷  解决 外部盒子设置overflow:hidden;  外部盒子设置一个边框
使用伪元素类：
.clearfix:before{
    content: '';
    display:table;
}

* 边框,背景,边距,溢出

css边框属性
	border:宽度 样式 颜色;
border-color;	border-left-color;
border-style; 	边框样式：solid实现，dotted点状线，dashed虚线
border-width:	border-left-width:
border-left-color;	border-left-style;
border-radius：	圆角
box-shadow:	设置或检索对象阴影

背景属性：background

	*background-color: 背景颜色
	*background-image: 背景图片
	*background-repeat：是否重复，如何重复?(平铺)
	*background-position：定位
	  background-attachment： 是否固定背景，
	            scroll:默认值。背景图像是随对象内容滚动
	            fixed:背景图像固定 
	background:url(../img/search_btn.png) no-repeat; 不改变背景图的大小;
	css3的属性                
	*background-size: 背景大小，如 background-size:100px 140px;

	多层背景：
	background:url(test1.jpg) no-repeat scroll 10px 20px,url(test2.jpg) no-repeat scroll 50px 		   60px,url(test3.jpg) no-repeat scroll 90px 100px;
	background-origin:content-box,content-box,content-box;
	background-clip:padding-box,padding-box,padding-box;
	background-size:50px 60px,50px 60px,50px 60px;





* Css颜色与文本
	
css颜色表示法
	颜色名表示，比如：red 红色，gold 金色
	16进制数值表示，比如：#ff0000 表示红色，这种可以简写成 #f00
	RGB颜色: 红(R)、绿(G)、蓝(B)三个颜色通道的变化 background-color: rgba(200,100,0);
	RGBA颜色: 红(R)、绿(G)、蓝(B)、透明度(A) background-color: rgba(0,0,0,0.5);
css文本设置
	font 同时设置文字的几个属性，写的顺序有兼容问题，建议按照如下顺序写：
    	  font：是否加粗 字号/行高 字体；如： font:normal 12px/36px '微软雅黑';
color:red;	文本颜色
font-size:10px;	字体大小
font-family:’宋体’;	设置字体
font-style:'italic'; 	italic倾斜 normal不倾斜
font-weight:bold;	加粗
line-height:30px;	设置行高
text-decoration:none; 	去下划线
text-indent:24px; 	首文字缩进
text-align:center;	文字水平居中


* Css选择器
	格式:
	<style type="text/css">
		选择器
	</style>

<div id="add">1</div>    ##id
<div class="c">2</div>  ##类
<div id="all">                   ##id
	<ul>
		<li>1</li>
		<li>2</li>
		<li>3</li>
	</ul>
</div>
行内>id>类>标签	选择器优先级
div{width: 300px;height: 300px;background:#f69;}	标签选择器
#add{width: 300px;height: 300px;background:#f69;}	id选择器
.c{width: 300px;height: 300px;background:#f69;}	点 类选择器
#all ul{width: 300px;height: 300px;background:#f69;}	空格 层级获取
div,#add,.c{width: 300px;height: 300px;background:#f69;}	并列获取 选择符,选择符,选择器{}
.box1:hover{color:red}	伪类选择器
a:before{content:"hi";} ⋅⋄⋅
a:after{content:”map”;} 	伪元素选择器
去掉列表原格式:
		list-style:none;
		margin:0;
		padding:0;



* Css基本语法
	css的定义方法是：
	选择器 { 属性:值; 属性:值; 属性:值;}
引入方法:
	如果选择器都一样的情况下,产生了样式冲突时,离元素最近的那个生效
	在页面中 行内样式的优先级最高
<link rel="stylesheet" href="./1.css">	外联式：通过link标签
<div style="width:500px;height;500px;background:#963;">	行内样式 通过style标签;在标签上直接写样式
<style type="text/css">                        div{width: 300px;height: 300px;background: #369;}              </style>	嵌入式：通过style标签，在网页上创建嵌入的样式表


HTML

* HTML表单	
	action=""  表示表单提交的地址 url  
	method=""  表单表单提交的方式 get
	enctype="multipart/form-data" 
		带有文件上传的表单时必须有该属性,负责将上传的文件进行编码
		只要需要上传文件时,写type="file"的表单项,1,form中的enctype必须有,2,method="post"
	get 提交的信息,1,在url地址栏可见,2,提交的数据大小有限制
	post 提交的信息,1,在url地址栏不可见,2,提交的数据大小 默认2M 受服务器限制(MAX_POST=2M,MAX_UPLOAD=2M)
格式:		
		<form action="">	
		表单	
		</form>	
<form action="">	
</form>		HTML表单用于搜集不同类型的用户输入
action=“”	属性定义表单数据提交的地址
<label>	标签定义表单控件的文字标注
type="radio"	单选框
type="checkbox"	复选框
<select name="" ></select>	下拉列表选择<option value=""></option>
type="text"	文本输入框 size=“”设置框大小
type="password"	密码输入框
type="submit"	表单提交按钮
type="reset"	表单重置为初始状态
type="hidden"	隐藏域
type="image"	图片按钮
<button type="button">Click Me!</button>
	按钮 disabled 禁用
border-radius: 3px ;	设置块元素的弧度
<textarea name=“info” id="" cols="30" rows="10”>…</textarea>	文本域
type="file"	文件上传选择框
checked 	默认选中 配合多选,单选用
disabled	禁用属性
readonly	输入框只读属性



text-decoration:none;	去链接的字样式
<a>	HTML链接
<a href="http://www.sohu.com/test.php" target="_blank">sohu</a>	HTML链接 targte=“_blank”在新窗口中打开
<ul><li>列表文字一</li></ul>	无序列表
<h3><a href="#t1">标题1</a></h3>	#锚点
* <ol></ol>	有序列表
<table></table>	声明一个表格
<td></td>和<th></th>标签	定义一行中的一个单元格，td代表普通单元格，th表示表头单元格加粗
colspan	水平合并单元格
rowspan	垂直合并单元格
	
height=“100”	高
width=“100”	宽
cellspacing="0"	定义表格的边框
border="1"	定义表格的边框
align=“center”	设置单元格中内容的水平对齐方式,设置值有：left | center | right
<head></head>	头文件 设置标题 网页编码格式 css样式 javascript文件等
<title></title> 	网页标题
<meta charset="utf-8"/>	meta设置关键字
charset=“utf-8”	charset网页编码
h1 h2 h3 h4 h5 h6	1到6级标题,1最大,6最小
<br> 	换行
<hr> 	分割线
<body></body> 	正文
<p> 	段落
<!--  -->	注释
&nbsp;	换行
&lt;	小于
&gt;	大于
<div> 	div标签 块元素，表示一块内容，没有具体的语,独占一行
<span>	span标签 行内元素，表示一行中的一小段内容，没有具体的语义,非独占一行
<del>	删除线
<strong>	strong标签 行内元素，表示非常重要的内容.有加粗效果
b	标签 行内元素，原本没有语义，w3c强加了语义，表示文档中的关键字或者产品名.加粗
em	em标签 行内元素，表示语气中的强调词,不换行
i	标签 行内元素，原本没有语义，w3c强加了语义，表示专业词汇b
<img src="" alt="">	图片 标签img 单标签 src图片路径,alt图片说明

 

	
