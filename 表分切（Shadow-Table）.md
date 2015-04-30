<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="表分切介绍"></a>表分切介绍<a href="#表分切介绍"
										class="section_anchor"></a>
								</h2>
								表分切是指将一张大表分成若干张小表，将1个领域对象（如日志，留言，评论等）按照一定的规则，分别存储在多张小表中。在guzz中命名表分切技术为shadow。guzz
								shadow支持开发人员为每个领域对象配置一个表分切规则，guzz在对领域对象进行存储和读取时，自动根据规则计算出对应的数据库表，再进行持久化操作。
								guzz在进行表分切时，允许传入一个参数，开发人员可以根据自己传入的参数来灵活控制分切方式（表分切规则也是由开发人员自己实现的一个接口org.guzz.orm.ShadowTableView）。
								guzz提供的所有持久化操作方式全部支持表分切，也就是说，即使你像ibatis一样在xml中配置复杂的sql语句也一样可以完成自动分表操作。例如：
								<pre class="prettyprint">  select sql_no_cache * from @@comment left join .... force index(idx_special)....</pre>
								这个sql通过@@comment域对象名称来代替直接的表名称，如果comment对象配置有表分切规则（视为shadow表），在执行这个sql时，guzz将通过程序传入的表分切参数计算出实际应该读取的表（如TB_Comment_2），再进行select操作。
								<h2>
									<a name="表分切应用场景"></a>表分切应用场景<a href="#表分切应用场景"
										class="section_anchor"></a>
								</h2>
								<ul>
									<li>1.
										大数据表分隔。通过时间，操作用户，栏目分类等将1个大表分隔成多个相互无关联的小表，降低数据量，提高查询效率。</li>
								</ul>
								<ul>
									<li>2.
										日志归档。通过时间，将日志按月生成，降低备份和维护成本。日志归档可以配合guzz多数据源技术，将归档日志传到归档数据库中，保持在线库瘦身。
									</li>
								</ul>
								<ul>
									<li>3. 特殊客户处理。如将付费用户和免费用户数据分开，提高付费用户的服务质量。</li>
								</ul>
								<h2>
									<a name="举例说明：下面实现1个表分切的使用案例"></a>举例说明：下面实现1个表分切的使用案例<a
										href="#举例说明：下面实现1个表分切的使用案例" class="section_anchor"></a>
								</h2>
								假设我们有1套新闻系统需要开发评论组件，为了提高性能我们设计将评论存储在2张表中，所有用户编号为偶数的存储到TB_COMMENT1，为奇数的存储到TB_COMMENT2。（实际的项目中，可能按照频道来分表，道理都一样）。
								下面的例子和代码是guzz的TestCase，可以在源代码的test目录下找到。
								<h3>
									<a name="step_1:_设计领域对象"></a>step 1: 设计领域对象<a
										href="#step_1:_设计领域对象" class="section_anchor"></a>
								</h3>
								简单起见，我们的评论包含一个自增的id，用户编号userId，用户昵称userName，评论内容content，以及发表时间createdTime
								。定义如下：
								<pre class="prettyprint">package org.guzz.test;

public class Comment {
	
	private int id ;
	
	private int userId ;
	
	private String userName ;
	
	private String content ;
	
