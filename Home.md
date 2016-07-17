##知识点目录梳理与复习
####day1	部分基础复习
####day3	js基础
####day4	js基础语法
####day5	js应用与练习
	javascript组成：
		EMCAScript(基本语法)
		BOM(Browser Object Model)	浏览器对象模型
		DOM(Document Object Model)文档对象模型
####day6	xml基础语法
####day7	xml解析相关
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
	
####day8	xml约束
	XML约束技术
		1.DTD约束：语法相对简单，功能也相对简单。学习成本也低。
		2.Schema约束：语法相对复杂，功能也相对强大。学习成本相对高！！！（名称空间）
* struts2配置文件struts.xml使用的是DTD约束
* spring配置文件中酒使用的是Schema约束
* mybatis映射文件使用的是DTD约束

####day8	web入门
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
		
####day9	http	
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
		
	