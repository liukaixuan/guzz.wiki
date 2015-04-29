<div id="wikicontent">
 <div class="vt" id="wikimaincol">
 <p>在数据库映射方面，guzz支持类似hibernate的领域对象class-table映射。也支持ibatis类似的在guzz.xml中映射。 </p><h2><a name="hibernate的hbm.xml映射"></a>hibernate的hbm.xml映射<a href="#hibernate的hbm.xml映射" class="section_anchor"></a></h2>guzz兼容hibernate的配置文件(xxx.hbm.xml)，你可以使用hibernate映射工具生成或维护这些映射，guzz将可以直接解析。 
使用hibernate映射文件时，某些guzz的特性在hibernate mapping dtd中没有定义，文本编辑时不能自动提示，甚至会报错，但不影响使用。 
<h2><a name="配置领域对象到系统中"></a>配置领域对象到系统中<a href="#配置领域对象到系统中" class="section_anchor"></a></h2><p>对于hbm.xml配置的领域对象，每个对象在guzz.xml中增加一个business来声明： </p><pre class="prettyprint">&lt;business name=&quot;user&quot; dbgroup=&quot;default&quot; file=&quot;classpath:org/guzz/test/User.hbm.xml&quot; /&gt;</pre><p>每个business标签对应1个领域对象。business拥有5个属性： </p><p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>属性名</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Required</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>作用</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> name </td><td style="border: 1px solid #ccc; padding: 5px;"> Required  </td><td style="border: 1px solid #ccc; padding: 5px;"> business name。</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> file </td><td style="border: 1px solid #ccc; padding: 5px;"> Required  </td><td style="border: 1px solid #ccc; padding: 5px;"> hbm.xml文件位置 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> dbgroup </td><td style="border: 1px solid #ccc; padding: 5px;"> Optional </td><td style="border: 1px solid #ccc; padding: 5px;"> 对象存储到的数据库组。默认为default。 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> class </td><td style="border: 1px solid #ccc; padding: 5px;"> Optional </td><td style="border: 1px solid #ccc; padding: 5px;"> 如果填写，覆盖hbm.xml中定义的域对象class </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> interpret </td><td style="border: 1px solid #ccc; padding: 5px;"> Optional </td><td style="border: 1px solid #ccc; padding: 5px;"> 自定义查询条件解析器。 </td></tr> </table></p><p><strong>一个典型的配置如下：</strong> </p><pre class="prettyprint">&lt;business name=&quot;user&quot; dbgroup=&quot;mainDB&quot; class=&quot;org.guzz.test.User&quot; interpret=&quot;&quot; file=&quot;classpath:org/guzz/test/User.hbm.xml&quot; /&gt;
&lt;business name=&quot;book&quot; class=&quot;org.guzz.test.Book&quot; file=&quot;classpath:org/guzz/test/Book.hbm.xml&quot; /&gt;</pre><p>其中，每个领域对象的定义可以在guzz测试源代码中找到。 </p><h2><a name="guzz自己的映射定义"></a>guzz自己的映射定义<a href="#guzz自己的映射定义" class="section_anchor"></a></h2>将hibernate hbm.xml的dtd定义头，改成 
<pre class="prettyprint">&lt;!DOCTYPE guzz-mapping PUBLIC &quot;-//GUZZ//GUZZ MAPPING DTD//EN&quot; &quot;http://www.guzz.org/dtd/guzz-mapping.dtd&quot;&gt;</pre>既可。余下内容与hibernate类似。 
mapping xml的root可以是<tt>&lt;guzz-mapping&gt;</tt>，也可以是<tt>&lt;hibernate-mapping&gt;</tt>(便于使用成熟的hibernate工具)。guzz在解析时只从<tt>&lt;class&gt;</tt>处开始读取，root元素如何定义无关紧要。 
<p>guzz mapping相对hibernate mapping也有一些变化。 </p><p><strong>class定义增加了3属性：</strong> </p>businessName：默认的business name。域对象在guzz.xml中声明时可以覆盖此设置。【guzz1.3.1新特性】 
<p>  dbGroup：对象默认存储在的数据库组。域对象在guzz.xml中声明时可以覆盖此设置。【guzz1.3.1新特性】 
  shadow：用于设置表分切和自定义表，使用方法在后面有详细的介绍。 
