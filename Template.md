Django Templates basic setup [check here](https://github.com/LogeshVel/Django/wiki#template)

# Template Dir

![image](https://user-images.githubusercontent.com/69865283/211773740-5b96addc-a03d-4124-bcf7-a9c2fb8f9e3b.png)

![image](https://user-images.githubusercontent.com/69865283/211773801-78d7dc1d-ef4a-427d-b2d5-465581abb767.png)

**Installing app**

![image](https://user-images.githubusercontent.com/69865283/211775317-203f2f47-b55e-46c3-a462-0da8c930e207.png)

![image](https://user-images.githubusercontent.com/69865283/211775478-b7fa61b2-d2fa-40b6-90db-0043db04e48c.png)

![image](https://user-images.githubusercontent.com/69865283/211775684-701f340b-7be3-444f-b4db-355238f28362.png)

![image](https://user-images.githubusercontent.com/69865283/211776438-8b341a1d-0e93-4508-8fac-f29839fe360c.png)

![image](https://user-images.githubusercontent.com/69865283/211776485-c43aeb9c-31e2-4084-a9c8-29ee86e776b3.png)

![image](https://user-images.githubusercontent.com/69865283/211776616-4f1449c9-f047-454f-a280-ee6403f69839.png)

![image](https://user-images.githubusercontent.com/69865283/211776847-ef52a2e8-7828-44eb-a3b0-40aa85d6172c.png)

![image](https://user-images.githubusercontent.com/69865283/211777039-b9a362e8-8be7-4191-903e-5a8895510dc2.png)

After the first migration step

![image](https://user-images.githubusercontent.com/69865283/211778422-fc54c251-5d39-47c2-87ca-5a0429cdfc1e.png)

go to settings.py

in the settings.py add our app class name (by dot path from the app dir)

![image](https://user-images.githubusercontent.com/69865283/211778714-b682bea4-5dff-4fd2-a652-1653c9a67520.png)

after adding run ```makemigrations```

![image](https://user-images.githubusercontent.com/69865283/211781907-f78f7efa-4284-4ddc-ba72-9896abe28e4a.png)

after that run ```migrate```

![image](https://user-images.githubusercontent.com/69865283/211782090-24d5b3e7-9428-4390-b61d-be3f2f107249.png)

Now we can create templates under my_app folder (apps folder - specific to that app) without worrying about the TEMPLATES variable in the settings.py since we dont use project level templates we have the app level templates.

![image](https://user-images.githubusercontent.com/69865283/211782626-75bec4a8-cf3b-4d14-8c3e-d22e0880a45e.png)


# Variables in Templates





















