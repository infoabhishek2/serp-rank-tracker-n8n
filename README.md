# 🔍 SERP Rank Tracker — Automated SEO Monitoring System

An automated workflow built with **n8n** that tracks Google search rankings for multiple keywords daily, saves data to Google Sheets, and sends real-time Telegram alerts when rankings drop.

---

## 🚀 What This Does

- ✅ Tracks **multiple keywords** on Google (India/any location)
- ✅ Fetches **real-time SERP data** using ValueSERP API
- ✅ Saves daily rankings to **Google Sheets** automatically
- ✅ Sends **Telegram alert** when position drops below threshold
- ✅ Runs **automatically every day** at 9:00 AM — zero manual work

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation |
| ValueSERP API | Google SERP data fetching |
| Google Sheets | Data storage & tracking |
| Telegram Bot | Real-time alerts |

---

## 📊 Workflow Architecture

```
Schedule Trigger (Daily 9AM)
        ↓
Code Node — Keywords List
        ↓
Loop Over Items
        ↓
HTTP Request — ValueSERP API
        ↓
Code Node — Extract Position
        ↓
Google Sheets — Save Data
        ↓
IF Node — Position Drop Check
        ↓
Telegram — Send Alert


👤 Author: Abhishek K. Singh (Built as part of SEO Automation portfolio — combining 10 years of SEO & research experience with modern automation tools.)
