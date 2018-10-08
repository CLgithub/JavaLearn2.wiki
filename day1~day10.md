## 知识点目录梳理与复习
#### day1	部分基础复习
#### day3	js基础
#### day4	js基础语法
#### day5	js应用与练习
	javascript组成：
		EMCAScript(基本语法)
		BOM(Browser Object Model)	浏览器对象模型
		DOM(Document Object Model)文档对象模型
#### day6	xml基础语法
#### day7	xml解析相关
	两种解析方式：DOM解析，SAX解析
	使用dom解析（一次性全部读取到document）
		读取：Document document=new SAXReader().read(xml文件输入流);
		创建：Document document=DocumentHelper.createDocument();
	写入xml文件（可指定编码、格式...）	（dom4j工具）
		new XMLWriter(fos,format).write(document);
	使用dom解析修改xml内容
		增加：文档，标签，属性
		修改：属性值，文本
		删除：标签，属性
	使用SAX解析（一点一点读取）
		//1.创建SAXParser对象
		SAXParser saxParser=SAXParserFactory.newInstance().newSAXParser();
		//2.调用parse方法，MyDefaultHandler2继承DefaultHandler类，实现里面的方法（startElement()读到开始标签,characters()读到文本等方法）来完成读取工作
		saxParser.parse(xml文件对象, new MyDefaultHandler2(sBuilder));

	DOM解析	
		原理： 一次性加载xml文档，不适合大容量的文件读取
		DOM解析可以任意进行增删改成
		DOM解析任意读取任何位置的数据，甚至往回读
		DOM解析面向对象的编程方法（Node，Element，Attribute）,Java开发者编码比较简单。
	SAX解析
		原理： 加载一点，读取一点，处理一点。适合大容量文件的读取
		SAX解析只能读取
		SAX解析只能从上往下，按顺序读取，不能往回读
		SAX解析基于事件的编程方法。java开发编码相对复杂。
dom操作xml节点方法
<table border=1 width='100%'>
	<tr>
		<td width='7%'></td>
		<td>标签</td>
		<td>属性</td>
		<td>文本</td>
	</tr>
	<tr>
		<td align='center'>增</td>
		<td>Element.addElement("标签名")</td>
		<td>Element.addAtrribute("name","value")</td>
		<td>／</td>
	</tr>
	<tr>
		<td align='center'>删</td>
		<td>Element.detach()</td>
		<td>Attribute.detach()</td>
		<td>／</td>
	</tr>
	<tr>
		<td align='center'>改</td>
		<td>／</td>
		<td>Attribute.setValue("value");修改属性值</td>
		<td>Element.setText("value")</td>
	</tr>
	<tr>
		<td align='center'>查</td>
		<td colspan='3' align='center'>XPath技术： 快速找到xml元素（标签，属性，文本）</td>
	</tr>
</table>

* 在dom4j中使用xPath技术

		List<Node> selectNodes("xpath表达式");   查询多个节点对象
		Node selectSingleNode("xpath表达式");  查询一个节点对象
		xPath语法
			/		绝对路径	表示从xml的根位置开始或子元素（一个层次结构）
			//					表示不分任何层次结构的选择元素。
			*		通配符		表示匹配所有元素
			[]		条件		表示选择什么条件下的元素
			@		属性		表示选择属性节点
			and		关系		表示条件的与关系（等价于&&）
			text()	文本		表示选择文本内容
	* xpath同样也可以查找html的document
	* 学习struts2时自己模拟实现struts2功能时有用到xml解析
	
#### day8	xml约束
	XML约束技术
		1.DTD约束：语法相对简单，功能也相对简单。学习成本也低。
		2.Schema约束：语法相对复杂，功能也相对强大。学习成本相对高！！！（名称空间）
* struts2配置文件struts.xml使用的是DTD约束
* spring配置文件中酒使用的是Schema约束
* mybatis映射文件使用的是DTD约束

