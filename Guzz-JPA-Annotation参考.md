<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h1>
									<a name="Guzz_JPA_Annotation_Reference"></a>Guzz JPA Annotation
									Reference<a href="#Guzz_JPA_Annotation_Reference"
										class="section_anchor"></a>
								</h1>
								<p>The Java Persistence API (JPA), part of the Java
									Enterprise Edition 5 (Java EE 5) Enterprise JavaBeans (EJB) 3.0
									specification, greatly simplifies Java persistence and provides
									an object-relational mapping approach that allows you to
									declaratively define how to map Java objects to relational
									database tables in a standard, portable way that works both
									inside a Java EE 5 application server and outside an EJB
									container in a Java Standard Edition (Java SE) 5 application.</p>
								<p>When using Guzz JPA, you can configure the JPA behavior
									of your entities using annotations. An annotation is a simple,
									expressive means of decorating Java source code with metadata
									that is compiled into the corresponding Java class files for
									interpretation at runtime by Guzz JPA to manage JPA behavior.</p>
								<p>For example, to designate a Java class as a JPA entity,
									use the @Entity annotation as follows:</p>
								<pre class="prettyprint">@javax.persistence.Entity
public class Employee implements Serializable { 
   ...
}</pre>
								<p>You can selectively decorate your entity classes with
									annotations to override defaults. This is known as
									configuration by exception.</p>
								<p>
									This reference quotes extensively from the <a
										href="http://jcp.org/aboutJava/communityprocess/pfd/jsr220/index.html"
										rel="nofollow">JSR-220 Enterprise JavaBeans v.3.0</a> Java
									Persistence API specification to summarize annotation
									information by category (see Table 1-1) and explains when and
									how you use these annotations to customize JPA behavior to meet
									your application requirements.
								</p>
								<p>For more information, see:
								<ul>
									<li><a href="#IndexOfAnnotations">Index of Annotations</a>
									</li>
									<li><a
										href="http://java.sun.com/javaee/5/docs/api/index.html?javax/persistence/package-summary.html"
										rel="nofollow">Complete JPA annotation Javadoc </a></li>
								</ul>
								</p>
								<h2>
									<a name="Table_1-1_JPA_Annotations_by_Category"></a>Table 1-1
									JPA Annotations by Category<a
										href="#Table_1-1_JPA_Annotations_by_Category"
										class="section_anchor"></a>
								</h2>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Category</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Annotations</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">Entity
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">By
											default, Guzz JPA assumes that a Java class is non-persistent
											and not eligible for JPA services unless it is decorated with
											this annotation. <br>
										<br>Use this annotation to designate a plain old Java
											object (POJO) class as an entity so that you can use it with
											JPA services.<br>
										<br>You must designate a class as a JPA entity (either
											using this annotation or the orm.xml file) before you can use
											the class.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@Entity">@Entity</a><br>
										<br>
										<a href="#@org.guzz.annotations.Entity">@org.guzz.annotations.Entity</a>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Database Schema Attributes</td>
										<td style="border: 1px solid #ccc; padding: 5px;">By
											default, Guzz JPA assumes that an entity&#x27;s name
											corresponds to a database table of the same name and that an
											entity&#x27;s data member names correspond to database
											columns with the same names. <br>
										<br>Use these annotations to override this default
											behavior and fine-tune the relationship between your object
											model and data model.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@Table">@Table</a><br>
										<br>
										<a href="#@Column">@Column</a><br>
										<br>
										<a href="#@org.guzz.annotations.Table">@org.guzz.annotations.Table</a><br>
										<br>
										<a href="#@org.guzz.annotations.Column">@org.guzz.annotations.Column</a>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Identity</td>
										<td style="border: 1px solid #ccc; padding: 5px;">By
											default, Guzz JPA assumes that each entity must have one
											field or property that serves as a primary key specifed by
											@Id.<br>
										<br>You can also use these annotations to fine-tune how
											your database maintains the identity of your entities.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@Id">@Id</a><br>
										<br>
										<a href="#@org.guzz.annotations.GenericGenerator">@org.guzz.annotations.GenericGenerator</a><br>
										<br>
										<a href="#@org.guzz.annotations.GenericGenerators">@org.guzz.annotations.GenericGenerators</a><br>
										<br>
										<a href="#@org.guzz.annotations.Parameter">@org.guzz.annotations.Parameter</a><br>
										<br>
										<a href="#@GeneratedValue">@GeneratedValue</a><br>
										<br>
										<a href="#@SequenceGenerator">@SequenceGenerator</a><br>
										<br>
										<a href="#@TableGenerator">@TableGenerator</a></td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">Direct
											Mappings</td>
										<td style="border: 1px solid #ccc; padding: 5px;">By
											default, Guzz JPA automatically configures a Basic mapping
											for most Java primitive types, wrappers of the primitive
											types, and enums. <br>
										<br>Use these annotations to fine-tune how your database
											implements these mappings.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@Basic">@Basic</a><br>
										<br>
										<a href="#@Enumerated">@Enumerated</a><br>
										<br>
										<a href="#@Temporal">@Temporal</a> (not supported)<br>
										<br>
										<a href="#@Lob">@Lob</a> (not supported)<br>
										<br>
										<a href="#@Transient">@Transient</a></td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Composition</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Some
											objects cannot exist on their own, but can only be embedded
											within owning entities.<br>
										<br>Use these annotations to specify objects that are
											embedded and to override how they are mapped in the owning
											entity&#x27;s table.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@AttributeOverride">@AttributeOverride</a><br>
										<br>
										<a href="#@AttributeOverrides">@AttributeOverrides</a></td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Inheritance</td>
										<td style="border: 1px solid #ccc; padding: 5px;">By
											default, Guzz JPA assumes that all persistent fields are
											defined by a single entity class. <br>
										<br>Use these annotations if your entity class inherits
											some or all persistent fields from one or more superclasses.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="#@MappedSuperclass">@MappedSuperclass</a></td>
									</tr>
								</table>
								</p>
								<h3>
									<a name="@"></a>@AttributeOverride<a href="#@"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA automatically assumes that a
									subclass inherits both persistent properties and their basic
									mappings as defined in a mapped superclass.</p>
								<p>
									Use the @AttributeOverride annotation to customize a basic
									mapping inherited from a <a href="#@MappedSuperclass">#@MappedSuperclass</a>
									to change the <a href="#@Column">#@Column</a> associated with
									the field or property.
								</p>
								<p>
									If you have more than one @AttributeOverride change to make,
									you must use <a href="#@AttributeOverrides">#@AttributeOverrides</a>.
								</p>
								<p>
									Table 1-4 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/AttributeOverride.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-4 @AttributeOverride Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											name of the field or property defined in the embedded object
											or mapped superclass.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">column</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Required
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The <a
											href="#@Column">#@Column</a> that is being mapped to the
											persistent attribute. <br>
										<br>The mapping type will remain the same as is defined
											in the embeddable class or mapped superclass.
										</td>
									</tr>
								</table>
								</p>
								<p>
									Example 1-5 shows how to use @AttributeOverride in the entity
									subclass to override the <a href="#@Column">#@Column</a>
									defined (by default) in the <a href="#@MappedSuperclass">#@MappedSuperclass</a>
									Employee for the basic mapping to id.
								</p>
								<p>With the @AttributeOverride annotation, the
									PartTimeEmployee table would have the id attribute mapped to
									the PTEMP_ID column. Other entity subclasses of Employee would
									inherit the default mapping to the ID column.</p>
								<p>
									<strong>Example 1-4 @MappedSuperclass</strong>
								</p>
								<pre class="prettyprint"> @MappedSuperclass
 public class Employee {
	 @Id protected Integer id;
	 ... 
 }</pre>
								<p>
									<strong>Example 1-5 @AttributeOverride</strong>
								</p>
								<pre class="prettyprint">@Entity
