# 🌤️ Daily Weather Email Automation (n8n)

An automated n8n workflow that fetches daily weather data and sends a formatted email every morning at **7:00 AM**.

Built as a simple but realistic automation project to demonstrate scheduling, API consumption, conditional logic, and email delivery using n8n.

---

## 🧠 What This Workflow Does

- Runs automatically every day at **7:00 AM**
- Fetches weather data from the **Open-Meteo API**
- Checks temperature conditions
- Sends a **formatted HTML email** with:
  - High & low temperature
  - Weather context
  - Friendly daily advice

---

## 🛠️ Tech Stack

- **n8n** (workflow automation)
- **Open-Meteo API** (weather data – no API key required)
- **Gmail (OAuth2)** for email delivery
- **Cron-based scheduling**

---

## 🔁 Workflow Logic

1. **Schedule Trigger**
   - Triggers daily at 7:00 AM

2. **HTTP Request**
   - Fetches today’s weather forecast based on latitude & longitude

3. **Conditional Logic**
   - If temperature is cold → send cold-weather advice
   - Else → send warm-weather advice

4. **Email Delivery**
   - Sends an HTML-formatted email with the forecast

---

## 🚀 How to Use This Workflow

1. Install and run **n8n** locally or on a server
2. Import the `workflow.json` file into n8n
3. Open the **Gmail node**
4. Add your own **Gmail OAuth2 credentials**
5. (Optional) Update:
   - Location coordinates
   - Email recipient
   - Message content
6. Activate the workflow

---

## 🔐 Credentials & Security

- **No credentials are included** in this repository
- Gmail credentials must be configured manually after import
- This design ensures the workflow is safe to share publicly

---

## 📍 Customization Ideas

- Change the city by updating latitude & longitude
- Add precipitation or wind conditions
- Send notifications to Slack or Discord instead of email
- Store daily weather logs in Google Sheets or a database

---

## 📸 Workflow Preview

> Screenshot available in the `screenshots/` folder

---

## 🧑‍💻 Why This Project Exists

This project is part of a personal initiative to:
- Practice real-world automation
- Build a clean and professional GitHub portfolio
- Demonstrate understanding of workflow logic, APIs, and security best practices