#### day8	web入门
	软件结构
		C/S		B/S
	服务器
		web服务器，把本地的资源共享给外部访问。
	常见服务软件
		WebLogic: BEA公司的产品。 收费的。支持JavaEE规范。(13种技术)
		WebSphere： IBM公司的产品。收费的。支持JavaEE规范
		JBoss: Redhat公司的产品。收费的。支持JavaEE规范
		Tomcat： 开源组织Apache的产品。免费的。支持部分的JavaEE规范。（servlet、jsp。jdbc，但ejb， rmi不支持）
			javase的规范,包含IO流，线程，集合，socket编程。。。。
		
	URL
		URL全名叫统一资源定位符，用于定位互联网的资源。
		问题： http://localhost:8081/myweb/test.html  看到文件？
		http://     协议。http协议。
		localhost    域名。为了找到IP地址。
						本地域名： localhost
						外部域名：www.google.com
		8081       端口。软件监听的
					8080： tomcat默认的端口
					3306：mysql数据库的端口
					1521： orace数据库的端口。
		/myweb:   web应用的名称。默认情况下，在webapps目录下找
		/test.html  ： 资源名称。
		
	url:统一资源定位符,用于定位互联网的资源,只标识互联网位置，是uri的特例（子）
	uri:统一资源标识符,用于标识资源位置,即可以是互联网位置，也可以是其他位置，可以是一个域，也可以是一个资源（父）
		
	Tomcat的目录结构
		|-bin: 存放tomcat的命令。
				catalina.bat 命令：
					startup.bat  -> catalina.bat start	
					shutdown.bat - > catalina.bat stop
	    |- conf: 存放tomcat的配置信息。其中server.xml文件是核心的配置文件。
		|-lib：支持tomcat软件运行的jar包。其中还有技术支持包，如servlet，jsp
		|-logs：运行过程的日志信息
		|-temp: 临时目录
		|-webapps： 共享资源目录。web应用目录。（注意不能以单独的文件进行共享）
		|-work： tomcat的运行目录。jsp运行时产生的临时文件就存放在这里
		
	WEB应用的目录结构
	|-WebRoot:web应用的根目录
		|-静态资源（html，css，js，image……）
		|-WEB-INF：固定写法
			|-classes:(可选)固定写法。存放class字节码文件
			|-lib：（可选）固定写法。存放jar包文件。
			|-web.xml
			|- TLD文件：标签库描述文件

	注意：
		1.WEB-INF目录里的资源不能通过浏览器直接访问
		2.如果希望访问到WEB-INF里面的资源，就必须把资源配置到一个叫web.xml的文件中。
		
#### day9	http	
	什么是http协议
	http协议：对浏览器和服务器端之间数据传输的规范
	一个请求一定有且仅有一个响应
	
* http协议内容
	
		general		全体的
			Request URL:http://127.0.0.1:8090/			JavaLearn2/hello2
			Request Method:GET
			Status Code:200 
			Remote Address:127.0.0.1:8087
		请求
			GET /day09/hello HTTP/1.1		－－请求行
			Accept:text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8		--请求头（多个key-value对象）
			Accept-Encoding:gzip, deflate, sdch
			Accept-Language:zh-CN,zh;q=0.8
			Cache-Control:max-age=0
			Connection:keep-alive
			Cookie:JSESSIONID=8F4B135677C87750F9261EE83B7A5F3B
			Host:127.0.0.1:8090
			Upgrade-Insecure-Requests:1
			User-Agent:Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/50.0.2661.102 Safari/537.36		--一个空行
			name=eric&password=123456             	--（可选）实体内容
		响应	
			Content-Length:69
			Content-Type:text/html;charset=utf-8
			Date:Sun, 15 May 2016 06:25:11 GMT
			Server:Apache-Coyote/1.1
			
* 请求行
	
		GET /day09/hello HTTP/1.1
		#http协议版本
			http1.0：当前浏览器客户端与服务器端建立连接之后，只能发送一次请求，一次请求之后连接关闭。
			http1.1：当前浏览器客户端与服务器端建立连接之后，可以在一次连接中发送多次请求。（基本都使用1.1）
		#请求方式
			常见的请求方式： GET 、 POST、 HEAD、 TRACE、 PUT、 CONNECT 、DELETE	
			常用的请求方式： GET  和 POST
			(请求方式在讲springMVC的restful时有提到)
		GET   vs  POST 区别
			1）GET方式提交 
				a）地址栏（URI）会跟上参数数据。以?开头，多个参数之间以&分割。
				b）GET提交参数数据有限制，不超过1KB。
				c）GET方式不适合提交敏感密码。
				d）注意： 浏览器直接访问的请求，默认提交方式是GET方式
			2）POST方式提交
				a）参数不会跟着URI后面。参数而是跟在请求的实体内容中。没有？开头，多个参数之间以&分割。
				b）POST提交的参数数据没有限制。
				c）POST方式提交敏感数据。
