# Ex09 Event Registration Web Application
# Date:6/12/26
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
<box border radius="lg" padding={3} gap={2}>
  <row align="center" gap={2}>
    <icon name="folder-open" color="#D6A54A" size="lg"/>
    **SAVEVENT**
  </row>
  <box padding={{left:4}} gap={2}>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A54A"/> **templates**
    </row>
    <box padding={{left:4}}>
      <row align="center" gap={2}>
        <icon name="file-code" color="#E58B8B"/> index.html
      </row>
      <row align="center" gap={2}>
        <icon name="file-code" color="#E58B8B"/> register.html
      </row>
    </box>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A54A"/> **static**
    </row>
    <box padding={{left:4}}>
      <row align="center" gap={2}>
        <icon name="folder" color="#D6A54A"/> css
      </row>
      <box padding={{left:4}}>
        <row align="center" gap={2}>
          <icon name="file-code" color="#4B9CE2"/> style.css
        </row>
      </box>
      <row align="center" gap={2}>
        <icon name="folder" color="#D6A54A"/> js
      </row>
      <box padding={{left:4}}>
        <row align="center" gap={2}>
          <icon name="file-code" color="#E5C34C"/> script.js
        </row>
      </box>
    </box>
    <row align="center" gap={2}>
      <icon name="file-code" color="#4B9CE2"/> app.py
    </row>
    <row align="center" gap={2}>
      <icon name="file-text" color="secondary"/> requirements.txt
    </row>
  </box>
</box>

<CodeBlock language="python" editable>
from flask import Flask, render_template, request, redirect, url_for, flash
import sqlite3

app = Flask(name)
app.secret_key = "savevent_secret_key"

def get_db():
conn = sqlite3.connect("events.db")
conn.row_factory = sqlite3.Row
return conn

def create_database():
conn = get_db()

conn.execute("""
CREATE TABLE IF NOT EXISTS registrations (
id INTEGER PRIMARY KEY AUTOINCREMENT,
name TEXT NOT NULL,
email TEXT NOT NULL,
department TEXT NOT NULL,
event TEXT NOT NULL
)
""")

conn.commit()
conn.close()

@app.route("/")
def home():
return render_template("index.html")

@app.route("/register", methods=["GET", "POST"])
def register():
if request.method == "POST":
name = request.form["name"]
email = request.form["email"]
department = request.form["department"]
event = request.form["event"]

conn = get_db()
conn.execute("""
INSERT INTO registrations
(name, email, department, event)
VALUES (?, ?, ?, ?)
""", (name, email, department, event))

conn.commit()
conn.close()

flash("Registration successful!")
return redirect(url_for("home"))

return render_template("register.html")

if name == "main":
create_database()
app.run(debug=True)
</CodeBlock>
```
# OUTPUT:
<img width="1353" height="910" alt="Screenshot 2026-12-11 094403" src="https://github.com/user-attachments/assets/a48e0aed-f828-4ac0-8ba0-fb851f6aae14" />
<img width="1817" height="810" alt="Screenshot 2026-12-11 094353" src="https://github.com/user-attachments/assets/9057fb22-ba9c-463d-a780-f91c2b8d0173" />
<img width="1788" height="877" alt="Screenshot 2026-12-11 094335" src="https://github.com/user-attachments/assets/4641c43c-769e-44e3-9cbc-30f5efa05940" />
<img width="1526" height="876" alt="Screenshot 2026-12-11 094227" src="https://github.com/user-attachments/assets/fbfba4f9-f983-4ef4-a3b2-51ece67897e6" />


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
