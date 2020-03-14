# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;resume&gt;
&lt;resume name="(string)"/&gt;

### Simple Example

    <resume name="nextCue"/>

### Content
* None

### Attributes
* name = the name of the &lt;[[que|QS-que-cmd]]&gt; to resume playing. If no name is set, all paused &lt;[[que|QS-que-cmd]]&gt;s will resume playing.

### Child Commands
* None

### Explained
resumes playing another paused &lt;[[que|QS-que-cmd]]&gt; inside the same script. If no name is specified, it will resume playing all paused ques. Using &lt;[[pause|QS-pause-cmd]]&gt; lets ques be paused.