@AttributeOverride(name=&quot;id&quot;, column=@Column(name=&quot;PTEMP_ID&quot;))
public class PartTimeEmployee extends Employee {
...
}</pre>
								<h3>
									<a name="@"></a>@AttributeOverrides<a href="#@"
										class="section_anchor"></a>
								</h3>
								<p>
									If you need to specify more than one <a
										href="#@AttributeOverride">#@AttributeOverride</a>, you must
									specify all your attribute overrides using a single
									@AttributeOverrides annotation.
								</p>
								<p>
									Table 1-5 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/AttributeOverrides.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-5 @AttributeOverrides Attributes</strong>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">value</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">To
											specify two or more attribute overrides, set value to an
											array of @AttributeOverride instances (see <a
											href="#@AttributeOverride">#@AttributeOverride</a>).
										</td>
									</tr>
								</table>
								</p>
								<p>Example 1-6 shows how to use this annotation to specify
									two attribute overrides.</p>
								<p>
									<strong>Example 1-6 @AttributeOverrides</strong>
								</p>
								<pre class="prettyprint">@Entity
@AttributeOverrides({
@AttributeOverride(name=&quot;id&quot;, column=@Column(name=&quot;PTEMP_ID&quot;)),
@AttributeOverride(name=&quot;salary&quot;, column=@Column(name=&quot;SAL&quot;))
}
public class PartTimeEmployee extends Employee {
	...
}</pre>
								<h3>
									<a name="@Basic"></a>@Basic<a href="#@Basic"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA automatically configures a @Basic
									mapping for most Java primitive types, wrappers of the
									primitive types, and enums.</p>
								<p>Use the @Basic annotation to configure the fetch type to
									LAZY.</p>
								<p>
									Table 1-6 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Basic.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-6 @Basic Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">fetch</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: FetchType.EAGER. By default, Guzz JPA uses a fetch
											type of EAGER: this is a requirement on Guzz JPA runtime that
											data must be eagerly fetched.<br>
										<br>If this is inappropriate for your application or a
											particular persistent field, set fetch to FetchType.LAZY:
											this is a hint that data should be fetched lazily when it is
											first accessed (if possible). For more information, see
											&quot;Lazy Loading&quot; in the <i>Guide</i>.
										</td>
									</tr>
								</table>
								</p>
								<p>Example 1-7 shows how to use this annotation to specify a
									fetch type of LAZY for a basic mapping.</p>
								<p>
									<strong>Example 1-7 @Basic</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Book implements Serializable {
...
@Basic(fetch=LAZY)
protected String toc;
...
}</pre>
								<h3>
									<a name="@Column"></a>@Column<a href="#@Column"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA assumes that each of an
									entity&#x27;s persistent attributes is stored in a database
									table column whose name matches that of the persistent field or
									property.</p>
								<p>Use the @Column annotation:
								<ul>
									<li>to associate a persistent attribute with a different
										name if the default column name is awkward, incompatible with
										a pre-existing data model, or invalid as a column name in your
										database</li>
									<li>to fine-tune the characteristics of a column in your
										database</li>
								</ul>
								</p>
								<p>
									Table 1-7 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Column.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-7 @Column Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: Guzz JPA assumes that each of an entity&#x27;s
											persistent attributes is stored in a database table column
											whose name matches that of the persistent field or property.<br>
										<br>To specify an alternative column name, set name to
											the String column name you want.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">unique</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Not
											supported.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											nullable</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Not
											supported.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											insertable</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: true. <br>
										<br>By default, Guzz JPA assumes that all columns are
											always included in SQL INSERT statements. <br>
										<br>If this column should not be included in these
											statements, set insertable to false.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">updatable</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: true. <br>
										<br>By default, Guzz JPA assumes that a column is always
											included in SQL UPDATE statements. <br>
										<br>If this column should not be included in these
											statements, set updatable to false.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											columnDefinition</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Not
											supported. You have to create your table on your own.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">table</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">length</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											precision</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">scale</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported.</td>
									</tr>
								</table>
								</p>
								<p>Example 1-8 shows how to use this annotation to make Guzz
									JPA persist salary to column SAL in secondary table EMP_SAL. By
									default, Guzz JPA persists salary to column salary in primary
									table EMPLOYEE.</p>
								<p>
									<strong>Example 1-8 @Column</strong>
								</p>
								<pre class="prettyprint">@Entity
@SecondaryTable(name=&quot;EMP_SAL&quot;)
public class Employee implements Serializable {
...
@Column(name=&quot;SAL&quot;, table=&quot;EMP_SAL&quot;)
private Long salary;
...
}</pre>
								<h3>
									<a name="@Entity"></a>@Entity<a href="#@Entity"
										class="section_anchor"></a>
								</h3>
								<p>Use the @Entity annotation to designate a plain old Java
									object (POJO) class as an entity and make it eligible for JPA
									services. You must designate a POJO class as an entity before
									you can use any other JPA annotations.</p>
								<p>
									Table 1-11 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Entity.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-11 @Entity Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported. Use org.guzz.annotations.Entity to specify the
											business name instead.</td>
									</tr>
								</table>
								</p>
								<p>Example 1-18 shows how to use this annotation.</p>
								<p>
									<strong>Example 1-18 @Entity</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Employee implements Serializable {
	...
}</pre>
								<h3>
									<a name="@Enumerated"></a>@Enumerated<a href="#@Enumerated"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA persists the ordinal values of
									enumerated constants.</p>
								<p>Use the @Enumerated annotation to specify whether Guzz
									JPA should persist ordinal or String values of enumerated
									constants if the String value suits your application
									requirements or to match an existing database schema.</p>
								<p>
									This annotation can be used with <a href="#@Basic@Basic">#@Basic@Basic</a>.
								</p>
								<p>
									Table 1-14 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Enumerated.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-14 @Enumerated Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">value</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: EnumType.ORDINAL.<br>
										<br>By default, Guzz JPA assumes that for a property or
											field mapped to an enumerated constant, the ordinal value
											should be persisted. <br>
										<br>In Example 1-26, the ordinal value of EmployeeStatus
											is written to the database when Employee is persisted.<br>
										<br>If you want the String value of the enumerated
											constant persisted, set value to EnumType.STRING.
										</td>
									</tr>
								</table>
								</p>
								<p>Given the enumerated constants in Example 1-25, Example
									1-26 shows how to use this annotation to specify that the
									String value of SalaryRate should be written to the database
									when Employee is persisted. By default, the ordinal value of
									EmployeeStatus is written to the database.</p>
								<p>
									<strong>Example 1-25 Enumerated Constants</strong>
								</p>
								<pre class="prettyprint">public enum EmployeeStatus {FULL_TIME, PART_TIME, CONTRACT}
public enum SalaryRate {JUNIOR, SENIOR, MANAGER, EXECUTIVE}</pre>
								<p>
									<strong>Example 1-26 @Enumerated</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Employee {
	...

	public EmployeeStatus getStatus() {
    ...
    }

	@Enumerated(STRING)
	public SalaryRate getPayScale() {
	...   
	}

	...
}</pre>
								<h3>
									<a name="@"></a>@GeneratedValue<a href="#@"
										class="section_anchor"></a>
								</h3>
								<p>
									By default, the application is responsible for supplying and
									setting entity identifiers (see <a href="#@Id@Id">#@Id@Id</a>).
								</p>
								<p>Use the @GeneratedValue annotation if you want Guzz JPA
									to provide and manage entity identifiers.</p>
								<p>
									Table 1-16 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/GeneratedValue.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-16 @GeneratedValue Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											strategy</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: GenerationType.AUTO.By default, Guzz JPA chooses the
											type of primary key generator that is most appropriate for
											the underlying database.If you feel that another generator
											type is more appropriate for your database or application,
											set strategy to the GeneratorType you want:<br>
										<br> IDENTITY - specify that Guzz JPA use a database
											identity column<br>
										<br> AUTO - specify that Guzz JPA should choose a primary
											key generator that is most appropriate for the underlying
											database.<br>
										<br> SEQUENCE - specify that Guzz JPA use a database
											sequence (see <a
											href="#@SequenceGenerator)&lt;br&gt;&lt;br&gt;">TABLE -
												specify that Guzz JPA assign primary keys for the entity
												using an underlying database table to ensure uniqueness (see
												[#@TableGenerator</a>)<br>
										<br>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											generator</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default:Guzz JPA assigns a name to the primary key generator
											it selects. <br>
										<br>If this name is awkward, a reserved word,
											incompatible with a pre-existing data model, or invalid as a
											primary key generator name in your database, set generator to
											the String generator name you want to use. <br>
										<br>If you want to use a expanded Generator in guzz, set
											the generator name you want to use, and defined a
											@org.guzz.annotations.GenericGenerator with that name.
										</td>
									</tr>
								</table>
								</p>
								<p>Example 1-33 shows how to use this annotation to tell
									Guzz JPA to use a primary key generator of type
									GeneratorType.SEQUENCE named CUST_SEQ.</p>
								<p>
									<strong>Example 1-33 @GeneratedValue</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Employee implements Serializable {
	...
	@Id
	@GeneratedValue(strategy=SEQUENCE, generator=&quot;CUST_SEQ&quot;)
	@Column(name=&quot;CUST_ID&quot;)
	public Long getId() {
			return id;
	}

	...
}</pre>
								<h3>
									<a name="@Id"></a>@Id<a href="#@Id" class="section_anchor"></a>
								</h3>
								<p>Use the @Id annotation to designate one or more
									persistent fields or properties as the entity&#x27;s primary
									key.</p>
								<p>
									This annotation has no attributes. For more details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Id.html"
										rel="nofollow">API</a>.
								</p>
								<p>Example 1-34 shows how to use this annotation to
									designate persistent field empID as the primary key of the
									Employee table.</p>
								<p>
									<strong>Example 1-34 @Id</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Employee implements Serializable {
	@Id
	private int empID;
	...
}</pre>
								<h3>
									<a name="@Lob"></a>@Lob<a href="#@Lob" class="section_anchor"></a>
								</h3>
								<p>
									@Lob is <strong>not</strong> supported in guzz.
								</p>
								<p>For a Clob, use @org.guzz.annotations.Column, and set
									type to &quot;clob&quot;.</p>
								<p>For a Blob, use @org.guzz.annotations.Column, and set
									type to &quot;blob&quot;.</p>
								<h3>
									<a name="@"></a>@MappedSuperclass<a href="#@"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA assumes that all the persistent
									fields of an entity are defined in that entity.</p>
								<p>Use the @MappedSuperclass annotation to designate a
									superclass from which your entity class inherits persistent
									fields. This is a convenient pattern when multiple entity
									classes share common persistent fields or properties.</p>
								<p>
									You can use the <a href="#@AttributeOverride">#@AttributeOverride</a>
									annotation in the subclass to override the superclass&#x27;s
									mapping configuration.
								</p>
								<p>
									This annotation has no attributes. For more details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/EmbeddableSuperclass.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									Example 1-51 shows how to use this annotation to specify
									Employee as a mapped superclass. Example 1-52 shows how to
									extend this superclass in an entity and how to use <a
										href="#@AttributeOverride">#@AttributeOverride</a> in the
									entity class to override configuration made in the superclass.
								</p>
								<p>
									<strong>Example 1-51 @MappedSuperclass</strong>
								</p>
								<pre class="prettyprint">@MappedSuperclass
public class Employee {
	@Id
	protected Integer empId;

	protected Integer version;
	...
}</pre>
								<p>
									<strong>Example 1-52 Extending a @MappedSuperclass</strong>
								</p>
								<pre class="prettyprint">@Entity
@AttributeOverride(name=&quot;address&quot;, column=@Column(name=&quot;ADDR_ID&quot;))
public class PartTimeEmployee extends Employee {

	@Column(name=&quot;WAGE&quot;)
	protected Float hourlyWage;
	...
}</pre>
								<h3>
									<a name="@"></a>@SequenceGenerator<a href="#@"
										class="section_anchor"></a>
								</h3>
								<p>
									If you use the <a href="#@GeneratedValue">#@GeneratedValue</a>
									annotation to specify a primary key generator of type
									SEQUENCE(create the sequence in the database yourself.), then
									you can use the @SequenceGenerator annotation to fine tune this
									primary key generator to:
								<ul>
									<li>change the allocation size to match your application
										requirements or database performance parameters</li>
									<li>the initial value is not supported.</li>
									<li>use a pre-defined sequence in an existing data model</li>
								</ul>
								</p>
								<p>
									Table 1-42 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/SequenceGenerator.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-42 @SequenceGenerator Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											name of the SequenceGenerator must match the generator name
											in a GeneratedValue with its strategy set to SEQUENCE.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											sequenceName</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: guzz_sequence. <br>
										<br>If you prefer to use an existing or pre-defined
											sequence or have a specific requirement for the name of the
											sequence, set sequenceName to the String name you want.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											initialValue</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported. Create the sequence yourself.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											allocationSize</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Optional
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">not
											supported. Create the sequence yourself.</td>
									</tr>
								</table>
								</p>
								<p>Example 1-78 shows how to use this annotation to specify
									the allocation size for the SEQUENCE primary key generator
									named CUST_SEQ.</p>
								<p>
									<strong>Example 1-78 @SequenceGenerator</strong>
								</p>
								<pre class="prettyprint">@Entity
public class Employee implements Serializable {
	...
	@Id
	@SequenceGenerator(name=&quot;CUST_SEQ&quot;, allocationSize=25)
	@GeneratedValue(strategy=SEQUENCE, generator=&quot;CUST_SEQ&quot;)
	@Column(name=&quot;CUST_ID&quot;)
	public Long getId() {
		return id;    
	}
	...
}</pre>
								<h3>
									<a name="@Table"></a>@Table<a href="#@Table"
										class="section_anchor"></a>
								</h3>
								<p>By default, Guzz JPA assumes that all the persistent
									fields of an entity are stored in a single database table whose
									name is unqualified name of the entity class.</p>
								<p>Use the @Table annotation to specify the primary table
									associated with an entity if:
								<ul>
									<li>the entity name is awkward, a reserved word,
										incompatible with a pre-existing data model, or invalid as a
										table name in your database</li>
									<li>you need to control what catalog or schema the table
										belongs to</li>
								</ul>
								</p>
								<p>
									Table 1-45 lists the attributes of this annotation. For more
									details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Table.html"
										rel="nofollow">API</a>.
								</p>
								<p>
									<strong>Table 1-45 @Table Attributes</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: Guzz JPA assumes that an entity&#x27;s database
											table has the same name as the entity class. In Example 1-84,
											the default name is Employee. <br>
										<br>If the entity class name is awkward, a reserved word,
											or incompatible with a pre-existing data model, set name to
											the appropriate database table name. In Example 1-84, Guzz
											persists the entity class Employee in the database table
											named EMP.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											catalog</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: Guzz JPA uses whatever the default catalog is for
											your database. <br>
										<br>If the default catalog is inappropriate for your
											application, set the catalog to the String catalog name to
											use.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">schema
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: Guzz JPA uses whatever the default schema is for
											your database. <br>
										<br>If the default schema is inappropriate for your
											application, set the schema to the String schema name to use.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											uniqueConstraints</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">Not
											supported.</td>
									</tr>
								</table>
								</p>
								<p>Example 1-84 shows how to use this annotation to specify
									the primary table name.</p>
								<p>
									<strong>Example 1-84 @Table</strong>
								</p>
								<pre class="prettyprint">@Entity
@Table(name=&quot;EMP&quot;)
public class Employee implements Serializable {
	...
}</pre>
								<h3>
									<a name="@Temporal"></a>@Temporal<a href="#@Temporal"
										class="section_anchor"></a>
								</h3>
								<p>Not supported.</p>
								<p>For to java.sql.Timestamp, use
									@org.guzz.annotations.Column, and set type to
									&quot;datetime&quot; .</p>
								<p>For to java.sql.Date, use @org.guzz.annotations.Column,
									and set type to &quot;date&quot; .</p>
								<p>For to java.sql.Time, use @org.guzz.annotations.Column,
									and set type to &quot;time&quot; .</p>
								<h3>
									<a name="@Transient"></a>@Transient<a href="#@Transient"
										class="section_anchor"></a>
								</h3>
								<p>
									By default, Guzz JPA assumes that all the fields of an entity
									that are neither transient nor static are persistent if the
									data type is one of: Java primitive types, java.lang.String,
									wrappers of the primitive types, java.math.BigInteger,
									java.math.BigDecimal, java.util.Date, java.sql.Blob,
									java.sql.Clob, java.util.Calendar, java.sql.Date,
									java.sql.Time, java.sql.Timestamp, user-defined guzz types,
									byte<a href=""></a>, Byte<a href=""></a>, byte, enum,
									org.guzz.pojo.lob.TranClob and org.guzz.pojo.lob.TranBlob.
								</p>
								<p>Use the @Transient annotation to specify a field or
									property of an entity that is not persistent, for example, a
									field or property that is used at run time but that is not part
									of the entity&#x27;s state.</p>
								<p>Guzz JPA will not persist for a property or field
									annotated as @Transient.</p>
								<p>
									This annotation can be used within classes denoted by <a
										href="#@Entity">#@Entity</a>, <a href="#@MappedSuperclass">#@MappedSuperclass</a>.
								</p>
								<p>
									This annotation has no attributes. For more details, see the <a
										href="http://java.sun.com/javaee/5/docs/api/javax/persistence/Transient.html"
										rel="nofollow">API</a>.
								</p>
								<p>Example 1-87 shows how to use this annotation to specify
									Employee field currentSession as not persistent. Guzz JPA will
									not persist this field.</p>
								<p>
									<strong>Example 1-87 @Transient</strong>
								</p>
								<pre class="prettyprint">@Entity public class Employee {
	@Id int id;    
	@Transient Session currentSession;   
	
	...

}</pre>
								<h2>
									<a name="Table_2-1_Guzz_extended_annotations"></a>Table 2-1
									Guzz extended annotations<a
										href="#Table_2-1_Guzz_extended_annotations"
										class="section_anchor"></a>
								</h2>
								<h3>
									<a name="@org.guzz.annotations.Entity"></a>@org.guzz.annotations.Entity<a
										href="#@org.guzz.annotations.Entity" class="section_anchor"></a>
								</h3>
								<p>Use guzz Entity to enchance a domain class to a business
									domain class.</p>
								<p>
									<strong>Table 2-2 GuzzEntity</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											businessName</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">A
											unique name referenced to the domain class.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											interpreter</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">the
											interpretor for the domain class.</td>
									</tr>
								</table>
								</p>
								<p>Example 2-3 shows how to use this annotation to specify
									the business&#x27;s name.</p>
								<p>
									<strong>Example 2-3 @GuzzEntity</strong>
								</p>
								<pre class="prettyprint">@javax.persistence.Entity
@org.guzz.annotations.Entity(businessName=&quot;comment&quot;)
public class Comment {
	....
}</pre>
								<h3>
									<a name="@org.guzz.annotations.Table"></a>@org.guzz.annotations.Table<a
										href="#@org.guzz.annotations.Table" class="section_anchor"></a>
								</h3>
								<p>
									<strong>Table 2-4 GuzzTable</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											name of the table. Defaults to the <a href="#@Table">@Table</a>&#x27;s
											name.<br>
										<br>For simpifying annotation when you don&#x27;t want to
											write <a href="#@Table">@Table</a>.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											dbGroup</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: the &#x27;default&#x27; database group. <br>
										<br>The database group to store the table.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">shadow
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: no shadow.<br>
										<br>The policy to split the table.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											dynamicUpdate</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Default: false. <br>
										<br>If you only want to update the changed properties in
											update() operation, set this to true.
										</td>
									</tr>
								</table>
								</p>
								<p>Example 2-5 shows how to use this annotation to specify
									the primary table name.</p>
								<p>
									<strong>Example 2-5 @GuzzTable</strong>
								</p>
								<pre class="prettyprint">@javax.persistence.Entity
@org.guzz.annotations.Entity(businessName = &quot;comment&quot;)
@Table(name=&quot;TB_COMMENT&quot;, shadow=CommentShadowView.class, dynamicUpdate=false, dbGroup=&quot;commentDB&quot;)
public class Comment {
	....
}</pre>
								<h3>
									<a name="@org.guzz.annotations.Column"></a>@org.guzz.annotations.Column<a
										href="#@org.guzz.annotations.Column" class="section_anchor"></a>
								</h3>
								<p>
									Use Guzz Column to enchance the <a href="#@Column">@Column</a>
									annotation.
								</p>
								<p>
									<strong>Table 2-6 GuzzColumn</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											nullValue</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											value returned when the stored value in the database is null.
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">loader
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											user-defined loader to fetch the property&#x27;s value.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">type</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">The
											data type of the column. <br></br>eg:string, int, varchar,
											TranBlob
										</td>
									</tr>
								</table>
								</p>
								<p>Example 2-7 shows how to use this annotation to specify
									the primary table name.</p>
								<p>
									<strong>Example 2-7 @GuzzColumn</strong>
								</p>
								<pre class="prettyprint">@javax.persistence.Entity
@org.guzz.annotations.Entity(businessName=&quot;userInfo&quot;)
@org.guzz.annotations.Table(name=&quot;TB_USER_INFO&quot;)
public class UserInfo {	

	@javax.persistence.Id
	@javax.persistence.Column(name=&quot;pk&quot;)
	private int id ;	

	@javax.persistence.Basic(fetch=FetchType.LAZY)
	@org.guzz.annotations.Column(loader = org.guzz.pojo.loader.TwoPhaseClobDataLoader.class, type=&quot;clob&quot;)
	private TranClob aboutMe ;

	....
}</pre>
								<h3>
									<a name="@org.guzz.annotations."></a>@org.guzz.annotations.GenericGenerator<a
										href="#@org.guzz.annotations." class="section_anchor"></a>
								</h3>
								<p>GenericGenerator is used to expand the JPA&#x27;s four id
									generators.</p>
								<p>Use this if JPA&#x27;s standard Id Generator doesn&#x27;t
									meet your needs.</p>
								<p>Since the definition of primary key generation strategy
									by @GenericGenerator achieve, guzz in JPA based on the
									expansion can be used like the way guzz introduced to generate
									unique primary key strategy is to add @GenericGenerator
									through.</p>
								<p>For example, JPA standard usage:</p>
								<pre class="prettyprint">@Id
@GeneratedValue(GenerationType.AUTO)</pre>
								<p>Guzz can be used on the specific use to achieve the
									following:</p>
								<pre class="prettyprint">@GeneratedValue(generator = &quot;paymentableGenerator&quot;)  
@GenericGenerator(name = &quot;paymentableGenerator&quot;, strategy = &quot;assigned&quot;)</pre>
								<p>
									<strong>Table 2-8 GuzzGenericGenerator</strong>
								</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">unique
											generator name</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											strategy</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Generator strategy either a predefined Hibernate strategy or
											a fully qualified class name.</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											parameters</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Optional generator parameters</td>
									</tr>
								</table>
								</p>
								<p>Example 2-9 shows how to use this annotation to specify
									the primary table name.</p>
								<p>
									<strong>Example 2-9 @GuzzGenericGenerator</strong>
								</p>
								<pre class="prettyprint">@Entity
@org.guzz.annotations.Entity(businessName=&quot;mailUid&quot;)
@Table(name=&quot;tb_mailUid&quot;)
@GenericGenerator(name = &quot;assignedGen&quot;, strategy = &quot;assigned&quot;)
public class MailUid {
	
	@Id
	@GeneratedValue(generator=&quot;assignedGen&quot;)
	@Column(name=&quot;m_mailUid&quot;)
	private String mailUid ;
	....
}</pre>
								<h3>
									<a name="@org.guzz.annotations."></a>@org.guzz.annotations.GenericGenerators<a
										href="#@org.guzz.annotations." class="section_anchor"></a>
								</h3>
								<p>A collection of @org.guzz.annotations.GenericGenerator.</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">value</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Generators</td>
									</tr>
								</table>
								</p>
								<h3>
									<a name="@org.guzz.annotations.Parameter"></a>@org.guzz.annotations.Parameter<a
										href="#@org.guzz.annotations.Parameter" class="section_anchor"></a>
								</h3>
								<p>Parameter for GenericGenerator (basically key/value
									pattern).</p>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Attribute</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Required</strong>
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><strong>Description</strong>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">name</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">key</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">value</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											Required</td>
										<td style="border: 1px solid #ccc; padding: 5px;">value</td>
									</tr>
								</table>
								</p>
								<p>for example:</p>
								<pre class="prettyprint">@GeneratedValue(generator = &quot;paymentableGenerator&quot;)
@GenericGenerator(name = &quot;paymentableGenerator&quot;, strategy = &quot;seqhilo&quot;, 
         parameters = { @Parameter(name = &quot;max_lo&quot;, value = &quot;5&quot;), @Parameter(name = &quot;sequence&quot;, value = &quot;seq_pmg&quot;) })
</pre>
								<h2>
									<a name=""></a>IndexOfAnnotations
								</h2>
								<ul>
									<li>A</li>
									<ol>
										<li><a href="#@AttributeOverride">@AttributeOverride</a>
										</li>
										<li><a href="#@AttributeOverrides">@AttributeOverrides</a>
										</li>
									</ol>
									<li>B</li>
									<ol>
										<li><a href="#@Basic">@Basic</a></li>
									</ol>
									<li>C</li>
									<ol>
										<li><a href="#@Column">@Column</a></li>
										<li><a href="#@org.guzz.annotations.Column">@org.guzz.annotations.Column</a>
										</li>
									</ol>
									<li>E</li>
									<ol>
										<li><a href="#@Entity">@Entity</a></li>
										<li><a href="#@org.guzz.annotations.Entity">@org.guzz.annotations.Entity</a>
										</li>
										<li><a href="#@Enumerated">@Enumerated</a></li>
									</ol>
									<li>G</li>
									<ol>
										<li><a href="#@GeneratedValue">@GeneratedValue</a></li>
										<li><a href="#@org.guzz.annotations.GenericGenerator">@org.guzz.annotations.GenericGenerator</a>
										</li>
										<li><a href="#@org.guzz.annotations.GenericGenerators">@org.guzz.annotations.GenericGenerators</a>
										</li>
										<li><a href="#@org.guzz.annotations.Parameter">@org.guzz.annotations.Parameter</a>
										</li>
									</ol>
									<li>I</li>
									<ol>
										<li><a href="#@Id">@Id</a></li>
									</ol>
									<li>L</li>
									<ol>
										<li><a href="#@Lob">@Lob</a></li>
									</ol>
									<li>M</li>
									<ol>
										<li><a href="#@MappedSuperclass">@MappedSuperclass</a></li>
									</ol>
									<li>S</li>
									<ol>
										<li><a href="#@SequenceGenerator">@SequenceGenerator</a>
										</li>
									</ol>
									<li>T</li>
									<ol>
										<li><a href="#@Table">@Table</a></li>
										<li><a href="#@TableGenerator">@TableGenerator</a></li>
										<li><a href="#@Temporal">@Temporal</a></li>
										<li><a href="#@Transient">@Transient</a></li>
									</ol>
								</ul>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>
