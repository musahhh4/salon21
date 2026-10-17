# Glamour Hair & Beauty Studio: Salon Booking System Documentation

| | |
|---|---|
| **Project name** | Glamour Hair & Beauty Studio: Salon Booking System |
| **Type** | C# Windows Forms desktop application |
| **Developer** | Bongumusa Seluleko Gumede |
| **Tools** | Visual Studio, C#, .NET, Git/GitHub |

---

## Table of contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Scope](#3-scope)
4. [Requirements](#4-requirements)
5. [Application flow](#5-application-flow)
6. [Screen-by-screen walkthrough](#6-screen-by-screen-walkthrough)
7. [Validation rules](#7-validation-rules)
8. [Business rules](#8-business-rules)
9. [Testing](#9-testing)
10. [Security and privacy](#10-security-and-privacy)
11. [Skills demonstrated](#11-skills-demonstrated)
12. [Known issue](#12-known-issue)
13. [Limitations and future improvements](#13-limitations-and-future-improvements)
14. [How to run](#14-how-to-run)

---

## 1. Introduction

**Glamour Hair & Beauty Studio** is a salon in Durban Central, KwaZulu-Natal, offering haircuts (men and women), hair styling, hair colouring, beard grooming, wash and blow dry, and special occasion styling.

Managing appointments manually leads to double bookings, missed information and a poor customer experience. This application solves that problem by letting customers register, book their own appointment, accept the terms, pay, and receive a clear summary, while the system checks every input and prevents scheduling conflicts.

## 2. Objectives

- Provide a simple, attractive booking experience for salon customers.
- Capture customer, booking and payment information accurately through validated forms.
- Prevent double bookings and scheduling conflicts.
- Apply pricing rules automatically based on hairstyle and client type.
- Ensure customers accept the salon's Terms and Conditions before payment.
- Give customers a clear booking summary as a record of their appointment.

## 3. Scope

**In scope**
- Homepage with salon information
- User registration and login
- Appointment booking (hairstyle, date, time)
- Student and normal client types
- Card payment screen, terms acceptance and payment approval
- Booking summary

**Out of scope (current version)**
- Real payment gateway integration
- Admin and staff dashboard
- Email or SMS notifications
- Online (web or mobile) access

## 4. Requirements

### 4.1 Functional requirements

| ID | Requirement |
|---|---|
| FR1 | The system shall display a homepage with the salon's location, hours, services, contact details and booking policy. |
| FR2 | A new customer shall be able to register an account (name, last name, customer type, gender, cellphone, email, username, password, preferred hairstyle). |
| FR3 | A registered customer shall be able to log in with a username and password. |
| FR4 | The system shall let the customer choose a hairstyle, date and time for an appointment. |
| FR5 | The system shall calculate the price automatically from the chosen hairstyle and client type. |
| FR6 | The system shall show a preview photo of the chosen hairstyle. |
| FR7 | The system shall enable the university and student number fields only for student clients. |
| FR8 | The system shall prevent double bookings and scheduling conflicts. |
| FR9 | The system shall require the customer to confirm their booking information before payment. |
| FR10 | The system shall collect card details (card number, expiry, CCV, postal code) for payment. |
| FR11 | The system shall require the customer to agree to the Terms and Conditions before payment is completed. |
| FR12 | The system shall display a "Payment Approved" confirmation after successful payment. |
| FR13 | The system shall display a booking summary with all appointment details and the final price. |

### 4.2 Non-functional requirements

| ID | Requirement |
|---|---|
| NFR1 | **Usability:** clear headings, logical screen order and disabled controls that guide the user. |
| NFR2 | **Reliability:** inputs are validated so that invalid data does not enter the system. |
| NFR3 | **Consistency:** the same salon-themed look across all screens. |
| NFR4 | **Clarity:** meaningful messages for errors and confirmations. |

## 5. Application flow

```mermaid
flowchart TD
    A[Homepage] -->|Visit Salon| B[Member Login]
    B -->|Register link| C[Create An Account]
    C -->|Create| B
    B -->|Login| D[Book An Appointment]
    D -->|Confirm information| E[Make Payment enabled]
    E --> F[Payment: card details]
    F -->|Confirm| G{Terms agreed?}
    G -->|No| H[Agreement Required message]
    H --> F
    G -->|Yes| I[Payment Approved]
    I -->|View Summary| J[Booking Summary]
    J -->|Done| K[Booking complete]
```

## 6. Screen-by-screen walkthrough

### Screen 1: Homepage
![Homepage](../screenshots/01-homepage.png)

The landing screen introduces the salon with a welcome message and clearly separated sections for **Location** (Durban Central, KwaZulu-Natal), **Operating Hours**, **Services Offered**, **Contact Details** and a short **Booking Policy**. The central **Visit Salon** button is the entry point and takes the user to the login screen. A dark overlay on the background photo keeps the text readable.

### Screen 2: Member Login
![Member Login](../screenshots/02-member-login.png)

Existing customers sign in with a username and password. A **Show** checkbox reveals the typed password. The **Register** link sends new users to the registration form, and the back-arrow button in the bottom-left corner returns to the previous screen.

### Screen 3: Create An Account (Register)
![Create An Account](../screenshots/03-register.png)

New customers register here. The form collects first name(s), last name, customer type (**Normal Customer** or **Student**), gender, cellphone number, email, username, password, confirm password and a preferred hairstyle from a drop-down list. Radio buttons restrict customer type and gender to one choice, and the **Confirm Password** field lets the system check the password was typed correctly. The **Create** button saves the account.

### Screen 4: Book An Appointment (empty form)
![Book An Appointment, empty](../screenshots/04-booking-empty.png)

After login, the customer reaches the booking screen. The **Customer Details** group holds name, last name, cellphone number, client type, hairstyle, university, student number, amount, day and time. **Choose University** and **Enter Student Number** are greyed out because they apply only to students. The **Chosen Hairstyle** picture area and the **Make Payment** button stay inactive until the booking is confirmed. The date picker defaults to the current date.

### Screen 5: Book An Appointment (completed form)
![Book An Appointment, completed](../screenshots/05-booking-completed.png)

The same screen after the customer has entered their details: **Normal Client**, hairstyle **Sew-In**, Saturday 2 May 2026 at 09:00. Choosing the hairstyle automatically fills the **Amount** with **R 700** and shows a preview photo of the style. The tooltip **"Only alphabets allowed (A–Z)"** on the name field shows input validation that stops numbers or symbols in names. Student fields stay disabled because the client type is Normal Client. Clicking **Confirm information** enables **Make Payment**.

### Screen 6: Payment Method (card details)
![Payment method](../screenshots/06-payment-card-details.png)

The customer pays by card (MasterCard logo shown). The **Payment Method** group asks for the card number, expiration date (MM/YY), CCV (4 digits) and postal code, with format hints beside the labels. After entering the details, the customer presses **Confirm**. The values shown in the screenshot are dummy test data.

### Screen 7: Terms and Conditions with agreement warning
![Terms and Conditions](../screenshots/07-terms-and-conditions.png)

Before payment is finalised, the system displays the salon's **Terms and Conditions**, covering booking confirmation, accurate information, arrival time, late arrival, cancellation, no-show, service availability, double-booking prevention, payment terms, changes to appointments, health and safety, and system use. The customer must tick **Agree terms and condition**. In this screenshot **Confirm** was clicked without ticking it, so an **Agreement Required** message appears ("Please agree to the Terms & Conditions before continuing."). This validation blocks the booking until consent is given.

### Screen 8: Payment Approved
![Payment Approved](../screenshots/08-payment-approved.png)

Shown after the payment passes validation and the terms are accepted. It displays **Payment Approved** with a green tick and a thank-you note telling the customer to check their email for the receipt. The **View Summary** button opens the booking summary.

### Screen 9: Booking Summary
![Booking Summary](../screenshots/09-booking-summary.png)

The final screen shows a receipt-style **Booking Details** summary: name, contact, student number (blank for a Normal Client), service (**Sew-In**), appointment (**Saturday, 02 May 2026 at 09:00**), client type and final price (**R 700.00**). The **Done** button closes the booking process. The contact number in the screenshot has been blurred for privacy.

## 7. Validation rules

| Area | Rule | Feedback to the user |
|---|---|---|
| Name fields | Letters only (A–Z); no numbers or symbols | Tooltip: "Only alphabets allowed (A–Z)" |
| Required fields | Registration and booking fields must be filled in | Message or blocked action |
| Password | Confirm Password must match Password | Message on mismatch |
| Customer type / gender | Only one option can be selected (radio buttons) | Enforced by the control |
| Student fields | University and student number enabled only for Students | Fields greyed out otherwise |
| Booking confirmation | Make Payment is enabled only after Confirm information | Button disabled until confirmed |
| Card details | Card number, expiry (MM/YY), CCV (4 digits) and postal code in the expected format | Format hints beside the labels |
| Terms and Conditions | The agreement checkbox must be ticked | "Agreement Required" message box |

## 8. Business rules

- **Pricing:** the amount is set automatically from the chosen hairstyle and client type (e.g. Sew-In for a Normal Client = R 700).
- **Operating hours:** Monday to Friday 08:00 to 18:00, Saturday 08:00 to 15:00, closed on Sundays and public holidays.
- **Time slots:** appointments are booked through the time drop-down.
- **Double booking prevention:** the system prevents two bookings for the same slot.
- **Terms:** customers must accept the Terms and Conditions before payment is completed.

## 9. Testing

Manual functional testing was performed. The scenarios below correspond to the behaviour shown in the screenshots.

| ID | Scenario | Steps | Expected result | Result |
|---|---|---|---|---|
| T1 | Homepage loads | Start the app | Welcome text and all information sections shown | Pass |
| T2 | Navigate to login | Click **Visit Salon** | Login screen opens | Pass |
| T3 | Navigate to register | Click **Register** on the login screen | Registration form opens | Pass |
| T4 | Show password | Tick **Show** on login | Password becomes visible | Pass |
| T5 | Client type: Student | Select **Student** | University and student number fields enabled | Add your own result |
| T6 | Client type: Normal | Select **Normal Client** | Student fields stay disabled | Pass |
| T7 | Name validation | Type a number in a name field | Tooltip "Only alphabets allowed (A–Z)" | Pass |
| T8 | Auto pricing | Choose Sew-In | Amount shows R 700 and the photo preview appears | Pass |
| T9 | Confirm booking | Click **Confirm information** | Make Payment becomes enabled | Pass |
| T10 | Terms not agreed | Click Confirm without ticking the checkbox | "Agreement Required" message | Pass |
| T11 | Successful payment | Tick the checkbox and Confirm | Payment Approved screen | Pass |
| T12 | Booking summary | Click **View Summary** | Summary shows correct name, service, date, time, price | Pass |
| T13 | Double booking | Book the same date and time twice | Second booking is rejected | Add your own result |
| T14 | Password mismatch | Enter different passwords on Register | Error message | Add your own result |

> Complete the "Add your own result" rows yourself and record what actually happened.

## 10. Security and privacy

- Card details in the screenshots are **dummy test values**. Real card data must never be entered into or stored by this application.
- For a production version, card payments should go through a PCI-compliant gateway (for example Paystack, PayFast or Stripe) rather than a custom form.
- Passwords should be stored **hashed and salted**, never as plain text.
- Customer data (names, phone numbers, student numbers) is personal information and should be handled in line with the **POPIA** (Protection of Personal Information Act) in South Africa.
- Personal details in the screenshots in this repository have been blurred.

## 11. Skills demonstrated

- **Windows Forms (.NET) development:** multi-screen desktop application with forms, labels, text boxes, radio buttons, check boxes, combo boxes, date/time pickers, buttons, group boxes and picture boxes.
- **UI and UX design:** consistent salon-themed look, background images, clear headings, logical flow from homepage to summary, and disabled controls that guide the user.
- **Navigation between forms:** Homepage, Login, Register, Booking, Payment, Approval and Summary, including back buttons and links.
- **Input validation:** letters-only names with tooltip feedback, required fields, password confirmation, card formats and mandatory Terms and Conditions agreement.
- **Conditional logic and event handling:** enabling or disabling student fields by client type, enabling Make Payment only after confirmation, responding to clicks and selection changes.
- **Pricing and business rules:** automatic amount from hairstyle and client type, time slots and double-booking prevention.
- **Working with dates and times:** date picker and time drop-down, formatted in the summary (e.g. Saturday, 02 May 2026 at 09:00).
- **Image handling:** hairstyle preview, backgrounds and icons.
- **User feedback and error handling:** message boxes such as "Agreement Required" and clear confirmation screens.
- **Data capture and display:** collecting customer, booking and payment details and presenting them as a formatted receipt.
- **Documentation and testing:** screen-by-screen documentation and manual test scenarios.

## 12. Known issue

The homepage **Booking Policy** says cancellations must be made at least **2 hours** in advance, while the **Terms and Conditions** screen says at least **24 hours**. These two should be made consistent so customers are not given conflicting information.

## 13. Limitations and future improvements

**Current limitations**
- Desktop only (Windows); no web or mobile access.
- No real payment gateway; card entry is a demonstration form.
- No admin or staff interface.
- Receipts are shown on screen; email delivery is not implemented.

**Future improvements**
- Fix the cancellation-policy inconsistency (see section 12)
- Integrate a real payment gateway
- Email or SMS confirmations and appointment reminders
- Admin dashboard for managing bookings, services and prices
- Reports (daily bookings, revenue by service)
- Cancel and reschedule options for customers
- Unit tests for validation and pricing logic
- A web or mobile version of the booking system

## 14. How to run

1. Install **Visual Studio 2022** with the **.NET desktop development** workload.
2. Clone the repository:
   ```bash
   git clone https://github.com/musahhh4/Hair-salon-booking-system.git
   ```
3. Open the solution (`.sln`) file in Visual Studio.
4. Build the solution (**Ctrl + Shift + B**).
5. Run the application (**F5**).

---

*Document version 1.0 · Author: Bongumusa Seluleko Gumede*
