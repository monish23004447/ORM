# Ex02 Django ORM Web Application
Name: MONISHKUMAR V
Reg no: 212223040116
# Date:05/12/26
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM :
```

brash:
django-admin startproject foodproject .
python manage.py startapp delivery
pthon:
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'delivery',
]
foodproject/urls.py:
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('delivery.urls')),
]
delivery/models.py:
from django.db import models


class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    cuisine = models.CharField(max_length=50)
    address = models.CharField(max_length=200)
    rating = models.DecimalField(max_digits=2, decimal_places=1, default=4.0)
    is_open = models.BooleanField(default=True)

    def __str__(self):
        return self.name


class MenuItem(models.Model):
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE, related_name='menu_items')
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=7, decimal_places=2)
    is_veg = models.BooleanField(default=True)
    available = models.BooleanField(default=True)

    def __str__(self):
        return f"{self.name} - ₹{self.price}"


class Customer(models.Model):
    name = models.CharField(max_length=100)
    phone = models.CharField(max_length=15, unique=True)
    address = models.CharField(max_length=200)

    def __str__(self):
        return self.name


class Order(models.Model):
    STATUS_CHOICES = [
        ('PLACED', 'Placed'),
        ('PREPARING', 'Preparing'),
        ('OUT_FOR_DELIVERY', 'Out for delivery'),
        ('DELIVERED', 'Delivered'),
        ('CANCELLED', 'Cancelled'),
    ]
    customer = models.ForeignKey(Customer, on_delete=models.CASCADE, related_name='orders')
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE, related_name='orders')
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='PLACED')
    created_at = models.DateTimeField(auto_now_add=True)

    @property
    def total(self):
        return sum(i.subtotal for i in self.items.all())

    def __str__(self):
        return f"Order #{self.id} - {self.customer.name}"


class OrderItem(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name='items')
    menu_item = models.ForeignKey(MenuItem, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField(default=1)

    @property
    def subtotal(self):
        return self.menu_item.price * self.quantity

    def __str__(self):
        return f"{self.quantity} x {self.menu_item.name}"
delivery/admin.py:
from django.contrib import admin
from .models import Restaurant, MenuItem, Customer, Order, OrderItem


class MenuItemInline(admin.TabularInline):
    model = MenuItem
    extra = 1


class OrderItemInline(admin.TabularInline):
    model = OrderItem
    extra = 1


@admin.register(Restaurant)
class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('name', 'cuisine', 'rating', 'is_open')
    list_filter = ('cuisine', 'is_open')
    search_fields = ('name',)
    inlines = [MenuItemInline]


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ('id', 'customer', 'restaurant', 'status', 'created_at')
    list_filter = ('status',)
    inlines = [OrderItemInline]


admin.site.register(MenuItem)
admin.site.register(Customer)
from django.contrib import admin
from .models import Restaurant, MenuItem, Customer, Order, OrderItem


class MenuItemInline(admin.TabularInline):
    model = MenuItem
    extra = 1


class OrderItemInline(admin.TabularInline):
    model = OrderItem
    extra = 1


@admin.register(Restaurant)
class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('name', 'cuisine', 'rating', 'is_open')
    list_filter = ('cuisine', 'is_open')
    search_fields = ('name',)
    inlines = [MenuItemInline]


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ('id', 'customer', 'restaurant', 'status', 'created_at')
    list_filter = ('status',)
    inlines = [OrderItemInline]


admin.site.register(MenuItem)
delivery/views.py:
from django.shortcuts import render, get_object_or_404, redirect
from django.db.models import Q
from .models import Restaurant, Customer, Order, OrderItem


def restaurant_list(request):
    restaurants = Restaurant.objects.filter(is_open=True).order_by('-rating')
    q = request.GET.get('q')
    if q:
        restaurants = restaurants.filter(Q(name__icontains=q) | Q(cuisine__icontains=q))
    return render(request, 'delivery/restaurant_list.html', {'restaurants': restaurants, 'q': q or ''})


def restaurant_detail(request, pk):
    restaurant = get_object_or_404(Restaurant, pk=pk)
    items = restaurant.menu_items.filter(available=True)

    if request.method == 'POST':
        customer, _ = Customer.objects.get_or_create(
            phone=request.POST['phone'],
            defaults={'name': request.POST['name'], 'address': request.POST['address']},
        )
        order = Order.objects.create(customer=customer, restaurant=restaurant)
        for item in items:
            qty = int(request.POST.get(f'qty_{item.id}', 0) or 0)
            if qty > 0:
                OrderItem.objects.create(order=order, menu_item=item, quantity=qty)
        if not order.items.exists():
            order.delete()
            return render(request, 'delivery/restaurant_detail.html',
                          {'restaurant': restaurant, 'items': items, 'error': 'Select at least one item.'})
        return redirect('order_detail', pk=order.pk)

    return render(request, 'delivery/restaurant_detail.html', {'restaurant': restaurant, 'items': items})


def order_list(request):
    orders = Order.objects.select_related('customer', 'restaurant').order_by('-created_at')
    return render(request, 'delivery/order_list.html', {'orders': orders})


def order_detail(request, pk):
    order = get_object_or_404(Order.objects.select_related('customer', 'restaurant'), pk=pk)
    if request.method == 'POST':
        order.status = request.POST['status']
        order.save()
        return redirect('order_detail', pk=pk)
    return render(request, 'delivery/order_detail.html',
                  {'order': order, 'statuses': Order.STATUS_CHOICES})
delivery/templates/delivery/base.html:
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8"><title>FoodDash</title>
<style>
 body{font-family:Arial,sans-serif;max-width:850px;margin:auto;padding:16px;background:#fafafa}
 nav{background:#e23744;padding:12px;border-radius:6px}
 nav a{color:#fff;margin-right:16px;text-decoration:none;font-weight:bold}
 .card{background:#fff;border:1px solid #ddd;border-radius:6px;padding:12px;margin:10px 0}
 table{width:100%;border-collapse:collapse} td,th{padding:6px;border-bottom:1px solid #eee;text-align:left}
 input,select,button{padding:6px;margin:3px 0} button{background:#e23744;color:#fff;border:0;border-radius:4px;cursor:pointer}
 .error{color:red}
</style>
</head>
<body>
<nav><a href="{% url 'restaurant_list' %}">FoodDash</a><a href="{% url 'order_list' %}">Orders</a><a href="/admin/">Admin</a></nav>
{% block content %}{% endblock %}
</body>
</html>
delivery/templates/delivery/restaurant_list.html:
{% extends 'delivery/base.html' %}
{% block content %}
<h2>Restaurants</h2>
<form method="get"><input name="q" value="{{ q }}" placeholder="Search name or cuisine"><button>Search</button></form>
{% for r in restaurants %}
<div class="card">
  <h3><a href="{% url 'restaurant_detail' r.pk %}">{{ r.name }}</a> ⭐ {{ r.rating }}</h3>
  <p>{{ r.cuisine }} · {{ r.address }}</p>
</div>
{% empty %}<p>No restaurants found.</p>{% endfor %}
{% endblock %}
delivery/templates/delivery/restaurant_detail.html:
{% extends 'delivery/base.html' %}
{% block content %}
<h2>{{ restaurant.name }}</h2><p>{{ restaurant.cuisine }} · ⭐ {{ restaurant.rating }}</p>
{% if error %}<p class="error">{{ error }}</p>{% endif %}
<form method="post">{% csrf_token %}
<table>
<tr><th>Item</th><th>Type</th><th>Price</th><th>Qty</th></tr>
{% for i in items %}
<tr><td>{{ i.name }}</td><td>{% if i.is_veg %}🟢 Veg{% else %}🔴 Non-veg{% endif %}</td>
<td>₹{{ i.price }}</td><td><input type="number" min="0" value="0" name="qty_{{ i.id }}" style="width:60px"></td></tr>
{% endfor %}
</table>
<h3>Delivery details</h3>
<input name="name" placeholder="Name" required><br>
<input name="phone" placeholder="Phone" required><br>
<input name="address" placeholder="Address" required size="40"><br>
<button>Place Order</button>
</form>
{% endblock %}
delivery/templates/delivery/order_list.html:
{% extends 'delivery/base.html' %}
{% block content %}
<h2>All Orders</h2>
<table><tr><th>#</th><th>Customer</th><th>Restaurant</th><th>Status</th><th>Total</th></tr>
{% for o in orders %}
<tr><td><a href="{% url 'order_detail' o.pk %}">{{ o.id }}</a></td><td>{{ o.customer.name }}</td>
<td>{{ o.restaurant.name }}</td><td>{{ o.get_status_display }}</td><td>₹{{ o.total }}</td></tr>
{% empty %}<tr><td colspan="5">No orders yet.</td></tr>{% endfor %}
</table>
{% endblock %}
delivery/templates/delivery/order_detail.html:
{% extends 'delivery/base.html' %}
{% block content %}
<h2>Order #{{ order.id }}</h2>
<p>{{ order.customer.name }} ({{ order.customer.phone }}) — {{ order.customer.address }}</p>
<p>From <b>{{ order.restaurant.name }}</b> · Status: <b>{{ order.get_status_display }}</b></p>
<table><tr><th>Item</th><th>Qty</th><th>Subtotal</th></tr>
{% for i in order.items.all %}<tr><td>{{ i.menu_item.name }}</td><td>{{ i.quantity }}</td><td>₹{{ i.subtotal }}</td></tr>{% endfor %}
<tr><th colspan="2">Total</th><th>₹{{ order.total }}</th></tr></table>
<form method="post">{% csrf_token %}
<select name="status">{% for v,l in statuses %}<option value="{{ v }}" {% if v == order.status %}selected{% endif %}>{{ l }}</option>{% endfor %}</select>
<button>Update status</button></form>
{% endblock %}
delivery/management/commands/seed.py:
from django.core.management.base import BaseCommand
from delivery.models import Restaurant, MenuItem


class Command(BaseCommand):
    help = 'Load sample restaurants and menu items'

    def handle(self, *args, **kwargs):
        data = {
            ('Saravana Bhavan', 'South Indian', 'T Nagar, Chennai', 4.5): [
                ('Masala Dosa', 90, True), ('Idli (2 pcs)', 50, True), ('Filter Coffee', 30, True)],
            ('Anjappar', 'Chettinad', 'Anna Nagar, Chennai', 4.3): [
                ('Chicken Biryani', 250, False), ('Chicken 65', 180, False), ('Veg Meals', 150, True)],
            ('Pizza Corner', 'Italian', 'Velachery, Chennai', 4.0): [
                ('Margherita Pizza', 220, True), ('Pepperoni Pizza', 320, False), ('Garlic Bread', 110, True)],
        }
        for (name, cuisine, addr, rating), items in data.items():
            r, _ = Restaurant.objects.get_or_create(name=name, defaults=dict(cuisine=cuisine, address=addr, rating=rating))
            for n, p, v in items:
                MenuItem.objects.get_or_create(restaurant=r, name=n, defaults=dict(price=p, is_veg=v))
        self.stdout.write(self.style.SUCCESS('Sample data loaded'))
```

# OUTPUT

<img width="1895" height="1025" alt="Screenshot 2026-11-29 215513" src="https://github.com/user-attachments/assets/3334628b-ed74-4566-bab9-478bafc1c105" />

<img width="1628" height="1003" alt="Screenshot 2026-11-29 215758" src="https://github.com/user-attachments/assets/e9226fde-dd8f-48d9-b216-f6077e0ee9ff" />

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
