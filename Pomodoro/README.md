# ⏱️ Pomodoro Timer (Python + Tkinter)

A simple yet fully functional **Pomodoro Timer** built using **Python's Tkinter GUI library**.  
It helps you stay productive by following the popular **Pomodoro technique** — 25-minute focused work sessions followed by short breaks.

---

## 🧠 About the Project

This project was created for practicing GUI programming in Python.  
It provides a visual timer with labels, buttons, and automatic session switching between:

- **Work session** – 25 minutes by default  
- **Short break** – 5 minutes  
- **Long break** – 20 minutes (after every 4 work sessions)

The interface uses a **tomato image** as the central visual element (the classic Pomodoro symbol 🍅).

---

## 🖥️ Features

✅ Simple, intuitive UI  
✅ Visual countdown timer  
✅ Automatic transitions between work and break sessions  
✅ Session progress tracker (✓ symbols)  
✅ Reset functionality  
✅ Customizable colors, fonts, and durations  

---

## 🧩 How It Works

1. **Click “Start”** to begin a work session (default: 25 minutes).  
2. When the session ends, the app automatically starts a **short or long break**.  
3. After each work session, a checkmark (✓) appears as a progress indicator.  
4. **Click “Reset”** at any time to stop and reset the timer.

---

## ⚙️ Installation

### 1. Clone this repository
```bash
git clone https://github.com/yourusername/pomodoro-timer.git
cd pomodoro-timer
2. Make sure you have Python 3 installed


python --version
3. Run the app


python main.py
🖼️ Required Files
Place the following image in the same directory as main.py:

tomato.png – (used as the background image of the timer)

If you don’t have one, you can download a free tomato image from Flaticon or any royalty-free source.

🎨 Customization
You can easily change timer durations at the top of the script:

python

WORK_MIN = 25
SHORT_BREAK_MIN = 5
LONG_BREAK_MIN = 20
For quick testing, you can shorten them (e.g. 0.1, 0.05).

💡 Future Improvements
Add sound notifications at the end of each session

Disable the "Start" button while the timer is running

Save completed sessions to a local file

Add dark mode

🧑‍💻 Technologies Used
Python 3

Tkinter (built-in GUI library)

Math module

📸 Preview
Example layout:
+------------------------------------+
|            Pomodoro Timer          |
|                                    |
|                🍅                  |
|              24:59                 |
|                                    |
|   [ Start ]           [ Reset ]    |
|                                    |
|             ✓✓✓✓                   |
+------------------------------------+
📝 License
This project is released under the MIT License.
Feel free to modify and use it in your own projects.

Author: Kamil Starmach
🕓 Built as a learning project to improve Python GUI skills.