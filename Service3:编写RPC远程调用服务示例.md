<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="远程服务编写与配置示例"></a>远程服务编写与配置示例<a href="#远程服务编写与配置示例"
										class="section_anchor"></a>
								</h2>
								假设我们提供一个管理员身份验证的远程RPC服务，用于检查管理员帐号是否正确，以及其所拥有的权限。
								<p>对外暴露的接口如下：</p>
								<pre class="prettyprint">
public interface AdminUserService {

	/**检查用户名和密码是否匹配*/
	public boolean checkAdminUser(String userName, String password) ;
	
	/**根据用户名获取管理员对象*/
	public AdminUser getUser(String userName) ;
	
	public List getAvailableAuthGroups() ;
	
}

/**
 * 管理员对象。
 */
public class AdminUser implements Serializable {
	
	private String userName ;
	
	private String nickName ;
		
	private String email ;
	
	private String[] authGroups ;

	.....
}</pre>
								<p></p>
								<h2>
									<a name="服务器端实现"></a>服务器端实现<a href="#服务器端实现"
										class="section_anchor"></a>
								</h2>
								在服务器端实现此接口，读取数据库等完成实际操作。
								<pre class="prettyprint">
public class AdminUserStubImpl implements AdminUserStub {
	
	private IUserAdminManager userAdminManager ;
	
	private IUserAuthGroupManager userAuthGroupManager ;

	public boolean checkAdminUser(String userName, String password) {
		if(StringUtil.isEmpty(password)){
			return false ;
		}
		
		UserAdmin admin = this.userAdminManager.getUserAdmin(userName) ;
		if(admin == null){
			return false ;
		}
		
		return password.equals(admin.getPassword());
	}

	public AdminUser getUser(String userName) {
		UserAdmin admin = this.userAdminManager.getUserAdmin(userName) ;
		if(admin == null){
			return null ;
		}
		
		AdminUser user = new AdminUser() ;
		user.setAuthGroups(new String[]{admin.getAuthGroup()}) ;
		user.setEmail(admin.getEmail()) ;
		user.setNickName(admin.getNickName()) ;
		user.setUserName(admin.getUserName()) ;
		
		return user ;
	}
	
	public List getAvailableAuthGroups(){
		List&lt;UserAuthGroup&gt; gs = this.userAuthGroupManager.listAllUserAuthGroups() ;
		
		LinkedList list = new LinkedList() ;
		
		for(UserAuthGroup g: gs){
			AdminAuth aa = new AdminAuth() ;
			aa.setAuthName(g.getAuthName()) ;
			aa.setShowName(g.getShowName()) ;
			
			list.addLast(aa) ;
		}
		
		return list ;
	}

	public IUserAdminManager getUserAdminManager() {
		return userAdminManager;
	}

	public void setUserAdminManager(IUserAdminManager userAdminManager) {
		this.userAdminManager = userAdminManager;
	}

	public IUserAuthGroupManager getUserAuthGroupManager() {
		return userAuthGroupManager;
	}

	public void setUserAuthGroupManager(IUserAuthGroupManager userAuthGroupManager) {
		this.userAuthGroupManager = userAuthGroupManager;
	}

}
</pre>
								<p>配置到spring的applicationContext.xml中，注入需要的持久层bean等。</p>
								<pre class="prettyprint">
&lt;bean id=&quot;adminUserService&quot; class=&quot;org.guzz.service.user.server.AdminUserStubImpl&quot;&gt;
    	&lt;property name=&quot;userAdminManager&quot; ref=&quot;userAdminManager&quot; /&gt;
    	&lt;property name=&quot;userAuthGroupManager&quot; ref=&quot;userAuthGroupManager&quot; /&gt;
&lt;/bean&gt;
</pre>
								<p>在spring的dispatch-servlet.xml中，将 adminUserService
									远程服务以HTTP请求的方式暴露出去。</p>
								<pre class="prettyprint">
&lt;bean name=&quot;/adminUserService&quot; class=&quot;org.phprpc.spring.remoting.PHPRPC_Exporter&quot;&gt;
	  &lt;property name=&quot;service&quot; ref=&quot;adminUserService&quot;/&gt;
	  &lt;property name=&quot;serviceInterface&quot; value=&quot;org.guzz.service.user.impl.AdminUserStub&quot;/&gt;
