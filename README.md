# 💇‍♀️ Glamour Hair & Beauty Studio: Salon Booking System

A **C# Windows Forms desktop application** that manages hair salon appointments from start to finish. Customers can register, log in, choose a hairstyle, book a date and time, accept the terms and conditions, pay by card and receive a booking summary. The application validates every input and prevents scheduling conflicts such as double bookings.

---

## ✨ Key features

- **Welcome homepage** with salon location, operating hours, services, contact details and booking policy
- **Member login** with a "Show password" option
- **Account registration** for Normal Customers and Students (name, gender, cellphone, email, username, password, preferred hairstyle)
- **Appointment booking** with hairstyle selection, date picker and time slots
- **Automatic pricing** based on the chosen hairstyle and client type, with a live hairstyle photo preview
- **Student-only fields** (university and student number) that are enabled only for student clients
- **Input validation** (letters-only names, required fields, password confirmation, card formats)
- **Double-booking and scheduling conflict detection**
- **Terms and Conditions** that must be accepted before payment
- **Card payment screen** and a **Payment Approved** confirmation
- **Booking summary** receipt with all appointment details and the final price

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Language | C# |
| Framework | .NET, Windows Forms |
| IDE | Visual Studio |
| Version control | Git & GitHub |
| Design | UML and UI mock-ups (see documentation) |

---

## 📸 Screenshots

![Homepage](screenshots/01-homepage.png)

![Member Login](screenshots/02-member-login.png)

![Create An Account](screenshots/03-register.png)

![Book An Appointment (empty form)](screenshots/04-booking-empty.png)

![Book An Appointment (completed form)](screenshots/05-booking-completed.png)

![Payment method](screenshots/06-payment-card-details.png)

![Terms and Conditions](screenshots/07-terms-and-conditions.png)

![Payment Approved](screenshots/08-payment-approved.png)

![Booking Summary](screenshots/09-booking-summary.png)

---

## 🚀 Getting started

### Prerequisites
- Windows 10 or 11
- [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **.NET desktop development** workload

### Run the application

```bash
# 1. Clone the repository
git clone https://github.com/musahhh4/Hair-salon-booking-system.git

# 2. Open the solution file (.sln) in Visual Studio

# 3. Build the solution (Ctrl + Shift + B)

# 4. Start the application (F5)
```

The application opens on the **Homepage**. Click **Visit Salon** to go to the login screen, or choose **Register** to create a new account.

---

## 🗺️ How the application flows

`Homepage` → `Login` (or `Register`) → `Book An Appointment` → `Payment` → `Terms & Conditions` → `Payment Approved` → `Booking Summary`

---

## 📚 Documentation

The full documentation (requirements, design, screen-by-screen walkthrough, validation rules, business rules, testing and future improvements) is in **[docs/DOCUMENTATION.md](docs/DOCUMENTATION.md)**.

---

## 🔒 Privacy and security note

The card details shown in the screenshots are **dummy test values**. Do not enter real card details, and never store real card data in this application. Personal details in the screenshots (such as phone numbers) have been blurred.

---

## 🔮 Future improvements

- Make the cancellation rule consistent across the application (the homepage says 2 hours, the Terms and Conditions say 24 hours)
- Integrate a real payment gateway instead of a card-details form
- Send email or SMS booking confirmations and reminders
- Add an admin dashboard for salon staff to manage bookings and services
- Add reporting (daily bookings, revenue by service)
- Add unit tests for validation and pricing rules

---

## 👤 Author

**Bongumusa Seluleko Gumede**
BCom Information Systems & Technology, University of KwaZulu-Natal
🔗 [LinkedIn](https://www.linkedin.com/in/bongumusagumede/) · 💻 [GitHub](https://github.com/musahhh4)
