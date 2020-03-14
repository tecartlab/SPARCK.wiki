# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;que&gt;
&lt;que name="(string)" loop="no|normal|palindrome"&gt;

### Simple Example

    <que name="Start" loop="no">
        <play name="Reset"/>
        <wait trigger="resetDone"/>
        <print>Reseted. Ready for action</print>
    </que>
    <que name="Reset" loop="no">
        <print>Executing Reset</print>
        <trigger>resetDone</trigger>
    </que>

### Attributes
* name = required. name of que
* loop = loop mode: no|normal

If the no loop is set, the &lt;que&gt; simply shuts itself down once the script reaches its end. Shuting down the &lt;que&gt; means, it will allow all &lt;[[anim|QS-anim-cmd]]&gt;'s that are still running to start fadeout until they are finished and then stop. If the loop is set to normal, the &lt;que&gt; will stop all still running animations (&lt;[[anim|QS-anim-cmd]]&gt;, &lt;[[while|QS-while-cmd]]&gt;) on the spot and start from the top again.

### Child Commands
* &lt;[[var|QS-var-cmd]]&gt;
* &lt;[[anim|QS-anim-cmd]]&gt;
* &lt;[[while|QS-while-cmd]]&gt;
* &lt;[[expr|QS-expr-cmd]]&gt;
* &lt;[[print|QS-print-cmd]]&gt;
* &lt;[[send|QS-send-cmd]]&gt;
* &lt;[[osc|QS-osc-cmd]]&gt;
* &lt;[[out|QS-out-cmd]]&gt;
* &lt;[[if|QS-if-cmd]]&gt;
* &lt;[[fade|QS-fade-cmd]]&gt;
* &lt;[[play|QS-play-cmd]]&gt;
* &lt;[[stop|QS-stop-cmd]]&gt;
* &lt;[[shutdown|QS-shutdown-cmd]]&gt;
* &lt;[[pause|QS-pause-cmd]]&gt;
* &lt;[[resume|QS-resume-cmd]]&gt;
* &lt;[[debugger|QS-debugger-cmd]]&gt;
* &lt;[[timer|QS-timer-cmd]]&gt;

### Explained
&lt;que&gt; defines the core structure of QueScript. &lt;que&gt;'s are executed with a Max message to the QueScript object like `play 'queName'` or from within another &lt;que&gt; with &lt;[[play|QS-play-cmd]]&gt;.

The messages `pause 'queName'` and `resume 'queName'` will pause and resume a specific que. This also can be achieved with &lt;[[pause|QS-pause-cmd]]&gt; and &lt;[[resume|QS-resume-cmd]]&gt; from within another &lt;que&gt;.

If the `autostart 1` message is sent to the QueScript objects before a script is loaded, QueScript will play the first &lt;que&gt; inside the &lt;script&gt; upon finishing loading.

If a new script is loaded and a &lt;que&gt; is still playing, it will keep on running until it either finishes or is stopped by a &lt;[[stop|QS-stop-cmd]]&gt; or &lt;[[shutdown|QS-shutdown-cmd]]&gt; command.

