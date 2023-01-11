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

```{{ }}```

Pass the variable object (dict) as the context argument to the render function.

![image](https://user-images.githubusercontent.com/69865283/211784420-79ce775b-6009-498f-bc8d-b84e30dbf949.png)

![image](https://user-images.githubusercontent.com/69865283/211784679-32ceec88-0f0d-40d9-96b4-664e47ad3977.png)

![image](https://user-images.githubusercontent.com/69865283/211784750-6ce42b54-59ab-411e-8866-70e59b264196.png)

we can have as many infos in that context 

![image](https://user-images.githubusercontent.com/69865283/211785180-f982781d-7646-4332-b8b7-af9239bf65f8.png)

![image](https://user-images.githubusercontent.com/69865283/211785268-98665956-ba9a-4e42-bf25-70a0f1653d14.png)

![image](https://user-images.githubusercontent.com/69865283/211785331-9bc622e8-5185-47f8-b4cc-ff9904e466e4.png)

Indexing of the list in template

![image](https://user-images.githubusercontent.com/69865283/211785524-8e57499b-667f-4f1c-bc22-a299557b1044.png)

dict

![image](https://user-images.githubusercontent.com/69865283/211785755-3dd2fc12-9c92-4932-8283-4ee1eec9677a.png)

![image](https://user-images.githubusercontent.com/69865283/211785846-169a3bfc-9b47-4a1d-99a5-6b421f22ef3c.png)

![image](https://user-images.githubusercontent.com/69865283/211785891-3bc63d75-5fec-4517-949d-bb7c305ba58c.png)

## comment in html template

{# ... #}

![image](https://user-images.githubusercontent.com/69865283/211786141-a5f6399c-c192-4499-8f5b-2dcfd6930f21.png)

# Filters

[Built-in template tags and filters](https://docs.djangoproject.com/en/4.1/ref/templates/builtins/)

either we can do it in the Python itself but we can also do this filtering in the template side

![image](https://user-images.githubusercontent.com/69865283/211787199-24be295e-bcd5-4406-a176-fee6af198f5b.png)

![image](https://user-images.githubusercontent.com/69865283/211787356-052c03a1-f13f-4b56-bf64-8695a754d4c5.png)

![image](https://user-images.githubusercontent.com/69865283/211787700-c5beb606-f842-4cba-a177-0825b974e9f7.png)

# Tags

```{% %}```

![image](https://user-images.githubusercontent.com/69865283/211791214-3b798ac9-dff3-4934-b4f6-a24ff53a7aa4.png)

## For Loop

![image](https://user-images.githubusercontent.com/69865283/211792428-f42f7ad5-c2f7-4f29-b42c-df551ba4b3bb.png)


![image](https://user-images.githubusercontent.com/69865283/211792245-8fabd052-bc42-4876-8324-085b146360a7.png)







