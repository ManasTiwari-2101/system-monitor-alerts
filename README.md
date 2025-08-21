# system-monitor-alerts
A Python-based system monitoring tool that tracks CPU and memory usage,  logs activity, and sends email alerts when usage exceeds thresholds.
------
Got it ✅ That’s a nice way to present your repo as both **educational** and a **personal learning journal**.
Here’s a ready-to-paste section for your `README.md`:

---

## 📖 About This Repository

This is an **educational mini project** I created during my **GeeksforGeeks DevOps course**.

The purpose of this repository is mainly:

* To **journal my progress** while learning DevOps concepts.
* To serve as **future notes** that I can revisit whenever needed.
* To keep a working reference of how monitoring and alerting can be implemented using Python.

At the end of this repository, I have also added my **own thoughts and ideas** on how this project could be further improved and extended.

---

# System Resource Monitoring and Alerting using Python

## 📌 Project Overview

This project is a **Python-based system monitoring tool** that continuously checks **CPU** and **Memory usage** of a system.

* If the usage goes above defined thresholds, it:

  * Logs the details into a file (`server_monitor.log`)
  * Sends an **email alert** to the administrator

This ensures system admins are notified when a server or PC is under heavy load.

---

## ⚙️ Code Explanation (Line by Line)

### 1. **Importing Required Modules**

```python
import psutil
import smtplib
import logging
import time
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
```

* **psutil** → Gets system details like CPU and memory usage.
* **smtplib** → Sends emails using the SMTP protocol.
* **logging** → Logs system activity and alerts into a file.
* **time** → Used for delays (`sleep`) between checks.
* **MIMEText & MIMEMultipart** → Helps format emails (subject, body).

---

### 2. **Configuration Settings**

```python
CPU_THRESHOLD = 80     # percent
MEMORY_THRESHOLD = 75  # percent
CHECK_INTERVAL = 300   # seconds = 5 minutes
```

* CPU usage alert if it exceeds **80%**.
* Memory usage alert if it exceeds **75%**.
* Check interval = **300 seconds (5 minutes)**.

```python
EMAIL_FROM = "your_email@gmail.com"
EMAIL_TO = "recipient_email@example.com"
EMAIL_PASSWORD = "your_app_password"
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587
```

* `EMAIL_FROM` → Sender’s Gmail ID (your account).
* `EMAIL_TO` → Recipient email (admin/your email).
* `EMAIL_PASSWORD` → Gmail **App Password** (16 characters).
* `SMTP_SERVER` → Gmail SMTP server.
* `SMTP_PORT` → Port 587 (TLS encryption).

```python
LOG_FILE = "server_monitor.log"
```

* All logs will be stored inside `server_monitor.log`.

---

### 3. **Logging Setup**

```python
logging.basicConfig(filename=LOG_FILE,
                    level=logging.INFO,
                    format='%(asctime)s:%(levelname)s:%(message)s')
```

* Logs are written into `server_monitor.log`.
* Includes timestamp, log level (INFO/ERROR), and message.

---

### 4. **Function: Send Email**

```python
def send_email(subject, body):
    try:
        msg = MIMEMultipart()
        msg['From'] = EMAIL_FROM
        msg['To'] = EMAIL_TO
        msg['Subject'] = subject
        msg.attach(MIMEText(body, 'plain'))
```

* Creates an email object with **sender, receiver, subject, and body**.

```python
        server = smtplib.SMTP(SMTP_SERVER, SMTP_PORT)
        server.starttls()
        server.login(EMAIL_FROM, EMAIL_PASSWORD)
        server.send_message(msg)
        server.quit()
```

* Connects to Gmail’s SMTP server.
* Starts TLS encryption (`starttls()`).
* Logs in using Gmail + App Password.
* Sends the email to the recipient.

```python
        logging.info("Email alert sent.")
    except Exception as e:
        logging.error(f"Email failed: {e}")
```

* If email is successfully sent → logs `"Email alert sent."`.
* If an error occurs → logs the error message.

---

### 5. **Function: Check System Resources**

