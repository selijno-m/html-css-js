# html-css-js
Learn HTML, CSS, &amp; JavaScript crash course from Net Ninja

//==18-12-2026 (Forms)==//
*HTML Web Forms*
We use web forms to capture user information and that user information can be for different things
Example:
 - Login form (capture the user login credentials like email and password)
 - Contact form (captures a name and message and contact number etc)
 - Sign up form
 - Feedback form
 - Search form
 - etc

Web forms made up of a series of different input fields
Forms use <form action=""></form> tag to cover the whole forms include input fields and <input type="text" id="" name=""> tag for the input fields
*type=""* attribute describes the type of input field or the type of data we expect from the user
*id=""* attribute is a identifier for the input tag, value of this attribute must be unique and no other elements on this page can have the same id. 
 - can use in css as a hook for styling
 - can use in javascript as a hook in case we want to reach in to the html and add some interactivity with
 - can link it up with a specific label (what of use i should do)
*name=""* attribute can be used for server side processing, server side file (example php) could use this attribute to get the value from that particular input field. this attribute also grouping different parts of forms (input fields) together (example when use radio button)
*value=""* attribute can be used for server side to see which value is submitted
*placeholder* attribute can tell user that they must fill the input fields or their forms cannot be submitted
*for=""* attribute can be used to linked the label tag to the id at the input tag
*action=""* attribute tells the browser what to do when we submit form

<label for=""></label> tag to tell the user, what to type in a input field. this tag is make for the input fields (like a title for the input fields) and make the input fields focus while we click the label (title)

<select name="" id=""></select> tag is for covering the dropdown fields
<option value=""></option> tag is for the option field of the dropdown option
<textarea name="" id=""></textarea> tag is for user to input long text in a input field

Quotes: With understanding comes a better memory of things
Tips: press "alt" then click the code fields that you want to change at the same time