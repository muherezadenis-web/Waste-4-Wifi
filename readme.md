# 🌐 Waste-4-WiFi

**A solar-powered, waste-for-internet exchange system for low-income communities in Uganda**

![Project Status: Prototype](https://img.shields.io/badge/status-prototype-yellow)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)
![UNICEF Venture Fund Applicant](https://img.shields.io/badge/UNICEF-Venture%20Fund-red)

---

## 📖 Table of Contents
1. [What is Waste-4-WiFi?](#what-is-waste-4-wifi)
2. [The Problem We Solve](#the-problem-we-solve)
3. [Our Solution: How It Works](#our-solution-how-it-works)
4. [Project Status & Pilot Results](#project-status--pilot-results)
5. [UNICEF Venture Fund Milestones (12-Month Plan)](#unicef-venture-fund-milestones-12-month-plan)
6. [Technology Stack](#technology-stack)
7. [Getting Started & Replication](#getting-started--replication)
8. [Partners & Advisors](#partners--advisors)
9. [License](#license)

---

## 🎯 What is Waste-4-WiFi?

Waste-4-WiFi is an open-source, low-cost system that sets up a community hub. Residents bring sorted, clean waste (plastic bottles, glass, aluminium cans) to the hub. After the waste is weighed, they receive a time-based WiFi voucher, giving them free internet access. The collected waste is then sold to certified recyclers to help sustain the hub.

This project is being developed as part of an application to the **UNICEF Venture Fund**.

## ❌ The Problem We Solve

In Kampala, Uganda, over **60% of household waste** is never collected, ending up in open drains or being burned. This causes flooding, respiratory diseases, and environmental damage. At the same time, **70% of youth cannot afford internet data**, creating a digital divide that locks them out of online education and job opportunities.

Our solution tackles **Sustainable Development Goals 1 (No Poverty), 5 (Gender Equality), 10 (Reduced Inequalities), 11 (Sustainable Cities), and 13 (Climate Action)**.

## 💡 Our Solution: How It Works

The process is designed to be simple and secure:

1.  A user brings sorted, clean plastic bottles, glass, or aluminium cans to a local hub, operated by a trained hub attendant.
2.  The attendant weighs the waste or counts the items.
3.  The user receives a unique voucher code (delivered via SMS to any phone).
4.  The user enters the code on their device and gets free WiFi for a set time (e.g., 30 min to 1 hour).
5.  The collected waste is sold to certified recyclers (e.g., EcoPlastics Uganda) to generate revenue, helping make the hub self-sustaining.

**Key design features include**:

- A **daily voucher limit per person** (e.g., 2 hours maximum) to prevent gaming the system.
- **No cash handling** – rewards are purely digital, eliminating theft risk.
- **Solar-powered hubs**, ensuring reliable operation in communities with unreliable grid electricity.

## 🧪 Project Status & Pilot Results

We have completed an initial field pilot of the core concept.

- **Date:** June 2026
- **Location:** Kisenyi, Kampala
- **Participants:** 62
- **Waste Collected:**
    - Plastic bottles: 1,240
    - Aluminium cans: 380
    - Glass bottles: 75
- **Engagement:** 186 vouchers were issued. Users spent an average of 42 minutes online.
- **User Feedback:** 93% (58 out of 62) stated they would return to the hub. One mother reported that her children now collect bottles instead of playing in garbage.

*(Photos, test logs, and qualitative user testimonials are available upon request or in the `/docs` folder of this repository).*

The current prototype is at **Technology Readiness Level 5 (TRL5)**. We have validated the core hypothesis: people will exchange waste for internet.

## 🗺️ UNICEF Venture Fund Milestones (12-Month Plan)

If funded, these are the targets for the next 12 months:

- **Months 1-2:** Build voucher software (Python + SMS). Purchase solar kits for two hubs. Secure off-take agreement with a recycler.
- **Months 3-4:** Deploy Hub 1 (Kisenyi). Train 3 female hub attendants. Engage 200 households. Collect 2,000 kg of waste.
- **Months 5-6:** Deploy Hub 2 (Bwaise). Reach 500 households. Collect 5,000 kg waste. Generate first revenue (~$500).
- **Months 7-9:** Collect gender-disaggregated data (target 60% women/girl users). Document open-source manuals. Reach 800 households.
- **Months 10-12:** Expand to Gulu (one hub). Reach 1,500 households. Collect 15,000 kg waste. Provide free internet access to 5,000 youth.

## 🛠️ Technology Stack

The system is built on low-cost, readily available components:

- **Hardware:** 100W solar panel, 12V 100Ah battery, TP-Link TL-WR902AC router, digital platform scale.
- **Software:** Python-based voucher generation system, an SMS gateway for code delivery, and a captive portal for WiFi authentication.
- **Design Philosophy:** All plans and code will be open-sourced under the GPLv3 license to allow any community to replicate it.

## 🚀 Getting Started & Replication

This project is designed for easy replication. The total cost for one hub is approximately **$1,000 USD**.

To set up a hub:
1.  Form a local partnership (e.g., with a women's cooperative or CBO).
2.  Purchase the bill of materials (see `/docs/hardware_bom.md`).
3.  Install the Python voucher system (see `/software/install.md`).
4.  Train community members as hub attendants.
5.  Launch and start exchanging waste for WiFi.

## 🤝 Partners & Advisors

- **Kisenyi Women's Development Group (CBO):** Confirmed in-kind partner providing space for Hub 1.
- **Makerere University, Dept. of Electrical Engineering:** Dr. Peter Okello provides pro bono technical advice on solar systems.
- **John Ssebunya (Recycling Advisor):** Former manager at EcoPlastics Uganda; advises on waste off-take pricing.
- **Sarah Ninsiima (Gender & Inclusion Advisor):** Digital inclusion specialist with prior UNICEF Uganda experience; advises on youth and gender strategy.

## ⚖️ License

This project is open-source and is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details. UNICEF Venture Fund recipients are required to operate under an OSI-approved license.[reference:6]