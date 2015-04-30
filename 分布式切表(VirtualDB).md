<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="概念介绍"></a>概念介绍<a href="#概念介绍" class="section_anchor"></a>
								</h2>
								分布式切表是指在（前面两章介绍的）将一张大表分切成N张小表的基础上，将这些小表分布到不同的数据库（机器）中，从而实现数据的分散存储和分散查询。
								分布式切表以Shadow Table为基础，应用在使用前必须完成普通的表分切。
								<h2>
									<a name="配置方式"></a>配置方式<a href="#配置方式" class="section_anchor"></a>
								</h2>
								配置分为2步，第一步创建虚拟数据库组并将需要分布式存储的领域对象指向此数据库组；第二步定义分切规则。虚拟数据库组的定义方式为（guzz.xml文件）：
								<pre class="prettyprint">	&lt;tran&gt;
		&lt;virtualdbgroup name=&quot;logDB&quot; dialectName=&quot;mysql5Dialect&quot; shadow=&quot;class.name.of.the.distributing.rules&quot; &gt;
			&lt;dbgroup name=&quot;log.db1&quot; masterDBConfigName=&quot;logDB1&quot; /&gt;
			&lt;dbgroup name=&quot;log.db2&quot; masterDBConfigName=&quot;logDB2&quot; /&gt;
			&lt;dbgroup name=&quot;log.db3&quot; masterDBConfigName=&quot;logDB3&quot; /&gt;
		&lt;/virtualdbgroup&gt;
		
		&lt;virtualdbgroup name=&quot;other&quot; dialectName=&quot;h2dialect&quot; shadow=&quot;xxxxxx&quot; /&gt;
	&lt;/tran&gt;</pre>
								与普通dbgroup平级，在tran属性中添加virtualdbgroup。virtualdbgroup中可以继续定义dbgroup，也可以不定义。
								virtualdbgroup中定义的dbgroup与直接在tran下定义的dbgroup在使用上完全一样，只是为了管理起来更清晰一点。
								<p>
									virtualdbgroup有三个属性，name为数据库组名称，dialectName为数据库方言，shadow为分切规则。dialectName如果不填按照&quot;default&quot;赋值。virtualdbgroup中的dbgroup不需要填写dialectName属性，默认继承自外部的virtualdbgroup。
								</p>
								virtualdbgroup我们称为 虚拟数据库组，dbgroup我们称为 实体数据库组。虚拟数据库组不能继续包含虚拟数据库组。
								<p>同一个虚拟数据库组中的所有实体数据库组必须为同一种数据库，例如都是Mysql5，都是Oracle
									11g等。不能混用。</p>
								<h2>
									<a name="案例说明：购物网站"></a>案例说明：购物网站<a href="#案例说明：购物网站"
										class="section_anchor"></a>
								</h2>
								继续前一章的购物网站，假设我们有2组数据库存储商品信息。其中 十字绣 存储在单独的一组数据库中，其他存储在另外一组。
								<p>
									<strong>1. 定义virtualdbgroup：</strong>
								</p>
								<pre class="prettyprint">	&lt;tran&gt;
		&lt;dbgroup name=&quot;default&quot; masterDBConfigName=&quot;masterDB&quot; /&gt;
		&lt;dbgroup name=&quot;mysql&quot; masterDBConfigName=&quot;mysqlDB&quot; dialectName=&quot;mysql5dialect&quot; /&gt;
		&lt;dbgroup name=&quot;oracle&quot; masterDBConfigName=&quot;oracleDB&quot; dialectName=&quot;oracle10gdialect&quot; /&gt;
		
		&lt;virtualdbgroup name=&quot;cargoDB&quot; dialectName=&quot;default&quot; shadow=&quot;org.guzz.test.shop.CargoVirtualDBView&quot; &gt;
			&lt;dbgroup name=&quot;cargoDB.cargo2&quot; masterDBConfigName=&quot;cargo2DB&quot; /&gt;
		&lt;/virtualdbgroup&gt;
		
	&lt;/tran&gt;
	
	....
	&lt;business name=&quot;cargo&quot; dbgroup=&quot;cargoDB&quot; file=&quot;classpath:org/guzz/test/shop/Cargo.hbm.xml&quot; /&gt;</pre>
								在business声明中，我们将cargo指向了虚拟数据库组cargoDB。
								<p>假设 十字绣
									存储在“cargoDB.cargo2”中，其他商品存储在&quot;default&quot;数据库组中。</p>
								<p>
									<strong>2. 定义分切规则：</strong>
								</p>
								虚拟数据库中，分切规则是面向数据库组的。分切规则的定义可以理解为：通过传入的tableCondition，应该使用那一组数据库。
								<p>对的，条件就是tableCondition，和Shadow
									Table的条件是一个对象。程序传入的tableCondition先传给ShaowTableView用于分表，然后传给这儿的VirtualDBView用于选择存储的数据库。同一个对象的同一个实例。
								</p>
								编写规则时，我们一般继承 org.guzz.connection.AbstractVirtualDBView
								<pre class="prettyprint">package org.guzz.test.shop;

