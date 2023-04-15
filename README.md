### Voice Mail
Project Description
This project is a simple WebMail System built using Python's Flask framework. It features multiple mail functionalities including composing, sending, receiving, starring, and deleting emails. It also includes pages like About, Help, Chatbot, and Login.

Features
- User authentication and login system
- Compose and send emails
- Inbox, Sent Mail, Starred, and Trash mail sections
- Chatbot page integration
- Help and About pages
- Clean UI using HTML templates

Requirements
- Python 3.6+
- Flask
- A modern web browser

## 📥 Installation
Clone this repository:

```bash
git clone https://github.com/yourusername/webmail-flask.git
cd webmail-flask
````

Install the required packages:

```bash
pip install flask
```

## 🚀 Usage

Run the Flask server:

```bash
python index.py
```

Open your browser and go to:

```
http://127.0.0.1:5000/
```

## 🗂️ Code Structure

```
webmail-flask/
│
├── index.py                  # Main Flask application
├── index.java                # (Optional) Unused file or integration
├── static/                   # Static files like CSS/JS
├── templates/                # HTML templates
│   ├── index.html
│   ├── login.html
│   ├── composemail.html
│   ├── mailinbox.html
│   ├── mailsent.html
│   ├── mailstarred.html
│   ├── mailtrash.html
│   ├── mailhome.html
│   ├── chatbot.html
│   ├── help.html
│   ├── about.html
│   └── newuser.html
└── .idea/                
```

## Customization

You can expand this project by:

* Adding a database (e.g., SQLite or MySQL)
* Integrating actual email sending (SMTP)
* Enhancing the UI with Bootstrap or TailwindCSS
* Adding session-based authentication

## Troubleshooting

* Make sure Flask is installed: `pip install flask`
* Ensure Python version is 3.6 or above
* Port `5000` should be free on your system

## Acknowledgments

* [Flask](https://flask.palletsprojects.com/) – Lightweight web framework for Python
* Python community for tutorials and guides


