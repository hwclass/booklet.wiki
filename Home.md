This wiki contains additional development information and links to know about everything for Booklet.

Booklet can be used to manage the views and its context by creating modules and attaching them to specific parts of the views like header, footer or content and etc. Creating configuration variables, using publish / subscribe for custom events and creating services are the basic usage patterns to manage your application.

The main attitude of this module binding system is inspired by Nicholas Zakas's presentation here : http://www.slideshare.net/nzakas/scalable-javascript-application-architecture

You can do with Booklet:

* Creating views attached with the application instance
* Initializing modules for the parts whatever you expect
* Setting configuration variables on Booklet and Page instance layer
* Invoking services that you often use
* Publishing custom events for which view subscribed

###Usage

####Create a Booklet instance

<pre lang="javascript">
<code>
var app = new Booklet('app', {someOption : 'some options'});
</code>
</pre>

####Generate a Page instance by invoking createView method with a page name

<pre lang="javascript">
<code>
var page = app.createView('page');
</code>
</pre>

####Bind a module into the instance with an init method calling the inner functions

<pre lang="javascript">
<code>
page.register('testModule', {
	init : function () {
		this.someMethod();
	},
	someMethod : function () {
		console.log('someMethod initialized');
	}
});
</code>
</pre>

####Make the new module begin to work specifically mentioning its name

<pre lang="javascript">
<code>
page.start('testModule');
</code>
</pre>

####Or make the all modules begin to work

<pre lang="javascript">
<code>
page.startAll();
</code>
</pre>

###Creating Services for Booklet Instance

####Create a Booklet Service

<pre lang="javascript">
<code>
app.createService('testService', function () {
   return 'testService invoked'
});
</code>
</pre>

####Invoke the Current Booklet Service

<pre lang="javascript">
<code>
page.register('menu', {
   init : function () {
      console.log(this.getServiceWorked()); //logs "testService invoked"
   },
   getServiceWorked : function () {
      var testService = app.getService('testService');
      return testService();
   }
})
</code>
</pre>

###Creating Services for Page Instance

####Create a Page Service

<pre lang="javascript">
<code>
page.createService('testService', function () {
   return 'testService invoked'
});
</code>
</pre>

####Invoke the Current Page Service

<pre lang="javascript">
<code>
page.register('menu', {
   init : function () {
      console.log(this.getServiceWorked()); //logs "testService invoked"
   },
   getServiceWorked : function () {
      var testService = page.getService('testService');
      return testService();
   }
})
</code>
</pre>

###Creating Configuration Options for Booklet instance

####Create a Booklet instance configuration option

<pre lang="javascript">
<code>
var app = new Booklet('app', {
  appOption : 1
});
</code>
</pre>

####Create a Page instance configuration option

<pre lang="javascript">
<code>
var page = app.createView('page', {
  pageOption : 2
})
</code>
</pre>

####Create a Module Using Configuration Options

<pre lang="javascript">
<code>
page.register('testModule', {
   init : function () {
      this.logOptions();
   },
   logOptions : function () {
      console.dir(app.defaults);
      console.dir(page.defaults);
   }
});
</code>
</pre>

###Creating Custom Events

####Subscribe for an Event with View Instance

<pre lang="javascript">
<code>
view.subscribe('testEvent', function (data) {
	console.log(data);
});
</code>
</pre>

####Publish an Event with Booklet Instance

<pre lang="javascript">
<code>
app.publish('testEvent', {
	testData : 'test data...'
}); // logs Object {testData: "test data..."}
</code>
</pre>
