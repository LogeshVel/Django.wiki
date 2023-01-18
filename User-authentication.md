# accounts/ url

We can add the accounts url in our project urls.py and by including the django builting urls. below you can see the number of variables thats been available by adding the ```accounts/``` url.

![image](https://user-images.githubusercontent.com/69865283/213061491-a02fae33-45b3-4570-b409-3fde04d6b2b7.png)

When we try to hit the login page after including the accounts/ url

![image](https://user-images.githubusercontent.com/69865283/213061868-cd05dac5-937e-4034-b5a2-cb71f3ba694b.png)

- we are responsible to create the template file.

> login.html -> under project/templates/registration

![image](https://user-images.githubusercontent.com/69865283/213062929-c9dcb8ef-e24d-4b0e-b821-d96df5802977.png)

![image](https://user-images.githubusercontent.com/69865283/213063086-75311ac9-6c4e-4445-87b8-547e1cb1ff73.png)

![image](https://user-images.githubusercontent.com/69865283/213063120-7a096f78-3372-4f7d-92e9-85f4bc946ee6.png)

![image](https://user-images.githubusercontent.com/69865283/213063159-e5ae95a8-9549-415d-94ba-a11895795c7a.png)


![image](https://user-images.githubusercontent.com/69865283/213063188-37bc75be-a0a7-4357-aa5e-2105b95db693.png)

![image](https://user-images.githubusercontent.com/69865283/213063220-49dfb6c6-b1a8-4b5e-850c-b0eef916e123.png)

![image](https://user-images.githubusercontent.com/69865283/213063256-6f30e380-f1fa-4032-ae66-c7dc4525e977.png)

- now we need to create another template for the login success redirection template.

 or else we could make the redirect to the homepage by adding the **LOGIN_REDIRECT** variable in the settings.py

![image](https://user-images.githubusercontent.com/69865283/213063823-e0116019-ecbc-4fb3-bf1b-c7c7989ba1e7.png)

it takes to the homepage after the successful auth

![image](https://user-images.githubusercontent.com/69865283/213064078-102a62b8-7750-4eaa-8f54-d433711a4d25.png)

# User authentication on views

Make access to certain page only after success auth of the user.










