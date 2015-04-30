# 安装标签
<div id="wikicontent">
 <div class="vt" id="wikimaincol">
<p>两步： <ul><li> 配置好guzz环境，让guzz跑起来。 </li><li> 在需要的jsp页面上引入标签库：&lt;%@ taglib uri=&quot;<a href="http://www.guzz.org/tags" rel="nofollow">http://www.guzz.org/tags</a>&quot; prefix=&quot;g&quot; %&gt; </li></ul></p>标签tld的定义在guzz的jar包META-INF下。 
<h2><a name="提供的标签："></a>提供的标签：<a href="#提供的标签：" class="section_anchor"></a></h2><p><strong>标签种类：</strong> </p><p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>标签</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>用途</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>标签体内可否写其他代码</strong>  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:boundary  </td><td style="border: 1px solid #ccc; padding: 5px;"> 定义条件范围。在此标签内的所有标签，都将自动获取其设定的查询条件。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 可以  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:addLimit  </td><td style="border: 1px solid #ccc; padding: 5px;"> 对当前的g:boundary中增加一个查询条件。 </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:addInLimit  </td><td style="border: 1px solid #ccc; padding: 5px;"> 对当前的g:boundary中增加一个in操作查询条件。 </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:count  </td><td style="border: 1px solid #ccc; padding: 5px;"> 执行统计操作  </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:get  </td><td style="border: 1px solid #ccc; padding: 5px;"> 执行list操作，并读取list的第一个对象。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:list  </td><td style="border: 1px solid #ccc; padding: 5px;"> 读取一个列表。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以。  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:page  </td><td style="border: 1px solid #ccc; padding: 5px;"> 读取一页对象。返回的对象默认为org.guzz.dao.PageFlip 对象。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以。  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:out  </td><td style="border: 1px solid #ccc; padding: 5px;"> 输出标签，类似c:out，但增加了javascript过滤处理，xslt，js串输出，native2ascii等功能。<br> g:out默认对xml进行转义，并对javascript转义，如果需要2这都打开，需要将2个属性都设置为false。</td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> g:inc  </td><td style="border: 1px solid #ccc; padding: 5px;"> 按照主键对域对象的1个字段进行自增操作。g:inc需要配置 <a href="/p/guzz/wiki/AppendCoreService?wl=zh-Hans">计数器更新队列服务</a> 方可生效。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 不可以。  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> 其他  </td><td style="border: 1px solid #ccc; padding: 5px;"> 执行数据库写操作，不计划支持。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 请勿使用 </td></tr> </table></p><h2><a name="标签中属性介绍："></a>标签中属性介绍：<a href="#标签中属性介绍：" class="section_anchor"></a></h2>所有标签中，如果属性名称相同，一般含义也相同。所有标签中使用的对象属性均为java领域对象pojo的属性，不是数据库字段名称。 
<p><strong>主要的属性有：</strong> </p><p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>属性名称</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>作用</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>注意事项</strong>  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> limit  </td><td style="border: 1px solid #ccc; padding: 5px;"> 查询条件。 如：userName=${param.name}；status=1；checked=true。 <br>也可以为应用自己定义的条件，如&quot;checkedPost&quot;；如果为这类特殊条件，需要程序实现interpretor，本节下面的翻页查询有详细介绍。<br><br><strong>注意：</strong>1个limit只能是一个条件，不能进行条件组合。<br>如果需要多个条件进行and查询，使用g:boundary标签包含查询标签，并通过g:addLimit或g:addInLimit添加更多条件。</td><td style="border: 1px solid #ccc; padding: 5px;"> 1个limit只允许写1个条件。<br>不支持多个条件的and or运算。 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> var  </td><td style="border: 1px solid #ccc; padding: 5px;"> 将结果保存到jsp对象中的名称。类似c:set中var的定义。  </td><td style="border: 1px solid #ccc; padding: 5px;"> - </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> scope  </td><td style="border: 1px solid #ccc; padding: 5px;"> 结果保存的范围。类似c:set中scope的定义。  </td><td style="border: 1px solid #ccc; padding: 5px;"> page,request,session,application  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> business  </td><td style="border: 1px solid #ccc; padding: 5px;"> 域对象名称，在guzz.xml中定义的business/name，也可以是域对象类的完整类名。  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> tableCondition  </td><td style="border: 1px solid #ccc; padding: 5px;"> 分表条件。具体请参看shadow table 和custom table介绍。 </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> skipCount  </td><td style="border: 1px solid #ccc; padding: 5px;"> 跳过记录数。默认为0，不跳过。  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> pageNo  </td><td style="border: 1px solid #ccc; padding: 5px;"> 页号。从1开始。  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> pageSize  </td><td style="border: 1px solid #ccc; padding: 5px;"> 每页读取记录数。  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> orderBy  </td><td style="border: 1px solid #ccc; padding: 5px;"> 排序方式，多个排序用英文的逗号分隔，如：name asc, id desc, friendCount asc  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> test  </td><td style="border: 1px solid #ccc; padding: 5px;"> addLimit和addInLimit标签使用，类似于c:if中的test。<br><br>如果条件为true，添加条件；如果为false，忽略条件。默认为true。  </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> </table></p><p>其中limit查询条件支持的运算符包括： </p><p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>operator</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>function</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>memo</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> =  </td><td style="border: 1px solid #ccc; padding: 5px;"> EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 等于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> == </td><td style="border: 1px solid #ccc; padding: 5px;"> EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 等于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> =~= </td><td style="border: 1px solid #ccc; padding: 5px;"> EQUAL_IGNORE_CASE </td><td style="border: 1px solid #ccc; padding: 5px;"> 字符相同（不区分大小写） </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> &gt;  </td><td style="border: 1px solid #ccc; padding: 5px;"> BIGGER </td><td style="border: 1px solid #ccc; padding: 5px;"> 大于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> &lt;  </td><td style="border: 1px solid #ccc; padding: 5px;"> SMALLER  </td><td style="border: 1px solid #ccc; padding: 5px;"> 小于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> &gt;= </td><td style="border: 1px solid #ccc; padding: 5px;"> BIGGER_OR_EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 大于等于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> &lt;= </td><td style="border: 1px solid #ccc; padding: 5px;"> SMALLER_OR_EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 小于等于 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> != </td><td style="border: 1px solid #ccc; padding: 5px;"> NOT_EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 不相等 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> &lt;&gt; </td><td style="border: 1px solid #ccc; padding: 5px;"> NOT_EQUAL </td><td style="border: 1px solid #ccc; padding: 5px;"> 不相等 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>~~</tt> </td><td style="border: 1px solid #ccc; padding: 5px;"> LIKE_IGNORE_CASE </td><td style="border: 1px solid #ccc; padding: 5px;"> 字符相似（不区分大小写）。<br><br>需要自己添加模糊查询的模糊匹配，与数据库匹配规则相同。%用于表示任意多个字符，?代表1个字符。<br>如：limit=&quot;name<tt>~~</tt>%${param.name}%&quot; </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> ~= </td><td style="border: 1px solid #ccc; padding: 5px;"> LIKE_CASE_SENSTIVE </td><td style="border: 1px solid #ccc; padding: 5px;"> 字符相似（大小写按照数据库字段定义决定是否区分）。注意事项同上。 </td></tr> </table></p><h2><a name="标签的使用示例"></a>标签的使用示例<a href="#标签的使用示例" class="section_anchor"></a></h2>guzz的标签主要用来处理数据库操作，一般情况下和jsp core标签协同使用。 
<h3><a name="单条件："></a>单条件：<a href="#单条件：" class="section_anchor"></a></h3>如果查询只有1个条件，或者没有查询条件，直接使用get/list/page等即可。下面的例子演示通过cid参数传入国家编号，进行国家内城市受欢迎数据的统计： 
<pre class="prettyprint">&lt;g:get var=&quot;m_coutry&quot; business=&quot;userCoutry&quot; limit=&quot;id=${param.cid}&quot; /&gt;

