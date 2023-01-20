![image](https://user-images.githubusercontent.com/69865283/211835085-6aee7cf1-26b2-4299-ac59-f268893e31e4.png)

 
![image](https://user-images.githubusercontent.com/69865283/211835487-c3868777-d8f7-4fb1-bdf2-cb918b1fa62a.png)

# Database

![image](https://user-images.githubusercontent.com/69865283/211836067-c5941fd8-39fb-475e-82a0-85d1e6dd5186.png)

![image](https://user-images.githubusercontent.com/69865283/211836505-b20f77de-53a9-4982-b257-71fa4bc9d532.png)

# Model

![image](https://user-images.githubusercontent.com/69865283/211837212-20efec09-7196-453b-87ad-c9557707e51e.png)

![image](https://user-images.githubusercontent.com/69865283/211837356-79818f4d-f020-4b27-9bd2-95c4cc29b50f.png)

![image](https://user-images.githubusercontent.com/69865283/211837454-6663dec5-f7cc-427b-878f-2fff8a324381.png)

![image](https://user-images.githubusercontent.com/69865283/211837854-f8330cf8-7d73-4eb6-9f29-e2afe86f1b15.png)

![image](https://user-images.githubusercontent.com/69865283/211838455-0d84f5a2-1b68-4f0e-9529-de710901be65.png)

![image](https://user-images.githubusercontent.com/69865283/211838627-6010fcec-3459-416f-9b55-db4ac6c93ee3.png)

![image](https://user-images.githubusercontent.com/69865283/211838729-6d5a32c6-342b-4160-861c-1ad07829aaf0.png)

![image](https://user-images.githubusercontent.com/69865283/211838783-43987e99-4b4a-466f-aa68-a14014bf680f.png)

![image](https://user-images.githubusercontent.com/69865283/211838928-16696063-6f5d-44a5-960d-26bea40687b9.png)

# Model Fields ordering using Meta class inside model

![image](https://user-images.githubusercontent.com/69865283/213740569-f3aadf63-22e9-4dd8-96ed-ad53679dcdcf.png)

**The - in the list of fields in the ordering varibale is to invert the result. By default the ordering is ascending to make the newest first based on some field (updated and created) then by using '-' gives descending order**


# Models and Fields in action

[Database high level - Doc](https://docs.djangoproject.com/en/4.1/ref/settings/#databases)

[Database - Doc](https://docs.djangoproject.com/en/4.1/ref/databases/)

![image](https://user-images.githubusercontent.com/69865283/211839707-94fbd975-6ad2-4489-91b8-acafadd6d841.png)

Once the project and app is setup in the settings.py we could see the DATABASE variable

![image](https://user-images.githubusercontent.com/69865283/211840631-6e06ad8a-bf6b-497e-959e-76126cbb74d4.png)

Now run the migration ```python manage.py migrate``` and we can see that db.sqlite3 in our Project dir

![image](https://user-images.githubusercontent.com/69865283/211842171-188d55fa-5177-4d0c-a206-d594ff4d14c8.png)

## creating models

[Model's fileds - Doc](https://docs.djangoproject.com/en/4.1/ref/models/fields/)

[Validators - Doc](https://docs.djangoproject.com/en/4.1/ref/validators/)

under apps dir there will be a modles.py file there we will be creating our models.

![image](https://user-images.githubusercontent.com/69865283/211844162-2ee2e207-a811-465a-b50f-da18e33e1225.png)

## migrations

![image](https://user-images.githubusercontent.com/69865283/211849872-09897cd8-b0e7-4b3a-b032-ce21aee7d6f8.png)

![image](https://user-images.githubusercontent.com/69865283/211849936-f93b6096-093d-43d2-8de1-8f73502b77da.png)

### makemigration

![image](https://user-images.githubusercontent.com/69865283/211850106-dc9bc01b-53a6-4393-96ae-121ec2ed774e.png)

![image](https://user-images.githubusercontent.com/69865283/211850447-8bd40c19-edac-4bfa-9817-a57a90ecb234.png)

### migrate

![image](https://user-images.githubusercontent.com/69865283/211850698-13945997-c98a-4813-99c9-7bec69d63005.png)

### sqlmigrate

![image](https://user-images.githubusercontent.com/69865283/211850820-4d4a5dca-8aff-4af2-8bc1-6f97a9278da4.png)

![image](https://user-images.githubusercontent.com/69865283/211851293-94f11a1c-1796-4369-8f25-61e87e58dc2b.png)

Now inorder to make migration to our app we need to register the app (INSTALL_APPS in settings.py)

once app is created and defined the model then register the app

![image](https://user-images.githubusercontent.com/69865283/211852344-ef67ea25-9631-464d-8b94-aa34ec9c9a88.png)

![image](https://user-images.githubusercontent.com/69865283/211852486-6aae9d07-6f78-42f7-84b3-000427b5c0c4.png)

now makemigrations

![image](https://user-images.githubusercontent.com/69865283/211852688-ee4120b1-db55-401c-a4f9-028a6244f86a.png)

To see the actual SQL statement that created by the makemigration ,use sqlmigration with the app name and the migration number

![image](https://user-images.githubusercontent.com/69865283/211853320-d79b30ce-b1bf-4e4d-a0ef-bfd32bf13e5c.png)

Now run the migrate command to actually execute the migrations

![image](https://user-images.githubusercontent.com/69865283/211853723-19ea599b-0b67-4f1b-a7ac-ca9ab35ac146.png)

# CRUD

## Create

![image](https://user-images.githubusercontent.com/69865283/211854258-e7efca27-2641-421e-b99c-6432660fedff.png)

![image](https://user-images.githubusercontent.com/69865283/211854412-57303448-d277-4694-ab67-f9037885addd.png)

![image](https://user-images.githubusercontent.com/69865283/211854475-707ba4f1-904a-42be-97a7-4723cb48bea7.png)

![image](https://user-images.githubusercontent.com/69865283/211854545-4f220a8a-305b-42e7-b2ce-0f9de7b35bdf.png)

To actually read or wrk with datas in the database created using the Django code we can use the shell provided by the manage.py file

![image](https://user-images.githubusercontent.com/69865283/211855350-e1128359-a318-4eaa-9d44-79b6d4334844.png)

**Create object and then insert to the database**

![image](https://user-images.githubusercontent.com/69865283/211855960-f3e93cc0-7ad7-4f70-9ccb-18a8434bcc61.png)

now new entry is created in our database

**Create and save in a single line**

![image](https://user-images.githubusercontent.com/69865283/211856443-f03b43ce-3c2b-4797-9af1-80147591e3be.png)

**Bulk create**

![image](https://user-images.githubusercontent.com/69865283/211857124-f4cce882-c0e2-4943-9d2e-296868cb8ffa.png)

## Read

[DB Queries - Doc](https://docs.djangoproject.com/en/4.1/topics/db/queries/)

![image](https://user-images.githubusercontent.com/69865283/211857535-3319ce2e-ab26-4bf3-bc6c-e5e5771e7b84.png)

![image](https://user-images.githubusercontent.com/69865283/211857743-109fc21c-343f-43f5-b646-2a0367926aa7.png)

```Patients.object``` is the manager for the Patient table(model)

![image](https://user-images.githubusercontent.com/69865283/211858862-fda4cfcf-8f57-4101-9fa0-4f812e68231a.png)

for more readable while printing the object of the Models we can implement the dunder str method.

![image](https://user-images.githubusercontent.com/69865283/211859308-05304995-1823-4473-be02-acb52df69916.png)

### get() and filter()

[Filter - Doc](https://docs.djangoproject.com/en/4.1/ref/models/querysets/#filter)

![image](https://user-images.githubusercontent.com/69865283/211860204-a51618f8-a178-4af6-a0e2-a5f07b9b525c.png)

![image](https://user-images.githubusercontent.com/69865283/211860396-34705ec4-4fe2-4944-b840-735ded795b2e.png)

![image](https://user-images.githubusercontent.com/69865283/211860449-273e2add-e16f-48d4-8efe-ccafc736d720.png)

![image](https://user-images.githubusercontent.com/69865283/211861187-6766d365-5b4b-4aeb-8aab-aabdfc15ae23.png)

pk is the Primary Key which created automatically. so we can get based on that.

![image](https://user-images.githubusercontent.com/69865283/211861631-05ba37e3-e5fc-4f0a-96f1-d945f0d5fdae.png)

stacking the filters

![image](https://user-images.githubusercontent.com/69865283/211861769-6b4f7b40-aaa2-41f9-b7ea-8433762fc780.png)

### Q

Query with logical operators in the filters

[Q - Doc](https://docs.djangoproject.com/en/4.1/ref/models/querysets/#q-objects)

![image](https://user-images.githubusercontent.com/69865283/211863033-a6dc31f9-ed45-4ab3-8f18-984b1abcb129.png)

### Filtering with fieldlookups

[Field Lookups - Doc](https://docs.djangoproject.com/en/4.1/ref/models/querysets/#field-lookups)

![image](https://user-images.githubusercontent.com/69865283/211863549-d1ee1b20-33ed-4ea0-9803-2aa208e8ac3d.png)

![image](https://user-images.githubusercontent.com/69865283/211863948-7815c482-edf4-4823-a772-1d49b356929e.png)

![image](https://user-images.githubusercontent.com/69865283/211864569-c8913328-6321-4085-b88a-c5f0ea84f045.png)

Even we use greater than or less than we need to use the equal sign

![image](https://user-images.githubusercontent.com/69865283/211864871-d9a82252-dfe1-4a32-96e7-5f1a308ac407.png)

## Update

updating existing data and adding new attribute to the model class(adding new column to the table)

### add new field

![image](https://user-images.githubusercontent.com/69865283/211866106-6776af66-6314-48f9-9001-b97a304ec587.png)

![image](https://user-images.githubusercontent.com/69865283/211866481-9a23521b-35de-4697-aa41-1f654c9dd6b7.png)

![image](https://user-images.githubusercontent.com/69865283/211866686-5efcbc73-f0fd-40ec-8929-cfa576594ec6.png)

Here in the below example ```heartrate``` filed is added without the default value and when we run the ```makemigrations``` it asks us to set the default value

![image](https://user-images.githubusercontent.com/69865283/211867369-566d56b9-2751-46d8-b98c-b662618d0ad1.png)

using default values

![image](https://user-images.githubusercontent.com/69865283/211867779-a83264b6-0143-46be-91a8-7eb6c8f63805.png)

#### validators 

[Validators - Doc](https://docs.djangoproject.com/en/4.1/ref/validators/)

![image](https://user-images.githubusercontent.com/69865283/211869029-6b7a751a-4e6a-4f82-a172-8c0f67fe1064.png)

Once the default value is set while adding the new field now run the ```makemigrations```

![image](https://user-images.githubusercontent.com/69865283/211869353-270adece-13ad-4c79-a151-295515fb5eeb.png)

Now run ```migration``` to apply changes

![image](https://user-images.githubusercontent.com/69865283/211869588-a00a24ae-d1b4-44db-aa49-1ecee2160013.png)

### update existing entries

![image](https://user-images.githubusercontent.com/69865283/211869846-6893a421-6600-4d9a-8398-791d230c7d1d.png)

get the entry

![image](https://user-images.githubusercontent.com/69865283/211870205-a4b94741-9c71-4e8c-a909-e3d404c7d07e.png)

update and save

![image](https://user-images.githubusercontent.com/69865283/211870537-d0738adf-cc75-4d83-a480-ef20400bca82.png)

verify

![image](https://user-images.githubusercontent.com/69865283/211870635-0b5b557f-331b-49d7-8af1-326163385789.png)

## Delete

Delete is super simple just call .delete()

![image](https://user-images.githubusercontent.com/69865283/211871248-43df4244-0ac4-47d8-a769-4014e270de04.png)

verify

![image](https://user-images.githubusercontent.com/69865283/211871323-f62c9ba2-8e25-45e9-918f-05d23ec52c01.png)


# Connecting templates and Database models

> Just the basic way but there is more efficient way of using this by Django Class based views

create ```urls.py``` inside the app/ dir and then make the Project urls.py to know the app urls.py

![image](https://user-images.githubusercontent.com/69865283/211960757-f729c48c-05aa-485c-85e4-b7429d0a838b.png)

- apps/urls.py

![image](https://user-images.githubusercontent.com/69865283/211961630-3d9e3b23-8768-4318-82d8-d2a0485d3a91.png)

- apps/views.py

![image](https://user-images.githubusercontent.com/69865283/211961800-c4e0b0a3-2a01-4a30-a089-d4ed06bfb8ef.png)


- apps/.html

![image](https://user-images.githubusercontent.com/69865283/211962015-8b120e09-8098-4c14-9160-5b68ec261b88.png)

by sending the objects directly to the template wecould use them as like that the Python object

![image](https://user-images.githubusercontent.com/69865283/211962051-6267da05-b886-4793-a925-67948033ec22.png)


***

# Model field based on class atrribute


## choices

![image](https://user-images.githubusercontent.com/69865283/212939845-afdeab7a-26e5-472f-a9c0-d463632c0fcb.png)

# Querysets

![image](https://user-images.githubusercontent.com/69865283/213608668-9a5afee8-8e1d-438d-abd9-7b434ce5ca63.png)

![image](https://user-images.githubusercontent.com/69865283/213608844-f9cfec22-a013-4d99-85b0-af22d34edbc8.png)

![image](https://user-images.githubusercontent.com/69865283/213608929-802f8ba6-509a-41dc-82c2-796f13910af2.png)

