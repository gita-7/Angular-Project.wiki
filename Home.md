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
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { UserDetailsComponent } from './user-details.component';
import { By } from '@angular/platform-browser';
import { of } from 'rxjs';
import { DebugElement } from '@angular/core';

describe('UserDetailsComponent', () => {
  let component: UserDetailsComponent;
  let fixture: ComponentFixture<UserDetailsComponent>;
  let debugElement: DebugElement;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [UserDetailsComponent],
    }).compileComponents();
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(UserDetailsComponent);
    component = fixture.componentInstance;
    debugElement = fixture.debugElement;
    component.user$ = of({
      image: 'path/to/image.jpg',
      firstName: 'John',
      lastName: 'Doe',
      email: 'john.doe@example.com',
      username: 'johndoe',
      age: 30,
      gender: 'Male',
      company: {
        name: 'Example Inc.',
        title: 'Developer',
        department: 'Engineering',
        address: {
          city: 'City',
          state: 'State',
          stateCode: 'ST',
          postalCode: '12345',
          country: 'Country',
          coordinates: {
            lat: 0,
            lng: 0,
          },
        },
      },
      password: 'password123',
      phone: '123-456-7890',
      birthDate: '1990-01-01',
      bloodGroup: 'O+',
      height: 180,
      weight: 75,
      eyeColor: 'Brown',
      hair: {
        color: 'Black',
        type: 'Straight',
      },
      ip: '192.168.0.1',
      macAddress: '00:1B:44:11:3A:B7',
      bank: {
        cardExpire: '12/23',
        cardNumber: '1234-5678-9012-3456',
        cardType: 'Visa',
        currency: 'USD',
        iban: 'US12345678901234567890',
      },
      crypto: {
        coin: 'Bitcoin',
        wallet: '1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa',
        network: 'BTC',
      },
      role: 'Admin',
      university: 'Example University',
      ein: '12-3456789',
      ssn: '123-45-6789',
      userAgent: 'Mozilla/5.0',
    });
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display user details', () => {
    const h2 = debugElement.query(By.css('h2')).nativeElement;
    expect(h2.textContent).toContain('John Doe');
  });
});