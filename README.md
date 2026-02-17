# AI Desktop Voice Assistant

A feature-rich voice-controlled Desktop Assistant built using Python.  
The assistant can perform automation tasks, fetch real-time data, and interact with system resources using voice commands.


# Project Overview

This project demonstrates the integration of:

- Speech Recognition
- Text-to-Speech Processing
- Web Automation
- API Integration
- Computer Vision
- Desktop Control Automation

The assistant responds to voice commands and executes tasks such as web browsing, weather updates, Wikipedia search, music playback, and webcam capture.


# Key Features

-  Voice Command Recognition
-  Text-to-Speech Response
-  Open Websites (Google, YouTube, Instagram, WhatsApp)
-  Wikipedia Search with Summary
-  Real-time Weather Updates (OpenWeather API)
-  Play Music on YouTube
-  Webcam Access & Image Capture (OpenCV)
-  Open Latest News
-  Current Time Announcement
-  Desktop Automation Controls


# Tech Stack

    Category    -       Technologies Used 

Language                Python 3.11 
Speech Recognition      SpeechRecognition, PyAudio 
Text-to-Speech          pyttsx3 
Computer Vision         OpenCV
Web Automation          webbrowser, pywhatkit 
APIs                    OpenWeatherMap API 
HTTP Requests           requests
GUI Automation          pyautogui


# Project Structure

Desktop-Voice-Assistant/
│
├── desktop_assistant.py
├── requirements.txt
├── README.md
├── .gitignore
└── captured_images/


# Installation Guide

## Clone Repository

git clone https://github.com/sagar06official/Desktop-Voice-Assistant.git
cd Desktop-Voice-Assistant


## Create Virtual Environment (Recommended)

python -m venv assistant_env
assistant_env\Scripts\activate


## Install Dependencies


pip install -r requirements.txt

## Run Application

python desktop_assistant.py


##  API Configuration

To enable weather functionality:

1. Create a free account at:
   https://openweathermap.org/

2. Generate API key.

3. Replace this line in code:


api_key = "YOUR_API_KEY"



##  Compatibility

This project works best with:

Python 3.11

⚠ Python 3.13 may cause PyAudio installation issues.



## 🚀 Future Improvements

- Wake-word detection (e.g., "Jarvis")
- GUI version with Tkinter or PyQt
- Face Recognition Integration
- ChatGPT API Integration
- System Control Commands (Shutdown, Restart)
- Cross-platform Support


## Learning Outcomes

This project demonstrates practical implementation of:

- Audio Processing
- REST API Integration
- Real-time Data Handling
- Computer Vision
- Automation Scripting
- Modular Python Design


## Author

**Sagar Sahu**

Aspiring Software & AI Developer  
Passionate about AI, Automation, and Embedded Systems  


##  License

This project is open-source and available under the MIT License.
