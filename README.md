# Ex02 Django ORM Web Application
Date:12\12\2026


AIM


To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

DESIGN STEPS


STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Execute Django admin and create details for 10 Orders


# PROGRAM
```

admin.py

from django.contrib import admin

from .models import Car, CarAdmin

admin.site.register(Car, CarAdmin)

models.py

  from django.db import models
  
  from django.contrib import admin

  class Car(models.Model):
  
     car_id = models.CharField(
         max_length=20,
         primary_key=True,
         help_text="Car ID"
     )

     brand = models.CharField(max_length=100)
     model = models.CharField(max_length=100)
     year = models.IntegerField()
     price = models.IntegerField()
     fuel_type = models.CharField(max_length=50)
     quantity = models.IntegerField()
     color = models.CharField(max_length=50)

     def _str_(self):
         return self.brand + " " + self.model


 class CarAdmin(admin.ModelAdmin):
 
     list_display = (
         'car_id',
         'brand',
         'model',
         'year',
         'price',
         'fuel_type',
         'quantity',
         'color'
     )
```
# OUTPUT
<img width="1717" height="811" alt="image" src="https://github.com/user-attachments/assets/652a5cb2-ed1f-43c6-aa8f-00a607b3aaa0" />

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