	private java.util.Date.Date createdTime ;
        //get and set methods</pre>
								同时定义用户对象User（略）。
								<h3>
									<a name="step_2:_配置与数据库表的映射"></a>step 2: 配置与数据库表的映射<a
										href="#step_2:_配置与数据库表的映射" class="section_anchor"></a>
								</h3>
								创建映射文件Comment.hbm.xml，定义如下：
								<pre class="prettyprint">&lt;?xml version=&quot;1.0&quot;?&gt;
&lt;!DOCTYPE guzz-mapping PUBLIC &quot;-//GUZZ//GUZZ MAPPING DTD//EN&quot; &quot;http://www.guzz.org/dtd/guzz-mapping.dtd&quot;&gt;
&lt;guzz-mapping&gt;
    &lt;class name=&quot;org.guzz.test.Comment&quot; table=&quot;TB_COMMENT&quot; shadow=&quot;org.guzz.test.CommentShadowView&quot;&gt;
        &lt;id name=&quot;id&quot; type=&quot;int&quot;&gt;
        	&lt;generator class=&quot;native&quot; /&gt;
        &lt;/id&gt;
        &lt;property name=&quot;userId&quot; type=&quot;int&quot; column=&quot;userId&quot; /&gt;
        &lt;property name=&quot;userName&quot; type=&quot;string&quot; column=&quot;userName&quot; /&gt;
        &lt;property name=&quot;content&quot; type=&quot;string&quot; column=&quot;DESCRIPTION&quot; /&gt;
        &lt;property name=&quot;createdTime&quot; type=&quot;datetime&quot; column=&quot;createdTime&quot; /&gt;
    &lt;/class&gt;
&lt;/guzz-mapping&gt;</pre>
								这个文件与hibernate映射类似，但多出了shadow=&quot;org.guzz.test.CommentShadowView&quot;属性。
								shadow属性表示当前域对象org.guzz.test.Comment对应着一个shadow表，表名称应该按照程序运行条件来动态判断。
								其中，org.guzz.test.CommentShadowView为表名判断规则，是项目自己实现的类，实现代码如下：
								<pre class="prettyprint">package org.guzz.test;

import org.guzz.exception.GuzzException;
import org.guzz.orm.AbstractShadowTableView;

public class CommentShadowView extends AbstractShadowTableView {

	public String toTableName(Object tableCondition) {
		if(tableCondition == null){ //强制要求必须设置表分切条件，避免编程时疏忽。
			throw new GuzzException(&quot;null table conditon is not allowed.&quot;) ;
		}
		
		User u = (User) tableCondition ;
		
		//如果用户ID为偶数，记入TB_COMMENT1, 否则写入TB_COMMENT2
		int i = u.getId() % 2 + 1 ;
		
		return super.getConfiguredTableName() + i;
	}

}</pre>
								CommentShadowView 继承自 AbstractShadowTableView，并实现了方法public
								String toTableName(Object
								tableCondition)。此方法返回当前应该映射的表名称，如在本例中，应该返回TB_COMMENT1或者TB_COMMENT2的一个。tableCondition为应用传递的表分切参数(后面会介绍如何传），在本例中传入的是一个User对象。
								super.getConfiguredTableName()返回的是在Comment.hbm.xml中配置的table属性值。本例中为TB_COMMENT。
								到这里，表分切的映射就已经配置完毕了。下面我们开始使用它。
								<h3>
									<a name="step_3:_将Comment对象加入guzz系统中"></a>step 3:
									将Comment对象加入guzz系统中<a href="#step_3:_将Comment对象加入guzz系统中"
										class="section_anchor"></a>
								</h3>
								在guzz.xml中添加一个领域对象配置：
								<pre class="prettyprint">&lt;business name=&quot;comment&quot; dbgroup=&quot;default&quot; file=&quot;classpath:org/guzz/test/Comment.hbm.xml&quot; /&gt;</pre>
								我们定义评论对象的名称为comment，以后在sql语句中可以通过@@comment来代替直接书写comment的表名称。
								<h3>
									<a name="step_4:_保存一个Comment对象"></a>step 4: 保存一个Comment对象<a
										href="#step_4:_保存一个Comment对象" class="section_anchor"></a>
								</h3>
								调用方法与普通对象一样，首先获取事务管理器，打开一个写事务，保存领域对象。
								<pre class="prettyprint">		        TransactionManager tm = guzzContext.getTransactionManager() ;
		        WriteTranSession session = tm.openRWTran(true) ;

                        Comment c = new Comment() ;			
			c.setContent(&quot;my content&quot;) ;
			Date now = new Date() ;
			c.setCreatedTime(now) ;
			c.setUserName(&quot;lucy&quot;) ;
			c.setUserId(i) ;
			
			Guzz.setTableCondition(new User(1)) ;
			
			session.insert(c) ;
</pre>
								我们看到代码中多了一行：Guzz.setTableConditon(new User(1))
								;，这个正是shadow参数的传递方式。guzz通过Guzz.setTableConditon(Object
								o)设置表分切的参数，这个参数会在执行持久化操作时传给分表规则（如上面定义的CommentShadowView#toTableName(Object
								tableCondition)）来获取真正的表名。
								<h3>
									<a name="step_5:_读取comment对象"></a>step 5: 读取comment对象<a
										href="#step_5:_读取comment对象" class="section_anchor"></a>
								</h3>
								在guzz中，数据提取主要有4种方式。我们假设通过昵称userName来查询评论。
								<p>
									<strong>第一：</strong>查询表达式。
								</p>
								<pre class="prettyprint">                TransactionManager tm = guzzContext.getTransactionManager() ;
		ReadonlyTranSession session = tm.openDelayReadTran() ;
		