```python
def check_system_resources():
    cpu = psutil.cpu_percent(interval=1)
    memory = psutil.virtual_memory().percent
```

* Gets CPU usage percentage (average over 1 second).
* Gets memory usage percentage.

```python
    logging.info(f"CPU: {cpu}%, Memory: {memory}%")
```

* Logs CPU and memory usage values.

```python
    if cpu > CPU_THRESHOLD or memory > MEMORY_THRESHOLD:
        subject = "Server Alert: High Usage"
        body = (f" High resource usage detected!\n\n"
                f"CPU Usage: {cpu}% (Limit: {CPU_THRESHOLD}%)\n"
                f"Memory Usage: {memory}% (Limit: {MEMORY_THRESHOLD}%)")
        send_email(subject, body)
```

* If CPU > `CPU_THRESHOLD` **OR** Memory > `MEMORY_THRESHOLD`:

  * Prepares an alert email.
  * Calls `send_email()` function.

---

### 6. **Main Program Loop**

```python
if __name__ == "__main__":
    logging.info("Monitoring started.")
    while True:
        check_system_resources()
        time.sleep(CHECK_INTERVAL)
```

* Script starts execution.
* Logs `"Monitoring started."`.
* Enters an **infinite loop**:

  1. Checks system resources.
  2. Waits for `CHECK_INTERVAL` seconds (5 minutes).
  3. Repeats forever.

---

## 📊 Example Log Output

`server_monitor.log` will look like this:

```
2025-08-21 16:30:23,INFO:Monitoring started.
2025-08-21 16:35:23,INFO:CPU: 25%, Memory: 60%
2025-08-21 16:35:23,INFO:Email alert sent.
```

---

## 📧 Example Email Alert

```
Subject: Server Alert: High Usage

High resource usage detected!

CPU Usage: 92% (Limit: 80%)
Memory Usage: 78% (Limit: 75%)
```

---

## 🚀 How to Run

1. Save the script as `resource_monitor.py`.
2. Add the shebang at the top:

   ```python
   #!/usr/bin/env python3
   ```
3. Make it executable:

   ```bash
   chmod +x resource_monitor.py
   ```
4. Run it:

   ```bash
   ./resource_monitor.py
   ```

   or

   ```bash
   python3 resource_monitor.py
   ```

---

## ✅ Summary

* This script **monitors CPU and Memory usage**.
* Logs usage into a file.
* Sends **email alerts** if thresholds are exceeded.
* Runs indefinitely, checking every 5 minutes.

---
# Modifications:
### 🔹 What happens when you run it like this:

```bash
./resource_monitor.py
```

or

```bash
python3 resource_monitor.py
```

* The script **enters an infinite loop** (because of `while True:`).
* It checks CPU & memory every 5 minutes, forever.
* BUT ⚠️ it only keeps running **as long as your terminal is open**.

  * If you close the terminal, or shut down the session, the script stops.

---

### 🔹 To run it in the background (still tied to session):

You can do:

```bash
python3 resource_monitor.py &
```

* The `&` means "run in the background".
* But still, if you **log out or reboot**, it stops.

---

### 🔹 To make it run **forever**, even after logout/reboot:

You have 2 better options:

#### 1. **Use `nohup` (no hang up)**

```bash
nohup python3 resource_monitor.py &
```

* Keeps running even after you log out.
* Logs will go into `nohup.out` unless redirected.

#### 2. **Use `cron` (recommended for scheduled tasks)**

* Open crontab:

  ```bash
  crontab -e
  ```
* Add this line to run on reboot:

  ```bash
  @reboot /usr/bin/python3 /home/yourusername/resource_monitor.py
  ```
* Now the script starts **automatically whenever your system boots** and keeps running.

#### 3. **Use systemd service (professional way)**

* You can create a systemd service file so it runs like a daemon.
* That way it’s properly managed (start/stop/status logs).

---

✅ So in short:

* By default → runs forever but only while your terminal is open.
* If you want it to run forever in true background → use `nohup`, `cron @reboot`, or a `systemd` service.

------
