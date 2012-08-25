###To use this tutorial, it is suggested that you know JavaScript, how to write JSON, and HTML. CSS is optional.

NOTE: This works in jsbin if you use https://raw.github.com/PyScripter255/Spark/master/spark.js as the url for spark.js and don't include main.js, use the JavaScript tab. Don't use that url in production! Just testing.

##Part 1

So, to start off, let's create a index.html file. You can use whatever code you want here, but remember that the script inserts HTML directly after itself. A simple index.html file might look like this:

```

<!doctype html>

<html>

<body>

<script src="/spark.js" type="text/javascript"></script>

<script src="/main.js" type="text/javascript"></script>

</body>

</html>

```

Really bare bones, just a template that contains our JavaScript files. Please note that the order is important. Spark.js must come before your main file (main.js). Now that you have your HTML, it is just going to stay that way. The rest will be JavaScript. Okay, so now edit the main.js file by typing this:

``` 

Spark.create('a', {'href':'http://www.google.com'}, 'Google')

```

Now, view your index.html file. You should see a link entitled "Google". Click on it. It will bring you to Google's homepage. Okay, so now to explain how that works. The first argument to the function Spark.create is a string that stands for the tag name. The second argument is a JSON object that lists the arguments. So, for  our anchor tag, the argument is the href argument, which tells the tag where to link to. Finally, the third argument is a string to go in between the opening and closing tag. The third argument is optional, but the second one is only option if you don't have a third argument. For example, you can do this:

``` 

Spark.create('a', {'href':'http://www.google.com'})

```

or

``` 

Spark.create('a')

```

but not

``` 

Spark.create('a', 'Google')

```

If you want to omit the attributes do this:

``` 

Spark.create('a', {}, 'Google')

```

##Part 2

By now, you probably get how to make HTML with Spark. We could even create a whole web page like that. Like so:

``` 

Spark.create('input', {'type': 'text, 'name': 'msg'})

Spark.create('button', {'type': 'submit'}, "Submit')

```

Pretty cool right? That's an HTML form, in JavaScript! But wait, there isn't a form tag! Easily remedied:

``` 

Spark.create('form', {'action': '/upload', 'method': 'POST'})

Spark.create('input', {'type': 'text, 'name': 'msg'})

Spark.create('button', {'type': 'submit'}, "Submit')

```

Or is it? If you tried the above method, then the HTML you output would look somewhat like this:

``` 

<form action="/upload" method="POST"></form> <input type="text" name="msg"><button type="submit">Submit</button>

```

That won't work. So what do you do? Well, we have a way to work with that. The way to make forms is like this:

```

Spark.start('form',{'action': '/upload','method':'POST'})

Spark.create('input', {'type': 'text', 'name': 'msg'})

Spark.create('button', {'type': 'submit'}, "Submit')

Spark.end('form')

```

So, you can start and end tags in addition to just creating them. This works with any tag technically, but is only meant for things like forms and divs.

##Part 3

So, we have seen the major feature of Spark, which is creating HTML from JavaScript. The other thing that Spark includes is a wrapper for native AJAX calls. It looks like this:

```

Spark.ajax(typeOfRequest, url, callbackFunction)

```

The callback function is passed the response text from the server. So, the callback function might look like this:

```

function callbackFunction(responseText){

Spark.create('div',{},responseText)

}

```

That creates a div tag, and it contains the response text from the server. That points out one of the interesting features of Spark, which is that it pretty much eliminates the need for templating systems, because elements can be created with variables for values. There is another wrapper around AJAX that Spark includes. It's a built-in get request. What we wrote above could be written like this instead:

``` 

Spark.get(url, callbackFunction)

```

Get requests are the most common type of requests in AJAX, so this simplifies the code a bit. Spark.ajax and Spark.get work the same way. 

If your a super AJAX master, you can use the Spark.superAjax function. It works the same as Spark.ajax, but instead of the response **text** you get the AJAX object passed to the callback. So, with superAjax, we would write the above request request like this:



```

Spark.superAjax("get", '/post', callbackFunction)

```



The callback function would look like this:



```

function callbackFunction(resObj){

Spark.create('div',{},resObj.responseText)

}

```

Spark.superAjax is unnecessary for most tasks, but is useful for advanced AJAX.



##Part 4

A quirk in the coding style of Spark.js also created a feature. 'Spark' is a bit long to always be typing. Instead you can easily bind 'Spark' to a variable. Like so:

``` 

Spark.create("button", {}, "Test") // Works

$.create("button", {}, "Test") // Doesn't Work



var $ = Spark



Spark.create("button", {}, "Test") // Works

$.create("button", {}, "Test") // Works

```

That binding can be done with any variable, so it works like jQuery.noConflict(). That way, Spark.js can be used with any framework out of the box (as long as it doesn't have a 'Spark' variable. If it does, then set a variable to 'Spark', set 'Spark' to undefined, and then load the other library with a 'Spark' variable).



##Part 5

###This is were you might want to know CSS.

You can create CSS styles with Spark.js, much like you can create HTML. You use the Spark.addStyle function. It works like this:

```

Spark.addStyle(".myClass", {'color': 'blue', 'background-color': 'red'})

```

Just like you list HTML attributes in a JSON object with Spark.add, you list CSS properties a the JSON object with Spark.addClass.



##Part 6:

With Spark, you can create HTML elements. You can also access them, using Spark.sel() Spark.sel() works a lot like jQuery's selectors. You can get elements by style, id, or by a list by tag name. It works like this:



```

Spark.create("div", {'class': 'test1', 'id': 'test'}, "Test")

a = Spark.sel('#test')

b = Spark.sel('.test1')

c = Spark.sel('@div') // Works like document.getElementsByTagName

c[0].className // test1

b.id // test

a.className // test1

```

The only difference from jQuery is the '@' symbol's use. It returns a list of the tags of the name specified (like document.getElementsByTagName)



##Learn More
Read out tutorial on widgets [here](https://github.com/PyScripter255/Spark/wiki/Making-Widgets).