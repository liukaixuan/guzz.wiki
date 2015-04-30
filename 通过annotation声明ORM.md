# 批量添加领域对象映射

<div id="wikicontent">
							<div class="vt" id="wikimaincol">

								对于大量的领域对象，可以通过 business-scan
									进行批量配置。guzz启动时，进行目录文件扫描，并自动加载。
								<p>
								目录扫描支持hbm.xml文件和annotation映射两种，支持映射文件存储在单个文件中，也支持在jar包中。
								
								</p>
								示例：
								<p></p>
								<pre class="prettyprint">
	&lt;business-scan resources=&quot;classpath*:/org/guzz/test/*.class&quot; /&gt;
	&lt;business-scan dbgroup=&quot;cargoDB&quot; resources=&quot;classpath*:org/guzz/test/shop/*.hbm.xml&quot; /&gt;
	
	&lt;a-business name=&quot;article&quot; dbgroup=&quot;appDB&quot; class=&quot;xxx.xxx.Article&quot; /&gt;</pre>
								business-scan
									在guzz.xml中声明，和business，a-business相同。
								business-scan
									需guzz1.3.1以上版本支持，需要spring-core包支持。
								<p>
								business-scan
									可以配置多个，按照在guzz.xml文件中从前往后的顺序加载。如果一个领域对象被声明多次，则第一次有效，其后的声明忽略。
									同一个 business-scan 内，域对象加载顺序是随机的，不可控。
								</p>
								business和a-business 单独声明的域对象，优先级高于
									business-scan。可以在 business-scan
									声明目录后，用business或a-business进行单个配置的覆盖。
								<p>
								business-scan支持两个属性：
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>属性名</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>作用</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											resources</td>
										<td style="border: 1px solid #ccc; padding: 5px;">必须</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											要扫描的目录。目录扫描使用的是spring的PathMatchingResourcePatternResolver，详细说明请参看
											<a
											href="http://static.springsource.org/spring/docs/2.5.x/api/org/springframework/core/io/support/PathMatchingResourcePatternResolver.html"
											rel="nofollow">PathMatchingResourcePatternResolver</a>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											dbgroup</td>
										<td style="border: 1px solid #ccc; padding: 5px;">可选</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											对象存储到的数据库组。默认使用扫描到的hbm.xml或是java
											annotation中声明的dbgroup。如果设置了此项，则所有符合此package-scan的映射，dbgroup全部覆盖成这里设置的dbgroup。
										</td>
									</tr>
								</table>
								</p>
								<h2>
									<a name="其他要求和例子"></a>其他要求和例子<a href="#其他要求和例子"
										class="section_anchor"></a>
								</h2>
								使用 package-scan，必须在类中或hbm.xml中声明
									business name。否则，扫描时会忽略。
								<p>
								
									例子，annotation方式：
									</p>
									<pre class="prettyprint">
@javax.persistence.Entity 
@org.guzz.annotations.Entity(businessName=&quot;user&quot;)
@org.guzz.annotations.Table(name=&quot;tb_user&quot;, dbGroup=&quot;mainDB&quot;)
public class User implements Serializable {

...

}
</pre>
								
								
									hbm.xml方式：
									<pre class="prettyprint">
&lt;?xml version=&quot;1.0&quot;?&gt;
&lt;!DOCTYPE guzz-mapping PUBLIC &quot;-//GUZZ//GUZZ MAPPING DTD//EN&quot; &quot;http://www.guzz.org/dtd/guzz-mapping.dtd&quot;&gt;
&lt;hibernate-mapping&gt;
    &lt;class name=&quot;org.guzz.service.core.impl.IncUpdateBusiness&quot; table=&quot;tb_guzz_su&quot; businessName=&quot;guzzSlowUpdate&quot; dbGroup=&quot;logDB&quot;&gt;
        &lt;id name=&quot;id&quot; type=&quot;bigint&quot; column=&quot;gu_id&quot;&gt;
        	&lt;generator class=&quot;native&quot;&gt;
        		&lt;param name=&quot;sequence&quot;&gt;seq_iub_id&lt;/param&gt;
        	&lt;/generator&gt;
        &lt;/id&gt;
        &lt;property name=&quot;dbGroup&quot; type=&quot;string&quot; column=&quot;gu_db_group&quot; /&gt;
        &lt;property name=&quot;tableName&quot; type=&quot;string&quot; column=&quot;gu_tab_name&quot; /&gt;
        &lt;property name=&quot;columnToUpdate&quot; type=&quot;string&quot; column=&quot;gu_inc_col&quot; /&gt;
        &lt;property name=&quot;pkColunName&quot; type=&quot;string&quot; column=&quot;gu_tab_pk_col&quot; /&gt;
        &lt;property name=&quot;pkValue&quot; type=&quot;string&quot; column=&quot;gu_tab_pk_val&quot; /&gt;
        &lt;property name=&quot;countToInc&quot; type=&quot;int&quot; column=&quot;gu_inc_count&quot; /&gt;
    &lt;/class&gt;
&lt;/hibernate-mapping&gt;
</pre>
								
								<p></p>
								<h2>
									<a name="内部实现原理"></a>内部实现原理<a href="#内部实现原理"
										class="section_anchor"></a>
								</h2>
								【仅供参考，以后可能会变】
								guzz启动时，使用spring的PathMatchingResourcePatternResolver加载所有符合resources条件的资源，只要资源可以读，则按照java类加载，然后根据annotation判断是否是域对象；是则加载，否则，按照hbm.xml加载。如果都不行，则忽略。
								
								<p>
								因此，package-scan时，guzz只考虑符合条件的文件内容，不考虑文件名称。
								
								
									假如 resources=&quot;classpath
									<tt>*</tt>
									:org/guzz/test/shop/
									<tt>*</tt>
									&quot; ，则此目录下即便有一个文件叫 abc.txt 或是
									abc.hbm.xml.bak，或是NotUseAnyMore.class.bak，只要文件内容是映射文件内容，一样会被加载。
								
								如果您需要package-scan，但又不使用spring，请留言。如果有较多这种场景，我们会开发不依赖spring的package-scan。 

</p>
</div>
</div>
</td>
<tr>
</table>
</div>

