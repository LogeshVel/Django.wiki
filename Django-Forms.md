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



