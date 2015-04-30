<div id="wikicontent">
<div class="vt" id="wikimaincol">
								<h2>
									<a name="概念介绍"></a>概念介绍<a href="#概念介绍" class="section_anchor"></a>
								</h2>
								动态SQL（Dynamic
								SQL）不是指应用程序动态的拼接SQL语句，动态SQL是指应用程序可以动态的获取配置好的SQL语句。在获取的过程中，SQL语句如何管理，由应用系统自身决定。
								换句话说，在ibatis中，sql语句配置到ibatis.xml文件中，在guzz中，配置到guzz.xml中。但当配置完成后，在系统运行期间这些sql都是不能修改的，如果需要添加1个sql或者修改优化1个sql语句，必须重启应用才能生效。而动态SQL允许应用系统动态的管理（添加/修改/优化/删除）sql语句以及查询结果到对象的映射关系（ORM），对于SQL的变更不再需要重启应用系统，以简化维护。
								<h2>
									<a name="应用场景"></a>应用场景<a href="#应用场景" class="section_anchor"></a>
								</h2>
								动态SQL主要有两种应用场景：SQL优化和动态数据源。
								<p>
									<strong>SQL优化：</strong>
									当发现某些SQL存在性能隐患时，用新优化的SQL在线替换旧的SQL语句。动态SQL可以配置策略，允许动态配置的SQL覆盖guzz.xml中同名的定义；这样开发时依然按照传统模式，需要修改SQL时，配置1条动态SQL在线覆盖guzz.xml中的定义，无需重启系统完成升级。
								</p>
								<p>
									<strong>提供动态数据源：</strong>
									这是一种比较新的设计模式，适合页面经常变动或者对外提供各式各样经常变化数据的系统。主要设计与使用模式：当系统添加新功能时，动态配置1条新的sql语句和映射（如上传1个新的sql文件），通过一个统一的jsp/servlet按照页面传入的id，参数，分页信息等读取sql（如约定id就是文件名，根据id换成文件名读取）完成查询并将结果转为json/xml返给调用者处理（如AJAX前端页面）。这样一个新功能的上线，只需要传1个sql定义文件，然后开发ajax前端展示数据即可，无需后台的开发和部署。在这个过程中，动态SQL根据id读取sql文件并进行解析，然后按照页面传入的参数进行命名查询，返回结果。
								</p>
								<p>有时候两种场景也可能混合使用，场景一为场景二的子集。下面以第二种场景为例说明动态SQL如何使用。</p>
								<h2>
									<a name="配置动态SQL"></a>配置动态SQL<a href="#配置动态SQL"
										class="section_anchor"></a>
								</h2>
								动态SQL在guzz中按照服务的方式进行配置，服务名称<strong>必须</strong>为guzzDynamicSQL，服务实现者必须实现org.guzz.service.core.DynamicSQLService接口。
								<p>
									guzz默认提供了一个基于文件系统的实现，实现类为：org.guzz.service.core.impl.FileDynamicSQLServiceImpl。此实现设定每个xml文件包含1个sql及其映射，文件名除去.xml后为sql的id（guzz通过id进行查询）。
								</p>
								下面以此为例，进行配置。首先在guzz.xml中声明服务：
								<pre class="prettyprint"> &lt;service name=&quot;guzzDynamicSQL&quot; configName=&quot;guzzDynamicSQL&quot; class=&quot;org.guzz.service.core.impl.FileDynamicSQLServiceImpl&quot; /&gt;</pre>
								再在properties文件中配置服务参数：
								<pre class="prettyprint"> [guzzDynamicSQL]
 #where to find the sql .xml files
 folder=/nas/conf/sqls/

 #file encoding
 encoding=UTF-8

 #When both this service and the guzz.xml have defined a sql for a same id, which one takes a priority? 
 #true: use sql from this service. false: use sql in the guzz.xml.
 overrideSqlInGuzzXML=false

 #cache the parsed sql in memory util the file changed?
 useCache=true</pre>
								<p>其中folder参数最为关键，指定sql文件的存储目录。文件格式后面会详细介绍。</p>
								<h2>
									<a name="使用动态SQL"></a>使用动态SQL<a href="#使用动态SQL"
										class="section_anchor"></a>
								</h2>
								动态SQL配置完成后，在使用时是透明的。下面按照场景2，设计1个SpringMVC
								Action，按照参数查询动态sql，并返回结果。
								<p>
									<strong>定义Action：</strong>
								</p>
								<pre class="prettyprint">public class AnyDataAction implements Controller {
	private GuzzContext guzzContext;

	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		String id = request.getParameter(&quot;id&quot;) ;
		int startPos = RequestUtil.getParameterAsInt(request, &quot;startPos&quot;, 1);
		int maxSize = RequestUtil.getParameterAsInt(request, &quot;maxSize&quot;, 20);
		
		Map&lt;String, String&gt; params = RequestUtil.getAllParamsAsMap(request) ;

		List&lt;Map&gt; data = null ;
		
		ReadonlyTranSession session = guzzContext.getTransactionManager().openDelayReadTran() ;
		try{
			data = session.list(id, params, startPos, maxSize) ;
		}finally{
			session.close() ;
		}
		
		//output the data as json
		String json = new Gson().toJson(data);
		
		PrintWriter out = response.getWriter();
		out.println(json);
		
		return null ;
	}

	public GuzzContext getGuzzContext() {
		return guzzContext;
	}

	public void setGuzzContext(GuzzContext guzzContext) {
		this.guzzContext = guzzContext;
	}
}</pre>
								<p>这个action通过参数id执行要查询的SQL，根据startPos和maxSize进行物理翻页，并将页面传入的所有参数，按照命名参数的方式传给ReadonlyTranSession实现参数绑定查询。
								</p>
								<p>
									（略去springMVC的配置，）假设我们配置好的Action地址为：<a
										href="http://company/anyData.do" rel="nofollow">http://company/anyData.do</a>
									，并已经上线开始使用。
								</p>
								<p>
									<strong>定义SQL：</strong>
								</p>
								<p>现在配置一个新的sql，取名为&quot;some-uuid-no-dup-id&quot;。我们创建一个文件some-uuid-no-dup-id.xml，并存放到/nas/conf/sqls/中。文件内容如下：
								</p>
								<pre class="prettyprint">&lt;sqlMap dbgroup=&quot;bookDB&quot;&gt;
	&lt;select orm=&quot;book&quot; result-class=&quot;java.util.HashMap&quot;&gt;
	select @bookName, m_price as price from tb_book join xxxx on xxx...... 
	....very
   so long...
		very long where @bookISBN = :isbn and book_author = :author order by ...... long long sql.

		&lt;paramsMapping&gt;
			&lt;map paramName=&quot;isbn&quot; propName=&quot;bookISBN&quot; /&gt;
			&lt;map paramName=&quot;author&quot; propName=&quot;author&quot; /&gt;
		&lt;/paramsMapping&gt;
	&lt;/select&gt;
