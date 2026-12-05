# Autonomous Smart Attendance System using Facial Recognition

Python Programming and Applications — Course Project, Group 05
III Semester R&AI, School of ECE, REVA University

## Team
| Name | SRN | GitHub |
|------|-----|--------|
| Neev Dave | R25EV029 | @Neev-d |
| Venkat Krishna G | R25EV058 | @venkatkrishnag3 |
| Tapasay Gupta | R25EV0032 | @zanzech |

## What this project does
To achieve contactless, low-cost, and tamper-resistant attendance logging, this system decouples video capture from heavy biometric computation:
• Edge Hardware Terminal: An ESP32-CAM module acts as a compact wireless camera and student-feedback unit mounted at eye level. Instead of running low-accuracy onboard face matching constrained by microcontroller RAM, it streams live video over HTTP and receives lightweight status commands back from the server.
• Server-Side Biometric Engine & Web Portal: A Python backend running on a classroom PC or local server processes the incoming stream using OpenCV's pre-trained YuNet and SFace models, stores verified check-ins in SQLite, and hosts a browser-accessible dashboard for faculty members.

## How to run it
```
python main.py
```
## Milestones
- [x] M0 - team charter and repository set up
- [ ] M1 - working console script (Unit 1)
- [ ] M2 - refactored into modules and classes (Unit 2)
- [ ] M3 - inheritance, custom exceptions, save/load (Unit 3)
- [ ] M4 - data analysis and dashboard (Unit 4)
