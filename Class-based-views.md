![image](https://user-images.githubusercontent.com/69865283/212544549-8bbfc74a-eedc-4803-8ca7-601b681c2c99.png)


![image](https://user-images.githubusercontent.com/69865283/212544583-296dfee4-cc8e-485a-99dd-2dcf0ae71ec6.png)

![image](https://user-images.githubusercontent.com/69865283/212544834-237b21f3-d62b-45e0-89a2-64286ad72fe2.png)

# Class based views - Basic

## Template View

![image](https://user-images.githubusercontent.com/69865283/212547108-c7b37bb0-5376-48c5-93df-42c7927e38d3.png)

- the attribute should be ```template_name```

> using the Class based view in the urls.py path function ```as_view()```

![image](https://user-images.githubusercontent.com/69865283/212547395-1adc89e5-e13f-4ec0-83c2-37f9de71efe5.png)

## Form view

### Form

- forms.py
 
![image](https://user-images.githubusercontent.com/69865283/212548115-c0453047-986c-4f35-ad9a-792289178466.png)

- contactform.html

![image](https://user-images.githubusercontent.com/69865283/212548221-3625bb6d-c931-4f1f-b525-ac5ae85cf5d0.png)


- views.py

![image](https://user-images.githubusercontent.com/69865283/212547622-14b796e1-459d-4dd5-a331-5695e7c10bc7.png)

![image](https://user-images.githubusercontent.com/69865283/212548196-04d38422-3fc5-467f-b5f6-847137072a42.png)

![image](https://user-images.githubusercontent.com/69865283/212549571-37db531b-79a1-4425-8558-35f47fad7a6a.png)

![image](https://user-images.githubusercontent.com/69865283/212549598-23f70e6e-3842-4a3d-a8ec-13d9f5cc71b4.png)

![image](https://user-images.githubusercontent.com/69865283/212549628-e39505a3-99fe-4fe5-8c71-8dfb95d4de48.png)

- to get the url by the url name. 

![image](https://user-images.githubusercontent.com/69865283/212549934-4c5f5cce-49fc-489a-a23a-64608f6d6fc0.png)

![image](https://user-images.githubusercontent.com/69865283/212549824-03113b3c-8bcb-43fb-a722-8be6e3a866ee.png)

## Create view

**Create new entry of that model**

![image](https://user-images.githubusercontent.com/69865283/212550072-177babb4-662d-47bc-9e11-0f0bdd04990c.png)

- import the View and the model

![image](https://user-images.githubusercontent.com/69865283/212550192-9802e5bf-312d-4460-a157-00c464f1f5b2.png)

![image](https://user-images.githubusercontent.com/69865283/212550393-e4b0a1f8-dd6c-4409-80b7-4a8959429567.png)

- now we need to create the template with that particular name

![image](https://user-images.githubusercontent.com/69865283/212550354-236b7e29-ca4f-47bf-b78c-475c06906dad.png)


- urls

![image](https://user-images.githubusercontent.com/69865283/212550519-cf0a9b8e-eeb0-45fe-af2f-9f6665bbd175.png)

output

![image](https://user-images.githubusercontent.com/69865283/212550501-13a351a1-cec3-42a0-aa4b-154659e4aa8b.png)

## ListView

To list all the entries

![image](https://user-images.githubusercontent.com/69865283/212550637-821eb1c2-cab7-45ce-9840-dceb22922a57.png)

![image](https://user-images.githubusercontent.com/69865283/212550706-fdf3dc7a-5511-45ad-9e24-58eebf2bcb1d.png)

- create the model_list.html 

![image](https://user-images.githubusercontent.com/69865283/212550768-e8d2aaa9-a6d9-4d83-bb3f-faf5daceaf58.png)

Django by default pass the ModelObjects list as a context in a name of ```object_list```.

To use our custom name then inside the Class give the value for the attribute ```context_object_name```

![image](https://user-images.githubusercontent.com/69865283/212551002-d7db073a-5dfd-41bb-8aa5-dfbda492b4d3.png)

![image](https://user-images.githubusercontent.com/69865283/212551021-872533ee-0c38-44a1-8465-01cfa76fc845.png)

> Also we could override the queryset of the default (.all()) provided by the ListView class by 

![image](https://user-images.githubusercontent.com/69865283/212551207-46b91c4b-42c1-49d6-ab3c-2865c725ee97.png)

- connect this view to the url

![image](https://user-images.githubusercontent.com/69865283/212550795-36538f2e-fe57-4ee8-9209-e9eb7135b939.png)


