&lt;/sqlMap&gt;</pre>
								<p>在这个xml文件中，dbgroup属性指定sql在guzz.xml中定义的哪个数据库组中执行。orm=&quot;book&quot;表示结果按照领域对象book映射（book的hbm.xml或者annotation定义的映射关系）。result-class表示将每条记录集映射为java.util.HashMap，而不是域对象book默认会映射的Book类。paramsMapping定义参数与对象属性的对应关系，用于guzz确定参数类型，将浏览器传入的字符串参数转换成需要的格式（如数字，日期，枚举等）。
								</p>
								<p>
									xml文件的格式类似于guzz.xml。<a
										href="/p/guzz/wiki/MoreFileDynamicSQLServiceFileFmt?wl=zh-Hans">阅读更多格式介绍</a>。
								</p>
								<p>同时在sql语句中我们看到有两个参数isbn和author，需要传入。</p>
								<p>
									<strong>执行SQL：</strong>
								</p>
								执行很简单，我们只需要访问<a
									href="http://company/anyData.do?id=some-uuid-no-dup-id&amp;pageNo=1&amp;pageSize=50&amp;isbn=xxx-aaaa&amp;author=me"
									rel="nofollow">http://company/anyData.do?id=some-uuid-no-dup-id&amp;pageNo=1&amp;pageSize=50&amp;isbn=xxx-aaaa&amp;author=me</a>
								这个SQL就会动态加载并执行，以json格式返回我们需要的前30条数据。sql中需要的参数通过http参数传入即可。
								如果系统需要一个新的数据源，只需要创建1个类似的xml文件，放到/nas/conf/sqls/下，给 <a
									href="http://company/anyData.do" rel="nofollow">http://company/anyData.do</a>
								传入不同的参数即可。
								<h2>
									<a name="编写应用自己的动态SQL策略"></a>编写应用自己的动态SQL策略<a
										href="#编写应用自己的动态SQL策略" class="section_anchor"></a>
								</h2>
								上面的例子是guzz提供的默认实现，应用也可以自己实现DynamicSQL服务，按照自身策略动态管理SQL。实现时，只需要编写一个服务实现org.guzz.service.core.DynamicSQLService接口，并配置到系统中即可。DynamicSQLService接口定义如下：
								<pre class="prettyprint">public interface DynamicSQLService {
	
	/**
	 * 
	 * Get sql by the id. 
	 * 
	 * &lt;p&gt;
	 * If the sql has been changed and should take effects, this method should return the new one.&lt;br&gt;&lt;br&gt;
	 * The implementor is responsible for moniting the change of sqls, 
	 * making decisions whether it should take effects now or not, caching it for performance, and flushing cache in cluster.
	 * &lt;/p&gt;
	 * 
	 * @param id The id used to identify sqls.
	 * @return CompiledSQL to be executed. Return null if no sql found for the given id.
	 */
	public CompiledSQL getSql(String id) ;
	
	/**
	 * When both this service and the guzz.xml have defined a sql for a same id, which one takes a priority?
	 * 
	 * @return true: use sql from this service.&lt;br&gt;false: use sql in the guzz.xml.
	 */
	public boolean overrideSqlInGuzzXML() ;

}</pre>
							</div>
</div>