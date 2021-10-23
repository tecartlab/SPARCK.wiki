# [[home|QueScript]]/[[reference v0.x|QS0-Reference]]/[[{expressions}|QS0-Expressions]]/Usage

this is a complete list where inside the quescript [[{expressions}|QS0-Expressions]] can be used

    <anim name="anim1" duration="{expr}" fadeout="{expr}">
        <track name="track1" fadeto="{expr}">0. {expr}</track>
        <send>/sendadress command {expr} {expr}</send>
    </anim>
&lt;[[anim|QS0-anim-cmd]]&gt;  
&lt;[[track|QS0-track-cmd]]&gt;

    <expr>{expr}</expr>
&lt;[[expr|QS0-expr-cmd]]&gt;  

    <wait until="{expr}"/>
    <wait while="{expr}"/>
&lt;[[wait|QS0-wait-cmd]]&gt;  

    <print>{expr}</print>
&lt;[[print|QS0-print-cmd]]&gt;  

    <send>/sendadress {expr}</send>
&lt;[[send|QS0-send-cmd]]&gt;  

    <out>{expr}</out>
&lt;[[out|QS0-out-cmd]]&gt;  

    <osc>{expr}</osc>
&lt;[[osc|QS0-osc-cmd]]&gt;  

    <trigger>{expr} {expr}</trigger>
&lt;[[trigger|QS0-trigger-cmd]]&gt;  

    <while init="{expr}" condition="{expr}" next="{expr}">
    </while>
&lt;[[while|QS0-while-cmd]]&gt;  

    <if true={expr}>
        <else>
        </else>
    </if>
&lt;[[if|QS0-if-cmd]]&gt;  

###Usage Examples

    <expr>{global = if(global==0, 45, global)}</expr>
Allows to execute expressions. Since it is also possible to assign variables inside expressions, more complex algorithmic constructions are possible.

    <anim name="anim1" duration="10s" fadeout="2s">
        <track name="t1" fadeto="{log(global)}">0. {global}</track>

&lt;[[track|QS0-track-cmd]]&gt; in combination with &lt;[[anim|QS0-anim-cmd]]&gt; creates two variables that changes its value over time, from the first set value (0) to the last set value ({global}) in 10 seconds.

the name of the first variable is t1 and can only be used inside the &lt;[[anim|QS0-anim-cmd]]&gt; command.
the name of the second variable is anim1.t1 and can be used inside the &lt;[[que|QS0-que-cmd]]&gt; command (as soon as the &lt;[[anim|QS0-anim-cmd]]&gt; node was executed)

        <send>/sendadress command {t1} {anim1.t1}</send>

this &lt;[[send|QS0-send-cmd]]&gt; command references the created values and creates a send message.

    </anim>

    <wait until="{anim1.t1 > (var_1 / 2)}"/>

the &lt;[[wait|QS0-wait-cmd]]&gt; command waits until the value of the variable anim1.t1 is greater than half of val_1. If this &lt;[[wait|QS0-wait-cmd]]&gt; command was right after the &lt;[[anim|QS0-anim-cmd]]&gt; command, it would wait for 5s before the script carries on, because it takes the &lt;[[anim|QS0-anim-cmd]]&gt; command 10 seconds to reach var_1 for the variable anim1.t1.
