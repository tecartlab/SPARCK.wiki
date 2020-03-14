# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;shutdown&gt;
&lt;shutdown name="(string)"/&gt;

### Simple Example

    <shutdown name="nextCue"/>

### Content
* None

### Attributes
* name = the name of the &lt;[[que|QS-que-cmd]]&gt; to shutdown. If no name is set, all other &lt;[[que|QS-que-cmd]]&gt;s will be shutdown.

### Child Commands
* None

### Explained
Shutdown another &lt;[[que|QS-que-cmd]]&gt; inside the same script. If no name is specified, it will shutdown all running ques. In comparison to &lt;[[stop|QS-stop-cmd]]&gt;, this will allow the running animations inside the que's to fadeout gracefully.