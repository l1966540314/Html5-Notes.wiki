### 伪类选择器,群组选择器,包含选择器,属性选择器

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		
		<style type="text/css">
			a:link{
				color: violet;
			}
			a:visited{
				color: black;
			}
			a:hover{
				color: yellow;
			}
			a:active{
				color: blue;
			}
			
			.line1{
				background: tan;
			}
			.line2{
				background: chocolate;
			}
			.lin3{
				background: mediumturquoise;
			}
			.line1,.line2,.lin3{
				width: 100px;
				height: 60px;
			}
			.line1 ol li{
				color: deepskyblue;
			}
			.pag{
				color: brown;
			}
			[class = "pag"]{
				background: yellow;
			}
		</style>
	</head>
	<body>
		<a href="#">点我呀!</a>
		
		<div class="line1">
			<ol>
				<li>y</li>
				<li>e</li>
				<li>s</li>
			</ol>
		</div>
		
		<div class="line2">
			<p class="pag">属性标签</p>
		</div>
		
		<div class="lin3"></div>
	</body>
</html>



<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			a:link{
				color:#333;  /*默认*/
			}
			a:visited{
				color: red;  /*鼠标按下之后  访问后*/ 
			}
			a:hover{           /*鼠标移上*/  
				color:blue;
			}
			a:active{
				color: yellow;    /*鼠标按下*/  
			}
			.box,h1,p,#all{
				width: 1000px; height: 200px;
			}
			.box{
				 background: red;
			}
			h1{
				 background: green;
			}
			p{
				 background: blue;
			}
			#all{
				 background: yellow;
			}
			.box1 ul li{
				color: pink;
			}
			[ type="text"]{
				width:300px;height:200px
			}
			/*
			 css选择器
			 5，伪类选择器  常用的是a和a:hover{}  如果四个状态全写，需要按照它的顺序来 link  visited  hover  active
			 6,群组选择器（集合选择器） 把相同的代码群组到一起，用逗号隔开
			 7，包含选择器（后代选择器） 用空格隔开
			 8,属性选择器
			 
			
			 * */
			
			/********css的注释****************/
		</style>
	</head>
	<body>
		<!--------------html的注释------------------->
		<a href="#">我和我的祖国</a>
		<div class="box"></div>
		<h1></h1>
		<p></p>
		<div id="all">
			<ul>
				<li>我是谁</li>
				<li>我在哪</li>
				<li>我在干什么</li>
			</ul>
		</div>
		<div class="box1">
			<ul>
				<li>我是谁</li>
				<li>我在哪</li>
				<li>我在干什么</li>
			</ul>
		</div>
		<input type="text"  />
	</body>
</html>

```

### float的使用

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>
			
		</title>
		<style>
			div{
				width: 200px; height: 200px; float: left;
			}
			.line1{
				background: red;
			}
			.line2{
				background: green; height: 300px;
			}
			.line3{
				background: blue; 
			}
			.line4{background: yellow;}
			#content{width: 1000px; height: 500px; background: black;}
		</style>
	</head>
	<body>
		<div id="content">
			<div class="line1"></div>
			<div class="line2"></div>
			<div class="line3"></div>
			<div class="line4"></div>
		</div>
	</body>
</html>

<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			.all{
				width:1000px; height:600px;background: #ccc;
			}
			.box1{
				width:300px; height: 300px; background: red; float:left;
			}
			.box2{
				width:300px; height: 200px; background: green;  float:left;
			}
			.box3{
				width:401px; height: 200px; background: blue;float:left;
			}
			
			/*
			 默认 从上往上加载的
			 从左往右加载需要用到float    你想让哪个标签从左往右走，就给哪个标签加float
			 切记，如果是上下走，千万不要加float
			 
			 子元素的宽度相加不能大于父元素的宽度
			 子元素的高度相加不能大于父元素的高度
			 
			 浮动
			 float:left right none
			 
			 清浮动
			 clear:left right none both
			 * */
		</style>
	</head>
	<body>
		<div class="all">
			<div class="box1"></div>
			<div class="box2"></div>
		
			<div class="box3"></div>
		</div>
	</body>
</html>

```

### 标签优先级

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			div div{
				width: 50px; height: 50px; background: red;
			}
			/*priority:0*/
			div{
				width: 200px; height: 50px; background: black; color: blueviolet;
			}
			/*priority:1*/
			p{
				color: yellow;
			}
			/*priority:2*/
			div p{
				color: chartreuse;
			}
			/*priority:10*/
			.line{
				color: red;
			}
			/*priority:11*/
			div .line{
				color: blueviolet;
			}
			/*priority:100*/
			#pline{
				/*priority:最高*/
				color: #D2691E !important;
			}
			/*priority:101*/
			div #pline{
				color: black;
			}
		</style>
	</head>
	<body>
		<div>
			<div></div>
			<p class="line" id="pline" style="color: blue;">hhh</p>
		</div>
	</body>
</html>


<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>css选择器的权重</title>
		<style type="text/css">
		
			.box,#box1,.box2,h2{
				width: 1000px;
			}
			
			.box{
				color: blue !important;   
			}
			
			#box1{
				color: yellow;  
			}
		
			.box2{
				color: yellow; 
			}
			h2{
				color: pink; 
			}
			
			.box3 span{
				color: pink;
			}
		
			.box4{
				color: cyan;
			}
			/*
			 css选择器的权重（优先级）(只有发生冲突的时候，才有权重的问题)
			  
			.box{color: blue !important;}  >  行内的样式(1000)    > id选择器 (100)  >   class选择 (10) > 标签选择器(1) > 继承的(0)
			
			群组选择器的权重为它本身(不群组谁的权重大，群组之后还是谁的权重大)
			后代选择器的权重是两个之和（相加）
			 * */
		</style>
	</head>
	<body>
		<div class="box" id="box1" style="color: pink;">好的代码就像粥一样，都是用时间熬出来的</div>
		<div class="box2">
			<p>为什么要有钱？因为有钱可以胡说八道</p>
		</div>
		<div class="box3">
			<span class="box4">因为有钱可以胡说八道</span>
		</div>
	</body>
</html>

```