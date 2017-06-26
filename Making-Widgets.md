# How to: Make Widgets

## Why do I want to make widgets?
Widgets are ways of saving bits of Spark.js code to use later. You create a widget by using the Spark.pack function. For example, here is how to create a simple form widget:
```
function formWg(){
Spark.start('form')
Spark.create('input', {'type': 'text'})
Spark.create('button', {'onclick': 'submit'})
Spark.end('form')
}
```
That is a basic function that creates a form. To make it a widget, do this:
```
Spark.pack('myWidget', formWg)
```
You can now access your widget like this:
```
Spark.widget.myWidget()
```
That creates an instance of your widget. NOTE: It is generally better form to write the function inline in Spark.pack. Like so:
```
Spark.pack('myWidget', function(){
    Spark.start('form')
    Spark.create('input', {'type': 'text'})
    Spark.create('button', {'onclick': 'submit'})
    Spark.end('form')
})
```
