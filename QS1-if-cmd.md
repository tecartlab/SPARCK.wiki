# [[home|QueScript]]/[[reference v1.x|QS1-Reference]]/&lt;if&gt;
&lt;if true="[[{expr}|QS1-Expressions]]"&gt;

### Simple Example

    <while name="whileLoop" init="{:whilevar = 0}" condition="{whilevar lt 100}" next="{whilevar = (whilevar + 1)}">
        <if true="{whilevar lt 50}">
            <print>inside while below 50: {whilevar}</print>
            <else>
                <print>inside while above 50: {whilevar}</print>
            </else>
        </if>
    </while>
    <wait anim="whileLoop"/>

### Attributes
* true =  its [[{expr}|QS1-Expressions]] has to be true (&gt;= 1) to execute the content, otherwise &lt;else&gt; is called, if it exists
* false =  its [[{expr}|QS1-Expressions]] has to be false (0) to execute the content, otherwise &lt;else&gt; is called, if it exists

### Child Commands
* &lt;[[else|QS1-else-cmd]]&gt;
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
the &lt;if&gt; cmd works like 'if' in classical langauges 
