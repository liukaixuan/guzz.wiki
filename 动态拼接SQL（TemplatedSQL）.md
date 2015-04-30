<div id="wikiheader">

							<span style="font-size: 120%; font-weight: bold">TutorialTemplatedSQLService</span>
							&nbsp;
							<div>



								<br /> <b>zh-Hans</b>, <a
									href="/p/guzz/wiki/TutorialTemplatedSQLService?wl=en"
									title="en">en</a>




								<div id="wikiauthor" style="float: right">
									Updated <span title="Tue Jul 17 18:56:07 2012"> Jul 17,
										2012</span> by <a class="userlink" href="/u/109194749880649875809/">liukaix...@gmail.com</a>

								</div>
							</div>
						</div>

						<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="什么是TemplatedSQL?"></a>什么是TemplatedSQL?<a
										href="#什么是TemplatedSQL?" class="section_anchor"></a>
								</h2>
								TemplatedSQL用于动态的拼接SQL语句，我们称做“模板SQL”。
								<p>
									你可以写一个包含逻辑条件的sql语句，在调用时传入参数。guzz根据传入的参数，把配置的sql语句合成匹配参数条件的语句，然后执行。
									类似Ibatis在配置sql时，可以写各种逻辑条件，TemplatedSQL的功能更加强大，不仅允许在配置时写模板SQL，也可以在程序中直接通过模板SQL进行调用。
									同时，下一节介绍的 <a
										href="/p/guzz/wiki/TutorialDynamicSQLService?wl=zh-Hans">TutorialDynamicSQLService</a>
									也支持sql语句写成 模板SQL。
								</p>
								<h2>
									<a name="配置模板SQL"></a>配置模板SQL<a href="#配置模板SQL"
										class="section_anchor"></a>
								</h2>
								在工程中放入velocity最新的jar包，我们测试使用的是velocity 1.7的引擎。
								模板SQL基于guzz服务来实现。目前guzz自带了基于Velocity模板引擎的条件解析。在guzz.xml中添加下面一行既可开启模板SQL：
								<p></p>
								<pre class="prettyprint">
&lt;service name=&quot;guzzTemplatedSQL&quot; class=&quot;org.guzz.service.core.impl.VelocityTemplatedSQLService&quot; /&gt;
</pre>
								<p>注意服务的名称为 guzzTemplatedSQL ，不可以更改。</p>
								在添加以上服务后，对于需要模板化解析的sql语句，在
								sql语句配置时，增加一个属性：templated=&quot;true&quot;
								，这样就可以使用velocity的模板语言来编写sql语句了。 举例：
								<pre class="prettyprint">	&lt;select id=&quot;listCommentsByName&quot; orm=&quot;commentMap&quot; templated=&quot;true&quot;&gt;
			select * from @@commentMap
			
			#notEmpty($userName)
			 	where @userName = :userName
			#end
			
			&lt;paramsMapping&gt;
				&lt;map paramName=&quot;userName&quot; propName=&quot;userName&quot; /&gt;
			&lt;/paramsMapping&gt;
		&lt;/select&gt;
</pre>
								<p>在举例来说，这次我们把参数直接拼接到语句中【这种方式请特别注意sql注入的问题】。</p>
								<pre class="prettyprint">
	&lt;sqlMap dbgroup=&quot;cargoDB&quot;&gt;
		&lt;select id=&quot;selectCrossSize&quot; orm=&quot;cargo&quot; result-class=&quot;org.guzz.orm.rdms.MyCrossStitch&quot; templated=&quot;true&quot;&gt;
			select name, price, gridNum, size, brand from @@cargo where id &gt; ${id}
		&lt;/select&gt;
	&lt;/sqlMap&gt;
</pre>
								<p>再给个例子：</p>
								<pre class="prettyprint">
	&lt;sqlMap dbgroup=&quot;default&quot;&gt;
		&lt;select id=&quot;selectTimedDeletedPosts&quot; orm=&quot;deletedPost&quot; templated=&quot;true&quot;&gt;&lt;![CDATA[
			select * from @@deletedPost where checkedTime&lt;&gt;&#x27;&#x27; and timediff(deletedTime,checkedTime) &gt; :time 
				 and timediff(deletedTime,now()) &lt; :sTime
			
			#notEmpty($title)
				and title like :title
			#end
			
			#notEmpty($userNick)
				and userNick = :userNick
			#end
			
			order by id desc
			]]&gt; 
			&lt;paramsMapping&gt;
				&lt;map paramName=&quot;time&quot; type=&quot;string&quot; /&gt;
				&lt;map paramName=&quot;sTime&quot; type=&quot;string&quot; /&gt;
				&lt;map paramName=&quot;title&quot; propName=&quot;title&quot; /&gt;
				&lt;map paramName=&quot;userNick&quot; propName=&quot;userNick&quot; /&gt;
			&lt;/paramsMapping&gt;
		&lt;/select&gt;
		
		&lt;select id=&quot;countTimedDeletedPosts&quot; orm=&quot;deletedPost&quot; templated=&quot;true&quot;&gt;&lt;![CDATA[
			select count(*) from @@deletedPost where checkedTime&lt;&gt;&#x27;&#x27; and timediff(deletedTime,checkedTime) &gt; :time
				 and timediff(deletedTime,now()) &lt; :sTime
			 
			#notEmpty($title)
				and title like :title
			#end
			
			#notEmpty($userNick)
				and userNick = :userNick
			#end
			]]&gt;
			&lt;paramsMapping&gt;
				&lt;map paramName=&quot;time&quot; type=&quot;string&quot; /&gt;
				&lt;map paramName=&quot;sTime&quot; type=&quot;string&quot; /&gt;
				&lt;map paramName=&quot;title&quot; propName=&quot;title&quot; /&gt;
				&lt;map paramName=&quot;userNick&quot; propName=&quot;userNick&quot; /&gt;
			&lt;/paramsMapping&gt;
		&lt;/select&gt;
	&lt;/sqlMap&gt;
