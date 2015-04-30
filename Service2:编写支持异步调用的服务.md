						<div id="wikicontent">
							<div class="vt" id="wikimaincol">
								<h2>
									<a name="异步服务介绍"></a>异步服务介绍<a href="#异步服务介绍"
										class="section_anchor"></a>
								</h2>
								异步调用服务是指服务在执行的同时，不阻塞当前线程的继续执行，当服务的计算完成时，再返回给当前线程使用，实现并行计算。guzz异步服务基于JDK5的concurrent包实现，异步服务实际上是将服务转交给1个线程池完成计算。线程池最大最小线程数，以及等待队列数都可以通过guzz标准的服务配置进行调整。
								guzz的服务是一个接口，如果不使用默认提供的异步服务支持，也可以自己实现一套。
								<h2>
									<a name="异步服务原理与应用场景"></a>异步服务原理与应用场景<a href="#异步服务原理与应用场景"
										class="section_anchor"></a>
								</h2>
								假设程序需要跨越网络读取3个服务器数据，按照传统模式，需要1个1个的进行网络阻塞读取，线性执行，操作总时间为3个网络服务需要时间之和。
								使用异步服务时，应用依旧顺序的调用3个网络服务，但返回的不是直接结果，而是<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>对象。用户需要从<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>中读取实际结果时才能真正的获取数据。在应用返回<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>的同时，后台进程将会并行的读取3个网络服务资源，并存储到<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>中，这样3个网络服务就完成了并行操作，实际网络操作时间为3个网络服务中最慢的1个。
								<h2>
									<a name="异步服务设计"></a>异步服务设计<a href="#异步服务设计"
										class="section_anchor"></a>
								</h2>
								异步服务设计主要有2个用途，1个是改进现有类库，1个是编写新的异步api。
								改进现有类库：目前大部分的网络类库都是同步阻塞的，可以将这些类库通过guzz异步服务薄薄的封装一次，按照异步来使用。例如对常用的memcached客户端进行封装。这种效果是非常明显的，比如著名的spymemcached客户端，仅仅提供了单线程的异步调用，性能就获得了巨大的提升（参看spymemcached
								wiki评论）。
								<h2>
									<a name="异步服务编写"></a>异步服务编写<a href="#异步服务编写"
										class="section_anchor"></a>
								</h2>
								异步调用一般为远程调用，分为2类。一类是通过底层的Socket等接口进行自定义协议式调用，另一类为RPC远程方法调用。
								<h3>
									<a name="自定义协议式调用"></a>自定义协议式调用<a href="#自定义协议式调用"
										class="section_anchor"></a>
								</h3>
								编写一个服务实现类，继承org.guzz.service.AbstractRemoteService
								<tt>&lt;T&gt;</tt>
								，其中T为结果返回类型。在实现自身服务方法时，如果需要远程调用，则通过调用父类（AbstractRemoteService）的
								<pre class="prettyprint">public FutureResult&lt;T&gt; sumbitTask(FutureDataFetcher&lt;T&gt; fetcher)</pre>
								返回<a href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>对象即可。<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>为异步调用结果的接口，可以通过此对象，在未来需要用到结果时读取结果数据。
								上面的方法，传入了一个FutureDataFetcher引用，定义如下：
								<pre class="prettyprint">package org.guzz.service;

public interface FutureDataFetcher&lt;T&gt; extends java.util.concurrent.Callable&lt;T&gt;{		
	public T getDefaultData() ;
}</pre>
								<p>FutureDataFetcher有2个方法：</p>
								public T call() throws Exception ;
								真正进行远程或费时操作的调用，如建立memcached连接并执行缓存操作等。 public T getDefaultData()
								; 在调用出错、或者任务取消时返回给调用者的默认值。有时候调用者希望忽略异常（避免烦人的try
								catch），使用默认值代替真正的结果，或使用默认值确定调用是否出错时使用。
								<p>AbstractRemoteService内部通过JDK
									concurrent包的ExecutorService执行异步调用，使用的服务需要注入org.guzz.service.core.impl.JDK5ExecutorServiceImpl来设置ExecutorService。如：
								</p>
								<pre class="prettyprint">&lt;service name=&quot;executorService&quot; configName=&quot;jdk5ExecutorService&quot; class=&quot;org.guzz.service.core.impl.JDK5ExecutorServiceImpl&quot; /&gt;	

&lt;service name=&quot;yourService&quot; dependsOn=&quot;executorService&quot; configName=&quot;yourServiceConf&quot; class=&quot;your service&#x27;s class name&quot; /&gt;	</pre>
								然后可以通过以下参数调整ExecutorService的线程池参数：
								<p></p>
								<pre class="prettyprint">[jdk5ExecutorService]
#最少线程数
corePoolSize=5

#最大线程数
maxPoolSize=50

#线程空闲最大时间（单位：毫秒），超出空闲时间的线程将被停掉，直到总线程数降到corePoolSize为止。
keepAliveMilSeconds=60000

