# Door Tracker with Web Server

A Door-Tracker with a Web Server powered by a Raspberry Pi

Project by Jonathan Renan Esponilla and John Dixon.

## What it is

An IoT Project that utilizes an ultrasonic sensor, a wooden block (or other object) and a Raspberry Pi 5 to track when and how many times a door has been opened.
Features include:
*   Recallibration Button
*   Web Server to track information
    -   Encrypted Password when accessing information
    -   Protection against online brute-force attack
    -   Encrypted web traffic when you're accessing information about your door.

## Applications

*   Tracking the number of times a student/person has entered a room (provided the time between each person is high enough)
*   Tracking if somebody has opened a box
*   Tracking how many times somebody has opened your fridge
*   Tracking when somebody has opened your car door
*   Fun to have information

## AI Usage

Consulted Google Gemini Notebook to generate base code as well as certain edits to fit needs. I am pretty sure I asked if this was alright.
I do have to add this to comply with the Academic Honesty guidelines.

>   To adhere to our scholarly values and to the Student Code of Conduct, students must cite any AI-generated material that informed their work; citations should include not only in-text citations and listing in the references, but also the full text of cited ChatGPT (or other Large Language Model (LLM) generator) as an appendix to the assignment.

While I think the specific wording applies to essays (something we don't have to do), I believe it's better/more honest to have this here than to not.

I will also be annotating these with notes.

---
---

>   Prompt:
>   So I have a Raspberry Pi 5, an HC-SR04, some a push button, and some LEDs. I want to make a door tracker that tracks how many times and when a door opens. When the distance sensor sees a big change in distance, the tracker tracks that. 1 LED indicates if the door is open: It's on if it's open. The pi also hosts a web server for users to access info about total door opens of the session, total door opens ever, and timestamps for when the door opens. A push button can be used to reset the distance at which the door is closed. Show me some code and how to wire this.
>   
>   Note:
>   This is for the base code. I wanted to get basic functionality out of the way before implementing security features. Even if I didn't get to a satisfactory amount, they were still considered.

Here is a complete wiring guide, circuit schematic, and Python application for your Raspberry Pi 5 door tracking system.

On Raspberry Pi 5 running Raspberry Pi OS (Bookworm), GPIO access is managed via `python3-rpi-lgpio` alongside the standard `gpiozero` library.

---

### **1. Hardware Connections & Wiring**

The Raspberry Pi 5 uses a standard 40-pin GPIO header. 

> **Important (Voltage Divider for HC-SR04):** The HC-SR04 sensor operates at **5V** and outputs a **5V Echo signal**. Raspberry Pi 5 GPIO pins are **3.3V tolerant only**. You must use a simple 2-resistor voltage divider (e.g., \\(1\text{ k}\Omega\\) and \\(2\text{ k}\Omega\\)) on the Echo pin to step down the signal to ~3.3V to protect the Pi.

#### **Pin Out Mapping Table**
| Component | Component Pin | Raspberry Pi 5 Pin | BCM GPIO Pin | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **HC-SR04** | VCC | Pin 2 | **5V Power** | Sensor power |
| | GND | Pin 6 | **Ground** | Common ground |
| | Trig | Pin 13 | **GPIO 27** | Distance trigger |
| | Echo | Pin 11 | **GPIO 17** | **Via voltage divider (3.3V)** |
| **Door LED** | Anode (+) | Pin 12 | **GPIO 18** | Via \\(220\Omega\\) resistor |
| | Cathode (-) | Pin 14 | **Ground** | Ground |
| **Push Button**| Pin A | Pin 15 | **GPIO 22** | Baseline calibration button |
| | Pin B | Pin 20 | **Ground** | Ground |

#### **Voltage Divider Diagram for Echo Pin**
\\[\text{Echo (HC-SR04)} \longrightarrow [1\text{ k}\Omega] \longrightarrow \text{GPIO 17 (Pin 11)} \longrightarrow [2\text{ k}\Omega] \longrightarrow \text{GND (Pin 6)}\\]

---

### **2. Software Installation**

Open the terminal on your Raspberry Pi 5 and install the required packages:
```bash
sudo apt update
sudo apt install python3-rpi-lgpio python3-flask -y
```

---

### **3. Complete Python Code (`door_tracker.py`)**

Save this code to a file named `door_tracker.py`. It handles sensor reading, LED status control, push button baseline recalibration, JSON data persistence across reboots, and a Flask web server running on port `5000`.

```python
import json
import os
import threading
import time
from datetime import datetime
from flask import Flask, jsonify, render_template_string
from gpiozero import Button, DistanceSensor, LED

app = Flask(__name__)

# --- Hardware Configuration (BCM Pins) ---
sensor = DistanceSensor(echo=17, trigger=27, max_distance=2.0)
door_led = LED(18)
reset_button = Button(22, pull_up=True, bounce_time=0.2)

DATA_FILE = "door_stats.json"
DELTA_THRESHOLD_M = 0.15  # 15 cm change above baseline indicates OPEN
lock = threading.Lock()

# --- State Storage ---
baseline_distance = 0.10  # Default initial baseline in meters

tracker_data = {
    "current_state": "Closed",
    "baseline_cm": 10.0,
    "session_open_count": 0,
    "all_time_open_count": 0,
    "events": [],
}

def load_persistent_stats():
    """Load all-time statistics and history from JSON file."""
    global tracker_data
    if os.path.exists(DATA_FILE):
        try:
            with open(DATA_FILE, "r") as f:
                saved = json.load(f)
                tracker_data["all_time_open_count"] = saved.get(
                    "all_time_open_count", 0
                )
                tracker_data["events"] = saved.get("events", [])
        except Exception as e:
            print(f"Error loading saved data: {e}")

def save_persistent_stats():
    """Save all-time count and timestamps to JSON file."""
    with lock:
        save_dict = {
            "all_time_open_count": tracker_data["all_time_open_count"],
            "events": tracker_data["events"],
        }
        try:
            with open(DATA_FILE, "w") as f:
                json.dump(save_dict, f, indent=2)
        except Exception as e:
            print(f"Error saving data: {e}")

def calibrate_baseline():
    """Recalibrates the closed baseline distance when the button is pressed."""
    global baseline_distance, tracker_data
    current_dist = sensor.distance
    with lock:
        baseline_distance = current_dist
        tracker_data["baseline_cm"] = round(current_dist * 100, 1)
    print(f"[CALIBRATED] New 'Closed' Baseline set to: {tracker_data['baseline_cm']} cm")

# Attach push button to baseline calibration function
reset_button.when_pressed = calibrate_baseline

def monitor_door():
    """Background monitoring loop for door state detection."""
    global tracker_data, baseline_distance
    is_open = False

    time.sleep(0.5)
    calibrate_baseline()  # Auto-calibrate baseline on startup

    while True:
        dist = sensor.distance

        with lock:
            target_baseline = baseline_distance

        # Check if measured distance exceeds baseline + threshold
        if dist > (target_baseline + DELTA_THRESHOLD_M) and not is_open:
            is_open = True
            door_led.on()  # Turn LED ON when door is open
            timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

            with lock:
                tracker_data["session_open_count"] += 1
                tracker_data["all_time_open_count"] += 1
                tracker_data["current_state"] = "Open"
                tracker_data["events"].append(
                    {"event": "Door Opened", "time": timestamp}
                )

            save_persistent_stats()
            print(f"[{timestamp}] Door OPENED (Session: {tracker_data['session_open_count']}, All-time: {tracker_data['all_time_open_count']})")

        elif dist <= (target_baseline + DELTA_THRESHOLD_M) and is_open:
            is_open = False
            door_led.off()  # Turn LED OFF when door is closed
            timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

            with lock:
                tracker_data["current_state"] = "Closed"

            print(f"[{timestamp}] Door CLOSED")

        time.sleep(0.1)

# --- HTML Dashboard Template ---
HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Raspberry Pi Door Tracker</title>
    <meta http-equiv="refresh" content="2">
    <style>
        body { font-family: Arial, sans-serif; margin: 30px; background-color: #f8f9fa; }
        .card { background: white; padding: 25px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); max-width: 650px; }
        .badge-open { color: #dc3545; font-weight: bold; font-size: 24px; }
        .badge-closed { color: #28a745; font-weight: bold; font-size: 24px; }
        .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 20px 0; }
        .stat-box { background: #e9ecef; padding: 15px; border-radius: 8px; text-align: center; }
        .stat-number { font-size: 28px; font-weight: bold; color: #007bff; }
        table { width: 100%; border-collapse: collapse; margin-top: 15px; }
        th, td { padding: 10px; border: 1px solid #dee2e6; text-align: left; }
        th { background-color: #343a40; color: white; }
    </style>
</head>
<body>
    <div class="card">
        <h2>🚪 Smart Door Tracker Dashboard</h2>
        <p>Current Status: 
            <span class="{{ 'badge-open' if data.current_state == 'Open' else 'badge-closed' }}">
                {{ data.current_state.upper() }}
            </span>
        </p>
        <p><em>Current Calibrated Baseline: <strong>{{ data.baseline_cm }} cm</strong></em></p>
        
        <div class="stats-grid">
            <div class="stat-box">
                <div>Session Door Opens</div>
                <div class="stat-number">{{ data.session_open_count }}</div>
            </div>
            <div class="stat-box">
                <div>All-Time Door Opens</div>
                <div class="stat-number">{{ data.all_time_open_count }}</div>
            </div>
        </div>

        <h3>Recent Open Timestamps</h3>
        <table>
            <tr><th>#</th><th>Event</th><th>Timestamp</th></tr>
            {% for ev in data.events[::-1] %}
            <tr>
                <td>{{ loop.revindex }}</td>
                <td>{{ ev.event }}</td>
                <td>{{ ev.time }}</td>
            </tr>
            {% else %}
            <tr><td colspan="3">No door open events recorded yet.</td></tr>
            {% endfor %}
        </table>
    </div>
</body>
</html>
"""

@app.route("/")
def index():
    with lock:
        return render_template_string(HTML_TEMPLATE, data=tracker_data)

@app.route("/api/status")
def api_status():
    with lock:
        return jsonify(tracker_data)

if __name__ == "__main__":
    load_persistent_stats()

    # Start hardware monitoring in a separate daemon thread
    monitor_thread = threading.Thread(target=monitor_door, daemon=True)
    monitor_thread.start()

    # Launch Flask server on port 5000 accessible across the local network
    app.run(host="0.0.0.0", port=5000)
```

---

### **4. Running the Code & Accessing the Dashboard**

1. Execute the Python script on your Raspberry Pi 5:
   ```bash
   python3 door_tracker.py
   ```
2. Find your Pi's local IP address using `hostname -I` (e.g., `192.168.1.105`).
3. Open any web browser on your phone, tablet, or PC connected to the local network and visit:
   \\[\text{[suspicious link removed]}\\]

---

### **5. Security Considerations for IoT Web Devices**

* **Web Interface Security:** Insecure web interfaces without authentication allow unauthorized users on your Wi-Fi to view logs or track activity.
* **Password & Credentials:** If extending the web application to support administrative reset buttons online, implement strong session tokens and non-default credentials to defend against account enumeration or dictionary attacks.
* **Transport Encryption (HTTPS):** Plain HTTP traffic over local networks can be eavesdropped. For production or external network exposure, deploy HTTPS/TLS encryption or access the device via an SSH tunnel.

---

🔒 Would you like to add HTTP Basic Authentication to protect your web dashboard from unauthorized local network users?

---
---

>   Are we able to secure the server via tcp?

**No, you generally do not need to enable both native SSL/TLS in Flask and a secure tunnel simultaneously—using one or the other depends on whether your users connect locally or over the internet.**

---

### **1. How the Two Approaches Compare**

* **Option A: Secure Encrypted Tunnel (`ngrok`)**
  * **How it works:** `ngrok` handles HTTPS/TLS encryption externally on its public cloud edge. It creates a secure encrypted tunnel from a public URL (e.g., `https://xxx.ngrok-free.app`) to your Raspberry Pi, and then forwards that traffic locally to Flask running over plain HTTP (e.g., `./ngrok http 5000`).
  * **When to use it:** Ideal when you need **remote/internet access** (for instance, controlling or viewing your Raspberry Pi from outside your home network or connecting cloud services like Alexa). Because `ngrok` handles TLS termination, you **do not** need to enable native SSL/TLS in Flask.

* **Option B: Native SSL/TLS in Flask**
  * **How it works:** You generate local X.509 certificates (e.g., via OpenSSL) on the Raspberry Pi and pass them directly to Flask using `ssl_context=('cert.pem', 'key.pem')`. This wraps the local TCP socket in SSL/TLS.
  * **When to use it:** Ideal for **local-only access** across your home Wi-Fi network when clients connect directly to your Pi's local IP address (e.g., `[suspicious link removed]`). It protects local traffic against packet sniffing or local eavesdropping.

---

### **2. Which One Should You Choose?**

| Use Case | Recommended Setup | Why |
| :--- | :--- | :--- |
| **Remote Access (Outside Home Network / Cloud Services)** | **`ngrok` alone** | `ngrok` provides a valid, CA-signed HTTPS certificate automatically. Flask can remain running as plain HTTP on `0.0.0.0:5000`. |
| **Local Access (Same Home Wi-Fi Network Only)** | **Native Flask SSL/TLS alone** | Encrypts local Wi-Fi packets between local devices and the Pi without routing data through an external cloud service. |

---

💡 Would you like help configuring `ngrok` for external access, or generating self-signed OpenSSL certificates for local native Flask HTTPS?

>   I'll do local native Flask HTTPS

Here is the step-by-step procedure to generate self-signed OpenSSL certificates on your Raspberry Pi 5 and configure your Flask application for native local HTTPS encryption.
1. Generate a Self-Signed Certificate using OpenSSL
Open a terminal on your Raspberry Pi, navigate to the folder where your door_tracker.py file is located, and execute the openssl command to generate a 4096-bit RSA private key and an X.509 certificate:

openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365

    -x509: Generates a self-signed identity certificate directly instead of a Certificate Signing Request (CSR).
    -nodes: Stores the private key without a passphrase so the Flask server can start automatically on boot without requiring manual password input.
    -days 365: Sets the certificate expiration period to 1 year. (You can press Enter through the prompts for Country, State, Organization Name, etc., to use default values).

2. Update door_tracker.py to Enable ssl_context
In your door_tracker.py script, modify the main execution block at the bottom to pass the ssl_context parameter referencing your generated cert.pem and key.pem files:

if __name__ == "__main__":
    load_persistent_stats()

    # Start hardware monitoring in a separate daemon thread
    monitor_thread = threading.Thread(target=monitor_door, daemon=True)
    monitor_thread.start()

    # Launch Flask web server with native SSL/TLS context
    app.run(
        host="0.0.0.0",
        port=5000,
        ssl_context=("cert.pem", "key.pem"),
    )

3. Start the Application and Access Over HTTPS

    Execute your updated script on the Raspberry Pi:

python3 door_tracker.py

    Open a web browser on any device connected to the same local Wi-Fi network and navigate using https://: https://<YOUR_PI_IP>:5000 (e.g., [suspicious link removed]).

4. Handling the Local Browser Warning
Because your self-signed certificate was generated locally on the Pi rather than signed by a recognized public Certificate Authority (CA) such as VeriSign or Let's Encrypt, your browser will display a security warning (such as "Your connection is not private" or "Potential Security Risk Ahead"):

    Click Advanced and select Proceed to 192.168.1.105 (unsafe).
    Once accepted, all web traffic, session data, and door timestamps passing over your local network are wrapped in SSL/TLS encryption, establishing confidentiality and protecting against local eavesdropping attacks.

💡 Would you like to configure your Raspberry Pi so door_tracker.py automatically runs in the background as a systemd service whenever the Pi boots up?

>   Writer's Note:
>   I never did make a systemd service, all my testing had the program start manually. This is something I considered, but I had other projects/work to take care of.
>   
>   I also imported the certificate to my own browser. It had mixed results.

---
---

>   Prompt:
>   How do I add password authentication to the website?

Adding password authentication to your Raspberry Pi web interface addresses key IoT security vulnerabilities, such as **Insecure Web Interfaces** and **Insufficient Authentication/Authorization**. 

When securing IoT web interfaces, cybersecurity frameworks require following core cryptographic and access control principles:
1. **Never Store Plaintext Passwords:** Passwords must be processed through a cryptographic hash function with a random **salt**. Salting appends random data before hashing, which ruins precomputed lookup tables and protects against offline dictionary attacks [75–76].
2. **Combine with HTTPS/TLS:** Password authentication must always run over SSL/TLS (which you already enabled) so credentials are encrypted in transit and protected against local network eavesdropping.
3. **Avoid Default Credentials:** Use non-default usernames and enforce password complexity requirements to prevent brute-force and dictionary guessing attacks.

---

### **Step-by-Step Implementation in Flask**

Flask includes `werkzeug.security` by default, which provides secure password hashing (`generate_password_hash` and `check_password_hash`) using PBKDF2/scrypt with automatic salting.

#### **1. Generate Your Hashed Password**
Run a quick Python command on your Raspberry Pi terminal to create your salted password hash:

```bash
python3 -c "from werkzeug.security import generate_password_hash; print(generate_password_hash('YourStrongPassword123!'))"
```
*Copy the resulting hash string (e.g., `scrypt:32768:8:1$vX8...`).*

---

#### **2. Update `door_tracker.py` with HTTP Basic Authentication**

Modify your existing `door_tracker.py` file to include an authentication decorator that protects your dashboard and API endpoints:

```python
from functools import wraps
import json
import os
import threading
import time
from datetime import datetime
from flask import Flask, Response, jsonify, render_template_string, request
from gpiozero import Button, DistanceSensor, LED
from werkzeug.security import check_password_hash, generate_password_hash

app = Flask(__name__)

# --- Authentication Configuration ---
# Replace with your actual username and the hash generated in Step 1
USER_DATA = {
    "admin": "scrypt:32768:8:1$vX8...YOUR_HASH_HERE..."  # Insert generated hash here
}

def check_auth(username, password):
    """Verifies username and checks salted password hash."""
    if username in USER_DATA:
        return check_password_hash(USER_DATA[username], password)
    return False

def requires_auth(f):
    """Decorator to prompt HTTP Basic Authentication in the browser."""

    @wraps(f)
    def decorated(*args, **kwargs):
        auth = request.authorization
        if not auth or not check_auth(auth.username, auth.password):
            return Response(
                "Authentication required to access Door Tracker.",
                401,
                {"WWW-Authenticate": 'Basic realm="Login Required"'},
            )
        return f(*args, **kwargs)

    return decorated

# --- Hardware Configuration & Tracker Logic ---
sensor = DistanceSensor(echo=17, trigger=27, max_distance=2.0)
door_led = LED(18)
reset_button = Button(22, pull_up=True, bounce_time=0.2)

DATA_FILE = "door_stats.json"
DELTA_THRESHOLD_M = 0.15
lock = threading.Lock()

baseline_distance = 0.10
tracker_data = {
    "current_state": "Closed",
    "baseline_cm": 10.0,
    "session_open_count": 0,
    "all_time_open_count": 0,
    "events": [],
}

# (Keep load_persistent_stats, save_persistent_stats, calibrate_baseline, and monitor_door unchanged)

# --- Protected Web Routes ---

@app.route("/")
@requires_auth  # Protects the HTML Dashboard
def index():
    with lock:
        return render_template_string(HTML_TEMPLATE, data=tracker_data)

@app.route("/api/status")
@requires_auth  # Protects the API endpoint
def api_status():
    with lock:
        return jsonify(tracker_data)

if __name__ == "__main__":
    load_persistent_stats()

    monitor_thread = threading.Thread(target=monitor_door, daemon=True)
    monitor_thread.start()

    # Native HTTPS execution over port 5000
    app.run(
        host="0.0.0.0",
        port=5000,
        ssl_context=("cert.pem", "key.pem"),
    )
```

---

### **3. How It Works When You Visit the Server**

1. Launch your updated script:
   ```bash
   python3 door_tracker.py
   ```
2. Navigate to `https://<YOUR_PI_IP>:5000` in your web browser.
3. Your browser will show a native pop-up login prompt asking for your **Username** and **Password**.
4. Once authenticated, your browser stores the session credential header for subsequent requests until the browser is closed.

---

🛡️ Would you like to configure account lockout mechanism rules (e.g., locking out an IP after 3–5 failed attempts) to prevent online password guessing attacks?

>   Writer's Note:
>   I placed the password hash in the source code. It's probably a better idea to place it elsewhere. It's also a good idea to actually encrypt information (passwords and also general door data). This wasn't implemented due to lack of time and also this is a tracker for information about your door. How important is that actually?

---
---

>   Prompt:
>   I would like to add temporarily locking out an ip after 3-5 attempts

Implementing an **account/IP lockout mechanism** after 3–5 failed login attempts is a standard defense against online password-guessing and brute-force dictionary attacks. Without lockout rules, attackers can continuously attempt combinations against your web server's login prompt.

---

### **How the IP Lockout System Works**
1. **IP Tracking:** Uses `request.remote_addr` to track failed login attempts per client IP address.
2. **Attempt Limit & Timeout:** Sets `MAX_ATTEMPTS = 5` and a lockout cooldown period (e.g., `LOCKOUT_TIME = 300` seconds / 5 minutes).
3. **Lockout Enforcement:** If an IP is currently locked out, Flask immediately returns an **HTTP 429 (Too Many Requests)** error without evaluating the password.
4. **Reset on Success:** When a user successfully authenticates, their IP's failure counter is reset to zero.

---

### **Updated Authentication Section for `door_tracker.py`**

Replace the authentication section of your `door_tracker.py` script with the following code:

```python
import time
from functools import wraps
from flask import Flask, Response, jsonify, render_template_string, request
from werkzeug.security import check_password_hash

app = Flask(__name__)

# --- Authentication & Lockout Configuration ---
USER_DATA = {
    "admin": "scrypt:32768:8:1$vX8...YOUR_HASH_HERE..."  # Insert generated hash here
}

MAX_ATTEMPTS = 5  # Lockout after 5 failed attempts
LOCKOUT_TIME = 300  # Lockout duration in seconds (5 minutes)

# Tracks failed attempts: { "ip_address": {"count": int, "lockout_until": float} }
ip_login_attempts = {}

def is_ip_locked_out(ip):
    """Check if the requesting IP address is currently locked out."""
    now = time.time()
    if ip in ip_login_attempts:
        record = ip_login_attempts[ip]
        if record["lockout_until"] > now:
            return True, int(record["lockout_until"] - now)
        elif record["lockout_until"] != 0 and record["lockout_until"] <= now:
            # Lockout period expired; reset tracker for this IP
            ip_login_attempts[ip] = {"count": 0, "lockout_until": 0}
    return False, 0

def record_failed_attempt(ip):
    """Increment failed login count for an IP and set lockout if limit reached."""
    now = time.time()
    if ip not in ip_login_attempts:
        ip_login_attempts[ip] = {"count": 0, "lockout_until": 0}

    ip_login_attempts[ip]["count"] += 1
    current_count = ip_login_attempts[ip]["count"]

    if current_count >= MAX_ATTEMPTS:
        ip_login_attempts[ip]["lockout_until"] = now + LOCKOUT_TIME
        print(
            f"[SECURITY ALERT] IP {ip} locked out for {LOCKOUT_TIME} seconds after {current_count} failed attempts."
        )

def reset_failed_attempts(ip):
    """Reset the failure counter upon successful login."""
    if ip in ip_login_attempts:
        ip_login_attempts[ip] = {"count": 0, "lockout_until": 0}

def requires_auth(f):
    """Decorator enforcing HTTP Basic Auth and IP Lockout defense."""

    @wraps(f)
    def decorated(*args, **kwargs):
        client_ip = request.remote_addr

        # 1. Check if IP is currently locked out
        locked_out, time_remaining = is_ip_locked_out(client_ip)
        if locked_out:
            return Response(
                f"Too many failed login attempts. IP locked out. Try again in {time_remaining} seconds.",
                429,
                {"Retry-After": str(time_remaining)},
            )

        # 2. Check HTTP Basic Auth header
        auth = request.authorization
        if not auth or not (
            auth.username in USER_DATA
            and check_password_hash(USER_DATA[auth.username], auth.password)
        ):
            record_failed_attempt(client_ip)
            return Response(
                "Authentication required.",
                401,
                {"WWW-Authenticate": 'Basic realm="Login Required"'},
            )

        # 3. Successful login -> reset lockout state for this IP
        reset_failed_attempts(client_ip)
        return f(*args, **kwargs)

    return decorated
```

---

### **Testing the Lockout System**
1. Restart your Flask application:
   ```bash
   python3 door_tracker.py
   ```
2. Navigate to `https://<YOUR_PI_IP>:5000` in Firefox or an Incognito window.
3. Enter an incorrect password 5 consecutive times.
4. On the 5th failed attempt, the server returns an **HTTP 429 Too Many Requests** message detailing how many seconds remain before you can try again.

---

⚙️ I could help you configure a `systemd` service to automatically start this secure door tracking app whenever your Raspberry Pi powers on.

>   Writer's Note
>   I didn't actually completely follow where to place the code. I tried organizing everything by "physical space functionality" and "web server"