&lt;c:if test=&quot;${empty param.order}&quot;&gt;
	&lt;g:list var=&quot;m_cities&quot; business=&quot;userCity&quot; limit=&quot;coutryId=${m_coutry.id}&quot; orderBy=&quot;id asc&quot; pageSize=&quot;200&quot; /&gt;
&lt;/c:if&gt;
&lt;c:if test=&quot;${not empty param.order}&quot;&gt;
	&lt;g:list var=&quot;m_cities&quot; business=&quot;userCity&quot; limit=&quot;coutryId=${m_coutry.id}&quot; orderBy=&quot;${param.order}&quot; pageSize=&quot;200&quot; /&gt;
&lt;/c:if&gt;

&lt;g:count var=&quot;m_cityAddedFavNum&quot; selectPhrase=&quot;sum(addedFavNum)&quot; business=&quot;userCity&quot; limit=&quot;coutryId=${m_coutry.id}&quot; /&gt;

&lt;g:count var=&quot;m_maxCityFavNum&quot; business=&quot;userCity&quot; selectPhrase=&quot;max(favNum)&quot; limit=&quot;coutryId=${m_coutry.id}&quot; /&gt;
&lt;g:count var=&quot;m_maxCityAddedFavNum&quot; business=&quot;userCity&quot; selectPhrase=&quot;max(addedFavNum)&quot; limit=&quot;coutryId=${m_coutry.id}&quot; /&gt;