public class CargoVirtualDBView extends AbstractVirtualDBView {
	
	public String getPhysicsDBGroupName(Object tableCondition) {
		String cargoName = (String) tableCondition ;
		Assert.assertNotEmpty(cargoName, &quot;tableCondition can&#x27;t be null, we don&#x27;t have any default db to store un-categoried cargoes.&quot;) ;
	
		//store crossStitch in cargo2 db.
		if(&quot;crossStitch&quot;.equals(cargoName)){
			return &quot;cargoDB.cargo2&quot; ;
		}
		
		//store others in the default database.
		return &quot;default&quot;;
	}

}
</pre>
								<p>很简单的实现，tableCondition为商品名，根据商品名决定使用那一组数据库。</p>
								这时候，您把 十字绣商品
								的表挪到cargo2DB中，并在properties文件中加上cargo2DB的连接池，其他代码不需要改动，就可以运行了。
								<p></p>
								<h2>
									<a name="案例说明：VirtualDBView"></a>案例说明：VirtualDBView<a
										href="#案例说明：VirtualDBView" class="section_anchor"></a>
								</h2>
								分布式分切规则定义接口VirtualDBView：
								<pre class="prettyprint">public interface VirtualDBView extends ContextLifeCycle {
	
	/**
	 * Set the configured dbgroup.
	 */
	public void setConfiguredVirtualDBGroup(VirtualDBGroup vdb) ;
	
	/**
	 * Retrieve the actually database group for the given condition.
	 * 
	 * &lt;p&gt;Guzz won&#x27;t cache the returned result.&lt;/p&gt;
	 * 
	 * @param tableCondition tableCondition
	 * @exception DaoException Raise a exception when no physics database group matched.
	 */
	public PhysicsDBGroup getDBGroup(Object tableCondition) throws DaoException ;

}</pre>
								setConfiguredVirtualDBGroup(VirtualDBGroup)
								在初始化时调用，传入定义的虚拟数据库组信息。
								<p>getDBGroup(Object tableCondition) 根据传入的分表条件，返回对应的
									实体数据库组（就是guzz.xml通过dbgroup定义的数据库组）。
									此接口还有startup和shutdown方法，也可以通过实现GuzzContextAware接口获取GuzzContext的注入。通过这些，开发者可以在运行时动态生成和管理数据库组，以更加灵活的控制。
									如果您用的数据库组都是在guzz.xml中定义的，实现规则时，可以更方便的继承org.guzz.connection.AbstractVirtualDBView，就像上面的例子一样。AbstractVirtualDBView
									只需要您根据条件，返回对应的数据库组名称即可。</p>
								<h2>
									<a name="VirtualDBView接口中方法调用顺序"></a>VirtualDBView接口中方法调用顺序<a
										href="#VirtualDBView接口中方法调用顺序" class="section_anchor"></a>
								</h2>
								<ul>
									<li>1. 解析配置文件，生成类实例</li>
								</ul>
								<ul>
									<li>2. 调用setConfiguredVirtualDBGroup(VirtualDBGroup vdb)</li>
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
								<p></p>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>