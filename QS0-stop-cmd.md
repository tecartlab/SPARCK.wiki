# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;stop&gt;
&lt;stop name="(string)"/&gt;

### Simple Example

    <stop name="nextCue"/>

### Content
* None

### Attributes
* name = the name of the &lt;[[que|QS0-que-cmd]]&gt; to stop playing. If no name is set, all other &lt;[[que|QS0-que-cmd]]&gt;s will be stopped.

### Child Commands
* None

### Explained
Stops another &lt;[[que|QS0-que-cmd]]&gt; inside the same script. If no name is specified, it will stop all running ques. In comparison to &lt;[[shutdown|QS0-shutdown-cmd]]&gt;, it will stop the ques immediately without any gracefull fadeouts.