		Guzz.setTableCondition(new User(1)) ; //设置分表条件
		
		SearchExpression se = SearchExpression.forClass(Comment.class) ;
		se.and(Terms.eq(&quot;userName&quot;, &quot;lily&quot;)) ; //添加查询条件
                
                //通过Guzz.setTableCondition设置的分表参数分表查询
                List comments = session.list(se) ;

                //设置本次查询的tableCondition，设置的条件优先级高于Guzz.setTableCondition。
                //设置的条件不能为null，否则继续使用Guzz.setTableCondition的条件（目前这种策略还在考虑其合理性）。
                se.setTableCondition(new User(2)) ; 
                comments = session.list(se) ; //此时查询的分表参数将为new User(2)</pre>
								<p>
									<strong>第二：</strong>程序拼装的sql。
								</p>
								<pre class="prettyprint">                TransactionManager tm = gf.getTransactionManager() ;
		ReadonlyTranSession session = tm.openDelayReadTran() ;
		
		String sql = &quot;select * from @@comment where userName = :param_userName&quot; ;
		CompiledSQL cs = tm.getCompiledSQLBuilder().buildCompiledSQL(Comment.class, sql) ;
		cs.addParamPropMapping(&quot;param_userName&quot;, &quot;userName&quot;) ; //设置参数param_userName（:param_userName）绑定到userName属性。用于增强参数类型检查。
		
		User u2 = new User() ;
		u2.setId(2) ;
		
		Guzz.setTableCondition(new User(1)) ;
		assertEquals(session.list(cs.bind(&quot;userName&quot;, &quot;lily&quot;), 1, 1000).size(), 500) ;
		assertEquals(session.list(cs.bind(&quot;userName&quot;, &quot;lucy&quot;), 1, 1000).size(), 0) ;

		//BindedCompiledSQL.setTableCondition条件优先级高于Guzz.setTableCondition。但同样不能为null，否则继续按照Guzz.setTableCondition的条件执行。
		assertEquals(session.list(cs.bind(&quot;userName&quot;, &quot;lily&quot;).setTableCondition(u2), 1, 1000).size(), 0) ;
		assertEquals(session.list(cs.bind(&quot;userName&quot;, &quot;lucy&quot;).setTableCondition(u2), 1, 1000).size(), 500) ;</pre>
								<p>
									<strong>第三：</strong>在guzz.xml中配置的sql（类似ibatis）。
								</p>
								首先我们需要在guzz.xml中配置sql语句以及属性和字段的映射关系，配置如下：
								<pre class="prettyprint">            &lt;sqlMap dbgroup=&quot;default&quot;&gt;
		....		
		&lt;select id=&quot;listCommentsByName&quot; orm=&quot;commentMap&quot;&gt;
			select * from @@commentMap where @userName = :userName
		&lt;/select&gt;
		
