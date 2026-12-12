# Ex02 Django ORM Web Application
# Date:12\12\2026
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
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
