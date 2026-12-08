# 🏋️ BulkUp: GymReaper


---

## 📌 Description

**BulkUp: GymReaper** is a comprehensive **fitness and gym management web application** built using:

- HTML
- CSS
- JavaScript
- Flask
- SQL

The aim is to provide an all-in-one platform for both **gym users** and **administrators** to interact with data related to:

- 💪 Workout routines  
- 🥗 Dietary tracking  
- 📈 Fitness progress  
- 💳 Fee management  

It replaces the traditional pen-and-paper method with a digital, efficient, and user-friendly solution.

---

## 🚀 Features

### 1. 🏠 Homepage
Landing page where users can view gym information, motivation, and facilities.

### 2. 🔐 Login & Register
Users can create accounts and access a personalized dashboard after logging in.

### 3. 📊 Dashboard
Shows:
- Number of workouts completed
- Total calories consumed
- Quick access links to other features

### 4. 🏋️ Workouts Page
Includes:
- Explanations of training splits (PPL, Bro Split)
- Quiz to recommend a workout split based on fitness goals

### 5. 📘 Workout Tracker
Users can log daily workouts, including:
- Exercise names
- Sets, reps, and weights used

### 6. 📆 Workout History
Chronological list of previous workouts for consistency and progress tracking.

### 7. 📈 Progress Graphs
Visual graphs showing trends like:
- Weekly workout frequency
- Total volume lifted
- Other performance stats

### 8. 🍽️ Diet Tracker
Track meals and view nutritional information:
- Calories, protein, carbs, fats
- Food logs and summaries

### 9. 👤 Personal Info Page
Users input:
- Age, weight, height, and goals
- System uses this to personalize recommendations and estimate maintenance calories

### 10. 🙍‍♂️ Profile Page
Centralized area showing:
- Personal stats
- Fitness goals
- Monthly fee payment status

---

## 🛠️ Admin Features (Restricted to Admin Users)

### ✅ Admin Page
Admins can update monthly fee payment status for users digitally.

### 💰 Fees Paid Tab
View a list of all users who have paid their fees — no manual registers required.

---

## 📂 How to Run This Project Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/mohammadfawazgoat/BulkUp-GymReaper.git

2. **Navigate to the project directory**
   ```bash
   cd BulkUp-GymReaper

3. **Install dependencies**
   ```bash
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt

4. **Run the App**
   ```bash
   set FLASK_APP=app.py
   flask run