&lt;g:count var=&quot;m_cityFavPeopleBase&quot; business=&quot;userCity&quot; selectPhrase=&quot;max(favPeople)&quot; limit=&quot;coutryId=${m_coutry.id}&quot; /&gt;
&lt;c:set var=&quot;m_cityFavNumBase&quot; value=&quot;${m_maxCityFavNum + m_maxCityAddedFavNum }&quot; /&gt;
</pre><h3><a name="组合条件："></a>组合条件：<a href="#组合条件：" class="section_anchor"></a></h3>如果查询条件多于1个，则需要增加boudary和limit标签，如： 
<pre class="prettyprint">&lt;g:boundary&gt;
	&lt;c:if test=&quot;${!consoleUser.systemAdmin}&quot;&gt;
		&lt;g:addInLimit name=&quot;authGroup&quot; value=&quot;${consoleUser.authGroups}&quot; /&gt;
	&lt;/c:if&gt;

	&lt;g:addLimit limit=&quot;channelStatus=checked&quot; /&gt;

	&lt;g:list var=&quot;m_channels&quot; business=&quot;channel&quot; orderBy=&quot;id desc&quot; pageSize=&quot;20&quot; /&gt;
&lt;/g:boundary&gt;</pre>列出用户有权限管理，并且通过审核的前20个频道；如果用户为系统管理员，则列出所有通过审核的前20个频道。 
组合条件之间按照 and 进行关联，不支持 or 操作。 
<h3><a name="翻页查询："></a>翻页查询：<a href="#翻页查询：" class="section_anchor"></a></h3>翻页查询按照条件同时执行&quot;select 字段名称&quot; 和 select count(<tt>*</tt>) 操作，并且按照pageNo和pageSize读取数据，并保存到var参数中。如： 
<pre class="prettyprint">&lt;g:boundary&gt;
	&lt;c:if test=&quot;${param.cid &gt; 0}&quot;&gt;
		&lt;g:addLimit limit=&quot;channelId=${param.cid}&quot; /&gt;
	&lt;/c:if&gt;
	&lt;g:addLimit limit=&quot;${consoleUser}&quot; /&gt;
	
	&lt;g:page var=&quot;m_votes&quot; business=&quot;blogVote&quot; orderBy=&quot;id desc&quot; pageNo=&quot;${param.pageNo}&quot; pageSize=&quot;20&quot; /&gt;