		&lt;orm id=&quot;commentMap&quot; class=&quot;org.guzz.test.Comment&quot; table=&quot;TB_COMMENT&quot; shadow=&quot;org.guzz.test.CommentShadowView&quot;&gt;
		    &lt;result property=&quot;id&quot; column=&quot;id&quot; type=&quot;int&quot;/&gt;
		    &lt;result property=&quot;userId&quot; column=&quot;userId&quot; type=&quot;int&quot;/&gt;
		    &lt;result property=&quot;userName&quot; column=&quot;userName&quot; type=&quot;string&quot; /&gt;
		    &lt;result property=&quot;createdTime&quot; column=&quot;createdTime&quot; type=&quot;datetime&quot; /&gt;
		&lt;/orm&gt;
	&lt;/sqlMap&gt;</pre>
								配置了1个sql语句，id为listCommentsByName，映射orm名称为commentMap。在sql语句中使用了@@替代表名,@替代属性名。注意：如果使用shadow表，必须使用@@替换真实的表名，否则guzz无法知道动态获取的真实表名应该拼接到sql语句的什么位置。
								在这个例子里面我们可以看到，@@后面也可以接orm的名称，但要求orm必须配置table属性。此时，如果没有shadow属性，@@commentMap将被替换为TB_COMMENT；如果有shadow属性，将会按照org.guzz.test.CommentShadowView运行时获取的表名进行替换。
								sql语句的orm也可以指定为领域对象名称，如：
								<tt>&lt;select id=&quot;listCommentsByName&quot;
									orm=&quot;comment&quot;&gt;</tt>
								，此时将按照comment领域对象的映射关系（Comment.hbm.xml）进行orm操作（hibernate的映射方式），不用在重复配置映射。
								言归正传，下面开始使用配置的sql执行查询：
								<pre class="prettyprint">                TransactionManager tm = gf.getTransactionManager() ;
		ReadonlyTranSession session = tm.openDelayReadTran() ;

		Guzz.setTableCondition(new User(1)) ;
		
		HashMap&lt;String, String&gt; params = new HashMap&lt;String, String&gt;() ;
		params.put(&quot;userName&quot;, &quot;lily&quot;) ;
		
		List&lt;Comment&gt; comments = session.list(&quot;listCommentsByName&quot;, params, 1, 10000) ;</pre>
								由于按照id查询方法不支持传入tableCondition参数，所有分表参数只能通过Guzz.setTableCondition设置。
								<p>
									<strong>第四：</strong>在jsp页面上通过guzz taglib读取。
								</p>
								taglib的list, get, page,
								inc以及boundary标签都支持传入tableCondition属性。只要传入此属性，就将按照此属性的值分表。如果没有传入，或者传入的为null，按照Guzz.setTableCondition设置的值分表。如果boundary设置了tableCondition，所有boundary之内的标签自动继承，也可以覆盖。
								例如读取名称为lily的前20条评论，按照当前用户分表：
								<pre class="prettyprint">&lt;g:list var=&quot;m_comments&quot; business=&quot;comment&quot; limit=&quot;userName=lily&quot; orderBy=&quot;id desc&quot; pageSize=&quot;20&quot; tableCondition=&quot;${currentUser}&quot; /&gt;</pre>
								<h2>
									<a name="多表查询"></a>多表查询<a href="#多表查询" class="section_anchor"></a>
								</h2>
								<p>请阅读下一章。</p>
								<h2>
									<a name="接口方法调用顺序"></a>接口方法调用顺序<a href="#接口方法调用顺序"
										class="section_anchor"></a>
								</h2>
								<ul>
									<li>1. 解析配置文件，生成类实例</li>
								</ul>
								<ul>
									<li>2. 调用setConfiguredTableName(String tableName)</li>
								</ul>
								<ul>
									<li>3.
										如果类实现了GuzzContextAware接口，调用setGuzzContext(GuzzContex
										guzzContext)</li>
								</ul>
								<ul>
									<li>4. 调用startup()</li>
								</ul>
								<ul>
									<li>5.
										如果类实现了ExtendedBeanFactoryAware，调用setExtendedBeanFactory(ExtendedBeanFactory
										factory)</li>
								</ul>
								<ul>
									<li>6. 对外服务……</li>
								</ul>
								<ul>
									<li>7. guzz关闭时调用shutdown()</li>
								</ul>
							</div>
						</div>
					</td>
				<tr>
			</table>
		</div>