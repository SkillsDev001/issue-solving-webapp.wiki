Welcome to the issue-solving-webapp wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SkillForges Solutions</title>
    <link rel="stylesheet" href="styles.css">
    <script defer src="script.js"></script>
</head>
<body>
    <header>
        <h1>SkillForges</h1>
        <p>Solving digital problems at the lowest cost and offering online courses</p>
    </header>
    <main>
        <!-- Submit Issues Section -->
        <section id="form-section">
            <h2>Submit Your Problem</h2>
            <form id="issue-form">
                <label for="problem-type">Select Problem Type:</label>
                <select id="problem-type" name="problem-type" required>
                    <option value="cybersecurity">Cybersecurity Threats</option>
                    <option value="digital-divide">Digital Divide</option>
                    <option value="misinformation">Online Misinformation</option>
                    <option value="privacy">Privacy Concerns</option>
                    <option value="cyberbullying">Cyberbullying</option>
                </select>

                <label for="description">Problem Description:</label>
                <textarea id="description" name="description" rows="4" placeholder="Describe your problem in detail" required></textarea>

                <label for="email">Your Email:</label>
                <input type="email" id="email" name="email" placeholder="Enter your email" required>

                <button type="submit">Submit</button>
            </form>
        </section>

        <!-- Online Courses Section -->
        <section id="courses-section">
            <h2>Explore Online Courses</h2>
            <div id="course-list">
                <!-- Courses will be dynamically loaded -->
            </div>
        </section>

        <!-- Solution Section -->
        <section id="solution-section" hidden>
            <h2>Solution Provided</h2>
            <p id="solution-message">Thank you! We’ll get back to you shortly.</p>
        </section>
    </main>
    <footer>
        <p>&copy; 2024 SkillForges | Affordable Digital Solutions and Learning</p>
    </footer>
</body>
</html>

