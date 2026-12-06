# 🏋️ FitTrack – Gym Tracker

FitTrack is a web-based fitness and gym tracking application designed to help users manage their workouts, monitor fitness progress, maintain diet plans and track their daily water intake.

The project provides a simple and interactive interface to make fitness tracking easier and more organized.

## Features

### 1. Home Page
- Introduction to FitTrack.
- Get Started option.
- Navigation to About Us and Login/Sign Up pages.
- Overview of fitness tracking features.

### 2. User Registration & Login
- Sign-up interface for entering personal details.
- Collects basic fitness information such as age, gender, height and weight.
- Fitness level and goal selection.
- Login interface.
- Password visibility toggle.

### 3. Dashboard
- Overview of fitness activities.
- Daily workout information.
- Progress overview.
- Daily meal plan.
- Quick fitness statistics.
- Personal fitness goals.

### 4. Workout Tracking
- View available workouts.
- Create custom workout plans.
- Add exercises with sets, repetitions and weights.
- Delete exercises.
- View workout summaries.

### 5. Diet Planning
- View daily meal plans.
- Add custom meals.
- Track meal calories.
- Monitor daily water intake.
- Nutrition tips.

### 6. Progress Tracking
- Weight progress.
- Workout progress.
- Fitness measurements.
- Consistency tracking.

### 7. Profile Management
- View personal details.
- Edit profile information.
- Update fitness level and fitness goals.
- Track personal statistics.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Functionality and interactivity |
| LocalStorage | Storing fitness data in the browser |

## Project Structure

```text
Gym-Tracker/
│
├── Aboutus/
│   ├── About.html
│   ├── about.css
│   └── about.js
│
├── dashboard/
│   ├── assets/
│   │   └── fittrack-logo.jpeg
│   │
│   ├── dashboard.html
│   ├── workout.html
│   ├── diet.html
│   ├── progress.html
│   ├── profile.html
│   ├── style.css
│   └── script.js
│
├── homepage/
│   ├── Homepage.html
│   ├── homepage.css
│   └── homepage.js
│
├── signupregister/
│   ├── signup.html
│   ├── register.css
│   └── register.js
│
├── images/
│   ├── background image.png
│   └── image1.jpeg
│
└── README.md
```

### Folder Description

- **Aboutus:** Contains the About Us page and its associated CSS and JavaScript files.
- **dashboard:** Contains the main dashboard, workout, diet, progress and profile pages, along with their styling, scripts and assets.
- **homepage:** Contains the landing page of FitTrack with its styling and JavaScript functionality.
- **signupregister:** Contains the user registration and login interface.
- **images:** Stores image assets used throughout the website.
- **README.md:** Provides project information, features, technologies and setup instructions.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder in VS Code.

3. Open `homepage/Homepage.html` in your browser.

4. Alternatively, install the **Live Server** extension in VS Code, right-click `Homepage.html` and select **Open with Live Server**.

## Data Storage

FitTrack uses the browser's LocalStorage to save dashboard information, including:

- User profile details.
- Workout routines and exercises.
- Meal information.
- Daily water intake.

The information remains stored in the same browser unless its local storage is cleared.

**Note:** This is a frontend project. It does not currently use a backend server or database for user authentication or cloud-based data storage.

## Project Objective

The main objective of FitTrack is to provide a convenient platform where users can organize their fitness routines, monitor their daily activities and maintain a healthier lifestyle through workout and diet tracking.
