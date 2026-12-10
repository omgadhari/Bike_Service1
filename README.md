🏍️ Machine Love Garage – Bike Service Booking Website

A web application for a motorcycle service garage. Customers can browse services and prices, book a slot online, and track their bike's service status. Staff can manage all bookings from a password-protected admin page. Booking data is stored in MySQL and analysed in a Power BI dashboard.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

🛠️ Tools

Python • Flask • MySQL • Jinja2 • HTML • CSS • Power BI (SQL + DAX)

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

📊 Data

Bookings are stored in a MySQL database named bike_service, created automatically by setup_db.py.

Tables

services – id, name, price, duration, description
bookings – id, name, phone, bike_model, reg_no, service_id, price_charged, service_date, notes, status, created_at, updated_at

Booking status is one of: Pending, In progress, Ready, Delivered, Cancelled.

Reporting views (used by Power BI)

vw_bookings – one row per booking with service details and revenue
vw_daily_summary – bookings, deliveries, cancellations and revenue per day
vw_service_summary – bookings and revenue per service

Database users

bike_app – used by the website (read/write)
powerbi – read-only, used by Power BI

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

📈 Website Pages
Home (/)
Book a Service (/book)
Booking Confirmation (/confirmation/<id>)
Track My Bike (/track)
Staff Login (/admin/login)
Admin Bookings Dashboard (/admin)

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
📊 Power BI Dashboard

Power BI connects to the MySQL reporting views with the read-only powerbi user. See powerbi/POWERBI_GUIDE.md for connection steps, DAX measures and a suggested report layout.

To design the dashboard before real bookings exist, load fake data with python seed_demo_data.py.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

📂 Project Structure
bike_service/
├── app.py                  # Flask routes and MySQL access
├── config.py               # Database settings and passwords
├── setup_db.py             # One-time database and user setup
├── seed_demo_data.py       # Fake data generator for Power BI
├── requirements.txt
├── README.md
├── sql/
│   └── schema.sql          # Tables and Power BI views
├── powerbi/
│   └── POWERBI_GUIDE.md    # Dashboard guide
├── static/
│   ├── css/style.css
│   └── images/
│       ├── hero.jpg
│       └── original.png
└── templates/
    ├── base.html
    ├── index.html
    ├── book.html
    ├── confirmation.html
    ├── track.html
    ├── login.html
    └── admin.html

------------------------------------------------------------------------------------------------------------------------------------------------------------------
    
🚀 How to Run
Install MySQL 8.0+ (or MariaDB 10.5+) and make sure it is running.
Clone the repository and open the folder in VS Code.
Create and activate a virtual environment:
Windows: python -m venv venv then venv\Scripts\activate
Mac/Linux: python3 -m venv venv then source venv/bin/activate
Install dependencies: pip install -r requirements.txt
One-time database setup: python setup_db.py (enter your MySQL root password when asked, or set ADMIN_PASSWORD in config.py). This creates the database, tables, Power BI views and both database users.
(Optional) Load demo data: python seed_demo_data.py
Run the app: python app.py
Open http://127.0.0.1:5000

Staff page: http://127.0.0.1:5000/admin (default password admin123).

Before going live: change the admin password, set ADMIN_PASSWORD and SECRET_KEY as environment variables, and change the database passwords in config.py (then re-run python setup_db.py).

------------------------------------------------------------------------------------------------------------------------------------------------------------------

👤 Author

Om Gadhari
