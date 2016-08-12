By the default RazorLight encodes Model values as HTML, but sometimes you want to output them as is.

### Example
````CSharp
string content = "Hello @Model.Name";
var model = new
{
    Name = "\"John Doe\""
};

string result = engine.ParseString(content, model);

//Output - Hello &quot;Jogn Doe&quot;
````
Use ````@Raw()```` method to output value without encoding it

````CSharp
string content = "Hello @Raw(Model.Name)";

//Output - Hello "John Doe"