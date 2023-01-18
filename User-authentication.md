[User authentication - Doc](https://docs.djangoproject.com/en/4.1/topics/auth/)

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

- After authentication we could get some user infos in the homepage template

![image](https://user-images.githubusercontent.com/69865283/213064670-8e0afb4f-7320-416e-ac1c-14d05c86d3d3.png)

![image](https://user-images.githubusercontent.com/69865283/213064854-04fa7dc1-f212-4f13-80e0-69a513433cd5.png)

- note as for now, the auth happens only when u hit the accounts/login page. but if we type the homepage url in the url box then without auth we could access that page. we will fix that later.

## logout

![image](https://user-images.githubusercontent.com/69865283/213065443-982cdf3d-124c-4570-8885-763f25e39a9a.png)

- index.html

to have a logout link and login link with the help of **next** url parameter.

![image](https://user-images.githubusercontent.com/69865283/213066231-bc47e3fc-9987-484b-a4f3-b6de1ee01897.png)

![image](https://user-images.githubusercontent.com/69865283/213066257-afba17ba-a6a2-4d61-bb26-f433b8617db3.png)

once i have clicked the LogOut then it takes to the **next** screen which is the request url itself. which means to the url which requested the logout. the homepage url requested the the logout so after logout it is redirected to the homepage.

![image](https://user-images.githubusercontent.com/69865283/213066522-63042454-98cd-4b0c-9c89-fec36c166ac5.png)


- what if the logout has no **next** url given

![image](https://user-images.githubusercontent.com/69865283/213066665-b8de4a8f-8de0-4e11-bfaa-2e9fe2089104.png)


no redirection happens only it takes to logout.html (if next url is provided then it will be redirect from the logout.html to that url)

![image](https://user-images.githubusercontent.com/69865283/213066930-0fed72ec-1ba6-4c49-9191-5db8836f69fb.png)


## auth user view

### function based view

- my_view (function based view) that is view only by the authnticated user

import the login_required decorator for the function based view only to access by the authenticated user

![image](https://user-images.githubusercontent.com/69865283/213068059-71998c3c-9468-4827-8d00-26bb0a8092f8.png)


![image](https://user-images.githubusercontent.com/69865283/213068125-e3beb134-36f3-406f-9191-35b8d809f9f1.png)

- template

![image](https://user-images.githubusercontent.com/69865283/213067752-9fbedab2-aa2e-4725-b8d8-0e952ae09e83.png)

- urls.py

![image](https://user-images.githubusercontent.com/69865283/213067841-ab64e3f3-47c1-4d01-b438-52f33f6b3087.png)

When i hit the ```my_view``` page without authenticating then it will redirect to the login page with the **next** parameter as the requested url

![image](https://user-images.githubusercontent.com/69865283/213068333-3c8035e8-acc4-4b19-b29f-b89c8f69b3f6.png)

### class based view

![image](https://user-images.githubusercontent.com/69865283/213068669-e3983717-52bc-4880-ac6a-72d045bad7f8.png)

inherit the LoginRequiredMixin class 

![image](https://user-images.githubusercontent.com/69865283/213068780-8e83cc56-9689-4c5a-bcae-dbdc77db45f3.png)

- now when i visit the ```create_book/``` page without auth then it will redirect to the login page with the **next** url as the requested url which is **create_book**

![image](https://user-images.githubusercontent.com/69865283/213069044-dabf3ae5-0c89-4a73-8818-9db995bfa608.png)


# user authentication Forms

[Doc](https://docs.djangoproject.com/en/4.1/topics/auth/default/)

## user creation form

![image](https://user-images.githubusercontent.com/69865283/213070794-c3d3134c-3ec0-4d6f-ad55-78265eabe446.png)

![image](https://user-images.githubusercontent.com/69865283/213071019-b40c976b-e56d-4fb3-8a3e-1f5363eb310a.png)

![image](https://user-images.githubusercontent.com/69865283/213071402-b89cc586-0d3e-4452-9662-00991f3b7e19.png)

![image](https://user-images.githubusercontent.com/69865283/213071467-fa34e020-2715-416e-ac2b-7373b025932f.png)

![image](https://user-images.githubusercontent.com/69865283/213071938-c1cc3d28-c9ff-4723-b1ce-5b22a13f13dc.png)

![image](https://user-images.githubusercontent.com/69865283/213072131-7c0de08f-0e01-4c4f-9b3b-c768707a074d.png)

# user specific page

Class based view that requires login and also it is a Listview. that overwrites the default queryset by using the filter that filters the Model by current user.

![image](https://user-images.githubusercontent.com/69865283/213201607-198a1b4f-b827-49ba-8fb7-75f5faaa6b3a.png)

- urls.py

![image](https://user-images.githubusercontent.com/69865283/213201913-48598c84-ad3d-41a3-911e-55c5078f80fd.png)

- profile.html

![image](https://user-images.githubusercontent.com/69865283/213202449-88731734-828d-478e-b643-0cbf319de390.png)

after login

![image](https://user-images.githubusercontent.com/69865283/213202651-1c0c24d2-b408-4305-ba64-60785cf56f55.png)

















