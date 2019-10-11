### 表格
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
	</head>
	<body>
		<form action="" method="">
			号码
			<input type="text" />
			<br />
			密码
			<input type="password" />
			<br />
			<input type="submit" value="登录" />
			<input type="reset" />
			<input type="button" value="忘记密码" />
			<button>注册</button>
		</form>
	</body>
</html>

```

### 表格练习

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
	</head>
	<body>
		<form>
		<table border="1" cellspacing="0" align="center">
			<tr align="center" height="50">
				<td rowspan="4" width="150" align="center">总体信息</td>
				<td colspan="2">用户注册</td>
			</tr>
			
			<tr >
				<td height="50" width="100" align="right">用户名:</td>
				<td width="250" align="left">
					<input type="text" value="填写用户名"  />
				</td>
			</tr height="50">
			
			<tr height="50">
				<td height="50" width="100" align="right">密码:</td>
				<td width="250" align="left">
					<input type="password"/>
				</td>
			</tr height="50">
			
			<tr>
				<td colspan="2" height="50">
					<div align="center">
						<input type="submit" />
						&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
						<input type="reset" />
					</div>
				</td>
			</tr>
		</table>
		</form>
	</body>
</html>

```
### 样式style的使用

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
<!--内部样式-->		
		<style type="text/css">
			p{
				color: #a65421;
			}
		</style>
	</head>
	<body>
<!--行内样式-->
		<h1 style="color: #45e461;">静夜思</h1>
		<p>床前明月光</p>
		<p>疑是地上霜</p>
		<p>举头望明月</p>
		<p>低头思故乡</p>
	</body>
</html>

```
### 外部链接css

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		
		<style type="text/css">
			/*p{
				color: #a65421;
			}*/
			
			@import url("css/css.css");
			
		</style>
		
		<!--<link href="css/css.css" rel="stylesheet" type="text/css" />-->
	</head>
	
	<body>
		<h1 style="color: #45e461;">静夜思</h1>
		<p>床前明月光</p>
		<p>疑是地上霜</p>
		<p>举头望明月</p>
		<p>低头思故乡</p>
	</body>
	<!--<div></div>-->
</html>


p{
	color: red;
}
```

### 标签
```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style>
			*{
				margin: 0;
				padding: 0;
			}
			div.box{
				color: red;
			}#box2{
				color: yellow;
			}.bg{
				background-color: blue;
			}.line3{
				color: green;
			}#lin4{
				color: goldenrod;
			}
		</style>
	</head>
	<body>
		<div class="box">床前明月光</div>
		<div id="box2" class="bg">疑是地上霜</div>
		<div class="line3 bg">举头望明月</div>
		<div id="lin4">低头思故乡</div>
		<dl>
			<dt>图片</dt>
			<dd>GIF搞笑</dd>
		</dl>
	</body>
</html>

```
### 样式表的使用

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			p{ 
				color:pink; 
			}
			/*@import url(css/css.css);*/
		</style>
	<link href="css/css.css" rel="stylesheet" type="text/css"/>
		<!--
			样式表的创建方法（3）
			1，行内样式表  直接写在标签的身上style="color:red" ,如<h1 style="color:#d84c29">静夜思</h1>  只作于当前行
			2，内部样式表   写在<head>
									<style type="text/css">
										p{ color:pink;}
									</style>
							</head>之间     只作用于内部(当前)文件
			
			3，外部样式表
				1) 引入样式表  写在<head><link href="相对路径" rel="stylesheet" type="text/css"/></head>
				2）导入 写在<head>
								<style>
									@import url(相对路径);
								</style>
						</head>之间            作用于所有文件
				
			
			css的语法
			标签名称{属性:属性值;}  在css样式里的数字除了0，其他都必须加单位px
			
			
			在html语法里等号前面是属性（名），等号后面双引号里面是属性值
			在css语法里冒号前面是属性（名），冒号后面是属性值
			
			有哪些标签（标记）
			h1-h6 p b strong i em div span img a dl dt dd ul li ol li form input table tr td body
			
			
			color 文字的颜色
		-->
	</head>
	<body>
		
		<h1 style="color:#d84c29">静夜思</h1>
		<p>1床前明月光</p>
		<p>2床前明月光</p>
		<p>3床前明月光</p>
		<p>4床前明月光</p>
		<h2>李白</h2>
	</body>
</html>


<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<link href="css/css.css" rel="stylesheet" type="text/css"  />
		<style type="text/css">
			*{padding:0; margin:0;}
			h1{
				color: yellow;
			}
			p{
				color: red;
			}
			.box1{
				color:gold;
			}
			.bg{
				background-color: #ccc;
			}
			#box2{
				color: blue;
			}
			
			/*
			 background-color 背景颜色
			 color   文字的颜色
			 
			 行内样式表的优先级（权重）  >  内部样式表(外部样式表) 谁后书写谁的权重大
			 
			 
			css的语法
			css选择器（标签名称+取名字的）{属性:属性值;}  在css样式里的数字除了0，其他都必须加单位px
			
			
			css选择器分为几种
			1，标签选择器
			2,class选择器（类选择器）  在样式里以点进行取名  在标签身上用class进行调用(在class调用的时候，名字不要再加点)  可以多次调用
			3，id选择器   以#号进行取名  以id进行调用(在id调用的时候，名字不要再加#)  具有唯一性  网站的外围结构
			4，通配符选择器  *{margin:0; padding:0;} 这里的*代码的是所有的标签，写在样式里的
			 
			 
			 有哪些标签（标记）
			h1-h6 p b strong i em div span img a dl dt dd ul li ol li form input table tr td body
			
			
			用同一样标签写文字，然后分别把文字的颜色改一改
			 * */
		</style>
		
	</head>
	<body>
		<h1>静夜</h1>
		<p class="box1 bg">1床前明月光</p>
		<p>2床前明月光</p>
		<p class="box1">3床前明月光</p>
		<p id="box2">4床前明月光</p>
		<dl>
			<dt>李白</dt>
			<dd>李白是诗仙</dd>
		</dl>
	</body>
</html>

```
### 表单的使用

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<link href="css/css.css" rel="stylesheet" />
	</head>
	<body>
		
			<form action="" method="" >
				用户名：<input type="text" /><br />
				密码:<input type="password" />
				<br />
				<input type="submit" value="注册" />
				<input type="button" value="按钮"  />
			
				<input type="reset"  />
			</form>
			<h2>李白</h2>
		<!--
			<form></form>
			<input type="text/文本框   password/密码框   submit/提交按钮    reset/重置  button/按钮" />
		-->
	</body>
</html>

```


