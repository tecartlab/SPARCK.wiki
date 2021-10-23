# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;play&gt;
&lt;play name="(string)"/&gt;

### Simple Example

    <play name="nextCue"/>

### Content
* None

### Attributes
* name = required. the name of the &lt;[[que|QS0-que-cmd]]&gt; to execute playing. 

### Child Commands
* None

### Explained
Plays another &lt;[[que|QS0-que-cmd]]&gt; inside the same script.

    <que name="Start" loop="no">
        <play name="Reset"/>
        <wait trigger="resetDone"/>
        <print>Reseted. Ready for action</print>
    </que>
    <que name="Reset" loop="no">
        <print>Executing Reset</print>
        <trigger>resetDone</trigger>
    </que>

When &lt;[[que|QS0-que-cmd]]&gt; 'Start' is played, first thing it will start playing &lt;[[que|QS0-que-cmd]]&gt; 'Reset' and &lt;[[wait|QS0-wait-cmd]]&gt; for a trigger called 'resetDone'. When &lt;[[que|QS0-que-cmd]]&gt; 'Reset' plays, it first &lt;[[print|QS0-print-cmd]]&gt;s out the message 'Executing Reset' and then sends a &lt;trigger&gt;-message 'resetDone'. Which the &lt;[[wait|QS0-wait-cmd]]&gt; cmd inside 'Start' will pickup and carry on with &lt;[[print|QS0-print-cmd]]&gt;ing 'Reseted. Ready for action'.