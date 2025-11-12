# 🏥 Hospital Management System (HMS)

## 📌 1. Purpose of the System
The **Hospital Management System (HMS)** is designed to manage all hospital activities in one centralized database.  
It automates tasks such as **patient record management, appointment scheduling, billing, treatment tracking**, and **report generation**.

### 🎯 Objectives
- To store all hospital data (Patients, Doctors, Staff, Bills, Reports) in a single database.  
- To automate manual operations like appointments, billing, and reports.  
- To reduce human errors and avoid duplicate data.  
- To improve efficiency and save time in hospital administration.

---

## 👤 2. Patient Table
The **Patient** table is the main part of the system because the entire hospital revolves around patients.

### 🧩 Attributes:
| Column | Description |
|---------|--------------|
| P_id | Patient ID (Primary Key) |
| P_name | Patient Name |
| P_age | Age |
| P_gender | Gender |
| P_bloodgroup | Blood Group |
| P_address | Address |
| P_phone_no | Contact Number |

### 💡 Reason:
Patients are the main entity who:
- Book appointments  
- Consult doctors  
- Pay bills  
- Undergo tests and treatments  

---

## 🧾 3. Receptionist & Appointment
Patients book appointments **through the Receptionist**, who manages and schedules all meetings.

### 🧩 Receptionist Table:
| Column | Description |
|---------|--------------|
| R_id | Receptionist ID |
| R_name | Name |
| R_phone | Phone Number |
| R_email | Email |
| R_shift | Shift Timing |

### 🧩 Appointment Table:
| Column | Description |
|---------|--------------|
| A_id | Appointment ID |
| P_id | Patient ID (FK) |
| D_id | Doctor ID (FK) |
| R_id | Receptionist ID (FK) |
| Appointment_date | Date of Appointment |
| Appointment_time | Time of Appointment |
| Status | Confirmed / Cancelled / Completed |

**Relationships:**
- One **Receptionist** can manage many appointments (1-to-Many)  
- One **Patient** can have many appointments (1-to-Many)  
- One **Doctor** can attend many appointments (1-to-Many)

---

## 👨‍⚕️ 4. Doctor Table
Doctors provide treatment and diagnosis. Each appointment connects a doctor with one or more patients.

### 🧩 Attributes:
| Column | Description |
|---------|--------------|
| D_id | Doctor ID |
| D_name | Doctor Name |
| D_specialization | Field of Expertise |
| D_phone | Contact Number |
| D_email | Email Address |
| D_salary | Salary |

**Relationships:**
- A doctor can treat many patients (1-to-Many)
- A patient can visit multiple doctors (Many-to-Many via Appointment)

---

## 💼 5. Employee Table
Stores all **hospital staff** such as nurses, lab technicians, and administrative employees.

### 🧩 Attributes:
| Column | Description |
|---------|--------------|
| E_id | Employee ID |
| E_name | Employee Name |
| E_role | Job Role |
| E_phone | Contact Number |
| E_email | Email |
| E_salary | Salary |

---

## 💰 6. Billing Table
Stores billing and payment information for each patient.

### 🧩 Attributes:
| Column | Description |
|---------|--------------|
| B_id | Bill ID |
| P_id | Patient ID (FK) |
| Bill_date | Date of Bill |
| Total_amount | Total Charges |
| Payment_status | Paid / Pending |

**Relationships:**
- One patient can have multiple bills (1-to-Many)

---

## 🔗 7. ERD (Entity Relationship Summary)
**Main Relationships:**
- Patient ↔ Appointment ↔ Doctor → Many-to-Many (via Appointment)
- Patient ↔ Receptionist → 1-to-Many (via Appointment)
- Patient ↔ Billing → 1-to-Many
- Employee includes all staff types

---

## ⚙️ 8. Technologies Used
- **Frontend:** HTML, CSS (optional if GUI added)  
- **Backend:** Python / Java / PHP (depending on your setup)  
- **Database:** MySQL / SQLite  
- **Tools:** XAMPP, VS Code, phpMyAdmin, or Jupyter Notebook  

---

## 🚀 9. Features
✅ Centralized database for all hospital operations  
✅ Easy appointment scheduling and billing system  
✅ Quick search and update of patient and doctor records  
✅ Secure data handling  
✅ Error-free, paperless management  

---

## 🧠 10. Future Enhancements
- Adding **Role-based Login System** (Admin, Doctor, Receptionist)  
- Integration of **Online Appointment Booking**  
- Adding **Data Analytics Dashboard** for hospital statistics  
- SMS/Email notification system for appointments  

---

## 🧑‍💻 Developer
**Name:** Mateen Ali  
**Field:** Artificial Intelligence  
**Skills:** Python, Django, MySQL, Machine Learning  

---

⭐ *This project is developed for educational purposes to demonstrate database design and system automation in healthcare management.*

