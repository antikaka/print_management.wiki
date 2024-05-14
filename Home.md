# Welcome to a brief overview of this print management module!

Heres how the models are interconnected:

![models](https://github.com/antikaka/print_management/assets/153006189/c4fbb631-7850-4e68-9e00-5452d622fa53)

Adding a new machine:


https://github.com/antikaka/print_management/assets/153006189/c56632b0-2adf-4980-872b-da6268dadc6a

Adding a new machine option:


https://github.com/antikaka/print_management/assets/153006189/7077bba2-f9d3-4c7f-b4c5-b2591acf9504

Adding a new product (product steps are created together with the product, because the sequence you choose the steps, is the sequence of production):


https://github.com/antikaka/print_management/assets/153006189/15d8e432-eb2e-46a4-ac1c-6383aaec8bf6

Adding a new order:
* order ID gets automatically assigned once the order is created (2 last digits of year + 2 digits of month + 2 digits of day + order sequence number)
* order received is todays date
* order due is today + 3 days
* after selecting product, fields appear to select appropriate machines for the labeled steps

https://github.com/antikaka/print_management/assets/153006189/d9720060-ca5b-439e-866c-9fa21915727c

Order moving forward to production:
* basically, order states update automatically, both in production and in order view

https://github.com/antikaka/print_management/assets/153006189/a9b40ab8-737c-4bc3-872d-164895997878

Order moving back and forward:
* moving it back and forward works properly, if its sent back, its deleted in production view, if its sent forward, its archived 

https://github.com/antikaka/print_management/assets/153006189/930774f3-e397-4c05-8e2f-4e69372b8b67

Other little things:
* search filters and grouping
* if order is in production, its green, if its only a day left to fulfill it, its orange, if its late, its red

https://github.com/antikaka/print_management/assets/153006189/18a4a902-fe25-4503-b8b0-95a55ff89526

***


This was my first module created on my own, so I am fully aware that it might not seem much, but I am happy that it works and that I improved my knowledge in odoo.

On the improving my knowledge, heres an interesting example: I had to solve the same question two times, once at the start of my project, then at the end. I am happy to see that I improved.


First attempt:

![old](https://github.com/antikaka/print_management/assets/153006189/527bd66e-1b17-434e-b53d-07c541de257c)

Second attempt:

![new](https://github.com/antikaka/print_management/assets/153006189/cfe48284-9c2c-4f66-b1b3-206c09a97f24)
