# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;[[if|QS-if-cmd]]&gt;/&lt;else&gt;
&lt;else&gt;

### Simple Example

    <while name="whileLoop" start="{whilevar = 0}" repeat="{whilevar lt 100}" step="{whilevar = (whilevar + 1)}">
        <if true="{whilevar lt 50}">
            <print>inside while below 50: {whilevar}</print>
            <else>
                <print>inside while above 50: {whilevar}</print>
            </else>
        </if>
    </while>
    <wait anim="whileLoop"/>

### Attributes
* None

### Parent Command
* &lt;[[if|QS-if-cmd]]&gt;

### Child Commands
* &lt;[[expr|QS-expr-cmd]]&gt;
* &lt;[[print|QS-print-cmd]]&gt;
* &lt;[[send|QS-send-cmd]]&gt;
* &lt;[[osc|QS-osc-cmd]]&gt;
* &lt;[[out|QS-out-cmd]]&gt;
* &lt;[[trigger|QS-trigger-cmd]]&gt;
* &lt;[[if|QS-if-cmd]]&gt;
* &lt;[[while|QS-while-cmd]]&gt;
* &lt;[[anim|QS-anim-cmd]]&gt;
* &lt;[[play|QS-play-cmd]]&gt;
* &lt;[[stop|QS-stop-cmd]]&gt;
* &lt;[[pause|QS-pause-cmd]]&gt;
* &lt;[[resume|QS-resume-cmd]]&gt;
* &lt;[[shutdown|QS-shutdown-cmd]]&gt;
* &lt;[[debugger|QS-debugger-cmd]]&gt;


### Explained
the &lt;else&gt; cmd works like 'else' in classical langauges 