</p><p><strong>property定义增加了2个属性：</strong> </p>null： 指定当数据库值为空时，字段取何值。默认为java定义此类型的默认值。这个属性一般在数据库升级字段时使用，避免hibernate恼人的cglib....get..set错误。 
loader： 指定字段的特殊读取类。通过loader可以定义某些字段的特殊读取策略，如从文件加载，或先读缓存再读数据库，或从第三方系统读取等。详细介绍请参看：LazyLoad 
<p><strong>type属性支持定义日期格式：</strong> </p>type用于指定数据类型，如：int, string等。对于日期类型数据，一般有三种：datetime表示时间戳（日期+时间），date表示日期，time表示时间。对于这三种类型，在定义时可以在类型后加&quot;|&quot;线，并跟上日期格式(参看DateFormat定义)完成格式定义。 
例如：type=&quot;datetime|YYYY-MM-dd HH:mm:SS&quot;，type=&quot;date|MM-dd&quot;。 
传入日期格式后，进行sql查询时，对于日期字段，可以传入按照格式生成的日期字符串直接查询，guzz将会自动按照格式转成需要的数据类型。这种特性，在按照用户输入日期进行查询或向guzz taglib传入日期参数时，会比较方便。 
<p><strong>枚举类型支持：</strong>   guzz支持按照ordinal和value两种方式映射枚举类型。对于ordinal方式，数据库字段需要定义为int整数类型；对于value方式，数据库字段需要定义为可以保存字符串的varchar等类型。 
</p>按照ordinal映射枚举定义方式：type=&quot;enum.ordinal|枚举类完整类名&quot;，如：type=&quot;enum.ordinal|com.company.EmployeeStatus&quot;。 
按照value映射枚举定义方式：type=&quot;enum.string|枚举类完整类名&quot;，如：type=&quot;enum.string|com.company.EmployeeStatus&quot;。 
<p><strong>主键生成(id generator)支持变化：</strong> </p><p><table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Generator</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>hibernate</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>guzz</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description for guzz</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> increment</td><td style="border: 1px solid #ccc; padding: 5px;">√</td><td style="border: 1px solid #ccc; padding: 5px;">×</td><td style="border: 1px solid #ccc; padding: 5px;">It generates identifiers of type long, short or int that are unique only when no other process is inserting data into the same table. It should not the used in the clustered environment.</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> identity</td><td style="border: 1px solid #ccc; padding: 5px;">√</td><td style="border: 1px solid #ccc; padding: 5px;">√</td><td style="border: 1px solid #ccc; padding: 5px;">It supports identity columns in DB2, MySQL, MS SQL Server, Sybase and HypersonicSQL. The returned identifier is of type long, short or int.</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> sequence</td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> The sequence generator uses a sequence in DB2, PostgreSQL, Oracle, SAP DB, McKoi or a generator in Interbase. The returned identifier is of type long, short or int </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> hilo</td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> The hilo generator uses a hi/lo algorithm to efficiently generate identifiers of type long, short or int, given a table and column (by default guzz_unique_key and next_hi respectively) as a source of hi values. The hi/lo algorithm generates identifiers that are unique only for a particular database. Do not use this generator with connections enlisted with JTA or with a user-supplied connection. 支持的参数：table, column, db_group, max_lo </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> seqhilo</td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> The seqhilo generator uses a hi/lo algorithm to efficiently generate identifiers of type long, short or int, given a named database sequence. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> uuid </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> The uuid generator uses a 128-bit UUID algorithm to generate identifiers of type string, unique within a network (the IP address is used). The UUID is encoded as a string of hexadecimal digits of length 32. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> guid </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> It uses a database-generated GUID string on MS SQL Server and MySQL. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> native </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> It picks identity, sequence or hilo depending upon the capabilities of the underlying database. Take it as an alias of the real identity generator used. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> assigned </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> lets the application to assign an identifier to the object before save() is called. This is the default strategy if no <tt>&lt;generator&gt;</tt> element is specified. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> select </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> × </td><td style="border: 1px solid #ccc; padding: 5px;"> retrieves a primary key assigned by a database trigger by selecting the row by some unique key and retrieving the primary key value. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> foreign </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> × </td><td style="border: 1px solid #ccc; padding: 5px;"> uses the identifier of another associated object. Usually used in conjunction with a <tt>&lt;one-to-one&gt;</tt> primary key association. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> silent </td><td style="border: 1px solid #ccc; padding: 5px;"> × </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> The silent generator does nothing. Usually used when you need to manage the id in the database, for example with a trigger. </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> random </td><td style="border: 1px solid #ccc; padding: 5px;"> × </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> A <tt>RandomIdGenerator</tt> that returns a string of length 32 (or the length you given in parameter:length). This string will consist of only a-z and 0-9, and is unable to predicate. <br><b>Note: the length maybe a little shorter than the given length.</b> <br>Mapping parameters supported: length </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> hilo.multi </td><td style="border: 1px solid #ccc; padding: 5px;"> × </td><td style="border: 1px solid #ccc; padding: 5px;"> √ </td><td style="border: 1px solid #ccc; padding: 5px;"> Works as hilo, but allows many Ids stored in a single table disguised by the primary key of each row. Mapping parameters supported: table, column, db_group, max_lo, pk_column_name, pk_column_value(requried, and must be a positive integer)</td></tr> </table></p>主键生成器的参数名称和含义与hibernate相同，只有一个例外：guzz中hilo的默认表名称为guzz_unique_key，而不是hibernate_unique_key。 
此外，在hilo,sequence,seqhilo生成器中，guzz还允许传入db_group参数，用于指定从那个数据库组获取主键。如果应用需要保持所有数据库组的id相互之间都不重复，可以通过此参数指定所有表从1组数据库生成主键。db_group参数默认为null，表示从当前表所在的数据库读取主键。 
<p><strong>id generator注意事项：</strong> </p><ul><li>1. oracle数据库的native默认使用seqence generator（序列），对于序列需要通过参数sequence传入数据库sequence的名称，
如：
</li></ul><pre class="prettyprint">&lt;generator class=&quot;native&quot;&gt;
        		&lt;param name=&quot;sequence&quot;&gt;seq_sometable_id&lt;/param&gt;
