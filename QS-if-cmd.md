# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;if&gt;
&lt;if true="[[{expr}|QS-Expressions]]"&gt;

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
* true =  its [[{expr}|QS-Expressions]] has to be true (&gt;= 1) to execute the content, otherwise &lt;else&gt; is called, if it exists
* false =  its [[{expr}|QS-Expressions]] has to be false (0) to execute the content, otherwise &lt;else&gt; is called, if it exists

### Child Commands
* &lt;[[else|QS-else-cmd]]&gt;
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
the &lt;if&gt; cmd works like 'if' in classical langauges 
