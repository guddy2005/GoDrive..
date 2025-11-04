# GoDrive — Self-Drive Car Rental Platform 🚗✨

GoDrive is a full-stack Django web application that allows users to browse, rent, and manage self-drive cars. It is built as a professional portfolio project including full documentation and deployment.

---

## 🔹 Features (MVP)
- 🔐 User authentication (Register/Login/Logout)
- 🚘 Car listings with images & pricing
- 📅 Booking with date-overlap validation
- 👤 Owner dashboard to manage cars & bookings
- 🔍 Search & filter by location and price
- ⭐ Review system for renters (future phase)

---

## 🛠 Tech Stack
| Layer | Tech |
|------|------|
| Backend | Django 4.x, Django REST Framework |
| Database | PostgreSQL (Production), SQLite (Dev) |
| Frontend | Django Templates + Bootstrap/Tailwind |
| Deployment | Render / Railway / Heroku / DigitalOcean |
| Others | Pillow (images), Stripe (future payments) |

---

## 📁 Project Structure
GoDrive/
├── godrive/ # Project settings
├── users/ # Authentication & profiles
├── vehicles/ # Vehicle models & listing
├── bookings/ # Booking logic & validations
├── reviews/ # Ratings & feedback
├── templates/ # UI templates
├── static/ # Static files
└── docs/ # Documentation

---

## ⚙ Setup Instructions

### 1️⃣ Clone the project

git clone https://github.com/<guddy2005>/GoDrive...git
cd GoDrive

### 2️⃣ Create & activate virtual environment

python -m venv venv
venv\Scripts\activate   # Windows
# or
source venv/bin/activate  # Mac/Linux

### 3️⃣ Install dependencies
pip install -r requirements.txt

###4️⃣ Run migrations
python manage.py migrate

###5️⃣ Start server
python manage.py runserver


✅ Visit: http://127.0.0.1:8000



### ✅ Testing
python manage.py test


📘 Documentation

All development documentation is inside the docs/ folder:

All development documentation is available inside the `docs/` folder.

- `docs/authentication.md`
- `docs/vehicles.md`
- `docs/booking_workflow.md`
- `docs/frontend.md`
- `docs/deployment_guide.md`

---

## 🚀 Deployment
Guides for deployment using GitHub β Render/Railway coming soon.

---

## 📌 Status
🚧Active Development Phase 2: Authentication

---

##⭐ License
MIT License

---

If you like this project, give it a ⭐ on GitHub!
