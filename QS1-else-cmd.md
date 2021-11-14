# [[home|QueScript]]/[[reference v1.x|QS1-Reference]]/&lt;[[if|QS1-if-cmd]]&gt;/&lt;else&gt;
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
* &lt;[[if|QS1-if-cmd]]&gt;

### Child Commands
* &lt;[[expr|QS1-expr-cmd]]&gt;
* &lt;[[print|QS1-print-cmd]]&gt;
* &lt;[[send|QS1-send-cmd]]&gt;
* &lt;[[osc|QS1-osc-cmd]]&gt;
* &lt;[[out|QS1-out-cmd]]&gt;
* &lt;[[trigger|QS1-trigger-cmd]]&gt;
* &lt;[[if|QS1-if-cmd]]&gt;
* &lt;[[while|QS1-while-cmd]]&gt;
* &lt;[[anim|QS1-anim-cmd]]&gt;
* &lt;[[play|QS1-play-cmd]]&gt;
* &lt;[[stop|QS1-stop-cmd]]&gt;
* &lt;[[pause|QS1-pause-cmd]]&gt;
* &lt;[[resume|QS1-resume-cmd]]&gt;
* &lt;[[shutdown|QS1-shutdown-cmd]]&gt;
* &lt;[[debugger|QS1-debugger-cmd]]&gt;


### Explained
the &lt;else&gt; cmd works like 'else' in classical langauges 
