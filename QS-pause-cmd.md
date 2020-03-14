# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;pause&gt;
&lt;pause name="(string)"/&gt;

### Simple Example

    <pause name="nextCue"/>

### Content
* None

### Attributes
* name = the name of the &lt;[[que|QS-que-cmd]]&gt; to pause. If no name is set, all other &lt;[[que|QS-que-cmd]]&gt;s will be paused.

### Child Commands
* None

### Explained
pauses another &lt;[[que|QS-que-cmd]]&gt; inside the same script. If no name is specified, it will pause all running ques (except itself). Using &lt;[[resume|QS-resume-cmd]]&gt; lets the paused ques playing again.