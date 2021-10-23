# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/&lt;anim&gt;
&lt;anim name="(string)" duration="[[time|QS0-Timestring]]|[[{expr}|QS0-Expressions]])" fadeout="[[time|QS0-Timestring]]|[[{expr}|QS0-Expressions]])" loop="no|normal|palindrome"&gt;

### Simple Example

    <anim name="simpleRamp" duration="5s" fadeout="2s">
        <track name="t1">0. 1.</track>
        <send>/address ramp {t1}</send>
    </anim>
    <wait anim="simpleRamp"/>

### Attributes
* name = required. name of animation
* duration = the duration of the animation. 1)
* fadeout =  the fadeout time of the animation. 1)
* loop = loop mode: no|normal|palindrome

### Child Commands
* &lt;[[track|QS0-track-cmd]]&gt;
* &lt;[[keys|QS0-keys-cmd]]&gt; 2)
* &lt;[[expr|QS0-expr-cmd]]&gt;
* &lt;[[print|QS0-print-cmd]]&gt;
* &lt;[[send|QS0-send-cmd]]&gt;
* &lt;[[osc|QS0-osc-cmd]]&gt;
* &lt;[[out|QS0-out-cmd]]&gt;
* &lt;[[if|QS0-if-cmd]]&gt;
* &lt;[[debugger|QS0-debugger-cmd]]&gt;

### Explained
&lt;anim&gt; creates key-based animations. It needs at least one &lt;[[track|QS0-track-cmd]]&gt; cmnd and one message (&lt;[[print|QS0-print-cmd]]&gt;, &lt;[[send|QS0-send-cmd]]&gt;, &lt;[[osc|QS0-osc-cmd]]&gt;, &lt;[[out|QS0-out-cmd]]&gt;). &lt;[[track|QS0-track-cmd]]&gt; defines a set of simple ramps that are interpolated during the specified duration of the animation. with &lt;[[keys|QS0-keys-cmd]]&gt; it is possible to adjust the timing of those ramps.

if &lt;anim&gt; has no loop and has reached its target, it will send an internal anim-message with its name, which can be picked up by a &lt;[[wait|QS0-wait-cmd]]&gt; cmnd. this way it is possible to let the quescript wait until an anim has finished until it continues.

if &lt;anim&gt; is fading out and has reached its end, it will send an internal faded-message with its name, which can be picked up by a &lt;[[wait|QS0-wait-cmd]]&gt; cmnd. this way it is possible to let the quescript wait until an anim has finished fading out until it continues.

### Notice 1)
When using [[{expr}|QS0-Expressions]] inside 'duration' and 'fadeout', the evaluated number is interpreted as milliseconds.

### Notice 2)
Only maximal one &lt;[[keys|QS0-keys-cmd]]&gt; cmnd is allowed and applies to all &lt;[[track|QS0-track-cmd]]&gt; cmnds. This means the number of &lt;[[track|QS0-track-cmd]]&gt; values must be n+2 of the &lt;[[keys|QS0-keys-cmd]]&gt; values.