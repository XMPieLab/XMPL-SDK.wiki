This page contains a range of code samples that demonstrate different form field validation techniques available with XMPL.

# Text input field
#### Required (mandatory)
Simply add the "required" parameter to the input tag to make a text input field mandatory:
````html
<p>First name: <input name="firstname" 
   type="text" 
   xmp-write-ador="xmp.r['FirstName']" 
   required></p>
````

You can also provide better feedback to your users by adding error messages with ng-show. For example:

````html
<p>First name: <input name="firstname" 
   type="text" 
   xmp-write-ador="xmp.r['FirstName']" 
   required></p>
<div class="error" ng-show="form.firstname.$invalid">
<span ng-show="form.firstname.$error.required">The first name is mandatory</span>
</div>
````

You can test and adjust the above sample code in this [working code example](http://codepen.io/scouch1/pen/grqVRJ).

#### Regular expressions (pattern matching)
Regular expressions provide a powerful pattern matching capability that allows you to validate almost any kind of data entry. In this example the pattern needed for zipcode is 2 letters followed by either 4 or 5 digits.

````html
<p>Zip code: <input name="zipcode" 
  type="text" 
  xmp-write-ador="xmp.r['ZipCode']" 
  ng-pattern="/^[a-zA-Z]{2}[0-9]{4,5}$/"></p>
````

You can also combine the ng-pattern and the required parameter to make the field mandatory as well as conform to a particular pattern:

````html
<p>Zip code: <input name="zipcode" 
  type="text" 
  xmp-write-ador="xmp.r['ZipCode']" 
  ng-pattern="/^[a-zA-Z]{2}[0-9]{4,5}$/"
  required></p>
````

You can test and adjust the above code samples in this [working code example](http://codepen.io/scouch1/pen/RRdbww)

For more information on Regular Expressions, refer to [w3schools regular expressions reference] (http://www.w3schools.com/jsref/jsref_obj_regexp.asp)

# Email
When an input tag with type="email" also includes the required parameter, validation checks for basic email address format. Note that while this parameter is quick and easy to use, it is not 100% accurate and can permit some invalid email addresses. (A better method might be a Regular Expression pattern as described above.)
````html
<p>Email: <input name="email" 
  type="email" 
  xmp-write-ador="xmp.r['Email']" 
  required></p>
````

You can test and adjust the above sample code in this [working code example](http://codepen.io/scouch1/pen/grqVRJ) which also demonstrates how you can show different error messages to the user based on whether they provide a value, and/or whether the value is a valid email address.

# Further reading
For more information, you can refer to:

[Angular JS Form documentation] (https://code.angularjs.org/1.3.0/docs/guide/forms)  

[XMPie Campus video demonstrating form validation](http://campus.xmpie.com/circletraining/Video.aspx?title=Validation)