&lt;/g:boundary&gt;</pre>此处根据参数频道号cid翻页读取频道内的所有有权限的投票，如果没有传入cid，则读取所有。 
<pre class="prettyprint">&lt;g:addLimit limit=&quot;${consoleUser}&quot; /&gt;</pre>此处limit传入的查询条件为应用程序自定义的条件“当前登录用户”，这是一种高级用法，<a href="/p/guzz/wiki/BlogVoteInterpreter?wl=zh-Hans">阅读更多。</a> 
page标签返回的对象为org.guzz.dao.PageFlip对象，通过.elements()方法获取列表数据，其他方法获取分页信息。page标签在将PageFlip对象结果设置到指定var属性的同时，还会将数据设置到名为PAGE_FLIP的属性中。如果您的系统所有分页展示方式一样，可以通过共用的分页jsp页面来完成，不用每次都写一遍分页代码。举例： 
<pre class="prettyprint">&lt;%@ taglib uri=&quot;http://www.guzz.org/tags&quot; prefix=&quot;g&quot; %&gt; 
&lt;%@ taglib uri=&quot;http://java.sun.com/jsp/jstl/core&quot; prefix=&quot;c&quot; %&gt; 

&lt;g:page var=&quot;m_channels&quot; business=&quot;channel&quot; orderBy=&quot;id desc&quot; pageNo=&quot;${param.pageNo}&quot; pageSize=&quot;20&quot; /&gt;
....
&lt;c:forEach items=&quot;${m_channels.elements}&quot; var=&quot;m_channel&quot;&gt;
     		&lt;tr&gt;
     			&lt;td&gt;${m_channel.id}&lt;/td&gt;
     			&lt;td&gt;${m_channel.name}&lt;/td&gt;
                        .....
     		&lt;/tr&gt;
&lt;/c:forEach&gt;
....
&lt;table border=&quot;0&quot; width=&quot;96%&quot; align=&quot;center&quot; class=&quot;data&quot;&gt;
     		&lt;tr align=&quot;left&quot;&gt;
     			&lt;c:import url=&quot;/WEB-INF/jsp/include/console_flip.jsp&quot; /&gt;
     		&lt;/tr&gt;
&lt;/table&gt;
....</pre>在上面的列子中，我们通过m_channels参数进行数据展示，而分页代码直接引用“/WEB-INF/jsp/include/console_flip.jsp” 进行后台样式的分页。console_flip.jsp的定义如下： 
<pre class="prettyprint">&lt;%@ page contentType=&quot;text/html;charset=UTF-8&quot;%&gt;
&lt;%@ taglib uri=&quot;http://www.guzz.org/tags&quot; prefix=&quot;g&quot; %&gt; 
&lt;%@ taglib uri=&quot;http://java.sun.com/jsp/jstl/core&quot; prefix=&quot;c&quot; %&gt; 

