# Face recognition attendance system

A Python desktop application that enrols students, trains an OpenCV face recogniser and records attendance by subject in CSV files. The interface uses Tkinter. The project requires a local webcam and a graphical desktop.

## Run on Windows

Use a local working copy with Python 3 and Tkinter installed. From the project root in PowerShell, run the following commands.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install numpy opencv-contrib-python openpyxl pandas pillow pyttsx3
New-Item -ItemType Directory -Force TrainingImage, TrainingImageLabel, StudentDetails, Attendance
.\.venv\Scripts\python.exe -c "import cv2, tkinter; print(hasattr(cv2, 'face'))"
```

The last command should print **True**. The recogniser uses the contrib build of OpenCV. In [attendance.py](attendance.py), set the training folder to the project-relative path `TrainingImage` before running. The current leading slash points outside the project. Check the paths in [automaticAttedance.py](automaticAttedance.py) as well, especially when moving between operating systems.

```powershell
.\.venv\Scripts\python.exe attendance.py
```

## Walk through the application

1. Register a test ID and name. Use **Take Image** with a consenting participant.
2. Choose **Train Image** to create the local recogniser file in the training label directory.
3. Select **Automatic Attendance** and enter a subject. Review recognised entries against the expected participants.
4. Open **View Attendance** and check the subject CSV. Correct any mismatches manually.

## Project map

| Step | Implementation |
| --- | --- |
| Desktop controls | [attendance.py](attendance.py) |
| Image collection | [takeImage.py](takeImage.py) |
| LBPH recogniser training | [trainImage.py](trainImage.py) |
| Recognition and export | [automaticAttedance.py](automaticAttedance.py) |
| Review | [show_attendance.py](show_attendance.py) |

Keep participant images, trained face data and attendance exports out of public commits. Use consented test data for demonstrations. Lighting, camera position and training images can affect recognition.

## Existing interface screenshots

The original README links to example screens from [Patelrahul4884’s attendance project](https://github.com/Patelrahul4884/Attendance-Management-system-using-face-recognition).

### Simple UI
<img src='https://github.com/Patelrahul4884/Attendance-Management-system-using-face-recognition/blob/master/Project%20Snap/1.PNG'>

### While taking Image
![Screenshot (103)](https://user-images.githubusercontent.com/26384517/86820502-c7f44500-c0a6-11ea-9530-6317ec2059d9.png)

## While taking Attendance
![Screenshot (91)](https://user-images.githubusercontent.com/26384517/86821090-9465ea80-c0a7-11ea-9680-777923663d0c.png)

## Attendance in tabular format 
<img src='https://github.com/Patelrahul4884/Attendance-Management-system-using-face-recognition/blob/master/Project%20Snap/7.PNG'>
