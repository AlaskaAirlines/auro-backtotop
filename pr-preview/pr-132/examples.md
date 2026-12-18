## Basic

<div class="exampleWrapper">
<!-- AURO-GENERATED-CONTENT:START (FILE:src=./../apiExamples/basic.html) -->
<!-- The below content is automatically added from ./../apiExamples/basic.html -->
<auro-backtotop>
<span slot="ariaLabel">Back to top</span>
    Back to top
</auro-backtotop>
<!-- AURO-GENERATED-CONTENT:END -->
<!-- AURO-GENERATED-CONTENT:START (FILE:src=./../apiExamples/basic_button-only.html) -->
<!-- The below content is automatically added from ./../apiExamples/basic_button-only.html -->
<auro-button
    aria-label="Back to top"
    shape="pill"
    size="lg">
    Back to top
<auro-icon customcolor category="interface" name="arrow-up"></auro-icon>
</auro-button>
<!-- AURO-GENERATED-CONTENT:END -->
</div>
<auro-accordion alignRight>
<span slot="trigger">See code</span>
<!-- AURO-GENERATED-CONTENT:START (CODE:src=./../apiExamples/basic.html) -->
<!-- The below code snippet is automatically added from ./../apiExamples/basic.html -->

<pre class="language-html"><code class="language-html">&lt;auro-backtotop&gt;
  &lt;span slot="ariaLabel"&gt;Back to top&lt;/span&gt;
  Back to top
&lt;/auro-backtotop&gt;</code></pre>
<!-- AURO-GENERATED-CONTENT:END -->
</auro-accordion>

## Property and attribute examples

### Disabled

Set `disabled` to turn the button off.

<div class="exampleWrapper">
<!-- AURO-GENERATED-CONTENT:START (FILE:src=./../apiExamples/disabled_button-only.html) -->
<!-- The below content is automatically added from ./../apiExamples/disabled_button-only.html -->
<auro-button
    aria-label="Back to top"
    disabled
    shape="pill"
    size="lg">
    Back to top
<auro-icon customcolor category="interface" name="arrow-up"></auro-icon>
</auro-button>
<!-- AURO-GENERATED-CONTENT:END -->
</div>
<auro-accordion alignRight>
<span slot="trigger">See code</span>
<!-- AURO-GENERATED-CONTENT:START (CODE:src=./../apiExamples/disabled.html) -->
<!-- The below code snippet is automatically added from ./../apiExamples/disabled.html -->

<pre class="language-html"><code class="language-html">&lt;auro-backtotop disabled&gt;
  &lt;span slot="ariaLabel"&gt;Back to top&lt;/span&gt;
  Back to top
&lt;/auro-backtotop&gt;</code></pre>
<!-- AURO-GENERATED-CONTENT:END -->
</auro-accordion>

### Variant

Set `variant="secondary"` for a quieter button. The default is `primary`.

<div class="exampleWrapper">
<!-- AURO-GENERATED-CONTENT:START (FILE:src=./../apiExamples/variant_button-only.html) -->
<!-- The below content is automatically added from ./../apiExamples/variant_button-only.html -->
<auro-button
    aria-label="Back to top"
    variant="secondary"
    shape="pill"
    size="lg">
    Back to top
<auro-icon customcolor category="interface" name="arrow-up"></auro-icon>
</auro-button>
<!-- AURO-GENERATED-CONTENT:END -->
</div>
<auro-accordion alignRight>
<span slot="trigger">See code</span>
<!-- AURO-GENERATED-CONTENT:START (CODE:src=./../apiExamples/variant.html) -->
<!-- The below code snippet is automatically added from ./../apiExamples/variant.html -->

<pre class="language-html"><code class="language-html">&lt;auro-backtotop variant="secondary"&gt;
  &lt;span slot="ariaLabel"&gt;Back to top&lt;/span&gt;
  Back to top
&lt;/auro-backtotop&gt;</code></pre>
<!-- AURO-GENERATED-CONTENT:END -->
</auro-accordion>

## Slot examples

### ARIA label

Use the `ariaLabel` slot to set the text screen readers read for the button, such as "Back to top". Without it, screen readers read "arrow-up", which names the icon instead of the action.

<div class="exampleWrapper">
<!-- AURO-GENERATED-CONTENT:START (FILE:src=./../apiExamples/aria-label_button-only.html) -->
<!-- The below content is automatically added from ./../apiExamples/aria-label_button-only.html -->
<auro-button
    aria-label="Back to top"
    shape="pill"
    size="lg">
    Back to top
<auro-icon customcolor category="interface" name="arrow-up"></auro-icon>
</auro-button>
<!-- AURO-GENERATED-CONTENT:END -->
</div>
<auro-accordion alignRight>
<span slot="trigger">See code</span>
<!-- AURO-GENERATED-CONTENT:START (CODE:src=./../apiExamples/aria-label.html) -->
<!-- The below code snippet is automatically added from ./../apiExamples/aria-label.html -->

<pre class="language-html"><code class="language-html">&lt;auro-backtotop&gt;
  &lt;span slot="ariaLabel"&gt;Back to top&lt;/span&gt;
  Back to top
&lt;/auro-backtotop&gt;</code></pre>
<!-- AURO-GENERATED-CONTENT:END -->
</auro-accordion>