#没有空闲线程时，任务排队队列最大程度
queueSize=2048</pre>
								上面属性给的值为不配置时的默认值。 多个异步服务可以共用一个ExecutorService。
								<p>
									<strong>TIPS*：AbstractRemoteService虽然名字上有Remote，但和“远程”调用无关；AbstractRemoteService本身并不依赖网络，可以用于本地需要异步执行的操作。
									</strong>
								</p>
								<h3>
									<a name="RPC远程方法调用"></a>RPC远程方法调用<a href="#RPC远程方法调用"
										class="section_anchor"></a>
								</h3>
								RPC(Remote Procedure
								Call)，人如其名，是指使用RMI、hessian、phprpc之类的框架，实现通过调用本地接口(stub)来完成远程实际方法的调用。在调用时，使用者仿佛就是在调用普通的方法，但实际上，这些方法只是一些代理的空方法，他们会把参数序列化然后通过某种网络协议（如http）传给远程的机器，在远程的机器上真正的执行运算后，在将结果以同样的方式返回给代理，代理在返给调用者。
								guzz为RPC做了一些准备，服务实现类通过继承org.guzz.service.AbstractRPCService
								<tt>&lt;T&gt;</tt>
								实现，其中T为服务返回数据类型。AbstractRPCService继承AbstractRemoteService，因此上面提到的<a
									href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>调用方法、线程池的配置参数依然有效。
								AbstractRPCService本身只是制定了RPC的一种使用规范。AbstractRPCService会在启动时初始化RPC调用代理（org.guzz.service.remote.RemoteRPCProxy），调用代理是具体RPC实现协议的对象生成工厂。调用代理通过服务配置参数rpc.protocol传入(protocol值为内置的代理名称或代理完整类名)，例如：
								<pre class="prettyprint">#设定rpc代理为PHPRPC实现
rpc.protocol=phprpc

#实际服务的地址。这个参数是每个代理(protocol)自身要求的参数
rpc.serviceURL=http://services.guzz.org/service/IPService</pre>
								在实际的服务实现过程中，是否将某个服务方法设置为异步，将由服务自身需要决定。如果不需要，则直接调用并返回结果；如果需要，则通过调用父类方法
								<pre class="prettyprint">public FutureResult&lt;T&gt; sumbitTask(FutureDataFetcher&lt;T&gt; fetcher)</pre>
								返回<a href="/p/guzz/wiki/FutureResult?wl=zh-Hans">FutureResult</a>即可。
								<h3>
									<a name="guzz自带RPC协议实现代理"></a>guzz自带RPC协议实现代理<a
										href="#guzz自带RPC协议实现代理" class="section_anchor"></a>
								</h3>
								<p>
								<table class="wikitable">
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">实现协议</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											rpc.protocol值</td>
										<td style="border: 1px solid #ccc; padding: 5px;">支持的参数</td>
										<td style="border: 1px solid #ccc; padding: 5px;">更多资料</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">
											hessian</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											hessian</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											rpc.url 接口实现服务地址<br>com.caucho.hessian.client.HessianProxyFactory中能够通过setXXX方法注入的属性（属性名前加rpc.）。<br>eg:
											rpc.user, rpc.password, rpc.connectionFactoryName, rpc.debug,
											rpc.overloadEnabled, rpc.chunkedPost, rpc.readTimeout,
											rpc.hessian2Request.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="http://hessian.caucho.com/" rel="nofollow">http://hessian.caucho.com/</a>
										</td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">burlap
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">burlap
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											rpc.url 接口实现服务地址<br>com.caucho.burlap.client.BurlapProxyFactory中能够通过setXXX方法注入的属性（属性名前加rpc.）。<br>eg:
											rpc.user, rpc.password, rpc.overloadEnabled.
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="http://hessian.caucho.com/doc/burlap.xtp"
											rel="nofollow">http://hessian.caucho.com/doc/burlap.xtp</a></td>
									</tr>
									<tr>
										<td style="border: 1px solid #ccc; padding: 5px;">PHPRPC
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">phprpc
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;">
											rpc.serviceURL 接口实现服务地址<br>org.phprpc.PHPRPC_Client中能够通过setXXX方法注入的属性（属性名前加rpc.）。
										</td>
										<td style="border: 1px solid #ccc; padding: 5px;"><a
											href="http://www.phprpc.org/" rel="nofollow">http://www.phprpc.org/</a>
										</td>
									</tr>
								</table>
								</p>
								<h3>
									<a name="异步调用的一个实际例子"></a>异步调用的一个实际例子<a href="#异步调用的一个实际例子"
										class="section_anchor"></a>
								</h3>
								线上系统的真实例子，网络协议为自定义协议。
								<p>
									<a
										href="http://code.google.com/p/halo-cloud/source/browse/JavaClient/src/main/java/storage/com/guzzservices/store/impl/MemcachedFixedLifeCountServiceImpl.java"
										rel="nofollow">http://code.google.com/p/halo-cloud/source/browse/JavaClient/src/main/java/storage/com/guzzservices/store/impl/MemcachedFixedLifeCountServiceImpl.java</a>#incCount
								</p>
							</div>
						</div>
					</td>
				<tr>
			</table>
		</div>