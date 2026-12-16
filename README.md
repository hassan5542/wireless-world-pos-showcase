# Wireless World POS

**Online multi-device point-of-sale app for mobile phone shops**

- **Tech:** Flutter · Supabase · Bluetooth ESC/POS printing
- **Status:** v1.1.5 — Android APK available for download below
- **By:** [Hassan Chand](https://github.com/hassan5542) · [LinkedIn](https://www.linkedin.com/in/hassanchand/)

Wireless World POS is a complete point-of-sale and inventory app built for mobile phone shops. It runs online with multi-device sync, so the owner, cashier and stock manager can work from different phones on the same shop data, each with their own login and only the modules they need.

## Features

- Online multi-device sync (Supabase) — 2+ phones, separate logins, one shop
- Cashier and Stock Manager logins with personal 4-digit PINs
- Cashier never sees cost or profit — enforced on the server, the data never reaches the cashier's phone
- Stock Manager also has no profit access; every sale shows the cashier's name
- Real Bluetooth thermal receipt printing (ESC/POS)
- Receipt can be shared as an image on WhatsApp
- IMEI numbers are masked on receipts (only the last 4 digits show)
- Camera barcode scanner with torch, active on every scan screen
- Walk-in seller purchases with name, number and CNIC record
- English by default, full Urdu script language option in Settings
- Daily backup options: Google Drive, local folder (auto-backup on every change, last 10 copies kept) and Supabase

## Download

**[Download WirelessWorldPOS.apk (v1.1.5)](https://github.com/hassan5542/wireless-world-pos-showcase/releases/download/v1.1.5/WirelessWorldPOS.apk)**

Android APK, about 69 MB. Install it on your phone and set up your shop to get started.

## Screens

### Dashboard

![Dashboard](images/01-Home-01-Dashboard.png)

### New sale

![New sale](images/02-Selling-01-New-Sale.png)

### Camera barcode scanner

![Camera barcode scanner](images/03-Selling-02-Barcode-Scanner.png)

### Payment

![Payment](images/04-Selling-08-Payment.png)

### Thermal receipt

![Thermal receipt](images/05-Selling-10-Thermal-Receipt-Preview.png)

### Products and stock

![Products and stock](images/06-Products-01-Products-List.png)

### Reports

![Reports](images/07-Reports-01-Reports-Home.png)

### More menu and settings

![More menu and settings](images/08-Settings-01-More-Menu.png)

### PIN login

![PIN login](images/09-Auth-06-Login-PIN-Fingerprint.png)

### Sales history

![Sales history](images/10-Selling-12-Sales-History.png)

---

This repository is a public showcase only. The source code is kept private.

More projects: [github.com/hassan5542](https://github.com/hassan5542)
