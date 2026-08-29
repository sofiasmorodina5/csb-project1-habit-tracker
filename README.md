<h1>Habit-Tracker</h1>

Important!!! I built this application for a databases and web programming course. I cloned it here and adapted it for this course.

<h2>App features:</h2>

- Users can create an account and log in to the application.
- Users can add new habits and edit or delete the habits they've added.
- Users can see all habits added to the application on the home page.
- Users can search for habits by title or category.
- The user page shows statistics (number of completions, best streak) and the habits the user has added.
- Users can choose a category for a habit (sports, wellbeing, health, learning, work, hobby) and a difficulty level (easy, neutral, hard).
- Users can log completions from a calendar by clicking a day.
- The streak counts how many days in a row a user has completed a given habit.
- The streak breaks if the user misses even a single day.
- Users can log a completion after the fact from the calendar if they forgot to log it earlier.
- Users can join habits created by other users by clicking the "Join" button.
- Only the habit's owner and participants can add comments and motivation notes.
- The habit's creator doesn't count toward the participant total.
- Users can leave motivational remarks and comments on other people's habits.
- Comments and notes are at most 30 characters long, and the application physically prevents typing more.
- The application prevents submitting empty comments and notes.
- Users can delete their own comments and notes.
- Users can leave a habit they're participating in with the "Leave" button.



<h2>Installing the app</h2>

These instructions work on macOS and Linux. First check that Python and SQLite are available:

<h3>Open a terminal and run:</h3>

```bash
python3 --version

sqlite3 --version
```

<h3>Clone the repository and move into its directory:</h3>

```bash
git clone https://github.com/sofiasmorodina5/csb-project1-habit-tracker.git

cd csb-project1-habit-tracker
```

<h3>Create a virtual environment and install Flask:</h3>

```bash
python3 -m venv venv

source venv/bin/activate

python3 -m pip install -r requirements.txt

sqlite3 database.db < schema.sql
```

<h3>Start the app:</h3>

```bash
flask run
```


<h3>The app can be accessed at:</h3>

```bash
http://127.0.0.1:5000
```


<h3>Installing the app (Windows)</h3>

First check that Python is available. Open PowerShell:</h3>

```bash
python --version
sqlite3 --version
```


<h3>Clone the repository and move into its directory:</h3>

```bash
git clone https://github.com/sofiasmorodina5/csb-project1-habit-tracker.git
cd csb-project1-habit-tracker
```


<h3>Create a virtual environment and install the dependencies:</h3>

```bash
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
sqlite3 database.db < schema.sql
```


<h3>Start the app:</h3>

```bash
flask run
```


The app can be accessed at:
http://127.0.0.1:5000
