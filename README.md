
from flask import Flask, render_template, request, redirect, session
import sqlite3

app = Flask(__name__)
app.secret_key = "school_secret_key"

def get_db():
    return sqlite3.connect("school.db")

# Create database
db = get_db()
db.execute("""
CREATE TABLE IF NOT EXISTS students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    class_name TEXT,
    phone TEXT
)
""")
db.commit()
db.close()

@app.route("/")
def home():
    return redirect("/login")

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        if (request.form["username"] == "admin" and
                request.form["password"] == "admin123"):
            session["admin"] = True
            return redirect("/dashboard")
        return "Invalid username or password"

    return render_template("login.html")

@app.route("/dashboard")
def dashboard():
    if not session.get("admin"):
        return redirect("/login")

    db = get_db()
    count = db.execute(
        "SELECT COUNT(*) FROM students"
    ).fetchone()[0]
    db.close()

    return render_template("dashboard.html", count=count)

@app.route("/students", methods=["GET", "POST"])
def students():
    if not session.get("admin"):
        return redirect("/login")

    db = get_db()

    if request.method == "POST":
        name = request.form["name"]
        class_name = request.form["class_name"]
        phone = request.form["phone"]

        db.execute(
            "INSERT INTO students (name, class_name, phone) VALUES (?, ?, ?)",
            (name, class_name, phone)
        )
        db.commit()

    data = db.execute("SELECT * FROM students").fetchall()
    db.close()

    return render_template("students.html", students=data)

@app.route("/logout")
def logout():
    session.clear()
    return redirect("/login")

if __name__ == "__main__":
    app.run(debug=True)
    
