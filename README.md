# Twilio → SMS: Missed-Call Text-Back Automation

This project follows up missed business calls using Twilio and Make.com.

The caller gets a text with a booking link, the team gets an email and the missed call is recorded.

---

## 🚀 Overview

This automation picks up unanswered, busy and after-hours calls and processes them to:

- Send a text message to the caller
- Use a different message in and out of business hours
- Notify the team by email
- Record the call for follow-up
- Respect opt-outs and avoid repeat messages

---

## ⚙️ How It Works

1. The business phone forwards a missed call to Twilio
2. The scenario checks opt-outs and recent messages
3. It checks whether the business is open
4. Twilio sends the matching text with the booking link
5. The team gets an email with the caller details and text status
6. A record is created for the callback

---

## 🛠️ Tools Used

- Make.com
- Twilio
- Email
- Call forwarding

---

## 📋 Modules Used

| Module | Service | Action |
|--------|---------|--------|
| Webhook | Make.com | Receive the missed call (Trigger) |
| Filter / Router | Make.com | Opt-out and business-hours checks |
| Twilio | Twilio | Send SMS |
| Email | Email provider | Notify the team |
| Record step | Data store | Track the missed call |

---

## 🔥 Key Features

- Automatic text after a missed call
- Open and closed hours messages
- Opt-out handling
- Duplicate message protection
- Callback tracking

---

## 📸 Scenario Diagram

<img width="961" height="457" alt="image" src="https://github.com/user-attachments/assets/80d35edd-61a7-4a0a-8a3e-71e1c46f4071" />


*Complete workflow showing missed call → SMS → team notification*

---

## 🎯 Use Case

- Clinics and professional practices
- Salons and consultants
- Appointment and service businesses

---

## 📈 Benefits

- Fewer lost enquiries
- Faster reply to callers
- Clear list of callbacks
- Less manual follow-up

> **Note:** this does not answer calls or book appointments. Business texting has consent and registration rules (in the US, A2P 10DLC).

---

## 🔄 Data Flow

```
Missed call → Twilio → Webhook → Checks → SMS → Team email → Callback record
```

