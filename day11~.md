####day11	cookie与session
	
* 会话管理：管理浏览器客户端和服务器之间会话过程中产生的数据
	
* 会话技术：
		Cookie技术：会话数据保存在浏览器客户端
		Session技术：会话数据保存在服务器端

	cookie技术
			
		特点：会话数据保存在浏览器客户端
		核心技术：Cookie类，用于存储会话数据的类
			1.构造对象
				Cookie cookie1 = new Cookie("cookieName1", "test1");
			2.设置cookie
				void setPath(java.lang.String uri)		设置cookie的有效访问路径
				void setMaxAge(int expiry)				设置cookie的有效时间
				void setValue(java.lang.String newValue) 设置cookie的值
			3.要发送cookie到浏览器端保存
				void response.addCookie(Cookie cookie)	发送cookie
			4.服务器接收cookie
					Cookie[] request.getCookies()		接收cookie
	cookie原理：
				
		1）服务器创建cookie对象，把会话保存到cookie对象中
			Cookie cookie1=new Cookie("cookieName1", "test1");
		2）服务器发送cookie对象到浏览器
			response.addCookie(cookie1);
		3）浏览器接收到服务器发来的cookie，然后保存到浏览器端
		4）浏览器下次访问服务器时，会带上cookie信息
			请求头里
		5）服务器接收到浏览器带来的cookie信息
			Cookie[] cookies = request.getCookie();

	cookei细节
				
		1) void setPath(Stirng uri)
			设置cookie有效路径，有效路径指的是cookie的有效路径设置在哪里，那么浏览器在访访问服务器该域（localhost）的有效路径（/JavaLearn2）时就才会带着cookie信息，否则则不带cookie信息
		2)void setMaxAge(int expiry) ： 设置cookie的有效时间。
			cookie1.setMaxAge(20);		//20s
			cookie1.setMaxAge(-1);		//保存在内存，直到浏览器退出	（会话cookie）	默认情况
			cookie1.setMaxAge(0);		//删除cookie1同名cookie
		3)cookie数据类型只能时非字符串，可以保存多个cookie，
			但是浏览器一般只允许存放300个Cookie，每个站点最多存放20个Cookie，每个Cookie的大小限制为4KB。

	session技术
	
	* 引入：
			
			cookie的局限
				1）cookie只能存储字符串，不能存储对象
				2）不能存储中文字符
				3）有大小限制，每个cookie不能超过4k
			如果要保存超过非字符串，超过4k内容，只能使用session技术
	* session特点：
				
			会话数据保存在服务器端（内存）
	* session技术核心
				
			HttpSession类：用于保存会话信息
				1）创建或得到HttpSession对象
					HttpSession HttpServletRequest.getSession()  
					HttpSession HttpServletRequest.getSession(boolean create) 
						create设置是否创建：（默认true）
							true：如果从request得不到匹配的session，就创建一个新的，如果得到就返回得到的
							false：如果从request得不到匹配的session，就返回null，如果得到就返回得到的
				2）设置session对象
					void setMaxInactiveInterval(int interval) 设置session有效时间（单位s）
					void invalidate()							销毁session对象
					java.lang.String getId()					得到session编号
				3）保存会话数据到session对象
					作为域对象使用
						setAttribute(String name,Object value)
						getAttribute(String name)
						removeAttribute(String name)

	* session原理		
					
			前提：在哪个session域对象存储数据，就应该在哪个域对象取数据
			解读：HttpSession httpSession = req.getSession();
				1）只要执行上面这个方法，就会创建一个session对象，给session分配一个唯一的id，叫JSESSIONID	Set-Cookie:JSESSIONID=00AA0FC5951ECF24AF5805BBB189FB55; Path=/JavaLearn2/; HttpOnly
				2）把JSESSIONID作为cookie发送到浏览器保存
				3）第二次访问的时候，浏览器带着JSESSIONID的cookie来访问服务器
				4）服务器得到JSESSIONID，在服务器内存中找到是否有对应id的session对象
				5）如果有这个session对象，直接返回该session对象，如果找不到，就创建一个新的session对象，继续走1的流程
	* session细节
				
			1）HttpSession.getId()	得到编号	其实就是JSESSIONID的值
			2)两个HttpServletRequest.getSession方法
				getSession(true)	等价与无参的，创建或得到session对象，没有匹配的session编号就创建，有匹配的session编号就返回
				getSession(false)	得到session对象，没有匹配的session编号，就返回null
			3） session销毁时间：
				（1）.默认时间：30分钟
				（2）.设置单个session的有效时间	httpSession.setMaxInactiveInterval(int inteval);	单位秒 s
				（3）.配置全局session有效时间	在web.xml中配置
					<session-config>
					  	<session-timeout>1</session-timeout>	单位分钟
					</session-config>
					
				（4）手动销毁session对象	session.invalidate();

	**总结：**
				
		会话管理：浏览器和服务器会话过程中产生的会话数据的管理
			cookie技术
			session技术

