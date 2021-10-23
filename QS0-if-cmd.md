# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;if&gt;
&lt;if true="[[{expr}|QS0-Expressions]]"&gt;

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
* true =  its [[{expr}|QS0-Expressions]] has to be true (&gt;= 1) to execute the content, otherwise &lt;else&gt; is called, if it exists
* false =  its [[{expr}|QS0-Expressions]] has to be false (0) to execute the content, otherwise &lt;else&gt; is called, if it exists

### Child Commands
* &lt;[[else|QS0-else-cmd]]&gt;
* &lt;[[expr|QS0-expr-cmd]]&gt;
* &lt;[[print|QS0-print-cmd]]&gt;
* &lt;[[send|QS0-send-cmd]]&gt;
* &lt;[[osc|QS0-osc-cmd]]&gt;
* &lt;[[out|QS0-out-cmd]]&gt;
* &lt;[[trigger|QS0-trigger-cmd]]&gt;
* &lt;[[if|QS0-if-cmd]]&gt;
* &lt;[[while|QS0-while-cmd]]&gt;
* &lt;[[anim|QS0-anim-cmd]]&gt;
* &lt;[[play|QS0-play-cmd]]&gt;
* &lt;[[stop|QS0-stop-cmd]]&gt;
* &lt;[[pause|QS0-pause-cmd]]&gt;
* &lt;[[resume|QS0-resume-cmd]]&gt;
* &lt;[[shutdown|QS0-shutdown-cmd]]&gt;
* &lt;[[debugger|QS0-debugger-cmd]]&gt;

### Explained
the &lt;if&gt; cmd works like 'if' in classical langauges 
