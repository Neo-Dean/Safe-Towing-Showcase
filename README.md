# 🚛 Safe Towing — Towing Service Management System

## About the Project

**Safe Towing** is a towing service management project that combines a **relational database design** with a **customer-facing website**. It models how a towing company handles customer requests, assigns trucks and drivers, calculates costs, and issues bills for two kinds of towing: **Flatbed** and **Hook and Chain**.

The database was designed from an Entity Relationship Diagram (ERD), normalized up to Third Normal Form (3NF), and implemented in **MariaDB**, with SQL used for data entry, updates, deletion, and reporting.

This project was developed by a team of six for **TMF2034 Database Concept and Design** at Universiti Malaysia Sarawak (UNIMAS).

---

## Key Features

📋 **Towing request management** to add, update, delete, and view requests  
🧾 **Towing assignments** that link each request to a truck, a driver, and a customer  
🚚 **Two service types**, Flatbed and Hook and Chain, each with its own truck specification table  
💰 **Cost and billing records** based on distance, urgency, service type, and vehicle type  
👤 **Customer and driver records** with contact and pickup details  
🟢 **Tow truck availability tracking**  
🔗 **Referential integrity** enforced through foreign keys across all tables
📊 **Reports** for monthly towing services, customer locations, most-used service type, and top five towing areas  

---

## Website Preview

The Safe Towing website presents the service to customers, with pages for services, company information, and contact.

### Home

<img src="assets/web-home.jpeg" alt="Safe Towing Home Page" width="700">

### Services

<img src="assets/web-services.jpeg" alt="Services Page" width="700">

### About

<img src="assets/web-about.jpeg" alt="About Page" width="700">

### Contact Us

<img src="assets/web-contact.jpeg" alt="Contact Us Page" width="700">

### Profile Menu

<img src="assets/web-profile-menu.jpeg" alt="Profile Menu" width="700">

| Service | Description |
|---------|-------------|
| **Roadside Assistant** | Collaboration with towing to support roadside assistance providers and their customers |
| **Flatbed Towing** | Secure, damage-free transport for vehicles with damaged wheels or suspension |
| **Hook and Chain Towing** | Traditional towing for vehicles with intact wheels and suspension |

---

## Database Design

### Entity Relationship Diagram (ERD)

![Entity Relationship Diagram](assets/erd.png)

**Key design decisions**

- A **TowingAssignment** table records each towing job created from a customer request.
- A **VehicleType** attribute distinguishes the kinds of vehicles being towed.
- A **ServiceType** attribute in TowingAssignment, Cost, and Bill separates Hook and Chain from Flatbed jobs.
- **Specialization:** `HookAndChain` and `FlatBed` are specialized tables of the tow truck, each storing details specific to that truck type.

### Relational Diagram

![Relational Diagram](assets/relational-diagram.png)

### Relational Schema

| Table | Primary Key | Foreign Keys | Purpose |
|-------|-------------|--------------|---------|
| **Customer** | CustID | none | Customer details, pickup location, and vehicle type |
| **Driver** | DriverID | none | Driver name and contact |
| **TowTruck** | TruckNumPlate | DriverID | Trucks and their availability |
| **Request** | RequestID | CustID, TruckNumPlate, DriverID | Towing requests made by customers |
| **TowingAssignment** | TowingID | RequestID, TruckNumPlate, DriverID, CustID | Each towing job, including distance, urgency, and service type |
| **Cost** | Amount | TowingID | Cost details for a towing job |
| **Bill** | BillID | CustID, TruckNumPlate, DriverID, RequestID, TowingID, Amount | Bills issued for towing services |
| **HookAndChain** | TruckNumPlate | TruckNumPlate | Capacity, chain length, winch type, and specialized equipment |
| **FlatBed** | TruckNumPlate | TruckNumPlate | Capacity, flatbed size, ramp availability, and safety equipment |

---

## Normalization

All attributes were first placed in one relation, then normalized step by step.

| Form | What was done |
|------|---------------|
| **1NF** | Listed all attributes in a single relation and identified the keys and the partial and transitive dependencies |
| **2NF** | Removed partial dependencies by splitting the relation into Customer, Driver, TowTruck, Request, TowingAssignment, and Bill |
| **3NF** | Removed the transitive dependency of Amount on TowingID, Distance, Urgency, DateAndTime, ServiceType, and VehicleType by creating the Cost table |

![First Normal Form Dependencies](assets/1nf-dependencies.png)

---

## Implementation

