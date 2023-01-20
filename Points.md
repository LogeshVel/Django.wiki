# To go back to the request page

![image](https://user-images.githubusercontent.com/69865283/213743880-d87d7eb0-24c5-48d7-8c91-94259edb1ed5.png)

# Filter DB based on query param

Here q is the query param based on that we are quering the database. Query param is optional so we do chk for the logic and also the filter is case insensitive. It all depends on the requirement

![image](https://user-images.githubusercontent.com/69865283/213747160-0e051699-c4da-4a36-82c4-fea64efc04b2.png)

# Search in the database from GUI

Before the code we need to under stand the basic html form working.

Form with the **GET** method can actually query the url that we specify in the form **action** attribute from the input we type using the **name** attribute as the Query paramter key and value as the text we type for that form input field.

Ex:


This is the target url : https://www.w3schools.com/tags/tryit.asp?filename=tryhtml_input_name


here **filename** is the query paramter and **tryhtml_input_name** is the value for that param.

__https://www.w3schools.com/tags/tryit.asp__ this is the url we will use that in the action for that Form with the method as **GET**.


This is how that page looks like

![image](https://user-images.githubusercontent.com/69865283/213751181-0fd18fdd-2009-45ac-82be-ec85c6c68bd0.png)


I will edit code as per our need

```html
<!DOCTYPE html>
<html>
<body>

<h1>The input name attribute</h1>

<form method="GET" action="https://www.w3schools.com/tags/tryit.asp">
  <input type="text" id="lname" name="filename">
</form>

</body>
</html>
```

This is the code i will use.


![image](https://user-images.githubusercontent.com/69865283/213751392-75794f34-9950-49ef-97ba-fa5278896ba1.png)



In the taxt field when i type the file name we need, which is **tryhtml_input_name** then it will be got for us.



![image](https://user-images.githubusercontent.com/69865283/213751646-a3e5c158-21b3-4210-9e9d-7cbb97868c48.png)

about to give enter now after typing that filename


**Now that page is request and displayed for us by this form**

![image](https://user-images.githubusercontent.com/69865283/213751839-924d2aa7-d83f-4ca2-bf17-f4b9fe6ec504.png)

> What happend is the value we entered is the query param value and the query param key is the **name** attribute of the input tag so this query param is applied to the url mentioned in the action attribute once we give enter then the url in action + query param (key is the name attribute and the value is the value for this input filed) is requested the GET request as provided by the Form.

## in django

View (home url)

![image](https://user-images.githubusercontent.com/69865283/213752825-9a0968c6-3d04-4bef-a327-560d59fc0040.png)

Query all if no query parameter(?q=value) is passed if passed then find that in the Model and return it back to template

Template (Query template not the home template)

![image](https://user-images.githubusercontent.com/69865283/213752643-3153311c-f836-4303-96f6-b43d6f24c9d6.png)