* 请求头
		
		Accept: text/html,image/*      -- 浏览器接受的数据类型
		Accept-Charset: ISO-8859-1     -- 浏览器接受的编码格式
		Accept-Encoding: gzip,compress  --浏览器接受的数据压缩格式
		Accept-Language: en-us,zh-       --浏览器接受的语言
		Host: www.it315.org:80          --（必须的）当前请求访问的目标地址（主机:端口）
		If-Modified-Since: Tue, 11 Jul 2000 18:23:51 GMT  --浏览器最后的缓存时间
		Referer: http://www.it315.org/index.jsp      -- 当前请求来自于哪里
		User-Agent: Mozilla/4.0 (compatible; MSIE 5.5; Windows NT 5.0)  --浏览器类型
		Cookie:name=eric                     -- 浏览器保存的cookie信息
		Connection: close/Keep-Alive            -- 浏览器跟服务器连接状态。close: 连接关闭  keep-alive：保存连接。
		Date: Tue, 11 Jul 2000 18:23:51 GMT      -- 请求发出的时间
* 实体内容
		
		只有POST提交的参数会放到实体内容中
* HttpServletRequest对象
	
		HttpServletRequest对象作用是用于获取请求数据。
		   核心的API：
			请求行： 
				request.getMethod();   请求方式
				request.getRequetURI()   / request.getRequetURL()   请求资源
				request.getProtocol()   请求http协议版本
			请求头：
				request.getHeader("名称")   根据请求头获取请求值
				request.getHeaderNames()    获取所有的请求头名称 其实不全
			实体内容:
				request.getInputStream()   获取实体内容数据
		（后期这个reqeust对象还会被当作域对象使用）
		
* Http响应

		Http响应
		General
			Request URL:http://127.0.0.1:8090/JavaLearn2/Servlet3
			Request Method:GET
			Status Code:200 
			Remote Address:127.0.0.1:8087
		响应：
			HTTP/1.1 200 OK 			--响应行
			Accept-Ranges:bytes			--响应头（key－value）
			Content-Length:300
			Content-Type:text/html
			Date:Sun, 15 May 2016 07:30:06 GMT
			Etag:W/"300-1463297405000"
			Last-Modified:Sun, 15 May 2016 07:30:05 GMT
			Server:Apache-Coyote/1.1
		
		aaabbb						--实体内容	
		
* 响应行
	
		http协议版本
		状态码: 服务器处理请求的结果（状态）
		常见的状态：
			200 ：  表示请求处理完成并完美返回
			302：   表示请求需要进一步细化。
			404：   表示客户访问的资源找不到。
			500：   表示服务器的资源发送错误。（服务器内部错误）	
			
* 常见的响应头
	
		Location: http://www.it315.org/index.jsp   -表示重定向的地址，该头和302的状态码一起使用。
		Server:apache tomcat                 ---表示服务器的类型
		Content-Encoding: gzip                 -- 表示服务器发送给浏览器的数据压缩类型
		Content-Length: 80                    --表示服务器发送给浏览器的数据长度
		Content-Language: zh-cn               --表示服务器支持的语言
		Content-Type: text/html; charset=GB2312   --表示服务器发送给浏览器的数据类型及内容编码
		Last-Modified: Tue, 11 Jul 2000 18:23:51 GMT  --表示服务器资源的最后修改时间
		Refresh: 1;url=http://www.it315.org     --表示定时刷新
		Content-Disposition: attachment; filename=aaa.zip --表示告诉浏览器以下载方式打开资源（下载文件时用到）
		Transfer-Encoding: chunked
		Set-Cookie:SS=Q0=5Lb_nQ; path=/search   --表示服务器发送给浏览器的cookie信息（会话管理用到）
		Expires: -1                           --表示通知浏览器不进行缓存
		Cache-Control: no-cache
		Pragma: no-cache
		Connection: close/Keep-Alive           --表示服务器和浏览器的连接状态。close：关闭连接 keep-alive:保存连接	
		
* HttpServletResponse对象

		HttpServletResponse对象修改响应信息：
		响应行： response.setStatus()  设置状态码
		响应头： response.setHeader("name","value")  设置响应头
		实体内容：
				response.getWriter().writer();   发送字符实体内容
				response.getOutputStream().writer()  发送字节实体内容	
		
	

#### day10 serlvet

* 1 servlet概念及相关接口简介
* 2 servet 执行过程
* 3 servlet路径映射
* 4 缺省servlet          --应用
* 5 servlet生命周期(重点)   --理解（重点）
* 6 Servlet自动加载
* 7 Servlet线程安全
* 8 servletConfig对象
* 9 Servlet相关接口详解
* 10 ServletContext对象     --知识点

	1 如何开发一个Servlet
        
		1.1 步骤：
			1）编写java类，继承HttpServlet类
			2）重新doGet和doPost方法
			3）Servlet程序交给tomcat服务器运行！！
				3.1 servlet程序的class码拷贝到WEB-INF/classes目录
				3.2 在web.xml文件中进行配置
		问题：访问次URL：  http://localhost:8090/JavaLearn2/Servlet6
		前提： tomcat服务器启动时，首先加载webapps中的每个web应用的web.xml配置文件。
			http://: http协议
			localhost： 		到本地的hosts文件中查找是否存在该域名对应的IP地址 127.0.0.1
			8090：    		找到tomcat服务器
			/JavaLearn2     在tomcat的webapps目录下找 JavaLearn2的目录
			/Servlet6    	资源名称。
				1）在JavaLearn2的web.xml中查找是否有匹配的url-pattern的内容（/Servlet6）
				2）如果找到匹配的url-pattern,则使用当前servlet-name的名称到web.xml文件中查询是否相同名称的servlet配置
				3）如果找到，则取出对应的servlet配置信息中的servlet-class内容：
				字符串： day10_servlet.Demo1
				通过反射：
					a）构造FirstServlet的对象
					b）然后调用FirstServlet里面的方法
    
    
    
	2 Servlet的映射路径(/day21/Doc1.java)
    
		<servlet-mapping>
			<servlet-name>Servlet6</servlet-name>
			<url-pattern>/Servlet6</url-pattern>
		</servlet-mapping>
			
		url-pattern			浏览器输入
		<url-pattern>有几种写法：
			1.完全匹配	必须使用"/"开始
			2.可以使用*通配符
				1.目录匹配		必须"/"开始
				2.后缀匹配		以*.xxx结束，不能以"/"开始
				
		注意：
			1）url-pattern要么以 / 开头，要么以*开头。例如， Servlet6是非法路径。
			2）后缀匹配,以*.xxx结束，不能以"/"开始	例如 /l/*.do是非法路径
			3）当有输入的URL有多个servlet同时被匹配的情况下：
				3.1 精确匹配优先。（长的最像优先被匹配）
				3.2 以后缀名结尾的模糊匹配优先级最低！！！
    
	3.servlet缺省路径
    	
		servlet的缺省路径是在tomcat服务器内置的一个路径。该路径对应的是一个org.apache.catalina.servlets.DefaultServlet（缺省servlet）
		这个缺省的servlet的作用是用于解析web应用的静态资源文件
			
		问题：url输入http://localhost:8090/JavaLearn2/index.jsp的时候是如何读取文件的？？？
			1）到JavaLearn2应用下的web.xml中去查找是否有匹配的 url－pattern，如果找到就处理
			2）如果某页匹配的url－pattern，则交给tomcat内置的DefaultServlet去处理，
			3）DefaultServlet程序到javalearn2应用的根目录下去查找是否存在一个名称为index.jsp的静态文件。
			4）如果找到改文件，这读取改文件内容，返回给浏览器，如果找不到，返回404
		结论：先找动态资源，再找静态资源
		
	4.servlet的生命周期（重点）

	* 4.1 引入
			
			servlet的生命周期，servlet对象什么时候创建，什么时候调用什么方法，什么时候销毁
			servlet程序的生命周期由tomcat服务器控制的    
	* 4.2 servlet重要的四个生命周期方法(创建，初始化，调用service方法执行业务，destroy方法销毁)
			
			默认情况下：第一次访问servlet的时候调用构造方法创建servlet对象，		构造方法
				只调用一次，证明时servlet对象在tomcat服务器中时单例的
			创建完成后调用init方法初始化		init方法
			每次发送请求的时候调用service方法为请求服务				service方法
			当停止服务器或重新部署web应用的时候，销毁servlet对象的时候调用destroy方法		destroy方法

	5.servlet的自动加载
		
		默认情况下。第一次访问servlet的时候创建servlet对象，如果servlet的构造方法或init方法中执行啦比较多的逻辑代码，那么会导致
			用户第一次访问servlet的时候比较慢
		改变servlet创建对象的时间：提前到加载web应用的时候
		在servlet的配置中加上一个<load-on-startup>1</load-on-startup>即可
	
	7.有参的init方法和无参的init方法 

		有参init方法
			该方法时servlet的生命周期方法，一定会被tomcat调用
			如果要编写初始化代码，不需要覆盖有参的init方法（看源码)
		无参init方法
			该方法是servlet的编写初始化代码的地方，是sun公司设计处理专门给开发者进行覆盖，然后在里面编写serlvet的初始化逻辑代码的地方
	8.servlet在tomcat下是单实例的
    
		多线程时，有线程安全问题，如果多个对象同时访问啦servlet对象的公共部分，可能会有线程安全问题
		解决办法：锁
	servlet核心4大对象：

		HttpServletRequest		请求对象：获取请求信息
		HttpServletResponse		相应对象：设置相应对象
		ServletConfig			servlet配置对象
		ServletContext			servlet上下文对象
	9.ServletConfig对象
	
	* 9.1作用
			
			1.主要是用于加载servlet的初始化参数
			2.获得servlet名字
			3.获得servletContext对象
	* 9.2对象的创建和得到
			
			创建时机：在创建问servlet对象之后，在调用init方法之前创建
 			得到对象：直接从有参数的init方法中得到
	* 9.3 servlet的初始化参数配置
	
			配置在web.xml文件中,放到servlet标签下
	 		<init-param>
				<param-name>path</param-name>
				<param-value>E:/aaa/a.txt</param-value>
			</init-param>
			
	 		注意： servlet的参数只能由当前的这个sevlet获取！！！！
	 		配置spring配置文件地址也在这配置
	 		<context-param>
				<param-name>contextConfigLocation</param-name>
				<param-value>classpath:day74_smm/applicationContext.xml</param-value>
			</context-param>
	
	
	ServletConfig的API：
		
		java.lang.String getInitParameter(java.lang.String name)		根据参数名获取参数值
		java.util.Enumeration getInitParameterNames()    	获取所有参数
	    ServletContext getServletContext()		得到servlet上下文对象
		java.lang.String getServletName()		得到servlet的名称    
		
		
		
	重定向与请求转发
	
		请求转发：（用requestDispatcher）
			this.getServletContext().getRequestDispatcher("/Servlet11").forward(request,response);
		请求重定向；(用response)
			response.sendRedirect(目标url);
	
		请求转发和重定向的区别：
			1）转发：
				a：地址栏不会改变
				b：只能转发到当前web应用内部资源
				c：能将数据保存到HttpServeltRequest域对象中
			2）重定向
				a：地址栏会发生改变
				b：可以跳转到其他域名
				c：不能用域对象传递数据

	10.ServletContext对象
	
	* 10.1 servletContext对象，就是传说中的servlet上下文对象
			
			表示一个当前的web应用环境，
			一个servlet环境封装到一个serlvetConfig对象
			整个web应用的环境（web.xml）都封装到servletContext对象中
			一个web应用中只有一个servletContext对象，多个servletConfig对象（一个servletConfig对应一个servlet）
	
	* 10.2 对象的创建与得到
			
			创建时机：加载当前web应用时创建ServletContext对象
			得到对象：从servletConfig的getServletContext方法得到
			(确定了小的可以得到大的)
	
	* 10.3 ServletContext对象的核心API(作用)
			
			java.lang.String getContextPath()   --得到当前web应用的路径
	
			java.lang.String getInitParameter(java.lang.String name) --得到当前web应用的初始化参数
			java.util.Enumeration getInitParameterNames()  
	
			void setAttribute(java.lang.String name, java.lang.Object object) --和域对象有关的方法
			java.lang.Object getAttribute(java.lang.String name)  
			void removeAttribute(java.lang.String name)  
		
			RequestDispatcher getRequestDispatcher(java.lang.String path)   --转发（类似于重定向）
		
			java.lang.String getRealPath(java.lang.String path)    --得到web应用的资源
			java.io.InputStream getResourceAsStream(java.lang.String path) 

	四大域对象：
		
		PageContext 			page			同一个页面
		HttpSerlvetRequest 		request 		同一个请求
		HttpSession 			session 		同一个会话
		ServletContext 			servletcontext 	同一个web应用

		
