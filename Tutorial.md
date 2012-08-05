<h3>To use this tutorial, it is suggested that you know JavaScript, how to write JSON, and HTML. We are going to use jsbin for our demo purposes</h3>

<h1>Part 1</h1>

<p>So, to start off, lets begin by creating an index.html file. You can use whatever code you want here, but the important part is that no content should be in the body. The page probably will meltdown horribly if you put anything there. A simple index.html file might look like this:</p>

<div class="highlight"><pre><span class="cp">&lt;!doctype html&gt;</span>
<span class="nt">&lt;html&gt;</span>
<span class="nt">&lt;body&gt;</span>
<span class="nt">&lt;script </span><span class="na">src=</span><span class="s">"/spark.js"</span> <span class="na">type=</span><span class="s">"text/javascript"</span><span class="nt">&gt;&lt;/script&gt;</span> <span class="c">&lt;!-- use https://raw.github.com/PyScripter255/Spark/master/spark.js in js as the url and don't include main.js in jsbin --&gt;</span>
<span class="nt">&lt;script </span><span class="na">src=</span><span class="s">"/main.js"</span> <span class="na">type=</span><span class="s">"text/javascript"</span><span class="nt">&gt;&lt;/script&gt;</span>
<span class="nt">&lt;/body&gt;</span>
<span class="nt">&lt;/html&gt;</span>
</pre></div>

<p>Really bare bones, just a template that contains our JavaScript files. Please note that the order is important. Spark.js <strong>must</strong> come before your main file (main.js). Now that you have your HTML, it is just going to stay that way. The rest will be JavaScript. Okay, so now edit the main.js file (the JavaScript tab in jsbin). Type this:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'a'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'href'</span><span class="o">:</span><span class="s1">'http://www.google.com'</span><span class="p">},</span> <span class="s1">'Google'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>Now, view your file. You should see a link entitled "Google". Click on it. It will bring you to Google's homepage. Okay, so now to explain how that works. The first argument to the function Spark.create is a string that stands for the tag name. The second argument is a JSON object that lists the arguments. So, for  our anchor tag, the argument is the href argument, which tells the tag where to link to. Finally, the third argument is a string to go in between the opening and closing tag. The third argument is optional, but the second one is only option if you don't have a third argument. For example, you can do this:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'a'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'href'</span><span class="o">:</span><span class="s1">'http://www.google.com'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>or</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'a'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>but not</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'a'</span><span class="p">,</span> <span class="s1">'Google'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>If you want to omit the attributes do this:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'a'</span><span class="p">,</span> <span class="p">{},</span> <span class="s1">'Google'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<h1>Part 2</h1>

<p>By now, you probably get how to make HTML with Spark. We could even create a whole web page like that. Like so:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'input'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'type'</span><span class="o">:</span> <span class="s1">'text, '</span><span class="nx">name</span><span class="s1">': '</span><span class="nx">msg</span><span class="s1">'})</span>
<span class="s1">Spark.create('</span><span class="nx">button</span><span class="s1">', {'</span><span class="nx">type</span><span class="s1">': '</span><span class="nx">submit</span><span class="s1">'}, "Submit'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>Pretty cool right? That's an HTML form, in JavaScript! But wait, there isn't a form tag! Easily remedied:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'form'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'action'</span><span class="o">:</span> <span class="s1">'/upload'</span><span class="p">,</span> <span class="s1">'method'</span><span class="o">:</span> <span class="s1">'POST'</span><span class="p">})</span>
<span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'input'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'type'</span><span class="o">:</span> <span class="s1">'text, '</span><span class="nx">name</span><span class="s1">': '</span><span class="nx">msg</span><span class="s1">'})</span>
<span class="s1">Spark.create('</span><span class="nx">button</span><span class="s1">', {'</span><span class="nx">type</span><span class="s1">': '</span><span class="nx">submit</span><span class="s1">'}, "Submit'</span><span class="p">)</span><span class="err">`</span>
</pre></div>

<p>Or is it? If you tried the above method, then the HTML you output would look somewhat like this:</p>

<div class="highlight"><pre><span class="nt">&lt;form</span> <span class="na">action=</span><span class="s">"/upload"</span> <span class="na">method=</span><span class="s">"POST"</span><span class="nt">&gt;&lt;/form&gt;</span> <span class="nt">&lt;input</span> <span class="na">type=</span><span class="s">"text"</span> <span class="na">name=</span><span class="s">"msg"</span><span class="nt">&gt;&lt;button</span> <span class="na">type=</span><span class="s">"submit"</span><span class="nt">&gt;</span>Submit<span class="nt">&lt;/button&gt;</span>`
</pre></div>

<p>That won't work. So what do you do? Well, we have a way to work with that. The way to make forms is like this:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">start</span><span class="p">(</span><span class="s1">'form'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'action'</span><span class="o">:</span> <span class="s1">'/upload'</span><span class="p">,</span> <span class="s1">'method'</span><span class="o">:</span> <span class="s1">'POST'</span><span class="p">})</span>
<span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'input'</span><span class="p">,</span> <span class="p">{</span><span class="s1">'type'</span><span class="o">:</span> <span class="s1">'text, '</span><span class="nx">name</span><span class="s1">': '</span><span class="nx">msg</span><span class="s1">'})</span>
<span class="s1">Spark.create('</span><span class="nx">button</span><span class="s1">', {'</span><span class="nx">type</span><span class="s1">': '</span><span class="nx">submit</span><span class="s1">'}, "Submit'</span><span class="p">)</span>
<span class="nx">Spark</span><span class="p">.</span><span class="nx">end</span><span class="p">(</span><span class="s1">'form'</span><span class="p">)</span>
</pre></div>

<p>So, you can start and end tags in addition to just creating them. This works with any tag technically, but is only meant for things like forms and divs.</p>

<h1>Part 3</h1>

<p>So, we have see the major feature of Spark, which is creating HTML from JavaScript. The other thing that Spark includes is a wrapper for native AJAX calls. It looks like this:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">ajax</span><span class="p">(</span><span class="nx">typeOfRequest</span><span class="p">,</span> <span class="nx">url</span><span class="p">,</span> <span class="nx">callbackFunction</span><span class="p">)</span>
</pre></div>

<p>The callback function is passed the response text from the server. So, the callback function might look like this:</p>

<div class="highlight"><pre><span class="kd">function</span> <span class="nx">callbackFunction</span><span class="p">(</span><span class="nx">responseText</span><span class="p">){</span>
<span class="nx">Spark</span><span class="p">.</span><span class="nx">create</span><span class="p">(</span><span class="s1">'div'</span><span class="p">,</span> <span class="p">{},</span> <span class="nx">responseText</span><span class="p">)</span>
<span class="p">}</span>
</pre></div>

<p>That creates a div tag, and it contains the response text from the server. That points out one of the interesting features of Spark, which is that it pretty much eliminates the need for templating systems, because elements can be created with variables for values. Their is one more wrapper around AJAX that Spark includes. It's a built in get request. What we wrote above could be written like this instead:</p>

<div class="highlight"><pre><span class="nx">Spark</span><span class="p">.</span><span class="nx">get</span><span class="p">(</span><span class="nx">url</span><span class="p">,</span> <span class="nx">callbackFunction</span><span class="p">)</span>
</pre></div>

<p>Get requests are the most common type of requests in AJAX, so this simplifies the code a bit. Spark.ajax and Spark.get work the same way.</p>