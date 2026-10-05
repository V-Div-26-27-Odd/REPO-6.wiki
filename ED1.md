<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Automatic Perpetual Calendar</title>

<style>
    * {
        box-sizing: border-box;
        font-family: Arial, sans-serif;
    }

    body {
        margin: 0;
        min-height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: #e8eef5;
    }

    .calendar {
        width: 430px;
        background: white;
        padding: 25px;
        border-radius: 20px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    }

    h1 {
        text-align: center;
        color: #174a8b;
        margin-bottom: 20px;
    }

    .clock {
        text-align: center;
        font-size: 20px;
        margin-bottom: 15px;
        color: #444;
    }

    .controls {
        display: flex;
        gap: 10px;
        margin-bottom: 15px;
    }

    select, input, button {
        padding: 10px;
        border-radius: 8px;
        border: 1px solid #aaa;
    }

    select, input {
        flex: 1;
    }

    button {
        background: #174a8b;
        color: white;
        border: none;
        cursor: pointer;
    }

    button:hover {
        background: #0d3565;
    }

    .date-display {
        text-align: center;
        background: #dcecff;
        padding: 15px;
        border-radius: 12px;
        margin-bottom: 15px;
    }

    #day {
        font-size: 30px;
        font-weight: bold;
        color: #174a8b;
    }

    #fullDate {
        font-size: 18px;
        margin-top: 5px;
    }

    .calendar-grid {
        display: grid;
        grid-template-columns: repeat(7, 1fr);
        gap: 4px;
    }

    .calendar-grid div {
        text-align: center;
        padding: 8px 2px;
    }

    .weekday {
        font-weight: bold;
        background: #174a8b;
        color: white;
        border-radius: 5px;
    }

    .today {
        background: #ffd54f;
        border-radius: 50%;
        font-weight: bold;
    }

    .info {
        margin-top: 15px;
        padding: 12px;
        background: #f1f1f1;
        border-radius: 10px;
    }

    .status {
        margin-top: 10px;
        text-align: center;
        color: green;
        font-weight: bold;
    }

    .alarm {
        margin-top: 10px;
        display: flex;
        gap: 10px;
    }
</style>
</head>

<body>

<div class="calendar">

    <h1>Perpetual Calendar</h1>

    <div class="clock" id="clock"></div>

    <div class="controls">
        <input type="date" id="dateInput">
        <button onclick="showDate()">Check</button>
    </div>

    <div class="date-display">
        <div id="day">---</div>
        <div id="fullDate">Select a date</div>
    </div>

    <div class="controls">
        <button onclick="previousYear()">◀ Previous Year</button>
        <button onclick="today()">Today</button>
        <button onclick="nextYear()">Next Year ▶</button>
    </div>

    <div class="calendar-grid" id="calendarGrid"></div>

    <div class="info">
        <b>Leap Year:</b>
        <span id="leapYear">---</span>
        <br><br>

        <b>Internet:</b>
        <span id="internet">Checking...</span>
        <br><br>

        <b>Temperature:</b>
        <span id="temperature">Approximate</span>
    </div>

    <div class="alarm">
        <input type="time" id="alarmTime">
        <button onclick="setAlarm()">Set Alarm</button>
    </div>

    <div class="status" id="status"></div>

</div>

<script>

let selectedDate = new Date();

/* ---------------- CLOCK ---------------- */

function updateClock() {
    const now = new Date();

    document.getElementById("clock").innerHTML =
        now.toLocaleTimeString();
}

setInterval(updateClock, 1000);
updateClock();


/* ---------------- LEAP YEAR ---------------- */

function isLeapYear(year) {
    return (year % 4 === 0 && year % 100 !== 0)
        || (year % 400 === 0);
}


/* ---------------- DISPLAY DATE ---------------- */

function showDate() {

    const input = document.getElementById("dateInput").value;

    if (!input) {
        alert("Please select a valid date.");
        return;
    }

    selectedDate = new Date(input + "T00:00:00");

    displayDate();
    generateCalendar();
}


/* ---------------- DATE DISPLAY ---------------- */

function displayDate() {

    const dayName = selectedDate.toLocaleDateString(
        "en-US",
        { weekday: "long" }
    );

    const dateName = selectedDate.toLocaleDateString(
        "en-US",
        {
            day: "numeric",
            month: "long",
            year: "numeric"
        }
    );

    document.getElementById("day").innerHTML = dayName;
    document.getElementById("fullDate").innerHTML = dateName;

    document.getElementById("leapYear").innerHTML =
        isLeapYear(selectedDate.getFullYear())
        ? "Yes"
        : "No";
}


/* ---------------- CALENDAR ---------------- */

function generateCalendar() {

    const grid = document.getElementById("calendarGrid");

    grid.innerHTML = "";

    const year = selectedDate.getFullYear();
    const month = selectedDate.getMonth();

    const weekdays =
        ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];

    weekdays.forEach(day => {

        const div = document.createElement("div");

        div.className = "weekday";
        div.innerHTML = day;

        grid.appendChild(div);
    });

    const firstDay = new Date(year, month, 1).getDay();

    const daysInMonth =
        new Date(year, month + 1, 0).getDate();

    for (let i = 0; i < firstDay; i++) {

        const empty = document.createElement("div");

        grid.appendChild(empty);
    }

    for (let day = 1; day <= daysInMonth; day++) {

        const div = document.createElement("div");

        div.innerHTML = day;

        if (
            day === selectedDate.getDate() &&
            month === selectedDate.getMonth() &&
            year === selectedDate.getFullYear()
        ) {
            div.className = "today";
        }

        grid.appendChild(div);
    }
}


/* ---------------- PREVIOUS YEAR ---------------- */

function previousYear() {

    selectedDate.setFullYear(
        selectedDate.getFullYear() - 1
    );

    displayDate();
    generateCalendar();
}


/* ---------------- NEXT YEAR ---------------- */

function nextYear() {

    selectedDate.setFullYear(
        selectedDate.getFullYear() + 1
    );

    displayDate();
    generateCalendar();
}


/* ---------------- TODAY ---------------- */

function today() {

    selectedDate = new Date();

    document.getElementById("dateInput").value =
        selectedDate.toISOString().split("T")[0];

    displayDate();
    generateCalendar();
}


/* ---------------- ALARM ---------------- */

function setAlarm() {

    const alarmTime =
        document.getElementById("alarmTime").value;

    if (!alarmTime) {

        alert("Please select an alarm time.");
        return;
    }

    document.getElementById("status").innerHTML =
        "Alarm set for " + alarmTime;

    localStorage.setItem("alarm", alarmTime);
}


/* ---------------- INTERNET STATUS ---------------- */

function checkInternet() {

    if (navigator.onLine) {
        document.getElementById("internet").innerHTML =
            "Connected";
    } else {
        document.getElementById("internet").innerHTML =
            "Offline";
    }
}

window.addEventListener("online", checkInternet);
window.addEventListener("offline", checkInternet);

checkInternet();


/* ---------------- INITIALIZATION ---------------- */

today();

</script>

</body>
</html>