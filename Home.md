# Django working

Key features of Django

- Model-Template-View (MTV) structure
  
  - ORM - Object-Relation Mapper

  - Models

  - URLs and Views 

  - Templates

![image](https://user-images.githubusercontent.com/69865283/211154876-c8a90faf-ebdc-4212-ad2e-233067461e13.png)

![image](https://user-images.githubusercontent.com/69865283/211155097-144abd0c-db08-40b6-861c-86e109cc3956.png)

## Initialize Django

After installing the Django use the below command to intialize the new django project

```
django-admin startproject <django_prjt_dir_name>
```

Ex:

```
$ django-admin startproject mysite
```

![image](https://user-images.githubusercontent.com/69865283/211156245-d42460f9-ebec-47c4-98cd-49693fb9bf6e.png)

![image](https://user-images.githubusercontent.com/69865283/211156254-22a15c88-2091-46a7-a905-8fdac1aaaaa7.png)

![image](https://user-images.githubusercontent.com/69865283/211156264-4cbd5f2f-68a2-4cbf-92d8-ede3d46b45ff.png)

[Official doc](https://docs.djangoproject.com/en/4.1/intro/tutorial01/)


Django Projects can have separated components called **apps**.

- A Django app is a sub-component of a single Django Project (Web application)

[Reference](https://learndjango.com/tutorials/django-best-practices-projects-vs-apps)

To create new app, we use the manage.py file created by the project 

```
python manage.py startapp <app_name>
```

# Views and URL

![image](https://user-images.githubusercontent.com/69865283/211177872-10541904-f6be-470b-ac9e-8cf1d3302f6c.png)

![image](https://user-images.githubusercontent.com/69865283/211444983-5cdc510b-be8c-49f6-bd65-a631fe1ae983.png)

Connecting a View to a URL with path()

- route

    - String code that contains URL pattern

    - Django will scan the relevant urlpatterns list until it finds a matching string route (e.g /app)

- view

    - Once a matching route is found the view argument connects to a function or view. typically defined in the views.py file of the relevant Django app.

- kwargs

    - Allows us to pass keyword arguments as a dict to the view.

- name

    - Allows us to name a URL in order to refernce it elsewhere in Django


Ex:

![image](https://user-images.githubusercontent.com/69865283/211446343-7e24d7ce-3213-4f12-ae6e-6dc9827b64dc.png)

![image](https://user-images.githubusercontent.com/69865283/211446378-d6bdb6b1-348b-498d-838e-da86b1f41ae2.png)

![image](https://user-images.githubusercontent.com/69865283/211446415-28d4393d-1fd3-4bd7-af55-0284ba9ff197.png)

![image](https://user-images.githubusercontent.com/69865283/211446450-7633da08-1fcd-49be-9a28-044a13cfef76.png)

![image](https://user-images.githubusercontent.com/69865283/211446540-21efecf6-242a-4d4a-b1bc-677b41d35a6c.png)

![image](https://user-images.githubusercontent.com/69865283/211446625-847d041c-4dfb-498d-9a56-5f047bc9cbe8.png)

![image](https://user-images.githubusercontent.com/69865283/211446650-91451337-2f1e-430e-88b7-8b5d7eef0af4.png)

[Views and URL](https://docs.djangoproject.com/en/4.1/intro/tutorial01/)



```python
# app/views.py
from django.http import HttpResponse
def view_fun(request):
    return HttpResponse("Thanks for View")

# app/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.view_fun),
]

# project/urls.py
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
    path('admin/', admin.site.urls), # domain.com/admin
    path('app/', include('app.urls')) # domain.com/app
]
```

- add the function that takes request as the first parameter and return the HttpResponse (can also return the HTML template)
- in urls.py of the app folder create the urlpatterns list and add the path to the view
- finally, in the urls.py of the project folder include tha path

### Dynamic view

```python
# app/views.py
from django.http import HttpResponse
def view_fun(request, pathvar1, pathvar2):
    return HttpResponse(f"{pathvar1}:{pathvar2}")

# app/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('<pathvar1>/<pathvar2>', views.view_fun), 
    # the name pathvar1 and pathvar2 must match the parameter of the given function 
    # ex: domain.com/app/pv1/pv2
]
# we can also specify the data type of the path variable by

# path('<str:pathvar1>/<int:pathvar2>', views.view_fun)


# project/urls.py
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
    path('admin/', admin.site.urls), # domain.com/admin
    path('app/', include('app.urls')) # domain.com/app
]
```

- add the parameter to that view function
- mention that parameter in the url path in the urlpatterns list

## HttpResponse

[Django HttpRequest Response doc](https://docs.djangoproject.com/en/4.1/ref/request-response/#ref-httpresponse-subclasses)

![image](https://user-images.githubusercontent.com/69865283/211743450-9cb45259-463f-47df-a52a-ad7a56d0528b.png)


## HttpResponseNotFound

[Docs](https://docs.djangoproject.com/en/4.1/topics/http/views/#returning-errors)

![image](https://user-images.githubusercontent.com/69865283/211743570-82e8754d-4842-46eb-a03a-34252caba88a.png)

## Http404 

![image](https://user-images.githubusercontent.com/69865283/211743812-c0e6a0e6-aeda-4588-9a1f-836357d8f77f.png)

## Customizing error views

[Docs](https://docs.djangoproject.com/en/4.1/topics/http/views/#customizing-error-views)

![image](https://user-images.githubusercontent.com/69865283/211744178-b10ace73-c63b-46fc-96de-865129ec3c7b.png)

## HttpResponseRedirect

We want to redirect the user when user enters ```domain.com/app/1``` to ```domain.com/app/first_page```

For this we need to have the view for ```first_page/``` that returns HttpResponse or Template and then need to have the view for ```1/``` that redirects to the specific page.

```python
# app/views.py
from django.http import HttpResponse, HttpResponseRedirect
def view_first_page(request):
    return HttpResponse("First Page in the app")

def view_redirect(request):
    return HttpResponseRedirect("first_page/") # here i have hardcoded but we can have the logic to handle and then redirect to the view we want.
# Also, the path to redirect to can be a fully qualified URL (e.g. 'https://www.domain.com/app/first_page'), an absolute path with no domain (e.g. '/app/first_page'), or even a relative path (e.g. 'first_page/').


# apps/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('first_page/', views.view_first_page),
    path('1/', views.view_redirect), # here i have hardcode the path variable as 1 but can make it as variable and then pass to the function view_redirect and then have logiv to direct to the views.
]

# project/urls.py
## have the usual urlpatterns list that points to the ```app/```
```

Flow,

- user types 1/ calls the view_redirect function and then it returns the HttpResponseRedirect() with the path "first_page/" so Django looks for that path in the urlpatterns of app/urls.py and then calls that specific view. **The redirect path must present in the urlpatterns list**.

## URL names and Reverse URLs

![image](https://user-images.githubusercontent.com/69865283/211753232-d3b547a1-dba7-433c-bb6f-c6369bb9baf9.png)

to solve this

***

![image](https://user-images.githubusercontent.com/69865283/211753644-1a4d06cc-2c67-4211-8582-5c4cc91697ac.png)


***

![image](https://user-images.githubusercontent.com/69865283/211754157-d67b5e75-2e52-4dcd-b55c-204208814ea0.png)

What if the one view function calls other url of the application (in this case use haven't entered the url, one of the views calls other view)

**We could use redirect**

![image](https://user-images.githubusercontent.com/69865283/211754673-447eef23-3906-4af6-8741-6ceafbb55f3b.png)

But that url is hardcode...(hardocoded in the sense we will/can dynamically pass that url path but still it is not more readable or backtrace is harder)

what if the url is change in the urls.py or we need to know what that url is indended for so many concerns.

![image](https://user-images.githubusercontent.com/69865283/211754787-d0cdf4c2-dc92-4c86-8a0c-0e7d89e1d872.png)


For this issue Django has the solution. Instead of using the url path hardcode we can have name to resolve to url by the reverse() function

![image](https://user-images.githubusercontent.com/69865283/211755588-efebfe95-3717-429e-b9f0-c78aac500203.png)


### URL name

Giving the url a name in the path() function

![image](https://user-images.githubusercontent.com/69865283/211756177-e1eefe07-18eb-4cfb-b827-325d5f69651b.png)

### Reverse

Before

![image](https://user-images.githubusercontent.com/69865283/211756613-c773afc5-ad2e-4370-95ff-502715d72495.png)


***

![image](https://user-images.githubusercontent.com/69865283/211756458-7af2b0f1-4570-40bc-beef-ebb1334ea2ca.png)

![image](https://user-images.githubusercontent.com/69865283/211757003-cd9f5b97-6757-4a3c-af6a-0c1eb6301942.png)

here we have used the reverse funtion to find the url by the name and passing the variables(path variables) in either as positional args or kwargs.

Now its more readable then the previous code.

## Template

![image](https://user-images.githubusercontent.com/69865283/211758557-ba253e5d-7679-435e-9d58-2bde612c468d.png)

![image](https://user-images.githubusercontent.com/69865283/211758682-20fe9b03-f7f6-427b-9ae8-9a7fa04c95ac.png)


***
![image](https://user-images.githubusercontent.com/69865283/211758897-26120006-ac48-4403-a97e-a4ea407082af.png)

![image](https://user-images.githubusercontent.com/69865283/211759334-ff953590-dce5-445c-abfc-8dd0abe54d11.png)

![image](https://user-images.githubusercontent.com/69865283/211759437-52c02390-cb36-40fb-998b-85dce4a7415e.png)

![image](https://user-images.githubusercontent.com/69865283/211759633-268e8e37-67af-4cd5-ba46-dee9f2bebc3b.png)

![image](https://user-images.githubusercontent.com/69865283/211759676-9b51b8db-90ee-49e8-b5f9-7058f6dacdff.png)

![image](https://user-images.githubusercontent.com/69865283/211759730-3ecf67a8-a634-4ce3-a8e7-ce112de84b34.png)

Now that we have

- html folder (templates)

- urls.py pointing

- views function return render(<html_path>)

now tell the Django to where to look the html files

In settings.py there will be a TEMPLATES variable there we need to specify that.

![image](https://user-images.githubusercontent.com/69865283/211761019-80b82fb8-55f4-4aca-bd2e-c9fb1bf28a9b.png)

Luckily, We have BASE_DIR variable which has the base dir path from that we will create our path to template using the os module

![image](https://user-images.githubusercontent.com/69865283/211761262-05f6eeb3-10dc-41b6-a58e-285a927bb4b5.png)

![image](https://user-images.githubusercontent.com/69865283/211761353-9f292ff4-4a52-436c-a700-630e10781473.png)

Now we told the Django to look for our Templates folder.


## Redirect 

### redirect in urls.py 

![image](https://user-images.githubusercontent.com/69865283/212934539-71b0a90e-c257-42de-a4c4-fb22a9c2fe91.png)

### redirect in views.py

![image](https://user-images.githubusercontent.com/69865283/212935265-de802d83-f331-4874-8456-8ab7c7508143.png)