The database was built and tested in MariaDB through the command-line interface.

### Tables

![Database Tables](assets/show-tables.png)

### Data Manipulation

**Insert**

![Insert Data](assets/insert-request.png)

**Update**

![Update Data](assets/update-request.png)

**Delete**

![Delete Data](assets/delete-request.png)

### Data Views

**All Customers**

![All Customers](assets/customers-list.png)

**All Bills**

![All Bills](assets/bills-list.png)

**All Towing Assignments**

![All Towing Assignments](assets/towing-assignments-list.png)

---

## Reports

| Report | What it shows |
|--------|---------------|
| **Monthly towing services** | Towing jobs filtered by month and year |
| **Customers and their locations** | Customer names with their areas |
| **Most-used service type** | Number of jobs per service type (Flatbed vs Hook and Chain) |
| **Top five towing locations** | The five pickup locations with the most towing requests |

**Monthly towing services**

![Monthly Towing Report](assets/report-monthly.png)

**Customers and their locations**

![Customer Locations Report](assets/report-customer-locations.png)

**Most-used service type**

![Service Type Report](assets/report-service-type.png)

**Top five towing locations**

![Top Five Locations Report](assets/report-top-locations.png)

---

## SQL and Database Concepts Demonstrated

| Concept | Where it is used |
|---------|------------------|
| **ER modeling** | ERD with entities, relationships, and a specialization |
| **Normalization** | 1NF, 2NF, and 3NF with dependency analysis |
| **DDL** | `CREATE TABLE`, `ALTER TABLE ... ADD FOREIGN KEY` |
| **DML** | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| **Referential integrity** | Foreign keys linking all tables |
| **Aggregation** | `COUNT(*)` with `GROUP BY` |
| **Filtering and sorting** | `WHERE`, `ORDER BY`, `LIMIT` |
| **Date functions** | `MONTH()` and `YEAR()` for monthly reports |

---

## Possible Future Improvements

- Replace `Amount` as the primary key of Cost with a dedicated `CostID`, since two jobs can have the same amount
- Reduce repeated attributes such as VehicleType and ServiceType across tables
- Add payment status and payment method to Bill
- Create views and indexes for frequently used reports
- Add stored procedures for common actions such as creating a towing assignment

---

## Tech Stack

| Purpose | Technology |
|---------|-----------|
| Database | MariaDB |
| Language | SQL |
| Interface | Command-line interface (MariaDB client) |
| Design | ER diagram, relational diagram, normalization diagrams |

---

## Team

| Name |
|------|
| Katalia Ruran Anak Katang |
| Ngoui Shui Xian |
| Nur Liyana Binti Mohamed Shafawi |
| Nur Sabrina Binti Mokhtar |
| Nurulain Sofwah Binti Muhd Yatim |
| Syajaratul Diana Binti A. Razak |

**Course:** TMF2034 Database Concept and Design, Faculty of Computer Science and Information Technology, UNIMAS

---

## Acknowledgments

- **Dr Liew Siaw Hong**, course lecturer, for guidance throughout TMF2034

---

## Disclaimer

Safe Towing is an academic project created for learning and portfolio purposes. All customer names, phone numbers, addresses, vehicle details, and testimonials shown are **fictional sample data**. Photos and background images are placeholders.

---

## Repository Structure

```
SafeTowing-Showcase/
├── README.md
├── LICENSE
└── assets/
    ├── banner.png
    ├── web-home.png
    ├── web-services.png
    ├── web-about.png
    ├── web-contact.png
    ├── web-profile-menu.png
    ├── erd.png
    ├── relational-diagram.png
    ├── 1nf-dependencies.png
    ├── show-tables.png
    ├── insert-request.png
    ├── update-request.png
    ├── delete-request.png
    ├── customers-list.png
    ├── bills-list.png
    ├── towing-assignments-list.png
    ├── report-monthly.png
    ├── report-customer-locations.png
    ├── report-service-type.png
    └── report-top-locations.png
```

---

### Connect With Me  
LinkedIn: GitHub: [@Neo-Dean](https://github.com/Neo-Dean)       
LinkedIn: [Syajaratul Diana Bt A.Razak](https://my.linkedin.com/in/syajaratul-diana-bt-a-razak-019145261)      
Email: syajaratuldianarazak@gmail.com  

---

## License

Copyright © 2024 The Safe Towing project team. All rights reserved.

This repository is provided for **portfolio, documentation, demonstration, and academic reference purposes only**.
