# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;while&gt;
&lt;while name="(string)" start="[[{expr}|QS-Expressions]]" repeat="[[{expr}|QS-Expressions]]" step="[[{expr}|QS-Expressions]])" &gt;

###Simple Example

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
* name = if name is set, &lt;while&gt; will sends an anim-message once the loop has exited (condition == false). this message can be caught by a &lt;wait anim="whileLoop"/&gt; cmd.
* init = if used, its [[{expr}|QS-Expressions]] is evaluated first. Usefull to create a local variable inside the loop.
* condition =  required. its [[{expr}|QS-Expressions]] has to be true (&gt;= 1) to go into the loop
* next = if used, its [[{expr}|QS-Expressions]] is evaluated after each loop. Useful to increment a local variable inside the loop.

### Child Commands
* &lt;[[expr|QS-expr-cmd]]&gt;
* &lt;[[print|QS-print-cmd]]&gt;
* &lt;[[send|QS-send-cmd]]&gt;
* &lt;[[osc|QS-osc-cmd]]&gt;
* &lt;[[out|QS-out-cmd]]&gt;
* &lt;[[if|QS-if-cmd]]&gt;
* &lt;[[play|QS-play-cmd]]&gt;
* &lt;[[stop|QS-stop-cmd]]&gt;
* &lt;[[shutdown|QS-shutdown-cmd]]&gt;
* &lt;[[pause|QS-pause-cmd]]&gt;
* &lt;[[resume|QS-resume-cmd]]&gt;
* &lt;[[fade|QS-fade-cmd]]&gt;
* &lt;[[trigger|QS-trigger-cmd]]&gt;
* &lt;[[debugger|QS-debugger-cmd]]&gt;

### Explained
the &lt;while&gt; cmd defines an loop like structure for an animation and works like 'while' or 'for' in classical languages 

### Notice
* if a name-attribute is used, once the condition is false the node will send an anim-message to be caught by a &lt;wait anim="whileLoop"/&gt; node.
* the init-attribute's expression {:whilevar = 0} sets the variable 'whilevar' to 0. the **:** at the beginning of the variable name indicates that if the variable doesn't exist yet, the script will create the 'whilevar' variable in the local variable scope. the &lt;while&gt; node (like the &lt;[[anim|QS-anim-cmd]]&gt; node) have a separate [[local variable scopes|QS-Expr-Variables]] to the &lt;[[que|QS-que-cmd]]&gt;. this way you can create variables that don't interfere with each other.