</pre>
								<h2>
									<a name="模板SQL的编写语言"></a>模板SQL的编写语言<a href="#模板SQL的编写语言"
										class="section_anchor"></a>
								</h2>
								完全基于Velocity模板实现，支持velocity的所有标签。具体可以参看：<a
									href="http://velocity.apache.org/engine/releases/velocity-1.7/vtl-reference-guide.html"
									rel="nofollow">http://velocity.apache.org/engine/releases/velocity-1.7/vtl-reference-guide.html</a>
								或者直接google velocity教程。
								Velocity在处理“空”时，标签比较弱，再加上参数可能来自网友输入，用起来非常不方便，因此guzz内置了两个判断空的标签，对velocity模板进行扩展。分别是：
								<pre class="prettyprint">			#notEmpty($param)
				something to go
			#end
			
			#isEmpty($param)
				something to go
			#end
</pre>
								<p>当param不为空时，#notEmpty内语句被执行；当param为空时 #isEmpty内语句被执行。
									空的条件如下：
								<ol>
									<li>如果 param 为null，算做空；</li>
								</ol>
								2. 如果 param 为String字符串，且 param.trim().length() == 0，算作空； 3. 如果
								param 为Collection集合，且 集合为空，则算作空； 4. 如果 param 为数组，且数组长度为0，则算作空；
								5. 其他情况，视作不为空。
								</p>
								<p>
									<strong>更多Velocity：</strong>
									guzz对velocity提供了完整的支持，不仅解析sql语句，如果项目中有其他内容模板需要解析，也可以使用guzz内置的自定义标签。<a
										href="/p/guzz/wiki/AppendVelocity?wl=zh-Hans">查看更多guzz对Velocity的支持特性</a>
								</p>
								<h2>
									<a name="在程序中直接构建模板SQL"></a>在程序中直接构建模板SQL<a
										href="#在程序中直接构建模板SQL" class="section_anchor"></a>
								</h2>
								与普通sql构造一样，先构造成CompiledSQL，然后用 CompiledSQL 绑定参数执行即可。
								区别在于，构造模板SQL的CompiledSQL时，调用
								CompiledSQLBuilder.buildTemplatedCompiledSQL
								系列方式。传入的sql语句，为模板化的sql语句【如包含velocity条件的sql】。
								<h2>
									<a name="模板SQL的性能"></a>模板SQL的性能<a href="#模板SQL的性能"
										class="section_anchor"></a>
								</h2>
								模板SQL由于每次都需要解析模板，因此性能低于普通SQL。如果sql不是条件化的，请不要添加
								templated=&quot;true&quot; 属性。
								在默认的Velocity实现中，sql语句会全部加载到内存中，消耗主要是CPU运算。
								<p>在guzz.xml中配置的sql语句，在velocity解析时，会使用解析好的结构化模板，加快速度。</p>
								程序中构建的模板SQL，模板每次都是重新解析。
								<p></p>
								<h2>
									<a name="自定义模板SQL的条件语言"></a>自定义模板SQL的条件语言<a
										href="#自定义模板SQL的条件语言" class="section_anchor"></a>
								</h2>
								<p>
									如果是在velocity模板的基础上，增加新的条件语句，请实现velocity的自定义directive，然后通过服务配置的方式配置即可。【请查看org.guzz.service.core.impl.VelocityTemplatedSQLService的源代码，里面为配置提供了支持，暂时不在文档中开放。】
									如果要抛开velocity，请实现一个继承 org.guzz.service.core.TemplatedSQLService
									接口的guzz服务，在上面的配置中，将class换成你的实现即可，如：</p>
								<pre class="prettyprint">
&lt;service name=&quot;guzzTemplatedSQL&quot; class=&quot;xxx.xxx.xxx.YourTemplatedSQLServiceImplementation&quot; /&gt;
</pre>
								<p></p>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>