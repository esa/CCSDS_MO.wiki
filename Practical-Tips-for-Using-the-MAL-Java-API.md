<h1 class="title">Practical Tips for Using the MAL Java API</h1>
</div>
<h1 id="introduction-to-the-concepts">Introduction to the concepts</h1>
<h2 id="basics">Basics</h2>
<h3 id="who-should-read-this">Who should read this?</h3>
<p>The intended audience of this tutorial is any software developer wishing to use the <a href="http://public.ccsds.org/publications/archive/523x1m1.pdf" title="Mission Operations Message Abstraction Layer - Java API (April 2013)">CCSDS Message Abstraction Layer (MAL) Java API</a> in order to implement a new MO service or a new transport binding (and/or data encoding). It also might be helpful to integrators whishing to integrate available Java components into a complete MO stack. It is not intended for people whising to <em>define</em> new MO services or technology bindings or developers not using the MAL Java API. It is assumed you are familiar with the <a href="http://public.ccsds.org/publications/archive/520x0g3.pdf" title="Mission Operations Services Concept (December 2010)">CCSDS Mission Operations (MO) framework</a> in general and the <a href="http://public.ccsds.org/publications/archive/520x1m1.pdf" title="Mission Operations Reference Model (July 2010)">MO reference model</a> and the <a href="http://public.ccsds.org/publications/archive/521x0b2e1.pdf" title="Mission Operations Message Abstraction Layer (March 2013)">MO MAL</a> in particular. It is the purpose of this document to help you get familiar with the <a href="http://public.ccsds.org/publications/archive/523x1m1.pdf" title="Mission Operations Message Abstraction Layer - Java API (April 2013)">MAL Java API</a>.</p>
<p>The second part of this document tries to get you started with the reference test bed distributed by the CCSDS so that you can easily verify your implementation is compliant to the standard.</p>
<h3 id="what-is-the-mal-java-api">What is the MAL Java API?</h3>
<p>The MAL Java API is a concrete technology binding of the abstract MAL. It provides an interface to the top, i.e. for consuming and providing MO services, and an interface to the bottom, i.e. for mapping the MAL messages to a concrete transport protocol. If any MAL implementation or transport binding implementation adheres to this standard, they can be plugged into the MO stack without major effort.</p>
<p>This tutorial gives you a hands-on approach for implementing a new transport binding and for implementing new MO services (the latter is planned for a future revision of the tutorial).</p>
<h3 id="where-do-i-get-the-mal-java-api">Where do I get the MAL Java API?</h3>
<p>The MAL Java API is standardised in <a href="http://public.ccsds.org/publications/archive/523x1m1.pdf" title="Mission Operations Message Abstraction Layer - Java API (April 2013)">CCSDS 523.1-M-1</a>. Based on this standard you may implement your own MAL Java API, but it is more likely you would like to use an existing implementation. CCSDS provides a reference implementation developed by ESA. Additionally, several transport bindings are available as well as a code generator to transform an abstract service specification in XML to stubs for different technologies (e.g. Java, Word documents, …).</p>
<p>The ESA contributions can be obtained from <a href="https://github.com/esa" title="ESA repositories on GitHub">GitHub</a>. In particular this tutorial assumes you have cloned the following repositories:</p>
<ol style="list-style-type: decimal">
<li><code>CCSDS_MO_POM</code></li>
<li><code>CCSDS_MO_XML</code></li>
<li><code>CCSDS_MO_StubGenerator</code></li>
<li><code>CCSDS_MO_APIS</code></li>
<li><code>CCSDS_MO_MAL_IMPL</code></li>
<li><code>CCSDS_MO_TRANS</code></li>
<li><code>CCSDS_MO_APPS</code></li>
</ol>
<p>These repositories contain a full MO stack to get you started (service definitions in XML, stub code auto generator, MAL API and reference implementation, different transport bindings and a test application). Please note that the test bed is contained in the <code>CCSDS_MO_TESTBEDS</code> repository, which helps you with testing and validating your implementations but is not part of an MO stack. Please refer to <a href="#the-mal-test-bed">The MAL test bed</a> section in this document to learn more about the test bed.</p>
<h4 id="install-the-reference-implementation">Install the reference implementation</h4>
<p>In order to start implementing your own service or transport binding you first need to compile the cloned repositories and make them available to you and your team. This process heavily relies on <a href="http://maven.apache.org" title="Apache Maven">Maven</a> and it is assumed you are familiar with its concepts. Please execute</p>
<pre><code>mvn install</code></pre>
<p>in repositories 1 to 5 of the above list in exactly this order. If you wish to make use of one of the example transport bindings execute</p>
<pre><code>mvn -P ESA install</code></pre>
<p>in <code>CCSDS_MO_TRANS</code> (repository #6). You may specify a different profile in the POM in order to use a different transport binding. If you want to make the libraries available to your team using a respoitory manager replace <code>install</code> with <code>deploy</code> in the commands above and do not forget to change the POMs according to your infrastructure. If you want to attach sources and documentation the Maven goals <code>source:jar</code> and <code>javadoc:jar</code> are your friends.</p>
<h4 id="run-the-demo-application">Run the demo application</h4>
<p>If you want to check that all artifacts installed successfully you can run the demo application which is included in <code>CCSDS_MO_APPS</code> (repository #7). The demo application consists of a data provider and several data consumers connecting to the provider. Compile it with <code>mvn install</code> and then execute</p>
<pre><code>runProvider.bat</code></pre>
<p>in the <code>CCSDS_MAL_DEMO</code> directory to start the provider (assuming you are on a Windows machine; running on different systems should be straight-forward with the batch file as starting point). You can start one or more consumers by executing</p>
<pre><code>runConsumer1.bat</code></pre>
<p>where you replace <code>1</code> with <code>2</code> or <code>3</code> to start a second and a third consumer. For each service entity a window pops up. Connect the consumers to the provider by clicking <em>Consumer &gt; Reconnect</em> in the consumer window. Start delivering telemetry by clicking <em>Publisher &gt; Start TM</em> in the provider window, optionally try different settings. You should see the consumers displaying the data.</p>
<h2 id="todo-making-the-connection-between-mal-and-its-realization-in-the-java-api">TODO: Making the connection between MAL and its realization in the Java API</h2>
<p>The concepts set forth in the MAL are realized in the MAL Java API. Unfortunately, the connection between the two is not always obvious. This section aims to explain how some of the MAL concepts are realized in the Java API.</p>
<ul>
<li>Realization of primitives (requests and indications) in MAL Java API.</li>
<li>Representation of the MAL data types.</li>
<li>…</li>
</ul>
<h2 id="structure-of-the-mal-java-api">Structure of the MAL Java API</h2>
<p>The MAL Java API is organized in several packages:</p>
<ul>
<li><code>org.ccsds.moims.mo.mal</code><br /> Interfaces and classes representing operations, services, standard errors and exceptions, and top-level MAL functions. Encoding and decoding interfaces are also defined here.</li>
<li><code>org.ccsds.moims.mo.mal.structures</code><br /> Representation of data types defined by the MAL.</li>
<li><code>org.ccsds.moims.mo.mal.consumer</code><br /> This part of the API is dedicated to the MAL clients initiating interactions as service consumers.</li>
<li><code>org.ccsds.moims.mo.mal.provider</code><br /> This part of the API is dedicated to the MAL clients handling interactions as service providers.</li>
<li><code>org.ccsds.moims.mo.mal.broker</code><br /> This part of the API is dedicated to the MAL clients handling PUBLISH-SUBSCRIBE interactions as brokers.</li>
<li><code>org.ccsds.moims.mo.mal.transport</code><br /> The transport API defines the interfaces and classes required by the MAL transport interface.</li>
<li><code>org.ccsds.moims.mo.mal.accesscontrol</code><br /> The access control API defines the interfaces and classes required by the MAL access control interface.</li>
<li><code>org.ccsds.moims.mo.mal.encoding</code><br /> The encoding API should be used by the transport modules that need to externalise the encoding behaviour of a body element.</li>
</ul>
<p>For the sake of simplicity the package name prefixes will be omitted from here on.</p>
<h1 id="using-the-mal-java-api">Using the MAL Java API</h1>
<p>This tutorial provides guidelines on how to use the MAL Java API in the following situations:</p>
<ul>
<li>Implementation of a transport binding. It will make use of the following MAL Java API packages:
<ul>
<li><code>transport</code> - transport API</li>
<li><code>encoding</code> - (transport) encoding API</li>
</ul></li>
<li>Implementation of an MO service (TODO for a future revision). It will make use of the following MAL Java API packages:
<ul>
<li><code>consumer</code></li>
<li><code>provider</code></li>
</ul></li>
</ul>
<p>The packages <code>mal</code> and <code>structures</code> are always needed. Of course not all classes and interfaces in these packages are implemented in the reference MAL implementation. Unfortunately, there does not seem to be any information about the implementation responsibilities available, so this tutorial will try to give an overview of what has been or needs to be implemented by a MAL implementation, a transport binding implementation and a service implementation.</p>
<p>The implementation of access controls, brokers or extensions to the MAL data model are not part of this tutorial.</p>
<h2 id="how-to-implement-a-new-transport-binding">How to implement a new transport binding</h2>
<p>In order to implement a transport binding most of the <code>transport</code> interfaces and classes (the <strong>transport API</strong>) have to be implemented. These are:</p>
<ul>
<li>class <code>MALTransportFactory</code></li>
<li>interface <code>MALTransport</code></li>
<li>interface <code>MALEndpoint</code></li>
<li>interface <code>MALMessage</code></li>
<li>interface <code>MALMessageHeader</code></li>
<li>interface <code>MALMessageBody</code></li>
<li>interface <code>MALErrorBody</code></li>
<li>interface <code>MALRegisterBody</code></li>
<li>interface <code>MALDeregisterBody</code></li>
<li>interface <code>MALPublishRegisterBody</code></li>
<li>interface <code>MALPublishBody</code></li>
<li>interface <code>MALNotifyBody</code></li>
</ul>
<p>The MAL exclusively uses this API for binding to a transport. However, in face of modularity and reusability it is recommended to use the <em>encoding API</em> provided by the MAL Java API if applicable to the transport. Usage of the encoding API is optional, but provides a means to separate the actual encoding from the transport interface. Because some API parts responsible for encoding reside outside the <code>encoding</code> package but inside the <code>mal</code> package, a more precise wording will be employed throughout this document: The API contained in the <code>encoding</code> package is called <em>transport encoding API</em> from now on (the MAL Java API calls this just <em>encoding API</em>). The API parts responsible for encoding in the <code>mal</code> package are now called <em>data encoding API</em>. Together they form the <em>encoding API</em>, but we try to avoid this term because it collides with the different meaning of what the MAL Java API defines as encoding API.</p>
<p><em>Data/transport encoding</em> here means the on-the-wire encoding of the message body contents of a MAL message, while <em>transport</em> stands for encoding everything else which is necessary to transport a MAL message (MAL message header, protocol specific information). The <em>transport</em> component uses the encoded MAL message body created by the <em>data/transport encoding</em> component as a <code>Blob</code> or byte array. The MAL Java API does not enforce this modularization and you are free to implement a monolithic transport binding, especially if the distinction between <em>data/transport encoding</em> and <em>transport</em> does not work for your transport binding.</p>
<p>If you decide to make use of this optional API, these are the classes and interfaces that need to be implemented:</p>
<ul>
<li><strong>transport encoding API</strong> (package <code>encoding</code>)
<ul>
<li>class <code>MALElementStreamFactory</code></li>
<li>interface <code>MALElementInputStream</code></li>
<li>interface <code>MALElementOutputStream</code></li>
</ul></li>
<li><strong>data encoding API</strong> (package <code>mal</code>)
<ul>
<li>interface <code>MALEncoder</code></li>
<li>interface <code>MALDecoder</code></li>
<li>interface <code>MALListEncoder</code></li>
<li>interface <code>MALListDecoder</code></li>
</ul></li>
</ul>
<p>So how do you know, if your transport is compatible with the data/transport encoding API? If you can split the encoding of a MAL message such that it can be encoded element-wise using a stream of elements, chances are high your transport is compatible with this API. You might even consider to reuse an already existing encoding implementation.</p>
<h3 id="how-are-messages-encoded-or-decoded">How are messages encoded or decoded?</h3>
<p>In order to implement a transport binding you should know how the transport API is supposed to be used by the MAL. This does not become very clear from the MAL Java API, so we try to give an overview here.</p>
<p>In order to use a transport the MAL creates an object that implements <code>MALTransportFactory</code>. It is by configuration that the MAL knows which <code>MALTransportFactory</code> implementations are able to handle which protocol (all available transport factories are held in a registry). This logic resides in the static methods of <code>MALTransportFactory</code>, which are already implemented. Because one factory class may handle multiple protocols, the protocol name is passed in during factory construction. There will be one transport factory instance for each protocol. When your specific transport protocol gets used for the first time the MAL calls <code>createTransport()</code>, which is the only method besides the constructor you have to implement.</p>
<p><code>createTransport()</code> is then responsible for creating an instance of <code>MALTransport</code>. Thus, there should be one instance of a <code>MALTransport</code> implementation for each protocol. Now, if the MAL wants service instances to communicate with each other, it assigns a so called <em>endpoint</em> to each of them (actually, there is a one-to-many relationship between endpoint and service instances). Each endpoint gets assigned a URI unique to this specific protocol. It is your responsibility as transport binding implementor to allocate this URI. The endpoint is represented by the <code>MALEndpoint</code> interface and created by the MAL calling <code>createEndpoint()</code> on the transport object. After the endpoint has been created, it can be used by the MAL to send and receive messages, which will be described in the following sections.</p>
<h4 id="message-sending">Message sending</h4>
<p>When the MAL has to send a message it does so by first constructing it with a call to the endpoint’s <code>createMessage()</code> method. This method exists in four overloaded definitions with the only difference being how the MAL operation and the message contents, the body, are passed in. While the representation of the MAL operation is only a technical detail, message content passing is more interesting. The MAL either passes an <code>Object</code> array or a <code>MALEncodedBody</code>. While the <code>MALEncodedBody</code> represents a message body that is already encoded (e.g. because it has been received by a broker and does not need to be decoded in order to relay it to subscribers), the <code>Object</code> array represents the message body elements. Unfortunately, the MAL Java API does not get concrete about the possible types in the <code>Object</code> array, so it is best to assume to get anything, from a Java mapping type, a <code>Union</code> type, <code>null</code> or even a <code>MALEncodedBodyElement</code>. The MAL expects a <code>MALMessage</code> as return type of <code>createMessage()</code>. If available, you should provide a specialized class of <code>MALMessage</code> depending on the operation being executed. The framework provides you with these specialized interfaces:</p>
<ul>
<li>interface <code>MALErrorBody</code></li>
<li>interface <code>MALRegisterBody</code></li>
<li>interface <code>MALDeregisterBody</code></li>
<li>interface <code>MALPublishRegisterBody</code></li>
<li>interface <code>MALPublishBody</code></li>
<li>interface <code>MALNotifyBody</code></li>
</ul>
<p>At some later point the MAL may decide to actually send a message and will call an endpoint’s <code>sendMessage()</code> or <code>sendMessages()</code> method. Now, it is up to the binding implementation to properly encode the message and send it out. If your binding uses splitting into transport and data/transport encoding, then this is all orchestrated by the transport component and you have to know how to use the encoding component properly. The idea behind the encoding API is that you can read and write elements from and to a stream. You extend <code>MALElementStreamFactory</code> to create these input and output streams (<code>MALElementInputStream</code>, <code>MALElementOutputStream</code>). Your implementation of <code>MALElementOutputStream</code> contains the method <code>writeElement()</code> that takes a MAL element, encodes it and writes it to the stream. Encoding of an element works by calling its <code>encode()</code> method. Because the element implementation is part of the MAL, it does not know how to encode itself. Therefore you pass in an implementation of <code>MALEncoder</code>, which contains encoding methods for all basic MAL element types. The element’s <code>encode()</code> method then uses these methods to encode itself. It is up to you as transport binding implementor to implement <code>MALEncoder</code>. If lists are about to be encoded, you should use an implementation of <code>MALListEncoder</code> in order to encode the list the way you want (e.g. with a length descriptor at the beginning or with a stop symbol or whatever you can think of or are required to do in order to stay compliant with your transport). To start encoding of the message body elements you can use <code>MALElementStreamFactory.encode()</code> that takes an array of message body elements.</p>
<h4 id="message-reception">Message reception</h4>
<p>It is the responsibility of the transport binding to ensure messages sent to it are received properly. This depends very much on the nature of the transport and you should know best how to do this (e.g. by creating threads waiting for input on some communication socket). The MAL is informed about new messages by calling the <code>onMessage()</code> method of a <code>MALMessageListener</code>. The object implementing the <code>MALMessageListener</code> interface has been previously set by the MAL on a specific endpoint using the enpoint’s <code>setMessageListener()</code> method. It is the MAL’s responsibility to provide a <code>MALMessageListener</code> implementation.</p>
<p>Decoding elements works similar to encoding them: You create an implementation of <code>MALElementInputStream</code>, call the <code>readElement()</code> method to read in an encoded element from the input stream and return the decoded element. However, you will soon realize that you need to pass in an element before you can read an element. This is on purpose, because in order to choose the right decoding method for the following element you need to know the type of the element to decode. The MAL passes in some kind of <em>prototype</em> element with a throw-away value, but whose <code>decode()</code> method you can use to properly decode the element in the input stream. This will not work if polymorphism is employed for the last message body element (it is only allowed there). In this case the passed in element is <code>null</code> and you have to determine the type by decoding type information that your encoder should have written to the stream. As for obtaining type information you can also query the MAL service that triggered the message to be generated. The service description defines the operations and data types and the MAL provides an API to retrieve this information. The following code snippets shows an example on how to use a <code>MALEncodingContext</code> to find out information about the current interaction and possible types:</p>
<pre class="sourceCode java"><code class="sourceCode java">MALEncodingContext ctx = ...;
MALMessageHeader header = ctx.<span class="fu">getHeader</span>();
UOctet stage = header.<span class="fu">getInteractionStage</span>();
InteractionType interaction = header.<span class="fu">getInteractionType</span>();
Boolean isError = header.<span class="fu">getIsErrorMessage</span>();
MALOperationStage operationStage = ctx.<span class="fu">getOperation</span>().<span class="fu">getOperationStage</span>(stage);
<span class="dt">int</span> bodyElementIndex = ctx.<span class="fu">getBodyElementIndex</span>();
Long shortForm = (Long) operationStage.<span class="fu">getElementShortForms</span>()[bodyElementIndex];
Object[] allowedShortForms = operationStage.<span class="fu">getLastElementShortForms</span>();</code></pre>
<p>This can be useful if your encoding scheme makes a distinction between a general abstract element and an abstract attribute. Because the passed in <em>prototype</em> element is <code>null</code> in both cases, you have to retrieve type information from the service (the allowed short forms) to decide if the element is an abstract attribute or not. You can then create your own <em>prototype</em> element using</p>
<pre class="sourceCode java"><code class="sourceCode java">MALContextFactory.<span class="fu">getElementFactoryRegistry</span>().<span class="fu">lookupElementFactory</span>(Long.<span class="fu">valueOf</span>(shortForm)).<span class="fu">createElement</span>();</code></pre>
<p>Unfortunately, these convenience methods are missing from the MAL Java API. Conceptually, decoding then works like encoding: The <code>decode()</code> method uses the decoding methods of the passed in implementation of <code>MALDecoder</code> or <code>MALListDecoder</code> that you provide.</p>
<h2 id="todo-how-to-implement-a-new-service">TODO: How to implement a new service</h2>
<p>future revision, ideas:</p>
<ul>
<li>How to run code auto-generator if service XML is available?</li>
<li>Explain the structure of the auto-generated code and how to go on from there (in fact this should already become clear from the MAL Java API, but wrap it up here in a way suitable as tutorial).</li>
<li>Make clear how services are used from user applications.</li>
</ul>
<h2 id="todo-pitfalls-and-gotchas">TODO: Pitfalls and gotchas</h2>
<p>elaborate on:</p>
<ul>
<li>Meaning of <em>MAL element types</em>.</li>
<li>Union types and native Java types.</li>
<li>Durations, Time, FineTime: Configuration and epoch information.</li>
<li>Somewhat convoluted configuration system.</li>
<li>Missing convenience functions.</li>
</ul>
<h1 id="the-mal-test-bed">The MAL test bed</h1>
<h2 id="what-is-the-test-bed-and-what-is-it-for">What is the test bed and what is it for?</h2>
<p>The MO test bed provides a common ground for testing new implementations of MO interfaces. At the time of writing tests exist covering the Message Abstraction Layer (MAL) and the Space Packet Protocol binding (MAL/SPP binding). Any implementation of these interfaces should pass the tests defined in this test bed in order to be considered MO compliant. The MAL/SPP binding tests are still work in progress and not yet usable as a reference test system.</p>
<h2 id="where-do-i-get-the-test-bed-and-how-do-i-install-it">Where do I get the test bed and how do I install it?</h2>
<p>The test bed is organized as a collection of several Maven artifacts. Therefore the described usage of the test bed heavily depends on <a href="http://maven.apache.org/">Maven</a>. Depending on your or your organization’s needs a repository manager such as Nexus is in place. Here it is assumed that you have a working infrastructure for getting and deploying Java artifacts.</p>
<h3 id="prerequisites">Prerequisites</h3>
<p>The following prerequisites have to be met in order to get the test bed up and running:</p>
<ul>
<li>Java 7 JDK</li>
<li>local Maven setup (with working repository manager if necessary)</li>
<li>the actual test bed (not yet publicly accessible), extracted into a directory <strong>without spaces</strong> (will be the root directory for all subsequent directory references)</li>
</ul>
<h2 id="what-is-included-in-the-test-bed">What is included in the test bed</h2>
<p>At the time of writing the test bed consists of these five components:</p>
<ul>
<li><code>MOIMS_TESTBED_MAL</code><br /> Contains test definition <a href="http://www.fitnesse.org/">FitNesse</a> wiki pages for testing a MAL implementation. The fixture code in Java connecting the wiki pages to the components under test is also included here.</li>
<li><code>MOIMS_TESTBED_POM</code><br /> The parent POM used by all test bed components. It is advisable to declare your dependencies in its <code>&lt;dependencyManagement&gt;</code> section.</li>
<li><code>MOIMS_TESTBED_SPP</code><br /> Contains test definition FitNesse wiki pages for testing a Space Packet Protocol binding implementation. In future this might serve as a template for testing other protocol bindings as well.</li>
<li><code>MOIMS_TESTBED_SPP_FRAMEWORK</code><br /> Contains the Space Packet Protocol binding fixture code in Java connecting the wiki pages to the components under test. In future this might serve as a template for other protocol bindings as well, provided they are structured similarly to the Space Packet Protocol binding implementation.</li>
<li><code>MOIMS_TESTBED_UTIL</code><br /> Contains the test bed components responsible for setting up the test framework, i.e. starting the FitNesse server and setting up providers and consumers. The exact setup is controlled by configuration files.</li>
</ul>
<h2 id="how-to-use-the-test-bed">How to use the test bed</h2>
<p>The test bed provides a means to set up two complete MO stacks communicating with each other through some underlying technology. The stacks are called <em>remote</em> and <em>local</em> and are executed in their own processes. Each stack consists of (from top to bottom):</p>
<ul>
<li>test application</li>
<li>service provider/consumer</li>
<li>MAL implementation</li>
<li>transport implementation</li>
</ul>
<p>The test bed is run as a dummy JUnit test contained in <code>MOIMS_TESTBED_MAL</code> or <code>MOIMS_TESTBED_SPP</code> using the FitNesse JUnit test runner. This test is contained in <code>src/test/java/org/ccsds/moims/mo/mal[spp]/test/suite/JUnitSuiteTest.java</code> and configured with annotations. The <code>@FitnesseDir</code> annotation denotes the root directory of FitNesse, the <code>@Name</code> annotation the test or suite name to be executed. Thus, in order to execute acceptance tests involving the whole MO stack simply execute this JUnit test. FitNesse then controls the test execution using the wiki pages and the fixture code.</p>
<p>It is your responsibility to define a sensible MO stack. First you need to define the dependencies you need in order to execute your tests. You do this by defining your own profile in the POM files of the tests and adding your artifacts there. In a second step you need to tell the FitNesse system how to wire together these components, i.e. you need to specify which implementation of the MO interfaces you want to use. This is done with two sets of configuration files, one for the local stack, another one for the remote stack. Your stack should consist of tested components except for the one you want to test. Otherwise you will have a hard time finding the culprit in case tests fail.</p>
<h3 id="configuration-files">Configuration files</h3>
<p>Configuration of the test bed is split across several files. The format is that of a standard Java property file. These files are loaded during start-up of the test bed in the order they are listed here. Their content is put in the global <code>System</code> properties (?). Not all of these files need to be present, as long as you properly set all configuration parameters required by your deployment. The file structure assists you in keeping like parameters together in one file. File location for the <em>local stack</em> is <code>./src/main/resources/deployment/[profile]/</code>, where <code>[profile]</code> is a profile for your configurations that should be present in the POM and selected with Maven’s <code>-P</code> option for executing the tests. The <em>remote stack’s</em> configuration files reside in <code>./</code>.</p>
<table>
<thead>
<tr class="header">
<th align="left">File name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>SuiteManagementEnv.properties</code></td>
<td align="left">deployment specific properties (?)</td>
</tr>
<tr class="even">
<td align="left"><code>SuiteManagement.properties</code></td>
<td align="left">test specific properties (?)</td>
</tr>
<tr class="odd">
<td align="left"><code>BaseLocalMALInstanceEnv.properties</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>BaseLocalMALInstanceMAL.properties</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>LocalMALInstanceEnv.properties</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>LocalMALInstanceMAL.properties</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>RemoteMALInstance.properties</code></td>
<td align="left">(test specific??)</td>
</tr>
<tr class="even">
<td align="left"><code>BaseTestServiceProviderEnv.properties</code>??</td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>BaseTestServiceProviderMAL.properties</code>??</td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>TestServiceProviderEnv.properties</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>TestServiceProviderMAL.properties</code></td>
<td align="left"></td>
</tr>
</tbody>
</table>
<h3 id="configuration-properties">Configuration properties</h3>
<p>The configuration properties currently understood by the test bed are listed here, together with a description. Names in the following tables’ first columns have to be prepended with <code>org.ccsds.</code> to yield the proper property name. Each component (including your own) may add its own list of configuration properties, which are not listed here of course.</p>
<h4 id="transport-properties">Transport properties</h4>
<table>
<thead>
<tr class="header">
<th align="left">Property name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>moims.mo.mal.transport.default.protocol</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.transport.factory</code></td>
<td align="left">fully qualified class name of the test bed transport factory</td>
</tr>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.transport.protocol</code></td>
<td align="left">transport protocol used for the test bed (e.g. malspp or rmi)</td>
</tr>
</tbody>
</table>
<h4 id="local-mal-properties">Local MAL properties</h4>
<table>
<thead>
<tr class="header">
<th align="left">Property name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.local.class</code></td>
<td align="left">local MAL class; the local MAL instance, brokers and service providers and consumers are brought into life here; for testing the MAL this would be <code>org.ccsds.moims.mo.mal.test.suite.LocalMALInstance</code></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.local.configuration.dir</code></td>
<td align="left">local configuration directory (?)</td>
</tr>
</tbody>
</table>
<h4 id="remote-mal-properties">Remote MAL properties</h4>
<table>
<thead>
<tr class="header">
<th align="left">Property name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>remote.cmdline.{OS_NAME}.{#}</code></td>
<td align="left">remote command line prefix; used to start the remote process; replace <code>{OS_NAME}</code> with your operating system name and replace spaces with underscores; replace <code>{#}</code> with the position of the command line argument, starting at 1 (e.g. <code>...Windows_XP.1=cmd</code>, <code>...Windows_XP.2=/c</code>)</td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.remote.class</code></td>
<td align="left">fully qualified class name of the test service provider; for testing the MAL this would be <code>org.ccsds.moims.mo.mal.test.suite.TestServiceProvider</code></td>
</tr>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.remote.output.dir</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.remote.configuration.dir</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.remote.extra.args</code></td>
<td align="left">extra arguments for starting the remote JVM; this could be useful if you want to connect a debugger to the remote JVM; in this case use something like <code>-agentlib:jdwp=transport=dt_socket,server=y,address=54320,suspend=n</code></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.remote.classpath.extra</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.remote.classpath.maven</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.remote.classpath.filter</code></td>
<td align="left"></td>
</tr>
</tbody>
</table>
<h4 id="other-properties">Other properties</h4>
<table>
<thead>
<tr class="header">
<th align="left">Property name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>moims.mo.testbed.wait.timeout</code></td>
<td align="left"></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.testbed.transport.level.shared.broker</code></td>
<td align="left"></td>
</tr>
<tr class="odd">
<td align="left"><code>moims.mo.mal.security.factory.class</code></td>
<td align="left"></td>
</tr>
</tbody>
</table>
<h4 id="even-more-properties">Even more properties</h4>
<table>
<thead>
<tr class="header">
<th align="left">Property name</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>moims.mo.mal.accesscontrol.factory.class</code></td>
<td align="left">fully qualified class name of the access control factory class; for a test access control factory class use <code>org.ccsds.moims.mo.mal.test.accesscontrol.TestAccessControlFactory</code></td>
</tr>
<tr class="even">
<td align="left"><code>moims.mo.mal.factory.class</code></td>
<td align="left">fully qualified class name of the MAL factory class; for the ESA MAL implementation this is <code>esa.mo.mal.impl.MALContextFactoryImpl</code></td>
</tr>
</tbody>
</table>
<p>In addition to those properties each component of the MAL stack may provide its own configuration parameters. Refer to the component’s documentation for more information. It is good practice to prepend the configuration parameters of your own components with their package names.</p>