&lt;/generator&gt;</pre>
<p>否则，guzz默认使用名称为guzz_sequence的序列，请提前创建此序列，guzz并不会自动创建。创建语句： </p><pre class="prettyprint">CREATE SEQUENCE guzz_sequence INCREMENT BY 1 START WITH 1</pre><ul><li>2. Mysql和H2数据库，native表示默认使用identify（数据库中的自增ID）。param name=&quot;sequence&quot;参数会自动忽略掉。 </li></ul><h2><a name="一个hbm.xml映射文件的例子"></a>一个hbm.xml映射文件的例子<a href="#一个hbm.xml映射文件的例子" class="section_anchor"></a></h2><pre class="prettyprint">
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
</pre><h2><a name="类似ibatis的映射"></a>类似ibatis的映射<a href="#类似ibatis的映射" class="section_anchor"></a></h2>在guzz.xml中进行定义，示例： 
<p>  </p><pre class="prettyprint">	&lt;sqlMap dbgroup=&quot;default&quot;&gt;
	
		&lt;update id=&quot;updateUserFavCount&quot; orm=&quot;userObjectMap&quot;&gt;
			update @@user set @favCount = favCount + 1
		&lt;/update&gt;
		
		&lt;update id=&quot;updateUserFavCount2&quot; orm=&quot;user&quot;&gt;
			update @@user set @favCount = favCount + 1
		&lt;/update&gt;
		
		&lt;select id=&quot;selectUsers&quot; orm=&quot;userObjectMap&quot;&gt;
			select @id, @name, @vip, @favCount from @@user
		&lt;/select&gt;
		
		&lt;select id=&quot;listCommentsByName&quot; orm=&quot;commentMap&quot; &gt;
			select * from @@commentMap where @userName = :userName
		&lt;/select&gt;
				
		&lt;orm id=&quot;userObjectMap&quot; class=&quot;org.guzz.test.UserModel&quot;&gt;
			&lt;result property=&quot;id&quot; column=&quot;pk&quot;/&gt;
		    &lt;result property=&quot;name&quot; column=&quot;userName&quot;/&gt;
		    &lt;result property=&quot;favCount&quot; column=&quot;FAV_COUNT&quot;/&gt;
		    &lt;result property=&quot;vip&quot; column=&quot;VIP_USER&quot;/&gt;
		&lt;/orm&gt;
		
		&lt;orm id=&quot;commentMap&quot; dbgroup=&quot;commentDB&quot; class=&quot;org.guzz.test.Comment&quot; table=&quot;TB_COMMENT&quot; shadow=&quot;org.guzz.test.CommentShadowView&quot;&gt;
			&lt;result property=&quot;id&quot; column=&quot;id&quot; type=&quot;int&quot;/&gt;
		    &lt;result property=&quot;userId&quot; column=&quot;userId&quot; type=&quot;int&quot;/&gt;
		    &lt;result property=&quot;userName&quot; column=&quot;userName&quot; type=&quot;string&quot; /&gt;
		    &lt;result property=&quot;createdTime&quot; column=&quot;createdTime&quot; type=&quot;datetime&quot; /&gt;
		&lt;/orm&gt;
	&lt;/sqlMap&gt;
</pre>
 </div>
 </div>
 </td><tr>
</table>
 </div>
