![image](https://user-images.githubusercontent.com/69865283/211962572-c454df5e-f9dd-4521-8450-c44f4f12ad1e.png)

![image](https://user-images.githubusercontent.com/69865283/211962637-07fe34ab-5627-458b-ad9f-0b927d26e60c.png)

# Create superuser

```python manage.py createsuperuser```

![image](https://user-images.githubusercontent.com/69865283/212476692-ab5d2f6c-bae6-46a5-a39b-03530a2fb0ce.png)

# Connecting our Model to admin interface

Reason for this is for the admin to have the visibility of the info that we choose. Say for example if X model is register with admin then the admin sees all the infos of the the X.

![image](https://user-images.githubusercontent.com/69865283/212477135-a3756067-1d89-4f02-abe8-396ca8464abe.png)


![image](https://user-images.githubusercontent.com/69865283/212476979-22933b31-a376-4a8d-8abf-50810c27706c.png)

in the above example I have the Car model of the **car** app in the Django project and I have registered to the admin by importing the model and then ```admin.site.register(Car)```

Now i can see the Cars app in my admin panel

![image](https://user-images.githubusercontent.com/69865283/212477048-bb7d3183-4b81-40bf-9a1f-fd083cdcbd63.png)

Literally admin can view the database in the admin site.

![image](https://user-images.githubusercontent.com/69865283/212477075-8bc9a68f-15f5-4f59-a610-19d46a185295.png)

## ModelAdmin

[Admin Site - Doc](https://docs.djangoproject.com/en/4.1/ref/contrib/admin/)

In the above section we have registered our Model to the Admin page. What if we need more flexibility to have for the Admin of that model (in addition to the default Admin power)

We can create one class in **admin.py** which will inherit the _admin.Model_ class and then register Our Model and the Model Admin class that we have created.

For now we haven't code any methods inside the class. (at this point the functionality will be the same by simply registering the model to admin as done in the previous section)

![image](https://user-images.githubusercontent.com/69865283/212477440-5172beab-0a5e-4b3b-b448-886b823b16d3.png)

Now we can specify what are all the fileds and in which order we need to display for the admin page in that class.

![image](https://user-images.githubusercontent.com/69865283/212477649-20bc91f4-34fb-40bb-bc49-4a2580137ad8.png)

![image](https://user-images.githubusercontent.com/69865283/212477661-5da7851d-2c64-417f-96b7-7e6b773a1e78.png)

Also, we could define our own section on how to display that Model's data by using the fieldsets.

**filedsets is a list of tuples**. 

The Tuple has 2 elements

- section name (user defined)

- dict - key as the fields and value as a list of fields name which will be displayed under this section.

![image](https://user-images.githubusercontent.com/69865283/212477789-1c9043ab-06fd-4354-b1cf-3e7786aac1dc.png)

![image](https://user-images.githubusercontent.com/69865283/212477872-6a1989a8-b7ca-41f7-9a4b-156eee15ece7.png)





















