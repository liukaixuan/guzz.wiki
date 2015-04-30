<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="背景"></a>背景<a href="#背景" class="section_anchor"></a>
								</h2>
								本人在公司项目中使用了近两年的velocity，根据我自己的实际项目需要，在guzz附属工程中增加了很多velocity支持。

								<p>以前放在halo-cloud工程中，由于具备通用性，在 guzz 1.3.1
									版，将其中完全通用的部分挪到了guzz主项目中。</p>
								<h2>
									<a name="guzz对velocity的支持"></a>guzz对velocity的支持<a
										href="#guzz对velocity的支持" class="section_anchor"></a>
								</h2>

								默认的动态拼接SQL，基于velocity实现。详细信息 <a
									href="/p/guzz/wiki/TutorialTemplatedSQLService?wl=zh-Hans">TutorialTemplatedSQLService</a>


								支持MMVC架构，Velocity也提供了类似JSP taglib的支持。<a
									href="/p/guzz/wiki/TutorialTaglib?wl=zh-Hans">JSP Taglib介绍</a>

								对Velocity补充的其他自定义标签【Velocity中称做Directive】。

								使用方法为将需要的Directive配置到你项目的velocity engine中即可【使用Velocity
								userdirective参数配置】。
								<p>

									可参考的使用例子：<a
										href="http://code.google.com/p/halo-cloud/source/browse/JavaClient/src/main/java/misc/com/guzzservices/velocity/impl/VelocityEngineService.java"
										rel="nofollow">http://code.google.com/p/halo-cloud/source/browse/JavaClient/src/main/java/misc/com/guzzservices/velocity/impl/VelocityEngineService.java</a>

								</p>
								<h2>
									<a name="Guzz&#x27;s_Velocity_Directive"></a>Guzz&#x27;s
									Velocity Directive<a href="#Guzz&#x27;s_Velocity_Directive"
										class="section_anchor"></a>
								</h2>

								如果你用过 <a href="/p/guzz/wiki/TutorialTaglib?wl=zh-Hans">Guzz
									JSP Taglib</a> ，Velocity Directives 就是翻版。

								<p>
									可以直接理解为在Velocity模板中，也可以通过声明的方式读取数据库数据，或是对字符串进行xml转义，过滤javascript等。

								</p>
								<p>
									<strong>Guzz提供的Directive：</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>标签</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>用途</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>标签体内可否写其他代码</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											isEmpty</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											判断条件是否为空。 为空的条件是：如果 param 为null，算做空；如果 param 为String字符串，且
											param.trim().length() == 0，算作空；如果 param 为Collection集合，且
											集合为空，则算作空；如果 param 为数组，且数组长度为0，则算作空；其他情况，视作不为空。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											notEmpty</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											与isEmpty相反</td>
										<td style="border: 1px solid #ccc; padding: 5px;">可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											escapeXml</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											输出标签。对xml进行转义。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											escapeJS</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											输出标签。过滤html javascript代码</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											utf8encoding</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											输出标签。将参数按照utf-8编码后输出</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzBoundary</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											定义条件范围。在此标签内的所有标签，都将自动获取其设定的查询条件。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzAddLimit</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											对当前的g:boundary中增加一个查询条件。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzAddInLimit</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											对当前的g:boundary中增加一个in操作查询条件。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzCount</td>
										<td style="border: 1px solid #ccc; padding: 5px;">执行统计操作
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzGet</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											执行list操作，并读取list的第一个对象。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzList</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											读取一个列表。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzPage</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											读取一页对象。返回的对象默认为org.guzz.dao.PageFlip 对象。</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											guzzInc</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											按照主键对域对象的1个字段进行自增操作。g:inc需要配置 <a
											href="/p/guzz/wiki/AppendCoreService?wl=zh-Hans">计数器更新队列服务</a>
											方可生效。
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">不可以</td>
									</tr>
								</table>
								</p>

								其中guzzXXX的Directive，与JSP taglib对应的g:XXX标签用途，含义，属性完全一样。请直接阅读 <a
									href="/p/guzz/wiki/TutorialTaglib?wl=zh-Hans">Guzz JSP
									Taglib 帮助</a>

								<p>Directive的标签和taglib写法不一样，下面举例说明下实际的使用方法。</p>
								<p>
									<strong>示例指南：</strong> 写法大致是
								</p>
								<pre class="prettyprint">
