###To use this tutorial, it is suggested that you know JavaScript, how to write JSON, and HTML. This works in jsbin (see comments)
##Part 1
So, to start off, lets begin by creating an index.html file. You can use whatever code you want here, but the important part is that no content should be in the body. The page probably will meltdown horribly if you put anything there. A simple index.html file might look like this:
```
<!doctype html>
<html>
<body>
<script src="/spark.js" type="text/javascript"></script> <!-- 
for jsbin use https://raw.github.com/PyScripter255/Spark/master/spark.js 
as the url and don't include main.js. Don't use https://raw.github.com/PyScripter255/Spark/master/spark.js
in production! Just testing please  -->
<script src="/main.js" type="text/javascript"></script>
</body>
</html>
```
Really bare bones, just a template that contains our JavaScript files. Please note that the order is important. Spark.js must come before your main file (main.js). Now that you have your HTML, it is just going to stay that way. The rest will be JavaScript. Okay, so now edit the main.js file (the JavaScript tab in jsbin). Type this:
``` 
Spark.create('a', {'href':'http://www.google.com'}, 'Google')
```
Now, view your file. You should see a link entitled "Google". Click on it. It will bring you to Google's homepage. Okay, so now to explain how that works. The first argument to the function Spark.create is a string that stands for the tag name. The second argument is a JSON object that lists the arguments. So, for  our anchor tag, the argument is the href argument, which tells the tag where to link to. Finally, the third argument is a string to go in between the opening and closing tag. The third argument is optional, but the second one is only option if you don't have a third argument. For example, you can do this:
``` 
Spark.create('a', {'href':'http://www.google.com')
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
Spark.create('button', {'type': 'submit'}, "Submit')`
Pretty cool right? That's an HTML form, in JavaScript! But wait, there isn't a form tag! Easily remedied:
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
Spark.start('form',{'action'>:'/upload','method':'POST'})
Spark.create('input', {'type': 'text, 'name': 'msg'})
Spark.create('button', {'type': 'submit'}, "Submit')
Spark.end('form')
```
So, you can start and end tags in addition to just creating them. This works with any tag technically, but is only meant for things like forms and divs.
##Part 3
So, we have see the major feature of Spark, which is creating HTML from JavaScript. The other thing that Spark includes is a wrapper for native AJAX calls. It looks like this:
```
Spark.ajax(typeOfRequest,url,callbackFunction>)
```
The callback function is passed the response text from the server. So, the callback function might look like this:
```
function callbackFunction(){
Spark.create('div',{},responseText)
}
```
That creates a div tag, and it contains the response text from the server. That points out one of the interesting features of Spark, which is that it pretty much eliminates the need for templating systems, because elements can be created with variables for values. Their is one more wrapper around AJAX that Spark includes. It's a built in get request. What we wrote above could be written like this instead:
``` 
Spark.get(url,callbackFunction)
```
Get requests are the most common type of requests in AJAX, so this simplifies the code a bit. Spark.ajax and Spark.get work the same way.