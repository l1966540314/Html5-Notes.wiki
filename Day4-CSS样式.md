### 文字属性

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			p{
				color:rgb(255,0,0);
				text-indent: 2em;
				/*line-height: 30px;
				font-size:14px;
				font-family:"微软雅黑，宋体";
				font-weight: 600;
				font-style:oblique;*/
				
				font:oblique 600 14px/30px "微软雅黑";
				text-decoration: blink;
				word-spacing: 30px;
				
			}
		h1{
			font-weight: 100;
			width:1000px;
			height: 300px;
			background-color: #ccc;
			/*vertical-align: middle;
			*/
			line-height:300px;
			text-align:justify;
		}
		i{
			font-style: normal;
		}
		a{
			width:300px;
			height: 300px; 
			text-align: center;
			color: #333;
			text-decoration: none;
		}
		a:hover{
			color: blue;
			text-decoration: underline;
		}
		
		.box{
			text-transform: uppercase;
			word-spacing: 30px;
		}
		.box1{
			font-variant: small-caps;
		}
			
			/*
			 color 文字的颜色
			 font-size：文字的大小   默认的文字大小16px=medium=1em     网页常用的字体12px 14px
			 font-family: 文字的字体
			 font-weight:文字加粗  normal  100-500不加粗（正常）bold bolder 600-900
			 line-height:文字的行高（想让文字上下居中的时候）
			 text-align:文本的水平对齐方式（想让文字左右居中的时候） left right center justify
			 text-decoration:文本修饰（是否要下划线）none没有线  underline 下划线   line-through删除线   overline上划线  blink 闪烁线
 
			
			
			text-transform：设置（检索）英文大小写   capitalize首字母大写 lowercase全部小写 uppercase全部大写
			font-variant:small-caps;把小写字母转为大写，但相对应的字母会变小
			vertical-align:垂直对齐  top middle bottom 此属性无法单独使用
			font-style: 文字的倾斜  normal oblique italic
			 text-indent:2em 首行缩进
			 letter-spacing字间距
			 word-spacing 词间距
			 * */
		</style>
	</head>
	<body>
		<p>将来的你 一定 会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你将来的你一定会感谢现在奋斗的你</p>
		<h1>这是老大哥</h1>
		<i>文字</i>><br />
		<a href="#">文字</a>
		<div class="box">
			fdafs fdafdsafdsf asdfadfsdaf dfadgADFE WQREWQRVDAFSD Afdsafds afdssda ASFfdafdsaf
		</div>
		<div class="box1">
			fdafs fdafdsafdsf asdfadfsdaf dfadgADFE WQREWQRVDAFSD Afdsafds afdssda ASFfdafdsaf
		</div>
	
	</body>
</html>

```

### 使用背景图

```HTML
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			ul li{
				list-style-type:bengali;
				/*list-style-image:url(images/pic.jpg) ;
				list-style-position:inside;*/
				list-style: none;
				
			}
			.box{
				width: 500px; height: 500px;
				/*background-color: rgb(255,0,0);
				background-image:url(images/pic.jpg);
				background-repeat:no-repeat;
				background-position:-20px -40px;*/
				background: rgb(255,0,0) url(images/pic.jpg) no-repeat 20px 40px;
			}
			.box1{
				width: 20px; height: 20px;
			}
			/*
			 list-style-type 列表的样式类型：none  不要列表的符号
			 list-style: none; 
			 
			 background-image 背景图
			 background-repeat:背景图是否平铺   repeat平铺  no-repeat不平铺 repeat-x repeat-y
			 background-position 背景图的位置 第一个值表示水平方向 left right center    第二个表示垂直方向 top bottom  center    如果 两个值相同，可以省略为一个
			 
			水平方向取值为正，往右走，水平方向取值为负，往左走
			垂直方向取值为正，往下走，垂直方向取值为负，往上走
			背景图要简写就都简写
			 
			 
			 background-attachment: fixed 背景图是否固定
			 
			 
			 插入图片不写宽高是图片的宽高
			 背景图如果不写高，高为0，如果不写宽，则是整个电脑屏幕的宽
			 
			 jpg gif png
			 * */
		</style>
	</head>
	<body>
		<ul>
			<li>浪个里个浪</li>
			<li>浪个里个浪</li>
			<li>浪个里个浪</li>
			<li>浪个里个浪</li>
			<li>浪个里个浪</li>
		</ul>
		<div class="box">
			这是背景图
		</div>
		
		
		<div class="box1">
			<img src="images/pic.jpg" />
		</div>
	</body>
</html>

```
## css命名规范

常用的CSS命名规则   

1.注释的写法:   
/* Footer */   
内容区    
/* End Footer */

2. id的命名:  
 (1)页面结构   
容器: container 
页头：header    
内容：content/container   
页面主体：main   
页尾：footer   
导航：nav   
侧栏：sidebar   
栏目：column    
页面外围控制整体布局宽度：wrapper   
左右中：left right center   

(2)导航   
导航：nav    
主导航：mainbav   
子导航：subnav   
顶导航：topnav   
边导航：sidebar   
左导航：leftsidebar   
右导航：rightsidebar   
菜单：menu    
子菜单：submenu   
标题: title    
摘要: summary   

(3)功能   
标志：logo   
广告：banner   
登陆：login    
登录条：loginbar   
注册：regsiter   
搜索：search   
功能区：shop 
标题：title    
加入：joinus   
状态：status   
按钮：btn   
滚动：scroll   
标签页：tab   
文章列表：list   
提示信息：msg   
当前的: current   
小技巧：tips   
图标: icon   
注释：note   
指南：guild   
服务：service   
热点：hot 
新闻：news   
下载：download   
投票：vote    
合作伙伴：partner   
友情链接：link   
版权：copyright   

3.class的命名:    
(1)颜色:使用颜色的名称或者16进制代码,如   
.red { color: red; }   
.f60 { color: #f60; }   
.ff8600 { color: #ff8600; }    

(2)字体大小,直接使用”font+字体大小”作为名称,如  
.font12px { font-size: 12px; }   
.font9pt {font-size: 9pt; }   

 (3)对齐样式,使用对齐目标的英文名称,如   
.left { float:left; }    
.bottom { float:bottom; }    

(4)标题栏样式,使用”类别+功能”的方式命名,如   
.barnews { }   
.barproduct { }   


主要的 master.css   
模块 module.css   
基本共用 base.css   
布局，版面 layout.css   
主题 themes.css   
专栏 columns.css   
文字 font.css   
表单 forms.css   
补丁 mend.css   
打印 print.css
