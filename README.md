# Attendance Project

A project for managing attendance records using Flask.

## How to Create a Flask Server

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Step 1: Install Flask
```bash
pip install flask
```

### Step 2: Create a Basic Flask Application
Create a file named `app.py` with the following content:

```python
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to Attendance Management System!"

@app.route('/api/attendance', methods=['GET'])
def get_attendance():
    # Sample attendance data
    attendance_data = [
        {"id": 1, "name": "John Doe", "date": "2024-01-15", "status": "present"},
        {"id": 2, "name": "Jane Smith", "date": "2024-01-15", "status": "present"},
        {"id": 3, "name": "Bob Johnson", "date": "2024-01-15", "status": "absent"}
    ]
    return jsonify(attendance_data)

@app.route('/api/attendance', methods=['POST'])
def add_attendance():
    data = request.get_json()
    # Here you would typically save to a database
    return jsonify({"message": "Attendance recorded successfully", "data": data}), 201

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

### Step 3: Run the Flask Server
```bash
python app.py
```

Your Flask server will start running on `http://localhost:5000`

### Step 4: Test the API Endpoints
- **Home page:** Visit `http://localhost:5000/`
- **Get attendance:** `GET http://localhost:5000/api/attendance`
- **Add attendance:** `POST http://localhost:5000/api/attendance`

### Step 5: Project Structure (Recommended)
```
attendence-project/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── templates/            # HTML templates
│   └── index.html
├── static/              # CSS, JS, images
│   ├── css/
│   └── js/
├── models/              # Database models
├── routes/              # Route handlers
└── README.md
```

### Step 6: Install Additional Dependencies
```bash
pip install flask-sqlalchemy  # For database operations
pip install flask-cors        # For handling CORS
pip install python-dotenv     # For environment variables
```

### Step 7: Create requirements.txt
```bash
pip freeze > requirements.txt
```

## Features to Implement
- [ ] User authentication
- [ ] Database integration
- [ ] Attendance tracking
- [ ] Reports generation
- [ ] Web interface
- [ ] API documentation

## Contributing
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License
This project is open source and available under the [MIT License](LICENSE).