question and answer of clients and designer including objective, functions and constraients 
<img width="1127" height="331" alt="10" src="https://github.com/user-attachments/assets/e265bbed-7263-4c5e-b32c-692396f7ce32" />
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Perpetual Calendar - Team 06</title>
    <style>
        :root {
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --text-dark: #1e293b;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --accent-yellow: #fef08a;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-dark);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        header {
            background-color: #facc15;
            color: #1e293b;
            padding: 2rem 1rem;
            text-align: center;
            border-bottom: 2px solid #eab308;
        }

        header h1 {
            margin: 0;
            font-size: 2.25rem;
            letter-spacing: 0.05em;
        }

        header p {
            margin-top: 0.5rem;
            font-weight: 500;
            color: #475569;
        }

        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2.5rem;
        }

        .card {
            background: var(--card-bg);
            border-radius: 8px;
            padding: 1.5rem;
            border: 1px solid var(--border);
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }

        .card h2 {
            margin-top: 0;
            color: var(--primary);
            font-size: 1.25rem;
            border-bottom: 2px solid #eff6ff;
            padding-bottom: 0.5rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: var(--card-bg);
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid var(--border);
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            margin-bottom: 2.5rem;
        }

        th, td {
            padding: 0.75rem 1rem;
            text-align: left;
            border-bottom: 1px solid var(--border);
            font-size: 0.95rem;
        }

        th {
            background-color: #dbeafe;
            color: #1e40af;
            font-weight: 600;
        }

        tr:hover {
            background-color: #f1f5f9;
        }

        .search-box {
            width: 100%;
            padding: 0.75rem 1rem;
            font-size: 1rem;
            border: 1px solid var(--border);
            border-radius: 6px;
            margin-bottom: 1.5rem;
            box-sizing: border-box;
        }

        .faq-item {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 6px;
            margin-bottom: 0.75rem;
            padding: 1rem;
        }

        .faq-question {
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 0.25rem;
        }

        .faq-answer {
            color: var(--text-muted);
            margin: 0;
        }

        footer {
            text-align: center;
            padding: 2rem;
            color: var(--text-muted);
            font-size: 0.875rem;
            border-top: 1px solid var(--border);
        }
    </style>
