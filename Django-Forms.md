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

# Widgets and Styling

![image](https://user-images.githubusercontent.com/69865283/212539527-6aa1da00-2d34-47ea-bf79-da3dec879746.png)

- css

![image](https://user-images.githubusercontent.com/69865283/212539606-61407183-dab9-4fbc-b268-41a3da6836c6.png)

- importing in the html template

![image](https://user-images.githubusercontent.com/69865283/212539685-69c6769c-dbde-41f0-9b19-a98f32654976.png)

![image](https://user-images.githubusercontent.com/69865283/212539697-8ac3b5fc-e8b1-4e3e-8b6d-41d2b8705466.png)

- given the ```myform``` class

![image](https://user-images.githubusercontent.com/69865283/212539720-a0fd5b07-abbe-44b4-8760-cf5632cd078e.png)

- migrate

![image](https://user-images.githubusercontent.com/69865283/212539745-be586924-2b11-4f0a-a5f2-b08a3a17f7c8.png)

![image](https://user-images.githubusercontent.com/69865283/212539769-c5edabdc-4cd1-4796-9448-d41f92da8933.png)

## widgets

[Widgets - Doc](https://docs.djangoproject.com/en/4.1/ref/forms/widgets/)

We could specify the widget for the particular field in the Forms Class.

![image](https://user-images.githubusercontent.com/69865283/212540262-0e6af9a9-4d5b-4560-b8a6-7938aa6c6419.png)


Also, we have the flexibility to set the HTML attribute with the help of ```attrs```

![image](https://user-images.githubusercontent.com/69865283/212540349-0390418f-3933-4308-a44e-c6befb731a89.png)

![image](https://user-images.githubusercontent.com/69865283/212540427-40cb89f6-3c68-4952-bde1-a2f952669cbe.png)

![image](https://user-images.githubusercontent.com/69865283/212540441-6c6b1591-d6d5-441f-86c8-0370a415e19b.png)

# ModelForm class

[Creating forms from models - Doc](https://docs.djangoproject.com/en/4.1/topics/forms/modelforms/)

![image](https://user-images.githubusercontent.com/69865283/212540689-901a7b87-2689-4e22-bcbc-5836773dd29f.png)

- create model

![image](https://user-images.githubusercontent.com/69865283/212540864-bbbd068d-bdb2-4879-a28e-496386c5b759.png)

- register the model

![image](https://user-images.githubusercontent.com/69865283/212540885-0a3f7adf-d870-489a-a603-7f870f4e29c8.png)

- makemigrations

![image](https://user-images.githubusercontent.com/69865283/212540898-c5793476-d6f6-4352-a6cc-909bec0e66f9.png)

- migrate

![image](https://user-images.githubusercontent.com/69865283/212540913-c6bee695-910f-4da7-b2e8-6d91f5ee04b5.png)

**Now the review model will be in our backend that is DB**

- now in our ```forms.py``` import the Review model for which Form needs to be created

![image](https://user-images.githubusercontent.com/69865283/212541014-7610d8b4-5671-4510-b1ec-b4f7140822cf.png)

in the forms.py just create a Class and in that create a subclass **Meta** with the field _model_ and assign our **Review** model

![image](https://user-images.githubusercontent.com/69865283/212542088-e221beb1-5d09-4a98-bce2-680c90da1951.png)

![image](https://user-images.githubusercontent.com/69865283/212542111-c012b286-7715-4d79-b33a-b47553088440.png)


Thats it. Django will create a form based on the Model for us.

- To create a entry in the database with the info provide by the user in the FormModel class, just use ```form.save()```

![image](https://user-images.githubusercontent.com/69865283/212541863-80c2ca00-b7b0-4e9e-98d6-d38e9b38c174.png)

This is will simply create an entry in the db

## Form Model customization

- we can give the custom labels for our Model fields in the form.

![image](https://user-images.githubusercontent.com/69865283/212542204-74456e65-7d57-42ef-8a88-ea15d5bd66d7.png)

![image](https://user-images.githubusercontent.com/69865283/212542213-609c6421-5a11-44e6-9bb3-0fa71466009a.png)

### form validators

- if we include the validator for the Models

![image](https://user-images.githubusercontent.com/69865283/212542628-88fd7a7f-afd0-4cbd-9f18-e100e553d23c.png)

> form.is_valid() in the view validates all this

![image](https://user-images.githubusercontent.com/69865283/212542654-0f222a5d-2902-4d86-8b68-9df5a1e92b28.png)

> If the change is done in the model page then run makemigrations and migrate

then if the form validation is failed and if we want to report to user then add the ```{{field.errors}}```

![image](https://user-images.githubusercontent.com/69865283/212543093-b956eb1b-57ee-4d8d-a425-499f83e95dee.png)

![image](https://user-images.githubusercontent.com/69865283/212543174-96efbb94-04b0-4503-a8cf-35b4bad7690b.png)

**To create a custom error message** 

[Form Fields - for err msg](https://docs.djangoproject.com/en/4.1/ref/forms/fields/)

![image](https://user-images.githubusercontent.com/69865283/212543846-32a541f3-e0c7-4dbb-a31e-2af49311c27e.png)

![image](https://user-images.githubusercontent.com/69865283/212544006-7f67c756-f26b-4534-8ab0-e771853bcc20.png)


# function based view to create with form and redirect

![image](https://user-images.githubusercontent.com/69865283/213738368-3a13f838-bc54-436f-a5f1-eec3e51bdbfd.png)

# function based view to update the form with prefilled

![image](https://user-images.githubusercontent.com/69865283/213742498-e746616b-cae2-47ed-ba18-d583d87376ae.png)

# function based view to delete the entry from db

![image](https://user-images.githubusercontent.com/69865283/213744568-88d6da75-1767-4274-ab49-a38258143b10.png)