* jsp
	* 4.1 jsp技术
		
			servlet的作用：用java语言开发动态资源的技术
			jsp的作用：用java语言+html语言开发动态资源的技术
			jsp就是servlet
	* 4.2 jsp的特点
		
			1)jsp的运行必须交给tomcat服务器运行
				work目录：tomcat服务器存放jsp运行时的临时文件
			2)jsp页面即可以写html，又可以写java代码
	* 4.4 jsp的执行过程
		
			问题：http://localhost:8090/JavaLearn2/page/day12/jspTest1.jsp 如何显示效果？？
				1) 访问到jspTest1.jsp页面：tomcat扫描到jsp文件，在%tomcat%/work目录把jsp文件翻译成java源文件
					jspTest1.jsp--->jspTest1_jsp.java				（翻译）
				2) tomcat服务器把java源文件编译成class字节码文件
					jspTest1_jsp.java---->jspTest1_jsp.class		（编译）
				3) tomcat服务器构造jspTest1_jsp类对象
				4) tomcat服务器调用jspTest1_jsp类对象的一下方法，返回内容显示到浏览器
				注意：
					第一次访问jsp
						走 	1) 2) 3) 4)
					第n次访问jsp
						走	4)
					jsp文件修改了或者jsp的临时文件（jspTest1_jsp.java，jspTest1_jsp.class）被删除了，要走翻译和编译的过程
	
	* 4.5 疑问：为什么jsp就是servlet
				
			jsp翻译java文件：
				public final class jspTest1_jsp extends org.apache.jasper.runtime.HttpJspBase
	    	implements org.apache.jasper.runtime.JspSourceDependent,
	                 org.apache.jasper.runtime.JspSourceImports {
	            HttpJspBase类：
	         	public abstract class org.apache.jasper.runtime.HttpJspBase extends javax.servlet.http.HttpServlet implements javax.servlet.jsp.HttpJspPage
	
			结论：jsp翻译成的jspTest1_jsp.java间接继承了HttpServlet，	jsp就是servlet程序

	* servlet的生命周期：
			
			servlet的生命周期：
				1）调用构造方法	（第一次访问才做）
				2）调研init()方法	（第一次访问才做）
				3）执行service方法
				4）销毁时执行destroy方法
			jsp的生命周期：
				1）翻译：jspTest1.jsp--->jspTest1_jsp.java
				2）编译：jspTest1_jsp.java---->jspTest1_jsp.class
				后面和servlet一样
				3）调用构造方法	（第一次访问才做）
				4）调研init()方法	（第一次访问才做）	_jspInit()
				5）执行service方法			_jspService()
				6）销毁时执行destroy方法		_jspDestroy()

    [jsp9大内置对象，3大指令，web4大域对象，el表达式，jsp标签，自定义标签总结](https://github.com/CLgithub/JavaLearn2/blob/master/WebContent/page/day12/4yu9neizObject.jsp)
		