Refocus – User Manual & Setup Guide

1. Introduction
Refocus is a lightweight Python-based productivity assistant designed to help you stay focused by:
•	Detecting when someone switch to social media apps
•	Sending reminders to stay focused
•	Tracking how long they spend in each window
•	Freezing the screen after 1 minute of social media usage
•	When active, the system runs silently in the background and continuously logs your productivity patterns throughout the day.

2. System Requirements
To run Refocus, we need:
1.	Operating System
•	Windows 10 or Windows 11
(Uses Windows-specific features: Active Window detection)
2.	Python Version
•	Python 3.9 – 3.12 (recommended: Python 3.10+)
3.	Required Python Libraries
Library	Purpose
pygetwindow	Detect active window
plyer	Notifications
tkinter	Freeze-screen UI
pandas	Log data to CSV
re	Pattern matching
threading	Running popups without stopping tracking
You will install these in Section 5.

4. Folder Structure
Create a folder on the PC:
Refocus/
   |-- Refocus_tracker.py
   |-- Refocus_log.csv (auto-generated)
Place your full code inside Refocus.py.
4. Required Software
 	i) Python
•	Download from: https://www.python.org/downloads/
•	During installation: Check “Add Python to PATH” 
5. Visual Studio Code (recommended)
or you can use:
•	PyCharm
•	Sublime Text
•	Notepad++
•	Windows CMD/PowerShell
But VS Code is ideal.
Download from:
https://code.visualstudio.com/
________________________________________
5. Installing Required Libraries
Open CMD or PowerShell and run:
pip install pygetwindow plyer pandas
Tkinter is included with Python by default.
If you get a security block for plyer notifications, run:
pip install win10toast
Optional but helpful.

6. How to Run Refocus
Step 1: Open VS Code
•	Go to your folder: Refocus/
•	Open Refocus.py
Step 2: Open the Terminal
In VS Code → Press:
CTRL + `
Or go to:
Menu → Terminal → New Terminal
Step 3: Run the App
Type:
python Refocus.py
If you are inside a different folder, use:
python D:\AI Project\focusflow_tracker_1.py
(Replace with your actual file path)

7. Using Refocus – How It Works
1. Start the App
When you run it, your terminal shows:
Refocus is now running... Press Ctrl+C to stop.
The program now runs silently in the background.
2. When You Switch to Social Media
If you go to Instagram, Facebook, YouTube, etc., you get:
 “You're moving to Instagram. Stay focused?”
The timer starts.
3. After 1 Minute on Social Media
A full-screen freeze appears:
•	Continue using social media
•	Return to previous window
•	Exit Refocus Prevents mindless scrolling..
5. When You Close the App
Press CTRL + C in the terminal.
The system automatically:
•	Saves all session data to:
Refocus _log.csv
•	Stops tracking safely
8. CSV Log Explanation
A file is generated:
Refocus _log.csv
Columns include:
Column	Meaning
window	Name of app/tab used
duration_sec	Time spent in seconds
timestamp	Date & time of entry
You can open it in:
•	Excel
•	Google Sheets
•	Pandas

9. Troubleshooting
Notifications not showing?
Run:
pip install win10toast
Or enable Notifications:
Settings → System → Notifications → Turn On

Tkinter window not appearing?
Some laptops block fullscreen overlays.
Fix by running:
pythonw Refocus _tracker.py
Window titles not detected properly?
Install pygetwindow compatibility:
pip install pygetwindow==0.0.9

10. Optional Enhancements
I can add instantly:
•	Daily summary report
•	Productivity score
•	Graphs of focus vs distraction
•	Auto-start on system startup
•	Auto-close social media tabs
•	Password-protected screen freeze
Just tell me what you want!
________________________________________
Want this as a PDF, PPT, or Word Report?
I can generate a:
•	Professional PDF
•	PowerPoint slides
•	IEEE-formatted report
•	Software documentation format (SRS / User Manual)
Just say “Make this into a PDF” or “Make a PPT slide deck.”

