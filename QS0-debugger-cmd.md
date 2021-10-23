# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;debugger&gt;

### Simple Example

    <debugger scope="que">

### Attributes
* scope = (script|que|local) specifies which [[variable scope|QS0-Expr-Variables]] it should print out to the console. 
* name = gives the debug message an identifier.

### Child Commands
* None

### Explained
&lt;debugger&gt; allows in runtime to see all the used Variables, sorted by scope. It only works if the Max message `debug 1` is sent to the QueScript object.
