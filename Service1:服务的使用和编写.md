<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="服务介绍"></a>服务介绍<a href="#服务介绍" class="section_anchor"></a>
								</h2>
								服务（Service）是guzz最重要的特性之一，用于帮助开发团队积累和重用代码。这种重用不仅仅是一些api的重用（类似apache
								commons包），而是更高层的功能模块的重用，类似于SOA。通过服务，团队或公司可以很快沉淀出通用的功能模块，并将其直接在新项目中使用，避免重复开发和重复维护。
								服务的主要设计目标是帮助缩短开发周期、提高项目代码质量、降低维护成本；而实现办法就是功能复用。
								<h2>
									<a name="服务实现"></a>服务实现<a href="#服务实现" class="section_anchor"></a>
								</h2>
								服务通过实现 org.guzz.Service 接口进行声明。在实现中，一般通过继承：
								<pre class="prettyprint">org.guzz.service.AbstractService</pre>
								来实现。对于需要进行远程调用/异步执行的服务，可以通过继承：
								<pre class="prettyprint">org.guzz.service.AbstractRemoteService&lt;ServiceReturnType&gt;</pre>
								来实现。 下面通过一个具体的例子说明服务如何编写和使用。
								<h2>
									<a name="反作弊服务"></a>反作弊服务<a href="#反作弊服务"
										class="section_anchor"></a>
								</h2>
								假设我们正在创建一个大型社区系统，为了防止用户刷屏需要设计反作弊模块。这个模块可能用于：限定一个IP
								1分钟只能发10个论坛帖子，一个用户10分钟只能投2票，一个人的博客同一个IP
								10秒钟内的访问只记录1次，新闻评论1个用户10分钟只能发8个评论……
								根据分析，虽然业务不同，但我们只需要设计一个接口检测一个标记是否超过了允许操作的次数就可以了。不同的系统可以以自己的要求去生成标记，如论坛以用户ID做标记防止刷屏，以帖子散列为标记去除重复的帖子，博客以IP为标记防止刷访问量等等。
								<h3>
									<a name="设计接口："></a>设计接口：<a href="#设计接口："
										class="section_anchor"></a>
								</h3>
								基于此，我们设计如下接口：
								<pre class="prettyprint">public interface FixedLifeCountService {
	
	/**
	 * 如果增加计数后的值小于或等于最大允许值，增加计数，并返回true；否则不进行计数操作，并返回false。
	 * 
	 * @param key 计数对象的唯一标识。
	 * @param addCount 增加计数值。正数增加计数，负数减少计数值。如果为0，不更改计数值。
	 * @param maxCountAllowed 最大允许计数到的值
	 * @param maxLifeInSeconds 计数有效时间
	 * @return 返回增加当前计数后，计数值是否超过最大允许值( &gt; @param maxCountAllowed)。
	 */
	public boolean incCountIfLess(String key, int addCount, int maxCountAllowed, int maxLifeInSeconds) ;
}</pre>
								<h3>
									<a name="实现服务："></a>实现服务：<a href="#实现服务："
										class="section_anchor"></a>
								</h3>
								接口定义好了，我们开始将接口做成服务。我们对准确性要求比较高，所以做成服务器端计算的，用一个memcached保存计数。
								<pre class="prettyprint">import java.io.IOException;

import net.spy.memcached.AddrUtil;
import net.spy.memcached.MemcachedClient;

import org.guzz.service.ServiceConfig;
import org.guzz.service.AbstractService;

public class MemcachedCountServiceClientImpl extends AbstractService implements FixedLifeCountService {
	protected MemcachedClient client ;

	private String appName ;

	public boolean incCountIfLess(String key, int addCount, int maxCountAllowed, int maxLifeInSeconds) {
		String m_key = appName + key ;

		//连接memcached，根据m_key查询已经记录了多少次，返回结果
		//如果没有作弊嫌疑，向memcached中增加计数，用于下次使用。
		int countNow = (int) client.incr(m_key, addCount, addCount , maxLifeInSeconds) ;
		
		return (maxCountAllowed &gt;= countNow) ;
	}

