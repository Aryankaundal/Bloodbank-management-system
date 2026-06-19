#  Blood Bank Management System

A web-based Blood Bank Management System built with **Django** and **PostgreSQL** to streamline donor registration and management. The application provides secure authentication, donor record management, and search capabilities to help organize blood donor information efficiently.

##  Features

-  User Authentication (Login/Logout)
-  Role-based access control for authorized users
-  Add new blood donors
-  Edit donor information
-  Delete donor records
-  Search and filter donors by blood group and area
-  Paginated donor listings for better usability
-  PostgreSQL database integration
-  Responsive interface built with Bootstrap

##  Tech Stack

- **Backend:** Django, Python
- **Database:** PostgreSQL
- **Frontend:** HTML, CSS, Bootstrap
- **ORM:** Django ORM

##  Project Structure

```
blood-bank-management-system/
│── bloodbank/
│── donor/
│── templates/
│── static/
│── manage.py
│── requirements.txt
```

##  Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/blood-bank-management-system.git
cd blood-bank-management-system
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the database

Update the PostgreSQL credentials in your environment variables or configuration.

### 6. Apply migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

Visit:

```
http://127.0.0.1:8000/
```

## Screenshots

### Home Page
![Home Page](Screenshots/Home.png)

### Registeration page
![Registeration Page](Screenshots/Register.png)

### Donor Form
![Donor Form](Screenshots/Form.png)

### Database
![Database](Screenshots/db.png)
## Future Enhancements

- Email notifications for blood requests
- REST API using Django REST Framework
- Blood inventory management
- Donation history tracking
- Analytics dashboard
- Location-based donor matching

## Contributing

Contributions and suggestions are welcome. Feel free to fork the repository and submit a pull request.

## License

This project is intended for educational and portfolio purposes.