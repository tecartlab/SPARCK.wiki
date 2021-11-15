# [[home|QueScript]]/[[reference v1.x|QS1-Reference]]/&lt;var&gt;

**&lt;var&gt; has ALWAYS to be the first node inside a &lt;script&gt; or &lt;que&gt; node**

### Simple Example

assign an array to a variable:

    <var name="variablename">{ARRAY(0,0,0)}</var>

reference an function to a variable:

    <var name="variablename">{-> ARRAY(COS(alpha),sin(alpha),2)}</var>


### Attributes
* name = name of a variable inside the scope of the node

### Explained
&lt;var&gt; instantiates a variable and sets either 
  * the result of the [[{expr}|QS1-Expressions]] as its value
  * the reference to the [[{expr}|QS1-Expressions]] as its value

setting a reference to a variable will execute the function each time the variable is used further along the code.
