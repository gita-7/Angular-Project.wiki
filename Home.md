Welcome to the Angular-Project wiki!
# User Details Component

## Overview
The `UserDetailsComponent` is responsible for displaying detailed information about a user. It includes various user attributes such as name, email, age, gender, company details, and more.

## HTML Template
The following is the HTML template for the `UserDetailsComponent`:

```html
<img [src]="user.image" alt="{{ user.firstName }}" class="user-image"/>
<h2>{{ user.firstName }} {{ user.lastName }}</h2>
<p><strong>Email:</strong> {{ user.email }}</p>
<p><strong>Username:</strong> {{ user.username }}</p>
<p><strong>Age:</strong> {{ user.age }}</p>
<p><strong>Gender:</strong> {{ user.gender }}</p>
<p><strong>Company:</strong> {{ user.company.name }}</p>
<p><strong>Password:</strong> {{ user.password }}</p>
<p><strong>Email:</strong> {{ user.email }}</p>
<p><strong>Phone:</strong> {{ user.phone }}</p>
<p><strong>Company Title:</strong> {{ user.company.title }}</p>
<p><strong>Birth Date:</strong> {{ user.birthDate }}</p>
<p><strong>Blood Group:</strong> {{ user.bloodGroup }}</p>
<p><strong>Height:</strong> {{ user.height }}</p>
<p><strong>Weight:</strong> {{ user.weight }}</p>
<p><strong>Eye Color:</strong> {{ user.eyeColor }}</p>
<p><strong>Hair Color:</strong> {{ user.hair.color }}, {{ user.hair.type }}</p>
<p><strong>IP Address:</strong> {{ user.ip }}</p>
<p><strong>Country:</strong> {{ user.address.country }}</p>
<p><strong>MAC Address:</strong> {{ user.macAddress }}</p>
<p><strong>User Address:</strong>
    {{ user.address.city }}, {{ user.address.state }}, {{ user.address.country }},
    {{ user.address.stateCode }}, {{ user.address.postalCode }}
</p>
<p><strong>Bank Details:</strong></p>

