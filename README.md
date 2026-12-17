# Human Security Project

## Overview
This project was developed as part of the Human Security course at Alexandria National University. It demonstrates common social engineering risks through practical experiments in controlled virtual environments.

The project focuses on phishing awareness and USB Drop risks.

## Project Components

### 1. GoPhish
GoPhish was used to prepare a phishing awareness email and landing page. A local SMTP server was configured to capture the test email without sending it to external recipients.

### 2. Social-Engineer Toolkit (SET)
SET was launched to explore its social engineering features. A separate local security awareness page was also created to explain how users can recognize suspicious emails and links.

### 3. USB Drop Demonstration
A USB device was connected to a Lubuntu virtual machine. A harmless text file was created and inspected using Linux commands such as `file` and `sha256sum`.

## Tools and Technologies
- Kali Linux
- Lubuntu
- GoPhish
- Social-Engineer Toolkit (SET)
- Python
- VirtualBox
- Linux Terminal

## Repository Structure

```text
Human-Security-Project/
│
├── README.md
│
├── Report/
│   └── Human_Security_Report.pdf
│
├── Screenshots/
│   ├── GoPhish/
│   ├── SET/
│   └── USB_Drop/
```

## Disclaimer
All demonstrations were performed in controlled virtual environments for educational purposes only. No real users were targeted, and no real credentials were collected.