</head>
<body>

    <header>
        <h1>TEAM NUMBER-06</h1>
        <p>Digital Perpetual Calendar Project Specification</p>
    </header>

    <div class="container">
        <!-- Highlights Cards -->
        <div class="grid">
            <div class="card">
                <h2>Key Features</h2>
                <ul>
                    <li>Accurate date, time, and day tracking</li>
                    <li>Automatic leap year calculations</li>
                    <li>Date search & prediction algorithm</li>
                    <li>LCD backlit screen for night viewing</li>
                    <li>Radio signal time synchronization</li>
                    <li>Integrated temperature monitoring</li>
                </ul>
            </div>

            <div class="card">
                <h2>Technical Specifications</h2>
                <ul>
                    <li><strong>Display:</strong> Backlit LCD Screen</li>
                    <li><strong>Power:</strong> Battery Operated (No constant AC required)</li>
                    <li><strong>Protection:</strong> Basic water, dust, & fire resistance</li>
                    <li><strong>Range:</strong> Full operation through year 2099</li>
                    <li><strong>Auto Shutdown:</strong> Safety trigger on power loss</li>
                </ul>
            </div>
        </div>

        <!-- System Requirements & Specs Table -->
        <h2>System Functional Matrix</h2>
        <table>
            <thead>
                <tr>
                    <th>Objective</th>
                    <th>Function</th>
                    <th>Constraint</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>To print date</td><td>Accurate date</td><td>Readable font</td></tr>
                <tr><td>Reusable</td><td>Leap year consideration</td><td>Leap year calculations</td></tr>
                <tr><td>Date and time alert</td><td>Falls on that date</td><td>Algorithm calculations</td></tr>
                <tr><td>Check history</td><td>Checking previous records</td><td>Algorithm calculations</td></tr>
                <tr><td>User reminder</td><td>Visual alarm</td><td>Alarm audio limit</td></tr>
                <tr><td>Network connectivity</td><td>Display connection status</td><td>Active internet connections</td></tr>
                <tr><td>Data reveal</td><td>Data lookup search</td><td>Valid date format</td></tr>
                <tr><td>Future predictions</td><td>Future calculations</td><td>Maximum supported range</td></tr>
                <tr><td>Low light visibility</td><td>Screen backlighting</td><td>LCD screen limits</td></tr>
                <tr><td>System automation</td><td>Auto time synchronization</td><td>Sync signal availability</td></tr>
                <tr><td>Error handling</td><td>Input validation alert</td><td>Predefined validation rules</td></tr>
                <tr><td>User interface</td><td>Physical data display</td><td>Hardware screen dimensions</td></tr>
                <tr><td>Extended lifespan</td><td>Post-2099 date tracking</td><td>Memory limits</td></tr>
                <tr><td>Device build quality</td><td>Environmental protection</td><td>Basic water resistance limits</td></tr>
                <tr><td>Versatile readability</td><td>Contrast scaling</td><td>Ambient light thresholds</td></tr>
                <tr><td>Climate monitoring</td><td>Temp tracking</td><td>Sensor tolerance limits</td></tr>
                <tr><td>Power safety</td><td>Automatic shutdown sequence</td><td>No internal battery backup</td></tr>
                <tr><td>Outdoor usability</td><td>Anti-glare rendering</td><td>Sun glare saturation</td></tr>
                <tr><td>Nighttime comfort</td><td>Night time comfort</td><td>Manual adjustment</td></tr>
                <tr><td>Precise timekeeping</td><td>Radio controlled sync</td><td>Atomic clock signal coverage</td></tr>
            </tbody>
        </table>

        <!-- Interactive FAQ Section -->
        <h2>Frequently Asked Questions</h2>
        <input type="text" id="searchInput" class="search-box" placeholder="Search questions or features..." onkeyup="filterFAQ()">
        
        <div id="faqContainer">
            <div class="faq-item"><p class="faq-question">1. What is perpetual calendar?</p><p class="faq-answer">A calendar system or mechanism which prints date, time, and day.</p></div>
            <div class="faq-item"><p class="faq-question">2. Does it consider leap year?</p><p class="faq-answer">Yes, it does.</p></div>
            <div class="faq-item"><p class="faq-question">3. How does it know which day a particular date falls on?</p><p class="faq-answer">It uses a day calculation algorithm to determine the day of the week.</p></div>
            <div class="faq-item"><p class="faq-question">4. Can I check previous years?</p><p class="faq-answer">Yes, if that year is within the supported range.</p></div>
            <div class="faq-item"><p class="faq-question">5. Does it show alarms?</p><p class="faq-answer">Yes, it does.</p></div>
            <div class="faq-item"><p class="faq-question">6. Does it show internet access?</p><p class="faq-answer">Yes.</p></div>
            <div class="faq-item"><p class="faq-question">7. Can I search for a particular date?</p><p class="faq-answer">Yes, if a date is accurate.</p></div>
            <div class="faq-item"><p class="faq-question">8. Can I check future years?</p><p class="faq-answer">Yes, it does.</p></div>
            <div class="faq-item"><p class="faq-question">9. Can it be read in the dark?</p><p class="faq-answer">Yes, it uses an LCD screen with backlighting.</p></div>
            <div class="faq-item"><p class="faq-question">10. Does it automatically sync?</p><p class="faq-answer">Yes, it does.</p></div>
            <div class="faq-item"><p class="faq-question">11. What happens if I enter a wrong date?</p><p class="faq-answer">The system shows an error.</p></div>
            <div class="faq-item"><p class="faq-question">12. Is it a software app or does it have a digital screen?</p><p class="faq-answer">It has a digital screen.</p></div>
            <div class="faq-item"><p class="faq-question">13. Will it work past the year 2099?</p><p class="faq-answer">Yes.</p></div>
            <div class="faq-item"><p class="faq-question">14. Is any maintenance required?</p><p class="faq-answer">Protecting the calendar from dust, fire, and water (it can handle small drips of water).</p></div>
            <div class="faq-item"><p class="faq-question">15. Is the display easy to read in different lighting conditions?</p><p class="faq-answer">Yes, it is easy to read at different lighting conditions.</p></div>
            <div class="faq-item"><p class="faq-question">16. Can it display temperature?</p><p class="faq-answer">Yes, but it is approximate.</p></div>
            <div class="faq-item"><p class="faq-question">17. What happens if power goes out?</p><p class="faq-answer">The calendar will be shut down by itself.</p></div>
            <div class="faq-item"><p class="faq-question">18. Is display visible in bright sunlight?</p><p class="faq-answer">No, it will be harder to have a perfect view.</p></div>
            <div class="faq-item"><p class="faq-question">19. Does it automatically night dim?</p><p class="faq-answer">No, it does not have an automatic night dimmer.</p></div>
            <div class="faq-item"><p class="faq-question">20. Does it sync via radio signals?</p><p class="faq-answer">Yes, it does.</p></div>
            <div class="faq-item"><p class="faq-question">21. Does it have to be connected to a power supply to run?</p><p class="faq-answer">No, it runs on battery.</p></div>
            <div class="faq-item"><p class="faq-question">22. Does it support multiple languages?</p><p class="faq-answer">No.</p></div>
        </div>
    </div>

    <footer>
        <p>Team Number-06 &copy; GitHub Pages Documentation</p>
    </footer>

    <script>
        function filterFAQ() {
            const input = document.getElementById('searchInput').value.toLowerCase();
            const items = document.getElementsByClassName('faq-item');

            for (let i = 0; i < items.length; i++) {
                const question = items[i].getElementsByClassName('faq-question')[0].innerText.toLowerCase();
                const answer = items[i].getElementsByClassName('faq-answer')[0].innerText.toLowerCase();

                if (question.includes(input) || answer.includes(input)) {
                    items[i].style.display = "";
                } else {
                    items[i].style.display = "none";
                }
            }
        }
    </script>
</body>
</html>