<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="先决条件"></a>先决条件<a href="#先决条件" class="section_anchor"></a>
								</h2>
								必须按照先前文档的介绍在spring中配置。
								<h2>
									<a name="在guzz中获取spring定义的bean"></a>在guzz中获取spring定义的bean<a
										href="#在guzz中获取spring定义的bean" class="section_anchor"></a>
								</h2>
								<p>
									<strong>自动注入：</strong>
								</p>
								对于guzz中项目可能需要自定义的组件，包括域对象interpreter，自定义加载属性接口，自动分切表和自定义属性表接口，在实现时通过声明
								<pre class="prettyprint">org.guzz.web.context.ExtendedBeanFactoryAware</pre>
								获取guzz的自动注入。 注入的 org.guzz.web.context.ExtendedBeanFactory 有2个方法：
								public Object getFactoryImpl() ;
								返回容器环境，对于spring容器返回的是org.springframework.context.ApplicationContext对象
								public Object getBean(String beanName) ; 通过spring bean的名称获取bean
								<p>
									<strong>GuzzContext获取：</strong>
								</p>
								也可以通过GuzzContext提供的2个方法直接获取。 public ExtendedBeanFactory
								getExtendedBeanFactory() ; 返回的为上面注入的ExtendedBeanFactory public
								Object getExtendedBean(String beanName) ; 通过bean的名称获取bean。
								不过这两个方法不能在guzz初始化时调用，只能在系统运行期间调用。因为在guzz初始化时，ExtendedBeanFactory并没有初始化，初始化阶段调用会报错。
								<h2>
									<a name="初始化与调用顺序"></a>初始化与调用顺序<a href="#初始化与调用顺序"
										class="section_anchor"></a>
								</h2>
								与spring协同时，guzz作为spring的一个bean启动。在guzz完成启动前并不能获取到完全启动后的spring环境（ApplicationContext），这时强制引用bean很容易出现spring
								bean的循环引用，引发错误；因此ExtendedBeanFactory的构建和注入是在guzz和spring都全部启动完成后调用的。接口：
								<pre class="prettyprint">org.guzz.web.context.ExtendedBeanFactoryAware</pre>
								是所有guzz可能执行的主动回调中最后的一个，甚至在startup()之后才能调用（如果有类似的启动方法）。使用时需要特别注意。
								<p></p>
								<h2>
									<a name="在spring中获取guzz服务"></a>在spring中获取guzz服务<a
										href="#在spring中获取guzz服务" class="section_anchor"></a>
								</h2>
								<p>例子：</p>
								<pre class="prettyprint">&lt;bean id=&quot;slowUpdateService&quot; class=&quot;org.guzz.web.context.spring.GuzzServiceFactoryBean&quot;&gt;
   	&lt;property name=&quot;serviceName&quot; value=&quot;guzzSlowUpdate&quot; /&gt;
&lt;/bean&gt;</pre>
								<p>定义一个bean，class为org.guzz.web.context.spring.GuzzServiceFactoryBean,
									serviceName的值为服务名称即可。一个bean对应一个服务。</p>
								<h2>
									<a name="在spring中获取guzz数据源"></a>在spring中获取guzz数据源<a
										href="#在spring中获取guzz数据源" class="section_anchor"></a>
								</h2>
								<p>例子：</p>
								<pre class="prettyprint">&lt;bean id=&quot;dataSource&quot; class=&quot;org.guzz.web.context.spring.GuzzDataSourceFactoryBean&quot;&gt;
	&lt;property name=&quot;masterDB&quot; value=&quot;true&quot; /&gt;
&lt;/bean&gt;</pre>
								<p>定义一个bean，class为org.guzz.web.context.spring.GuzzDataSourceFactoryBean，有4个可选属性：
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>属性</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>取值</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											dbGroup</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											数据库分组，默认为default。</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											tableCondition</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											如果数据库库为VirtualDB，传入定位到需要数据源的分库条件。</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											masterDB</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											true或者false。获取主库数据源。与下面的slaveDB属性选择1个。</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											slaveDB</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											true或者false。获取1台从库的数据源。</td>
									</tr>
								</table>
								</p>
								<p></p>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>