	public boolean configure(ServiceConfig[] scs) {
		if(scs.length == 0){
			log.warn(&quot;FixedLifeCountService is not started. no configuration found.&quot;) ;
			return false ;
		}

		String serverList = scs[0].getProps().getProperty(&quot;serverList&quot;) ;
		this.appName = scs[0].getProps().getProperty(&quot;appName&quot;) ;

		try {
			this.client = new MemcachedClient(AddrUtil.getAddresses(serverList)) ;
				
			return true ;
		} catch (IOException e) {
			log.error(serverList, e) ;
			return false ;
		}		

		return true ;
	}

	public boolean isAvailable() {
		return super.isAvailable() &amp;&amp; client != null ;
	}

	public void shutdown() {
		if(client != null){
			client.shutdown() ;
		}
	}

	public void startup() {
	}

}</pre>
								在本实现中，incCountIfLess是继承反作弊接口的实现，通过连接memcached计算key的值是否超出要求。
								public boolean configure(ServiceConfig<a href=""></a> scs)
								方法为配置方法，guzz允许对服务进行配置，并且一个服务可以配置多组（如slave数据库可以通过3个配置组配置3台）。在系统启动时，guzz调用此方法将配置信息注入服务实现中。本例中，我们将appName（应用系统的名称）注入，在实际使用时blog、bbs等配置不同的值，防止key在memcached中冲突。configure方法返回true表示配置成功，可以继续调用startup()启动服务；否则表示启动失败。
								public boolean isAvailable() 返回服务是否可用。由应用自己设计用途自己使用。 public void
								shutdown() 在应用关闭时调用，释放资源。 public void startup()
								在configure(ServiceConfig<a href=""></a> scs)
								返回true后调用，用于服务初始化自身某些资源。如在本例中初始化memcached连接池等。
								<h3>
									<a name="配置服务："></a>配置服务：<a href="#配置服务："
										class="section_anchor"></a>
								</h3>
								服务实现完成以后，需要将他配置到各个应用系统中去。首先将服务的代码打成jar包，放到各个系统的lib中。随后，以论坛为例，将服务暴露给论坛开发人员使用。
								服务的配置在guzz.xml中通过标签
								<tt>&lt;service&gt;</tt>
								进行，可以配置无限多个。如我们的反作弊服务配置为：
								<pre class="prettyprint">&lt;guzz-configs&gt;
…
&lt;config-server&gt;
		&lt;server class=&quot;org.guzz.config.LocalFileConfigServer&quot;&gt;
			&lt;param name=&quot;resource&quot; value=&quot;bbs.properties&quot; /&gt;
		&lt;/server&gt;
&lt;/config-server&gt;
…
&lt;service name=&quot;fixedLifeCountService&quot; configName=&quot;fundFixedLifeCountServiceClient&quot; class=&quot;org.guzz.service.impl.MemcachedCountServiceClientImpl &quot; /&gt;
…
&lt;/guzz-configs&gt;</pre>
								<p>
									<tt>&lt;service&gt;</tt>
									标签中需定义以下属性：
								</p>
								<ol>
									<li>name：服务名称，应用系统通过名称获取服务。</li>
									<li>configName（可选属性）：配置文件(.properties)中的配置组名称。</li>
									<li>dependsOn（可选属性）:
										依赖的服务。属性的值为所依赖的服务名称，多个服务之间用英文逗号分隔。guzz在服务初始化时进行IOC依赖注入，注入时调用服务实现类的public
										void setXXXXService(所依赖服务类型
										)注入；方法必须以set开头，以Service结尾，参数为所依赖服务的类型。</li>
									<li>class：服务实现完整类名</li>
								</ol>
								每个服务都可以有他自己的配置属性（记得上面说的appName？），guzz通过ConfigManager获取这些配置信息，如以上配置文件中的org.guzz.config.LocalFileConfigServer，通过读取本地文件bbs.properties获取服务配置信息。（ConfigManager可以自己实现，从统一的配置管理服务器读取配置。）
								bbs.properties的格式类似于Mysql的配置文件，以[组名]进行分组。对于我们的服务，需要在bbs.properties中添加如下配置：
								<pre class="prettyprint">[fundFixedLifeCountServiceClient]
