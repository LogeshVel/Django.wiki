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

## if, elif, else

[Doc](https://docs.djangoproject.com/en/4.1/ref/templates/builtins/#if)

![image](https://user-images.githubusercontent.com/69865283/211795152-25095081-634a-45cf-b1fa-e7b33a4c9d91.png)


![image](https://user-images.githubusercontent.com/69865283/211793651-dfb1ab51-f313-4c50-a25d-b974aa8060f7.png)

![image](https://user-images.githubusercontent.com/69865283/211793691-ba57a88a-d04e-4c01-8611-afca0107b293.png)

![image](https://user-images.githubusercontent.com/69865283/211794127-646e0b6f-fc1d-4127-abf4-3c54b4c3b3da.png)


![image](https://user-images.githubusercontent.com/69865283/211794074-d2838222-0a0a-4fe7-a769-3244d7c8ad69.png)

![image](https://user-images.githubusercontent.com/69865283/211794863-d5f8705e-ee75-4989-a06e-f238d0537606.png)

## URL names

![image](https://user-images.githubusercontent.com/69865283/211796055-b5a937b1-d33a-4cee-aa0d-90afb8a85d54.png)

Special variable ```app_name``` in the app/urls.py

![image](https://user-images.githubusercontent.com/69865283/211796743-bf2a97e6-5b89-4807-8871-b49c8c5adac4.png)

now name the urls in the urlpatterns list

![image](https://user-images.githubusercontent.com/69865283/211796938-487a8fa4-d8a1-41af-a3b1-7e18dd46f791.png)

now in the template use the special variable ```url``` and mention which url to take by giving the ```app_name:url_name``` give the exact spaces that needed.

![image](https://user-images.githubusercontent.com/69865283/211797455-7abe0985-ee36-4398-9f8a-a89a2157fcf8.png)

now we have used the anchor tag to move to another page via template url name.

![image](https://user-images.githubusercontent.com/69865283/211797686-9f33b2dc-4d82-4bc8-be39-61cfaf321537.png)

![image](https://user-images.githubusercontent.com/69865283/211797718-abffba69-c3e7-4eff-9b7c-88504b8849cf.png)


***


### url names with dynamic path variable

![image](https://user-images.githubusercontent.com/69865283/213606396-b435a3f5-01ca-4b98-8e81-80cb38c27621.png)


![image](https://user-images.githubusercontent.com/69865283/213606166-4f2b266a-2c22-46fa-8c3c-2f033888b5d0.png)

![image](https://user-images.githubusercontent.com/69865283/213606226-b25c802a-9535-436f-919f-226f30b13648.png)

![image](https://user-images.githubusercontent.com/69865283/213606274-0b039a7d-e555-4f9d-9156-a8a97ec7bab1.png)




# Template Inheritance

![image](https://user-images.githubusercontent.com/69865283/211799230-7986af0a-cdc7-4a95-ae0d-0bac6a760ea7.png)

![image](https://user-images.githubusercontent.com/69865283/211799464-f1123bd9-a565-4bb6-b8a4-03b603adc678.png)

Lets create a template dir in the Project level and place this base.html there.

![image](https://user-images.githubusercontent.com/69865283/211800168-ca860c4b-2eb3-493c-924f-c8f0ace74ef1.png)

now that we are using the Project level template then in the **settings.py** we need to tell the Django where to look for the templates.

![image](https://user-images.githubusercontent.com/69865283/211800915-e431aaf7-89ac-4c8e-bffd-db02fea018ff.png)


now use this base.html in our apps/template html files

![image](https://user-images.githubusercontent.com/69865283/211800530-cc073520-82b1-48ec-ad77-7588933e6193.png)

if we are using the html file from the apps/templates folder then 

```html
{% extends 'my_app:base.html' %}
```

![image](https://user-images.githubusercontent.com/69865283/211801310-c1037352-eb1c-402d-8548-9bf8eb89c493.png)

# Custom error templates

![image](https://user-images.githubusercontent.com/69865283/211801638-8ed1db01-144e-492d-8be4-a8ac8c3acf71.png)

## custom 404

In the Project level templates create a file named ```404/html``` (it should be named like this but will show how to give custom name later)

![image](https://user-images.githubusercontent.com/69865283/211802107-80971125-4760-4d67-a172-698034c6f550.png)

with this if you try to chk for the page that doesn't exists then again u will see the default 404 page if DEBUG is set to True.

![image](https://user-images.githubusercontent.com/69865283/211802439-98eb1ffa-6f12-48f5-bec0-e54a092847db.png)

set DEBUG to false

![image](https://user-images.githubusercontent.com/69865283/211802527-a9f6e9d2-5053-4648-adbe-33c56172ec02.png)

once debug is set to false we need to give the allowed host (for now allow the localhost)

![image](https://user-images.githubusercontent.com/69865283/211802683-ea965b99-4762-4667-9b14-95aa389eb6fe.png)

now goto the url that doesn't exists we get our custom 404 page

![image](https://user-images.githubusercontent.com/69865283/211802823-fcaf2996-a7cf-46c2-aba4-4b752bcd2028.png)

Now we have overwritten the Django default 404.html file.


To give the custom name to the 404.html file 

[Doc - Customizing error views](https://docs.djangoproject.com/en/4.1/topics/http/views/#customizing-error-views)

For this

- we need create new 404 view with our custom 404 file named html template

- in urls.py assign the path to the view in string to the special variable ```handler404```

![image](https://user-images.githubusercontent.com/69865283/211803673-891024d4-bba0-4d94-9526-4e5a4e286c92.png)

![image](https://user-images.githubusercontent.com/69865283/211803921-ae6c9f21-fb51-478d-964c-9689603f5cda.png)

# Static files

[Static files - Doc](https://docs.djangoproject.com/en/4.1/howto/static-files/)

![image](https://user-images.githubusercontent.com/69865283/211804928-efad51f2-5a63-4695-b62b-82e61fb7001a.png)

Make sure the settings.py file has the staticfiles app installed (it will be by default)

![image](https://user-images.githubusercontent.com/69865283/211805354-233e227b-3d67-4615-b0c8-3394bad10111.png)

Also, check for the ```STATIC_URL``` variable

![image](https://user-images.githubusercontent.com/69865283/211805497-a1c6fde0-62a0-4699-a1e0-f7e504c5f8f2.png)

the folder structure is similar to the Templates. we can place the static files in the Project level and/or in the app level. (Follow the same folder structure as it is for the template. just instead of the templates/ give static/)

![image](https://user-images.githubusercontent.com/69865283/211806234-2a1050c3-0082-4e93-8518-a017a36b9d67.png)

Now in the template to load the static file we need to do 2 things

- use the load static tag

- and now give the static path

![image](https://user-images.githubusercontent.com/69865283/211806756-376a1260-5a30-4f70-b816-3ca140192c18.png)












