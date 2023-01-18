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

**other example**

![image](https://user-images.githubusercontent.com/69865283/213203574-c6d002ec-61bb-4784-af5a-8e75f547a011.png)


## Detail View

To view to single instance of the model in detail

- views.py

import DetailView

![image](https://user-images.githubusercontent.com/69865283/212551597-938b798e-1cbd-4070-91df-ebe3ee6968c4.png)

and we need to know which entry to display  for that we need to have some sort of indication in the url

![image](https://user-images.githubusercontent.com/69865283/212551698-e55e0061-7a39-499e-a052-fcc9fcce5b4e.png)

the ```pk``` should be given as it is in the url path variable since the DetailView will look for that primary key in the Model entry.

so now in the List view i have included the href to that particular teacher by

![image](https://user-images.githubusercontent.com/69865283/212551939-83ed6b45-3e64-4ca7-a2f0-fe2d7169d2f4.png)

![image](https://user-images.githubusercontent.com/69865283/212551985-78efa5c8-6d1b-4039-8fa7-7f60c5b208c3.png)

![image](https://user-images.githubusercontent.com/69865283/212551998-d69593d8-d7c6-4948-bc53-4219921faf48.png)

## Update View

Its kind of mix of the create view with the prefilled with the DetailedView

![image](https://user-images.githubusercontent.com/69865283/212552242-55aeb030-5558-4658-99b2-6d3fd270c181.png)

![image](https://user-images.githubusercontent.com/69865283/212552373-34db546d-4713-4972-a08e-175d19c2f8ae.png)

> If we want to limit the fields that is updated in the create_form then give only that list of field names for the **fields** attribute.

- urls.py

![image](https://user-images.githubusercontent.com/69865283/212552441-91cd83b7-b4df-4363-a28d-02357cc93c83.png)

- adding the anchor in the listview to update

![image](https://user-images.githubusercontent.com/69865283/212552518-74d07f9b-751b-43bb-97c5-0c30b77019e0.png)

![image](https://user-images.githubusercontent.com/69865283/212552541-41dcb2f9-413d-47b4-9dec-83c1f0d2f15b.png)

![image](https://user-images.githubusercontent.com/69865283/212552616-fa397a6c-6bce-4f00-b6f6-ba0b63246d6e.png)


## DeleteView

import the DeleteView in the views.py

![image](https://user-images.githubusercontent.com/69865283/212552916-4644cb5c-6b26-44c4-8923-4547d4b8ea73.png)

delete the entry based on pk and then return to list view. DeleteView has the confirmation form with a button.

- urls.py

![image](https://user-images.githubusercontent.com/69865283/212552894-5340c50d-ea8d-4c37-8dfa-fa4b03694691.png)

- delete template

![image](https://user-images.githubusercontent.com/69865283/212552943-aa6b8221-8fd7-44c0-a604-28d2a95e577b.png)

link the delete in the list view as done for update and detail view

![image](https://user-images.githubusercontent.com/69865283/212553005-29c5b4f1-47e0-4474-bf30-e0ff2f2ef9fc.png)

![image](https://user-images.githubusercontent.com/69865283/212553022-f97fd63b-2cfd-437f-a727-ce814baff8e5.png)

![image](https://user-images.githubusercontent.com/69865283/212553036-fc06673c-62c0-4368-b7ed-77684e39d8cb.png)











