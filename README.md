# Salesforce Basics Assignment

## Overview

This assignment covers the foundational concepts of Salesforce development using a **Salesforce Developer Edition Org**. The tasks include creating a custom object, defining fields, configuring picklist values, designing page layouts, assigning layouts, and creating compact layouts with formula fields.

---

## Table of Contents

1. [Salesforce Developer Edition Org Setup](#1-salesforce-developer-edition-org-setup)
2. [Custom Object: Student](#2-custom-object-student)
3. [Fields in the Student Object](#3-fields-in-the-student-object)
4. [Picklist Configuration for Grade Field](#4-picklist-configuration-for-grade-field)
5. [Page Layout Design](#5-page-layout-design)
6. [Page Layout Assignment](#6-page-layout-assignment)
7. [Compact Layout and Formula Fields](#7-compact-layout-and-formula-fields)
8. [Screenshots](#8-screenshots)

---

## 1. Salesforce Developer Edition Org Setup

- Signed up for a free **Salesforce Developer Edition** account via [https://developer.salesforce.com/signup](https://developer.salesforce.com/signup)
- Verified email and logged in to the org
- Accessed **Setup** to begin configuration

---

## 2. Custom Object: Student

A custom object was created in the Salesforce Object Manager with the following details:

| Property           | Value         |
|--------------------|---------------|
| Object Name        | `Student`     |
| Plural Label       | `Students`    |
| API Name           | `Student__c`  |
| Description        | Object stores student data |
| Deployment Status  | Deployed      |
| Custom             | ✔             |

**Screenshot:** [Student Object Details](screenshots/Screenshot%202026-07-01%20105140.png)

---

## 3. Fields in the Student Object

The following custom fields were added to the `Student__c` object:

| Field Label   | API Name        | Data Type    | Notes              |
|---------------|-----------------|--------------|--------------------|
| Student Name  | `Name`          | Text(80)     | Standard Name field (required) |
| Phone         | `Phone__c`      | Phone        | Student contact number |
| Email         | `Email__c`      | Email        | Student email address |
| Grade         | `Grade__c`      | Picklist     | Academic grade level |

**Screenshot:** [Fields & Relationships](screenshots/Screenshot%202026-07-01%20105432.png)

---

## 4. Picklist Configuration for Grade Field

Picklist values were configured for the `Grade__c` field as follows:

| Value Label | API Name |
|-------------|----------|
| Grade A     | GradeA   |
| Grade B     | GradeB   |
| Grade C     | GradeC   |
| Grade D     | GradeD   |
| Grade E     | GradeE   |

### Modifications Made
- **Added:** `GradeC`, `GradeD`, and `GradeE` after initial creation of `GradeA` and `GradeB`
- Values can be reordered, deactivated, or deleted using the **Edit**, **Del**, and **Deactivate** actions

**Screenshot:** [Picklist Values](screenshots/Screenshot%202026-07-01%20105555.png)

---

## 5. Page Layout Design

A custom **Page Layout** named `Student Layout` was created for the `Student__c` object.

### Layout Sections

| Section             | Fields Included                              |
|---------------------|----------------------------------------------|
| Information         | Student Name, Phone, Email, Grade, Owner     |
| System Information  | Created By, Last Modified By                 |
| Custom Links        | (auto-generated section)                     |

### Design Highlights
- All custom fields (Phone, Email, Grade) are placed in the **Information** section
- Required field `Student Name` is marked with a red asterisk (\*)
- Layout is organized for ease of use with logical field groupings

**Screenshot:** [Page Layout Editor](screenshots/Screenshot%202026-07-01%20110021.png)

---

## 6. Page Layout Assignment

The `Student Layout` was assigned to all profiles including **System Administrator**.

| Profile                  | Assigned Layout  |
|--------------------------|------------------|
| Standard Platform User   | Student Layout   |
| Standard User            | Student Layout   |
| System Administrator     | Student Layout   |
| Work.com Only User       | Student Layout   |

### Verification
- Created a new `Student` record and confirmed that the `Student Layout` is displayed correctly with all fields visible and organized.

**Screenshots:**
- [Page Layout Assignment](screenshots/Screenshot%202026-07-01%20151926.png)
- [Student Layout Preview](screenshots/Screenshot%202026-07-01%20151951.png)

---

## 7. Compact Layout and Formula Fields

### Compact Layout

A **Compact Layout** named `Student Compact Layout` (`Student_Compact_Layout`) was created for the `Student__c` object.

#### Selected Fields (in order):

| Order | Field        |
|-------|--------------|
| 1     | Student Name |
| 2     | Phone        |
| 3     | Email        |

The compact layout displays key identifying information when viewing student records in list views, related lists, and the Salesforce mobile app.

**Screenshot:** [Compact Layout Configuration](screenshots/Screenshot%202026-07-01%20152524.png)

### Formula Fields

Formula fields such as an **Age** field can be created in `Fields & Relationships` using the `Formula` data type. A sample formula for age based on a Date of Birth field would be:

```
FLOOR((TODAY() - Date_of_Birth__c) / 365.25)
```

This returns the student's age in years as a whole number.

---

## 8. Screenshots

All screenshots are located in the [`screenshots/`](screenshots/) folder:

| File | Description |
|------|-------------|
| [Screenshot 2026-07-01 105140.png](screenshots/Screenshot%202026-07-01%20105140.png) | Student custom object details |
| [Screenshot 2026-07-01 105432.png](screenshots/Screenshot%202026-07-01%20105432.png) | Fields & Relationships view |
| [Screenshot 2026-07-01 105555.png](screenshots/Screenshot%202026-07-01%20105555.png) | Grade picklist values configuration |
| [Screenshot 2026-07-01 110021.png](screenshots/Screenshot%202026-07-01%20110021.png) | Page layout editor |
| [Screenshot 2026-07-01 151926.png](screenshots/Screenshot%202026-07-01%20151926.png) | Page layout assignment to profiles |
| [Screenshot 2026-07-01 151951.png](screenshots/Screenshot%202026-07-01%20151951.png) | Student layout preview |
| [Screenshot 2026-07-01 152524.png](screenshots/Screenshot%202026-07-01%20152524.png) | Compact layout configuration |
| [Screenshot 2026-07-01 163729.png](screenshots/Screenshot%202026-07-01%20163729.png) | Quiz result (93% — Passed) |

---

## Technologies Used

- **Salesforce Developer Edition** (free org)
- **Salesforce Setup > Object Manager** for object and field configuration
- **Salesforce Classic / Lightning Experience** UI

---

## Author

**Sahil**  
CGI Infinity — Salesforce Basics Assignment  
Date: July 2026
