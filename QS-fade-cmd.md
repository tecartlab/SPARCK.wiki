# [[home|QueScript]]/[[reference|QS-Reference]]/&lt;fade&gt;
&lt;fade name="(string)" timeout="[[time|QS-Timestring]]|[[{expr}|QS-Expressions]])"&gt;

### Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait countdown="2s"/>
    <fade name="simpleRamp" countdown="5s"/>

This example starts an animation with a duration of 5 seconds, waits for 2 seconds and then sends the animation a fadeout message.

### Attributes
* name = required. name of animation to fadeout. if the animation is a &lt;[[while|QS-while-cmd]]&gt;, it will stop the loop immediately.
* fadeout =  the fadeout time of the animation. This overrides the fadeout-attibute of the &lt;[[anim|QS-anim-cmd]]&gt; cmd.

### Child Commands
* None

### Explained
&lt;fade&gt; sends a 'fadeout' - message to all animations (&lt;[[anim|QS-anim-cmd]]&gt; , &lt;[[while|QS-while-cmd]]&gt;) with the indicated name inside this &lt;[[que|QS-que-cmd]]&gt;

### Notice
When using [[{expr}|QS-Expressions]] inside 'fadeout' the evaluated number is interpreted as milliseconds.