#guzzBoundary()
	#guzzAddLimit(true, [&quot;status!=5&quot;])
	#guzzList({&quot;business&quot;:&quot;gift&quot;, &quot;var&quot;: &quot;m_gifts&quot;,  &quot;limit&quot; : &quot;toUserId=$user.userId&quot;,  &quot;pageNo&quot; : 1, &quot;pageSize&quot; : 6,  &quot;orderBy&quot; :  &quot;id desc&quot; })
#end
</pre>

								<p>将执行的sql语句为：</p>
								<pre class="prettyprint">Select * from tb_gift where status!=5 and toUserId=...order  by  id desc</pre>
								<p>这样就可以按照vm中的变量引用规则来遍历这个list了：</p>
								<pre class="prettyprint">#foreach($m_gift in $m_gifts)
##显示数据
........
.........
#end</pre>
								<p>如果查询条件只有一个，那么可以直接这样写：（省略guzzBoundary及guzzAddLimit标签）</p>
								<pre class="prettyprint">#guzzList({&quot;business&quot;:&quot;gift&quot;, &quot;var&quot;: &quot;m_gifts&quot;,  &quot;limit&quot; : &quot;toUserId=$user.userId&quot;,  &quot;pageNo&quot; : 1, &quot;pageSize&quot; : 6,  &quot;orderBy&quot; :  &quot;id desc&quot; })</pre>
								<p>这里要注意几个问题：</p>
								<p>(1) guzz标签中的business指的是针对的实体名称，也就是与数据库表映射的实体类名，并不是数据库表名。
								</p>
								<p>(2) 如果这里不需要指定要查询的条数，要全部显示，pageSize属性设置成一个非常大的值。</p>
								<p>(3)
									如果查询条件较多，可以继续增加guzzAddLimit标签以设置多个查询条件，但条件之间为“与”的关系，不支持“或”的关系。比如：
								</p>
								<pre class="prettyprint">
#guzzBoundary()
	#guzzAddLimit(true, [&quot;status=1&quot;])
	#guzzAddLimit(true,[&quot;public=1&quot;])
	#guzzAddLimit(true,[&quot;anonymous=1&quot;])
	#guzzList({&quot;business&quot;:&quot;gift&quot;, &quot;var&quot;: &quot;m_gifts&quot;,  &quot;limit&quot; : &quot;toUserId=$user.id&quot;,  &quot;pageNo&quot; : 1, &quot;pageSize&quot; : 6,  &quot;orderBy&quot; :  &quot;id desc&quot; })
#end
</pre>
								<p>(4) guzz标签中可以引用vm中的变量，比如上述例子中就使用了$user.userId这个变量</p>
								<p></p>
								<h2>
									<a name="详细介绍下这里所使用到的guzz标签"></a>详细介绍下这里所使用到的guzz标签<a
										href="#详细介绍下这里所使用到的guzz标签" class="section_anchor"></a>
								</h2>
								<p>
									<strong>#guzzList()</strong>
									根据limit字段中设置的条件查询结果，并返回一个list。“business”：“gift”指出该查询针对的实体是gift，&quot;var&quot;:&quot;m_gifts&quot;用来设置返回的list所在变量，&quot;limit&quot;:&quot;toUserId=$user.userId&quot;用来设置条件,pageNo为页号，pageSize为每页显示条数，&quot;orderBy&quot;:&quot;id
									desc&quot;为按id倒序排列。
								</p>
								<p>
									<strong>#guzzAddLimit()</strong>
									用来添加查询条件的，在这里我们设置要查询对象的status不等于5。
								</p>
								<p>
									<strong>#guzzBoundary()</strong> 用于划定条件添加范围。放在
									list/get/page等数据读取标签外部，以#end结束。
								</p>
								<p>
									在 <strong>#guzzBoundary</strong> 与#end之间加入 <strong>guzzAddLimit</strong>
									标签，表示将guzzAddLimit设置的条件附加到随后出现的guzzList等查询请求中。
								</p>
								<p>
									<strong>#guzzGet</strong> 用来查询数据库中的单条记录，写法如下：
								</p>
								<pre class="prettyprint">#guzzGet({&quot;business&quot;:&quot;giftInfo&quot;, &quot;var&quot;: &quot;m_gift_info&quot;,  &quot;limit&quot; : &quot;id=$infoId&quot;, &quot;orderBy&quot; :  &quot;id desc&quot; })</pre>
								<p>其中business指定要查询的实体对象为giftInfo。var表示查询后的结果用变量m_gift_info来存储引用，limit表示查询条件是id=$infoId,
									orderBy表示查询结果按id倒序后取第一个。</p>
								<p>
									<strong>更完整的例子：</strong>
								</p>
								<pre class="prettyprint">&lt;!--查出所有符合limit条件礼物记录的前六条记录--&gt;
