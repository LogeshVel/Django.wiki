![image](https://user-images.githubusercontent.com/69865283/212478286-b4811287-47e4-4783-b1a6-61f37b0efa1d.png)

![image](https://user-images.githubusercontent.com/69865283/212478978-5823f822-3221-40b3-b7c3-8566c81aefe3.png)

# Form Class

[Forms - Doc](https://docs.djangoproject.com/en/4.1/topics/forms/)

[Form fields - Doc](https://docs.djangoproject.com/en/4.1/ref/forms/fields/)

![image](https://user-images.githubusercontent.com/69865283/212530366-f23e9021-7fe0-4622-884c-f263c31524c2.png)

**Django form class takes the heavy lifting of the HTML forms by generating all the input fields of the forms in the FormClass. In the HTML template we only need to provide the form tag and the submit tag**

- In the Form class we will mention our input fields

![image](https://user-images.githubusercontent.com/69865283/212532569-e6c1f03e-2a4c-46e2-8209-cb00efe90e05.png)

- And in the template(html file) just give the  ```{{ form }}``` inside the HTML form tag. And we should give the csrf protect for that we could use the csrf_token tag. ```{% csrf_token %}```

the **form** will be pass from the views context like all other variables

![image](https://user-images.githubusercontent.com/69865283/212532907-77e95dd0-2481-4d64-9f5c-3a70d9b30ee5.png)

- views

![image](https://user-images.githubusercontent.com/69865283/212532802-92787afc-ab16-4a28-bf3f-9a5f5c67a627.png)

outputs

![image](https://user-images.githubusercontent.com/69865283/212532960-3ebadc15-8652-4e63-bed5-73318b22a1a8.png)

# Django Forms - Template Rendering

![image](https://user-images.githubusercontent.com/69865283/212535501-b2939fbb-ecf5-400b-bbca-826fceccf4db.png)

- Render the form inside a paragraph

![image](https://user-images.githubusercontent.com/69865283/212535579-57bed25e-5f49-4ad3-8fc9-8c1261c46871.png)

![image](https://user-images.githubusercontent.com/69865283/212535586-89f21b73-fa57-4f12-9577-42e6f4e5c215.png)

- We can use the bootstrap to make the form nicer

[Bootstrap - Doc](https://getbootstrap.com/docs/5.3/forms/form-control/)

in the html template ```import the bootstrap css``` and then loop through the Django form fields and place them in a div

![image](https://user-images.githubusercontent.com/69865283/212535812-2188926c-4c9c-469d-b560-438b394d7cec.png)

![image](https://user-images.githubusercontent.com/69865283/212535882-01a79e41-de2e-4273-b208-1f7713ed979a.png)

- used another bootstrap class for the form tag

![image](https://user-images.githubusercontent.com/69865283/212535938-2e51e1a5-39cd-43a3-bf26-a8971546db7f.png)

![image](https://user-images.githubusercontent.com/69865283/212535947-0d78d736-2e5a-47c4-a01b-49edf5ab9c34.png)

Choose the bootstrap design u like and then use them.








