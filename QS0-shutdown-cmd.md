# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;shutdown&gt;
&lt;shutdown name="(string)"/&gt;

### Simple Example

    <shutdown name="nextCue"/>

### Content
* None

### Attributes
* name = the name of the &lt;[[que|QS0-que-cmd]]&gt; to shutdown. If no name is set, all other &lt;[[que|QS0-que-cmd]]&gt;s will be shutdown.

### Child Commands
* None

### Explained
Shutdown another &lt;[[que|QS0-que-cmd]]&gt; inside the same script. If no name is specified, it will shutdown all running ques. In comparison to &lt;[[stop|QS0-stop-cmd]]&gt;, this will allow the running animations inside the que's to fadeout gracefully.