#guzzBoundary()
	#guzzAddLimit(true, [&quot;status=1&quot;])
	#guzzAddLimit(true,[&quot;public=1&quot;])
	#guzzAddLimit(true,[&quot;anonymous=1&quot;])
	#guzzList({&quot;business&quot;:&quot;gift&quot;, &quot;var&quot;: &quot;m_gifts&quot;,  &quot;limit&quot; : &quot;toUserId=$user.id&quot;,  &quot;pageNo&quot; : 1, &quot;pageSize&quot; : 6,  &quot;orderBy&quot; :  &quot;id desc&quot; })
#end
            
    #if($m_gifts.size()&gt;0)  
		  &lt;div class=&quot;sns_liwu clearfix&quot;&gt;
		    &lt;ul&gt;
           &lt;!--对找到的m_gifts进行遍历显示--&gt;
             #foreach($m_gift in $m_gifts)
              &lt;li&gt;
              #set($infoId=$m_gift.giftInfoId)
             &lt;!--根据礼物信息ID查询礼物信息表，得到此礼物信息--&gt;
              #guzzGet({&quot;business&quot;:&quot;giftInfo&quot;, &quot;var&quot;: &quot;m_gift_info&quot;, &quot;limit&quot; : &quot;id=$infoId&quot;, &quot;orderBy&quot; :  &quot;id desc&quot; })
			  &lt;a href=&quot;&quot; &gt;&lt;img src=&quot;$m_gift_info.imageUrl&quot; border=&quot;0&quot; width=&quot;50&quot; height=&quot;50&quot; alt=&quot;$m_gift_info.name&quot; /&gt;&lt;/a&gt;&lt;br /&gt; 
              &lt;a href=&quot;&quot;&gt;$m_gift_info.name&lt;/a&gt;
               &lt;/li&gt;
              #end
			 &lt;/ul&gt;
		  &lt;/div&gt;
      #else
           	还没有收到礼物
      #end
</pre>
								<h2>
									<a name="更多示例"></a>更多示例<a href="#更多示例" class="section_anchor"></a>
								</h2>

								分页查询（查询到的结果为 PageFlip 对象）：
								<pre class="prettyprint">#guzzBoundary()
	#guzzAddLimit(true, [&quot;averageScore&gt;0&quot;])
	#guzzPage({&quot;business&quot;:&quot;filmInfo&quot;, &quot;var&quot;: &quot;films&quot;,  &quot;limit&quot; : &quot;status=1&quot;, &quot;pageNo&quot; : 0, &quot;pageSize&quot; : 10,  &quot;orderBy&quot; :  &quot;averageScore desc&quot; })&lt;!-- 好评电影 --&gt;
#end</pre>

								<p>utf8encoding:</p>
								<pre class="prettyprint">&lt;td&gt;&lt;a target=&quot;_blank&quot; href=&quot;$!{mdomain}/xxxxx.do?ut=1&amp;user=#utf8encoding(${user.nickname})&quot;&gt;检索&lt;/a&gt;&lt;/td&gt;</pre>
								<p></p>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>