&lt;/bean&gt;
</pre>
								<p>
									这里以PHPRPC协议方式暴露，如果用其他协议请参看spring文档： <a
										href="http://static.springsource.org/spring/docs/2.0.x/reference/remoting.html"
										rel="nofollow">http://static.springsource.org/spring/docs/2.0.x/reference/remoting.html</a>
									。
								</p>
								<p>例如使用hessian，就是把上面的class属性值换成“org.springframework.remoting.caucho.HessianServiceExporter”
									等。</p>
								<p>
									启动服务器端，假设 /adminUserService 的外部访问地址为： <a
										href="http://myhost.com/services/adminUserService"
										rel="nofollow">http://myhost.com/services/adminUserService</a>
								</p>
								<h2>
									<a name="（通用模式）客户端的编写"></a>（通用模式）客户端的编写<a href="#（通用模式）客户端的编写"
										class="section_anchor"></a>
								</h2>
								<p>编写客户端服务，调用远程的phprpc协议暴露的服务：</p>
								<pre class="prettyprint">public class AdminUserServiceClientImpl extends AbstractRPCService implements AdminUserService {
	
	private AdminUserStub stub ;

	public boolean checkAdminUser(String userName, String password) {
		return stub.checkAdminUser(userName, password) ;
	}

	public AdminUser getUser(String userName) {
		return stub.getUser(userName) ;
	}
	
	public List getAvailableAuthGroups(){
		return stub.getAvailableAuthGroups() ;
	}

	public boolean configure(ServiceConfig[] scs) {		
		if(super.configure(scs)){
			stub = (AdminUserStub) remoteRPCProxy.getRemoteStub(AdminUserStub.class) ;
			return true ;
		}else {
			log.warn(&quot;AdminUserService is not started. no configuration found.&quot;) ;
			return false ;
		}
	}

	public boolean isAvailable() {
		return super.isAvailable() &amp;&amp; stub != null ;
	}
}

public interface AdminUserStub {

	/**检查用户名和密码是否匹配*/
	public boolean checkAdminUser(String userName, String password) ;
	
	/**根据用户名获取管理员对象*/
	public AdminUser getUser(String userName) ;
	
	public List getAvailableAuthGroups() ;
	
}
</pre>
								<p>配置到客户端服务到 guzz.xml 中：</p>
								<pre class="prettyprint">&lt;service name=&quot;adminUserService&quot; configName=&quot;fundAdminUserServiceClient&quot; class=&quot;org.guzz.service.user.impl.AdminUserServiceClientImpl&quot; /&gt;</pre>
								<p>在properties文件增加此服务的详细配置：</p>
								<pre class="prettyprint">[fundAdminUserServiceClient]
rpc.protocol=phprpc
rpc.serviceURL= http://myhost.com/services/adminUserService</pre>
								<p>服务已经配置完毕，在applicationContext.xml中将服务导出为spring的bean，方便spring进行注入：
								</p>
								<pre class="prettyprint">
&lt;bean id=&quot;adminUserService&quot; class=&quot;org.guzz.web.context.spring.GuzzServiceFactoryBean&quot;&gt; 
	&lt;property name=&quot;serviceName&quot; value=&quot;adminUserService&quot; /&gt; 
&lt;/bean&gt;
</pre>
								<p>这时，在spring中，就可以用名称为 adminUserService，类型为“public interface
									AdminUserService ” 的bean进行操作了。</p>
								<h2>
									<a name="使用自动代理，实现客户端"></a>使用自动代理，实现客户端<a href="#使用自动代理，实现客户端"
										class="section_anchor"></a>
								</h2>
								<p>对于一般的远程RPC调用，guzz内置了自动代理方式封装远程调用的接口。 例如对于上面的例子，首先在
									guzz.xml 中声明服务：</p>
								<pre class="prettyprint">
&lt;service name=&quot;adminUserService&quot; configName=&quot;fundAdminUserServiceClient&quot; class=&quot;org.guzz.service.core.impl.RPCServiceImpl&quot; /&gt;
</pre>
								<p>注意service的class已经换成了guzz内置的实现类：org.guzz.service.core.impl.RPCServiceImpl
								</p>
								<p>修改properties文件，增加详细配置：</p>
								<pre class="prettyprint">
[fundAdminUserServiceClient]
rpc.protocol=phprpc
rpc.serviceInterface=org.guzz.service.user.AdminUserService
rpc.serviceURL=http://services.guzz.org/service/adminUserService
</pre>
								<p>与上面的通用方式对比，增加一个新的配置项 rpc.serviceInterface，用于指定要自动代理的服务接口。
								</p>
								<p>至此，就完成了org.guzz.service.user.AdminUserService
									服务的配置。如果使用spring，可以用下面的方式把此服务导出为bean来使用：</p>
								<pre class="prettyprint">
&lt;bean id=&quot;adminUserService&quot; class=&quot;org.guzz.web.context.spring.GuzzServiceFactoryBean&quot;&gt; 
	&lt;property name=&quot;serviceName&quot; value=&quot;adminUserService&quot; /&gt; 
&lt;/bean&gt;
</pre>
								<p>导出的 adminUserService bean 的java类型为 rpc.serviceInterface
									参数指定的 org.guzz.service.user.AdminUserService。</p>
							</div>
						</div>
					</td>
				<tr>
			</table>
</div>