&lt;!-- we need propery PAGE_FLIP --&gt;
		&lt;td class=&quot;page_bar&quot;&gt;
			第&lt;c:out value=&quot;${PAGE_FLIP.pageNo}&quot;/&gt;页&amp;nbsp;共&lt;c:out value=&quot;${PAGE_FLIP.pageCount}&quot;/&gt;页
			&amp;nbsp;(记录总数：&lt;c:out value=&quot;${PAGE_FLIP.totalCount}&quot;/&gt;)&amp;nbsp;	
			&lt;c:forEach begin=&quot;${PAGE_FLIP.pageStart}&quot; end=&quot;${PAGE_FLIP.pageEnd}&quot; step=&quot;1&quot; var=&quot;index&quot;&gt;
				&lt;c:if test=&quot;${index == PAGE_FLIP.pageNo}&quot;&gt; 
					&lt;span style=&quot;color:red;font-weight:bold;&quot;&gt;&lt;c:out value=&quot;${index }&quot; /&gt;&lt;/span&gt; 
				&lt;/c:if&gt;
				&lt;c:if test=&quot;${index != PAGE_FLIP.pageNo}&quot;&gt; 
					&lt;a href=&#x27;&lt;c:out value=&quot;${PAGE_FLIP.flipURL}&quot; /&gt;&amp;&lt;c:out value=&quot;${PAGE_FLIP.webPageNoParam}&quot; /&gt;=&lt;c:out value=&quot;${index}&quot;/&gt;&#x27;&gt;
                                        &lt;span style=&quot;text-decoration: none;color:gray;&quot;&gt;&lt;c:out value=&quot;${index}&quot; /&gt;&lt;/span&gt;&lt;/a&gt;  
				&lt;/c:if&gt;&amp;nbsp;
			&lt;/c:forEach&gt;
		&lt;/td&gt;</pre>PageFlip不仅包含从数据库获取的数据，还包含计算分页展示的算法，以及通过get方法传递的参数（会自动删除页面中传递pageNo的参数）。PageFlip的具体实现类，可以在进行<a href="/p/guzz/wiki/SearchExpression?wl=zh-Hans">SearchExpression</a>查询时指定，不过目前的标签不支持自定义。PageFlip默认的分页展示算法为类似google查询的分页算法。 
如果您也完成了此步骤，你的分页查询和分页展示将可以非常简单的进行编写和维护。 
<h3><a name="g:inc计数器标签："></a>g:inc计数器标签：<a href="#g:inc计数器标签：" class="section_anchor"></a></h3>计数器标签将根据主键进行的自增类更新操作（如典型的阅读次数）记录到临时表中，在通过后台算法，将临时表数据写回到主表中。一方面通过合并算法，减少更新SQL语句执行次数；另一方面，避免更新操作影响主业务响应速度。 
g:inc标签属性： 
<p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>属性名称</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>作用</strong>  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>注意事项</strong>  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> business  </td><td style="border: 1px solid #ccc; padding: 5px;"> 要更新的域对象名称，在guzz.xml中定义的business/name，也可以是域对象类的完整类名。  </td><td style="border: 1px solid #ccc; padding: 5px;"> - </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> updatePropName </td><td style="border: 1px solid #ccc; padding: 5px;"> 要更新的对象属性  </td><td style="border: 1px solid #ccc; padding: 5px;"> page,request,session,application  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> pkValue  </td><td style="border: 1px solid #ccc; padding: 5px;"> 要更新域对象的主键值。</td><td style="border: 1px solid #ccc; padding: 5px;"> 只支持按照主键进行更新。 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> count  </td><td style="border: 1px solid #ccc; padding: 5px;"> 要增加的计数值。  </td><td style="border: 1px solid #ccc; padding: 5px;"> 整数代表增加，负数表示减少 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> tableCondition  </td><td style="border: 1px solid #ccc; padding: 5px;"> 分表条件。具体请参看shadow table 和custom table介绍。 </td><td style="border: 1px solid #ccc; padding: 5px;">- </td></tr> </table></p>举例： 
<pre class="prettyprint">&lt;g:inc business=&quot;blogArticle&quot; pkValue=&quot;${article.id}&quot; updatePropName=&quot;readCount&quot; count=&quot;1&quot; /&gt;

&lt;g:inc business=&quot;comment&quot; pkValue=&quot;${comment.id}&quot; updatePropName=&quot;readCount&quot; count=&quot;1&quot; tableCondition=&quot;${article.channel}&quot; /&gt;</pre><h2><a name="Taglib_Documentation"></a>Taglib Documentation<a href="#Taglib_Documentation" class="section_anchor"></a></h2><a href="http://www.guzz.org/docs/tlddocs/index.html" rel="nofollow">http://www.guzz.org/docs/tlddocs/index.html</a> 

 </div>
 </div>
 </td><tr>
</table>
 </div>