appName=bbs
serverList=localhost:11211</pre>
								与Mysql配置文件不同的时，配置组可以重复，以实现对一个服务配置多组。<strong>假如</strong>我们的这个服务需要传入3个appName，则可以配置成：
								<pre class="prettyprint">[fundFixedLifeCountServiceClient]
appName=bbs
serverList=localhost:11211

[fundFixedLifeCountServiceClient]
appName=bbs1
serverList=localhost:11211

[fundFixedLifeCountServiceClient]
appName=bbs2
serverList=localhost:11211
</pre>
								对于这种配置，public boolean configure(ServiceConfig<a href=""></a>
								scs) 在执行时将传入长度为3的配置数组。如果不配置，传入长度为0的数组。
								<h3>
									<a name="获取与使用服务："></a>获取与使用服务：<a href="#获取与使用服务："
										class="section_anchor"></a>
								</h3>
								获取服务的方式有2种，通用的一种是通过GuzzContext获取。首先获取到GuzzContext对象，然后调用：
								<pre class="prettyprint">FixedLifeCountService fixedLifeCountService = (FixedLifeCountService) this.getGuzzContext().getService(&quot;fixedLifeCountService&quot;) ;</pre>
								另外一种模式是在spring中将服务设置为1个bean：
								<pre class="prettyprint">    &lt;!-- guzzframework --&gt;
    &lt;bean id=&quot;guzzContext&quot; class=&quot;org.guzz.web.context.spring.GuzzContextBeanFactory&quot; factory-method=&quot;createGuzzContext&quot;&gt;
    	&lt;constructor-arg&gt;&lt;value&gt;/WEB-INF/guzz.xml&lt;/value&gt;&lt;/constructor-arg&gt;
    &lt;/bean&gt;
    
    &lt;bean id=&quot;fixedLifeCountService&quot; class=&quot;org.guzz.web.context.spring.GuzzServiceFactoryBean&quot;&gt;
    	&lt;property name=&quot;serviceName&quot; value=&quot;fixedLifeCountService&quot; /&gt;
    &lt;/bean&gt;
</pre>
								然后通过IOC的ref引用注入给需要的类。 获取到服务后，便可以按照应用需要调用服务方法，如：
								<pre class="prettyprint">If(!fixedLifeCountService.incCountIfLess(userId, 1,10, 600)){
	throw new Exception(“别刷屏！”) ;
}</pre>
								<p></p>
								<h2>
									<a name="Service启动顺序和生命周期:"></a>Service启动顺序和生命周期:<a
										href="#Service启动顺序和生命周期:" class="section_anchor"></a>
								</h2>
								<ul>
									<li>1. Class.forName(service class name).newInstance() to
										instance the service;</li>
								</ul>
								<p>
								<ul>
									<li>2. Inject depended services</li>
								</ul>
								<ul>
									<li>3. call setGuzzContext(GuzzContex guzzContext) if the
										GuzzContextAware interface is declared;</li>
								</ul>
								<ul>
									<li>4. call {@link #configure(ServiceConfig<a href=""></a>)}
										to start the initialization
									</li>
								</ul>
								<ul>
									<li>5. call startup();</li>
								</ul>
								<ul>
									<li>6. register the service to guzz&#x27;s {@link
										ServiceManager} (where you can query the service by name).</li>
								</ul>
								<ul>
									<li>7. call setExtendedBeanFactory(ExtendedBeanFactory
										factory) if the ExtendedBeanFactoryAware interface is
										declared;</li>
								</ul>
								<ul>
									<li>8. running....;</li>
								</ul>
								<ul>
									<li>9. call shutdown() when guzz exits.</li>
								</ul>
								</p>
							</div>
						</div>
					</td>
				<tr>
			</table>
		</div>
