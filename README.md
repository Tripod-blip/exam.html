<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>exam site</title>
</head>
<body>
           <style>
        body { 
            font-family: Arial, sans-serif; background: #f0f4f8; margin: 0; padding: 0; color: #333; }
        header { 
            background: #4a90e2; color: white; padding: 20px; text-align: center; position: relative; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }

        
            header h1 { margin: 0; font-size: 2.5em; }
        #user-greeting { position: absolute; top: 20px; right: 20px; font-size: 1.1em; }
        #logout-btn { background: none; border: none; color: white; cursor: pointer; text-decoration: underline; font-size: 1em; }
        nav { background: #357bd8; padding: 12px; text-align: center; }
        nav button { background: none; border: none; color: white; font-size: 1.1em; padding: 10px 20px; margin: 0 10px; cursor: pointer; border-radius: 20px; }
        nav button.active, nav button:hover { background: #4a90e2; }
        #auth-section { max-width: 400px; margin: 60px auto; padding: 30px; background: white; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.15); text-align: center; }
        input { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 25px; box-sizing: border-box; }
        button { width: 100%; padding: 12px; background: #4a90e2; color: white; border: none; border-radius: 25px; cursor: pointer; font-size: 1.1em; }
        button:hover { background: #357bd8; }
        .toggle-link { margin-top: 15px; color: #4a90e2; cursor: pointer; }
        #search-bar { margin: 20px auto; width: 80%; max-width: 600px; }
        #search-input { width: 100%; padding: 12px; font-size: 1.1em; border: 1px solid #ddd; border-radius: 25px; }
        #subjects-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 20px; max-width: 1200px; margin: 0 auto; }
        .subject-card { background: white; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); padding: 30px; text-align: center; cursor: pointer; transition: all 0.3s; }
        .subject-card:hover { transform: translateY(-10px); box-shadow: 0 10px 20px rgba(0,0,0,0.2); }
        .subject-card h2 { margin: 0; color: #4a90e2; }
        #exam-section, #analytics-section, #subjects-view { display: none; max-width: 900px; margin: 20px auto; padding: 20px; background: white; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        #exam-title { text-align: center; color: #4a90e2; font-size: 1.8em; }
        #timer { text-align: center; font-size: 1.8em; font-weight: bold; color: #e74c3c; margin: 20px 0; }
        .question { margin-bottom: 25px; padding: 15px; background: #f9f9f9; border-radius: 8px; border: 1px solid #eee; }
        .option { display: block; margin: 10px 0; }
        #submit-btn, #back-btn, #back-analytics-btn { display: block; margin: 30px auto; padding: 12px 30px; font-size: 1.2em; }
        #back-btn, #back-analytics-btn { background: #7f8c8d; }
        #score { text-align: center; font-size: 2em; margin: 30px 0; color: #4a90e2; }
        .analytics-card { background: #f9f9f9; padding: 20px; border-radius: 10px; margin: 20px 0; text-align: center; }
        .progress-bar { height: 30px; background: #ddd; border-radius: 15px; overflow: hidden; margin: 15px 0; }
        .progress-fill { height: 100%; background: #4a90e2; width: 0%; transition: width 1s ease; }
        table { width: 100%; border-collapse: collapse; margin: 20px 0; }
        th, td { padding: 12px; border: 1px solid #ddd; text-align: center; }
        th { background: #4a90e2; color: white; }
        .hidden { display: none; }
        #demo-note { max-width: 800px; margin: 20px auto; padding: 15px; background: #d4edda; border: 1px solid #c3e6cb; border-radius: 8px; color: #155724; text-align: center; font-weight: bold; }
    </style>
</head>
<body>

    <header>
        <h1>Online Exam Portal</h1>
        <div id="user-greeting"></div>
    </header>

    <div id="demo-note">
        QUICK TEST: Login with → Username: <strong>test</strong> | Password: <strong>test123</strong>
    </div>

    <nav id="nav-menu" class="hidden">
        <button id="nav-subjects" class="active">Subjects</button>
        <button id="nav-analytics">My Results & Analytics</button>
    </nav>

    <!-- Authentication -->
    <div id="auth-section">
        <div id="login-form">
            <h2>Login</h2>
            <input type="text" id="login-username" placeholder="Username" required>
            <input type="password" id="login-password" placeholder="Password" required>
            <button id="login-btn">Login</button>
            <p class="toggle-link" id="show-register">No account? Register here</p>
        </div>

        <div id="register-form" class="hidden">
            <h2>Register</h2>
            <input type="text" id="reg-username" placeholder="Username" required>
            <input type="email" id="reg-email" placeholder="Email" required>
            <input type="password" id="reg-password" placeholder="Password (min 6 chars)" required>
            <button id="register-btn">Register</button>
            <p class="toggle-link" id="show-login">Already registered? Login</p>
        </div>

        <p id="auth-message" style="margin-top:15px; min-height:24px;"></p>
    </div>

    <!-- Main Application -->
    <div id="main-app" class="hidden">

        <div id="subjects-view">
            <div id="search-bar">
                <input type="text" id="search-input" placeholder="Search subjects...">
            </div>
            <div id="subjects-container">
                <div class="subject-card" data-subject="mathematics"><h2>Mathematics</h2></div>
                <div class="subject-card" data-subject="english"><h2>English</h2></div>
                <div class="subject-card" data-subject="physics"><h2>Physics</h2></div>
                <div class="subject-card" data-subject="chemistry"><h2>Chemistry</h2></div>
                <div class="subject-card" data-subject="biology"><h2>Biology</h2></div>
                <div class="subject-card" data-subject="government"><h2>Government</h2></div>
            </div>
        </div>

        <div id="exam-section">
            <h2 id="exam-title"></h2>
            <div id="timer">Time Left: 60:00</div>
            <form id="exam-form"></form>
            <button id="submit-btn">Submit Exam</button>
            <button id="back-btn" class="hidden">Back to Subjects</button>
            <div id="score"></div>
        </div>

        <div id="analytics-section">
            <h2 style="text-align:center; color:#4a90e2;">My Exam Results & Analytics</h2>
            <div id="overall-stats" class="analytics-card">
                <h3>Overall Performance</h3>
                <p>Average Score: <span id="avg-score">0%</span></p>
                <p>Exams Completed: <span id="exams-taken">0</span></p>
                <div class="progress-bar"><div id="overall-progress" class="progress-fill"></div></div>
            </div>

            <h3 style="text-align:center;">Subject-wise Breakdown</h3>
            <table id="results-table">
                <thead>
                    <tr>
                        <th>Subject</th>
                        <th>Attempts</th>
                        <th>Best Score</th>
                        <th>Average</th>
                        <th>Latest</th>
                        <th>Progress</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
            <button id="back-analytics-btn">Back to Subjects</button>
        </div>
    </div>

    <script>
        // =============== QUESTIONS DATA (50 per subject) ===============
        const questions = {
            mathematics: [],
            english: [],
            physics: [],
            chemistry: [],
            biology: [],
            government: []
        };

        // Helper to add questions
        function addQuestions(subject, qList) {
            questions[subject] = qList;
            // Fill to exactly 50
            while (questions[subject].length < 50) {
                const i = questions[subject].length + 1;
                questions[subject].push({
                    q: `Question ${i}: Additional practice in ${subject.charAt(0).toUpperCase() + subject.slice(1)}`,
                    options: ["Option A", "Option B", "Option C", "Option D"],
                    ans: 0
                });
            }
        }

        addQuestions("mathematics", [
              { q: "If log₁₀ x = -2, what is x?", options: ["0.01", "100", "0.001", "-2"], ans: 0 },
  { q: "Solve the equation 3x² - 12x + 9 = 0", options: ["x = 1 (double root)", "x = 3", "x = -1", "no real roots"], ans: 0 },
  { q: "The nth term of an arithmetic progression is given by", options: ["a + (n-1)d", "a + nd", "a - (n-1)d", "Sₙ - Sₙ₋₁"], ans: 0 },
  { q: "sin²θ + cos²θ is equal to", options: ["1", "0", "sin θ", "cos θ"], ans: 0 },
  { q: "The derivative of eˣ with respect to x is", options: ["eˣ", "x eˣ", "ln x", "1/x"], ans: 0 },
  { q: "The angle subtended by an arc at the centre is twice the angle at the circumference when the arc is", options: ["semicircle", "minor arc", "major arc", "any arc"], ans: 0 },
  { q: "∫ (1/x) dx equals", options: ["ln|x| + C", "x²/2 + C", "eˣ + C", "1/x² + C"], ans: 0 },
  { q: "The probability of an impossible event is", options: ["0", "1", "0.5", "undefined"], ans: 0 },
  { q: "Factorise completely 4x² - 9", options: ["(2x - 3)(2x + 3)", "(4x - 3)(x + 3)", "(2x - 9)(2x + 1)", "(4x - 9)(x + 1)"], ans: 0 },
  { q: "The quadratic equation whose roots are 2 and -3 is", options: ["x² + x - 6 = 0", "x² - x - 6 = 0", "x² + x + 6 = 0", "x² - x + 6 = 0"], ans: 0 },
  { q: "tan 45° is equal to", options: ["1", "0", "√3", "undefined"], ans: 0 },
  { q: "What is 20% of 150?", options: ["30", "20", "40", "15"], ans: 0 },
  { q: "The mode of the numbers 2, 3, 3, 4, 5 is", options: ["3", "2", "4", "no mode"], ans: 0 },
  { q: "In vector terms, i × j =", options: ["k", "-k", "0", "i"], ans: 0 },
  { q: "The value of π is approximately", options: ["3.1416", "3.142", "3.14", "All are approximate"], ans: 0 },
  { q: "Solve the inequality |x - 5| = 3", options: ["x = 8 or x = 2", "x = 5", "x = 3", "no solution"], ans: 0 },
  { q: "The gradient of the line y = 4x - 2 is", options: ["4", "-2", "2", "1/4"], ans: 0 },
  { q: "cos 60° is equal to", options: ["0.5", "1", "√3/2", "0"], ans: 0 },
  { q: "The volume of a sphere is", options: ["(4/3)πr³", "πr²h", "4πr²", "πr³"], ans: 0 },
  { q: "If A = {1,2,3}, B = {2,3,4}, then A ∩ B =", options: ["{2,3}", "{1,2,3,4}", "{1,4}", "∅"], ans: 0 },
  { q: "lim(x→0) (sin x)/x =", options: ["1", "0", "undefined", "∞"], ans: 0 },
  { q: "The first term in the binomial expansion of (1 + x)^n is", options: ["1", "nx", "n", "x^n"], ans: 0 },
  { q: "In complex numbers, i² =", options: ["-1", "1", "0", "i"], ans: 0 },
  { q: "The mean of 1, 2, 3, 4, 5 is", options: ["3", "15", "5", "2.5"], ans: 0 },
  { q: "If 2x² - kx - 2 is divisible by (x - 4), find k", options: ["9", "-9", "4", "-4"], ans: 0 },
  { q: "The sum of the interior angles of a hexagon is", options: ["720°", "540°", "1080°", "360°"], ans: 0 },
  { q: "If sin θ = 3/5, then cos θ =", options: ["4/5", "3/4", "5/3", "-4/5"], ans: 0 },
  { q: "The roots of x² - 5x + 6 = 0 are", options: ["2 and 3", "1 and 6", "-2 and -3", "5 and 1"], ans: 0 },
  { q: "The variance of 1, 2, 3 is", options: ["2/3", "1", "0", "3"], ans: 0 },
  { q: "Simplify 3² × 3⁴", options: ["3⁶", "9⁶", "3⁸", "81"], ans: 0 },
  { q: "If log₂ 8 = 3, then log₂ 32 =", options: ["5", "4", "6", "3"], ans: 0 },
  { q: "The number of ways of arranging 5 people in a line is", options: ["120", "60", "20", "5"], ans: 0 },
  { q: "The equation of a straight line passing through (0,5) and (3,0) is", options: ["y = -5/3 x + 5", "y = 5/3 x + 5", "y = -3x + 5", "y = 3x - 5"], ans: 0 },
  { q: "If tan θ = 1, then θ =", options: ["45°", "60°", "30°", "90°"], ans: 0 },
  { q: "The area of a sector of a circle with radius 7 cm and angle 60° is (take π = 22/7)", options: ["77/3 cm²", "154/3 cm²", "77 cm²", "22 cm²"], ans: 0 },
  { q: "Solve the simultaneous equations: 2x + y = 7, x - y = 1", options: ["x=2, y=3", "x=3, y=1", "x=4, y=-1", "x=1, y=5"], ans: 0 },
  { q: "The probability of picking a red ball from a bag with 3 red and 2 blue balls is", options: ["3/5", "2/5", "3/2", "5/3"], ans: 0 },
  { q: "Differentiate y = 3x² + 4x - 5", options: ["6x + 4", "6x - 4", "3x + 4", "6x"], ans: 0 },
  { q: "The median of 3, 7, 9, 12, 15 is", options: ["9", "7", "12", "10"], ans: 0 },
  { q: "If D = b² - 4ac for x² + 6x + 5 = 0, then D =", options: ["16", "36", "4", "-16"], ans: 0 },
  { q: "Evaluate sin 45°", options: ["√2/2", "1/2", "√3/2", "1"], ans: 0 },
  { q: "The sum of the roots of x² - 7x + 12 = 0 is", options: ["7", "12", "-7", "5"], ans: 0 },
  { q: "Expand (x + 3)(x - 5)", options: ["x² - 2x - 15", "x² + 2x - 15", "x² - 8x - 15", "x² + 8x - 15"], ans: 0 },
  { q: "The area of a circle of radius 7 cm (take π = 22/7) is", options: ["154 cm²", "44 cm²", "22 cm²", "308 cm²"], ans: 0 },
  { q: "Solve 4x² - 1 = 0", options: ["x = ±1/2", "x = ±1", "x = ±2", "x = ±4"], ans: 0 },
  { q: "If the roots are equal, the discriminant is", options: ["0", "positive", "negative", "infinite"], ans: 0 },
  { q: "The value of cos 0° is", options: ["1", "0", "-1", "undefined"], ans: 0 },
  { q: "The range of the function f(x) = x² is", options: ["y ≥ 0", "y ≤ 0", "all real y", "y > 0"], ans: 0 },
  { q: "If a = 2, b = 3, find a³ + b³", options: ["35", "8 + 27", "both A and B", "125"], ans: 2 },
  { q: "The number of subsets of a set with 4 elements is", options: ["16", "8", "4", "32"], ans: 0 },
  { q: "Convert 60° to radians", options: ["π/3", "π/6", "π/2", "π/4"], ans: 0 }


            
            // Add more real ones as needed...
            
        ]);

        addQuestions("english", [
            {q: "Synonym of 'Happy'?", options: ["Joyful", "Sad", "Angry", "Tired"], ans: 0},
            {q: "Past tense of 'go'?", options: ["Went", "Gone", "Going", "Goes"], ans: 0},
            {q: "Plural of 'child'?", options: ["Children", "Childs", "Childes", "Child"], ans: 0},
            {q: "'Quickly' is an:", options: ["Adverb", "Adjective", "Noun", "Verb"], ans: 0},
            {q: "What is the antonyn of Audacity?:", options: ["Cowardice", "Irritability", "moodiness", "Insolence"], ans: 0},
            {q: "From the word lettered 6 to 11, choose the word that best completes each of the following sentences. The recent floods in some countries have .......... many lives :", options: ["Claimed", "drowned", "buried", "Injured"], ans: 0},
            {q: "The two players Protested aganist the ........", options: ["Fitness twice-weekly practice", "Practice fitness twice-weekly", "Twice-weekly practice fitness ", "twice weekly fitness practice"], ans: 0},
            {q: "Their ....... house is by the side of the road", options: ["father-in-law's", "father's-in-law", "fathers'-in-law", "father-in-law"], ans: 0},
            {q: "Remember to return it to ruth; ........ hers", options: ["is", "it's", "it ", "its"], ans: 0},
            {q: "When the false alarm went off, we all ........ the door", options: ["made at", "made to", "made after", "made for"], ans: 0},
            {q: "Remember to return it to ruth; ........ hers", options: ["is", "it's", "it ", "its"], ans: 0},
            {q: "From the word lettered 12 to 15, choose the word that has the same vowel sound as the one represented by the letter(s) unerlined. lynch with y underlined :", options: ["flee", "dye", "you", "Lick"], ans: 0},
            {q: "Said with 'a' underlined", options: ["paid", "maid", "many", "harm"], ans: 0},
            {q: "core with 'ore' underlined ", options: ["pole", "cot", "loud", "saw"], ans: 0},
            {q: "dance with 'a' underlined", options: ["dunce", "aunt", "friend", "mace"], ans: 0},
            {q: "In each of the following sentences, the word that receives the emphatic stress is written in capital letters. From questions 16 to 20, choose the one to which the given sentence is the appropraite answer, He is the press photographer", options: ["Is she the press photographer", "Waas he the press photographer", "Is he the musuem photographer", "Is he the press editor"], ans: 0},
            {q: "His cousin is usually HOSPITABLE to strangers ", options: ["Is his mother usually hospitable to strangers?", "Is his cousin usually hospitable to strangers?", "Is his cousin Seldom hospitable to strangers?", "Is his cousin usually hospitable to foes?"], ans: 0},
            {q: "The FRENCH village is located in badagry", options: ["Is the german village located in badagry?", "Is the french embassy located in badagry", "Is the french village located in Ikoyi", "Was the french village located in badagry?"], ans: 0},
            {q: "john father was PROMOTED yesterday", options: ["was peters father promoted yesterday?", "Was john's mother promoted yeaterday", "Was john's father sacked yesterday", "Was john's father promoted last year"], ans: 0},
            {q: "The principal punished the students for being DISHONEST", options: ["did the teacher punish the student for being dishonest", "Did the principal praise the student for  being dishonest", "Did the principal punish the student for being sincere? ", "Did the principal punish the teachers for being dishonest?"], ans: 0},
            {q: "From the words lettered 21-25, choose the word that rhymes with the given word. Hatch", options: ["stash", "match", "Chain", "Chat"], ans: 0},
            {q: "roam", options: ["come", "done", "home", "from"], ans: 0},
            {q: "callow", options: ["colour", "brow", "allow", "shallow"], ans: 0},
            {q: "fasted", options: ["instead", "lasted", "harvest", "practised"], ans: 0},
            {q: "lose", options: ["shoes", "loose", "dose", "mouse"], ans: 0},
            {q: "In each of the following questions, the main/primary stress is indicated, by writing the syllable in which it occours in captital letters. From the word lettered 26 to 30 choose the one that has the correct stress. Institution", options: ["IN-sti-tu-tion", "ins-STI-tu-tion", "in-sti-TU-tion", "in-sti-tu-TION"], ans: 0},
            {q: "spectacular", options: ["SPEC-tac-u-lar", "spec-TAC-u-lar", "spec-tac-U-lar", "spec-tac-u-LAR"], ans: 0},
            {q: "parochial", options: ["PA-ro-chi-al", "pa-Ro-chi-al", "pa-ro-CHI-al", "pa-ro-chi-AL"], ans: 0},
            {q: "curriculum", options: ["CUR-ric-u-lum", "cur-RIC-u-lum", "cur-ric-U-lum ", "cur-ric-u-LUM"], ans: 0},
            {q: "affidavit", options: ["AFF-i-da-vit", "aff-I-da-vit", "aff-i-DA-vit ", "cur-ric-u-LUM"], ans: 0},
        ]);

        addQuestions("physics", [
              { q: "The SI unit of force is", options: ["Newton", "Joule", "Watt", "Pascal"], ans: 0 },
  { q: "Acceleration due to gravity on Earth is approximately", options: ["9.8 m/s²", "10 m/s²", "8.9 m/s²", "9.0 m/s²"], ans: 0 },
  { q: "Newton's first law is also known as the law of", options: ["Inertia", "Acceleration", "Action-Reaction", "Gravitation"], ans: 0 },
  { q: "The speed of light in vacuum is", options: ["3 × 10⁸ m/s", "3 × 10⁶ m/s", "3 × 10¹⁰ m/s", "300 m/s"], ans: 0 },
  { q: "Kinetic energy is given by", options: ["½ mv²", "mgh", "F × d", "P × t"], ans: 0 },
  { q: "Ohm's law states that V =", options: ["IR", "I/R", "P/I", "W/t"], ans: 0 },
  { q: "The unit of electric charge is", options: ["Coulomb", "Ampere", "Volt", "Ohm"], ans: 0 },
  { q: "In a series circuit, current is", options: ["the same through all components", "different in each component", "zero", "infinite"], ans: 0 },
  { q: "Wave speed v =", options: ["f λ", "f / λ", "λ / f", "f + λ"], ans: 0 },
  { q: "Focal length of a plane mirror is", options: ["infinity", "zero", "positive", "negative"], ans: 0 },
  { q: "Momentum is given by", options: ["mv", "ma", "Ft", "both A and C"], ans: 3 },
  { q: "Work done is", options: ["force × distance", "power × time", "energy", "all of the above"], ans: 0 },
  { q: "The image formed by a plane mirror is", options: ["virtual and erect", "real and inverted", "virtual and inverted", "real and erect"], ans: 0 },
  { q: "The unit of electric power is", options: ["Watt", "Joule", "Ampere", "Volt"], ans: 0 },
  { q: "The boiling point of water is", options: ["100 °C", "0 °C", "212 °F", "both A and C"], ans: 3 },
  { q: "Specific heat capacity is the heat required to raise the temperature of", options: ["1 kg by 1 K", "1 g by 1 °C", "1 kg by 1 °C", "1 g by 1 K"], ans: 0 },
  { q: "The principle of conservation of energy states that energy", options: ["cannot be created or destroyed", "can be created", "can be destroyed", "is constant only in isolated systems"], ans: 0 },
  { q: "The frequency of a wave is", options: ["number of cycles per second", "distance between two crests", "maximum displacement", "time for one cycle"], ans: 0 },
  { q: "The refractive index of a medium is", options: ["c/v", "v/c", "sin i / sin r", "sin r / sin i"], ans: 0 },
  { q: "In a p-n junction diode, the depletion region", options: ["creates a potential barrier", "increases current flow", "has no charge carriers", "is always forward biased"], ans: 0 },
  { q: "The half-life of a radioactive substance is the time for", options: ["half the atoms to decay", "all atoms to decay", "quarter to decay", "one-third to decay"], ans: 0 },
  { q: "The unit of magnetic flux is", options: ["Weber", "Tesla", "Henry", "Gauss"], ans: 0 },
  { q: "Lenz's law is a consequence of the law of conservation of", options: ["energy", "momentum", "charge", "mass"], ans: 0 },
  { q: "The dimension of pressure is", options: ["ML⁻¹T⁻²", "MLT⁻²", "ML⁻¹T⁻¹", "ML²T⁻²"], ans: 0 },
  { q: "The escape velocity from Earth's surface is approximately", options: ["11.2 km/s", "7.9 km/s", "25 km/s", "1.4 km/s"], ans: 0 },
  { q: "The critical angle for total internal reflection occurs when", options: ["light goes from denser to rarer medium", "angle of incidence = 90°", "refractive index = 1", "light travels in air only"], ans: 0 },
  { q: "The power of a lens is measured in", options: ["dioptre", "metre", "cm⁻¹", "both A and C"], ans: 3 },
  { q: "The specific latent heat of fusion of ice is", options: ["334 J/g", "2260 J/g", "4200 J/kg K", "2100 J/kg K"], ans: 0 },
  { q: "The process of heat transfer without medium is", options: ["radiation", "conduction", "convection", "diffusion"], ans: 0 },
  { q: "The Young's modulus is the ratio of", options: ["stress to strain", "strain to stress", "force to area", "extension to length"], ans: 0 },
  { q: "The terminal velocity of a falling object occurs when", options: ["weight = drag force", "acceleration = g", "net force = 0", "both A and C"], ans: 3 },
  { q: "The unit of electric field intensity is", options: ["N/C or V/m", "V/m only", "N/m", "C/m²"], ans: 0 },
  { q: "Capacitance is measured in", options: ["Farad", "Coulomb", "Volt", "Ampere"], ans: 0 },
  { q: "The direction of induced current is given by", options: ["Fleming's right-hand rule", "left-hand rule", "right-hand grip rule", "Ampere's rule"], ans: 0 },
  { q: "The energy stored in a capacitor is", options: ["½ CV²", "CV", "½ QV", "both A and C"], ans: 3 },
  { q: "The photoelectric effect demonstrates that light", options: ["behaves as particles", "behaves as waves", "has dual nature", "has no energy"], ans: 0 },
  { q: "The de Broglie wavelength is", options: ["h / p", "h / mv", "both A and B", "mv / h"], ans: 2 },
  { q: "The binding energy per nucleon is maximum for", options: ["iron-56", "uranium-235", "hydrogen-1", "helium-4"], ans: 0 },
  { q: "In nuclear fission, mass is converted to", options: ["energy", "charge", "momentum", "volume"], ans: 0 },
  { q: "The half-life of a radioactive element is 4 days. After 12 days, the fraction remaining is", options: ["1/8", "1/4", "1/16", "1/2"], ans: 0 },
  { q: "The dimensional formula for impulse is", options: ["MLT⁻¹", "MLT⁻²", "ML²T⁻²", "ML⁻¹T⁻²"], ans: 0 },
  { q: "The principle behind the hydraulic press is", options: ["Pascal's principle", "Archimedes' principle", "Bernoulli's principle", "Hooke's law"], ans: 0 },
  { q: "The frequency of a sound wave is 500 Hz and speed is 340 m/s. The wavelength is", options: ["0.68 m", "1.47 m", "170000 m", "0.34 m"], ans: 0 },
  { q: "The image formed by a convex lens when object is beyond 2F is", options: ["real, inverted, diminished", "virtual, erect, magnified", "real, erect, same size", "virtual, inverted, diminished"], ans: 0 },
  { q: "The unit of specific resistance is", options: ["ohm-metre", "ohm", "ohm⁻¹ metre", "siemens"], ans: 0 },
  { q: "The e.m.f. of a cell is measured using", options: ["potentiometer", "voltmeter", "ammeter", "galvanometer"], ans: 0 },
  { q: "The efficiency of a transformer is maximum when", options: ["load = no load", "copper loss = iron loss", "primary = secondary turns", "frequency is zero"], ans: 1 },
  { q: "The phenomenon of rainbow is due to", options: ["dispersion, refraction and reflection", "reflection only", "refraction only", "diffraction"], ans: 0 },
  { q: "The critical angle for water-air interface (refractive index 1.33) is approximately", options: ["48.6°", "41.8°", "60°", "90°"], ans: 0 },
  { q: "The unit of surface tension is", options: ["N/m", "N m", "J/m²", "kg/s²"], ans: 0 }


        ]); 

         addQuestions("chemistry", [
              { q: "The atomic number of carbon is", options: ["6", "8", "12", "14"], ans: 0 },
  { q: "The chemical formula for water is", options: ["H₂O", "HO", "H₂O₂", "OH"], ans: 0 },
  { q: "The pH of a neutral solution is", options: ["7", "0", "14", "1"], ans: 0 },
  { q: "The gas commonly used to fill balloons is", options: ["Helium", "Hydrogen", "Oxygen", "Nitrogen"], ans: 0 },
  { q: "The valency of oxygen in most compounds is", options: ["2", "1", "8", "0"], ans: 0 },
  { q: "Acid + base →", options: ["salt + water", "gas", "precipitate", "nothing"], ans: 0 },
  { q: "The symbol for gold is", options: ["Au", "Ag", "Fe", "Cu"], ans: 0 },
  { q: "The number of periods in the modern periodic table is", options: ["7", "18", "8", "32"], ans: 0 },
  { q: "1 mole of any substance contains", options: ["6.022 × 10²³ particles", "1 gram", "22.4 dm³ at STP", "both A and C"], ans: 3 },
  { q: "Organic chemistry is mainly the study of compounds containing", options: ["carbon", "hydrogen", "oxygen", "nitrogen"], ans: 0 },
  { q: "Electrolysis of water produces", options: ["hydrogen and oxygen", "only hydrogen", "only oxygen", "carbon dioxide"], ans: 0 },
  { q: "The most electronegative element is", options: ["fluorine", "chlorine", "oxygen", "nitrogen"], ans: 0 },
  { q: "The functional group in alcohols is", options: ["-OH", "-COOH", "-CHO", "-NH₂"], ans: 0 },
  { q: "The IUPAC name of CH₃CH₂OH is", options: ["ethanol", "methanol", "propanol", "ethanal"], ans: 0 },
  { q: "The gas responsible for the greenhouse effect is", options: ["carbon dioxide", "oxygen", "nitrogen", "helium"], ans: 0 },
  { q: "Hard water contains large amounts of", options: ["calcium and magnesium ions", "sodium ions", "potassium ions", "iron ions"], ans: 0 },
  { q: "The catalyst used in the contact process is", options: ["vanadium(V) oxide", "iron", "platinum", "nickel"], ans: 0 },
  { q: "The oxidation number of chlorine in HClO₄ is", options: ["+7", "+5", "+3", "-1"], ans: 0 },
  { q: "The allotrope of carbon used in making pencil lead is", options: ["graphite", "diamond", "fullerene", "charcoal"], ans: 0 },
  { q: "The reaction between an acid and a metal carbonate produces", options: ["salt + water + CO₂", "salt + H₂", "salt + O₂", "salt only"], ans: 0 },
  { q: "The monomer of polyethene is", options: ["ethene", "propene", "styrene", "vinyl chloride"], ans: 0 },
  { q: "The test for chloride ion is", options: ["white precipitate with AgNO₃ soluble in NH₃", "yellow precipitate", "brown ring", "blue precipitate"], ans: 0 },
  { q: "The shape of ammonia molecule is", options: ["pyramidal", "tetrahedral", "linear", "trigonal planar"], ans: 0 },
  { q: "The main source of aluminium is", options: ["bauxite", "cryolite", "kaolin", "limonite"], ans: 0 },
  { q: "The Haber process is used for the manufacture of", options: ["ammonia", "sulphuric acid", "nitric acid", "fertilizer directly"], ans: 0 },
  { q: "The functional group in carboxylic acids is", options: ["-COOH", "-OH", "-CHO", "-NH₂"], ans: 0 },
  { q: "The gas that turns lime water milky is", options: ["CO₂", "O₂", "H₂", "N₂"], ans: 0 },
  { q: "The atomic radius decreases across a period because of", options: ["increasing nuclear charge", "decreasing shielding", "both A and B", "increasing electrons"], ans: 2 },
  { q: "The compound with the formula C₂H₅OH is", options: ["ethanol", "ethanoic acid", "ethene", "ethyne"], ans: 0 },
  { q: "The number of electrons in the outermost shell of noble gases is", options: ["8", "2", "0", "18"], ans: 0 },
  { q: "The reaction 2H₂ + O₂ → 2H₂O is an example of", options: ["combination", "decomposition", "displacement", "double decomposition"], ans: 0 },
  { q: "The pH of a solution with [H⁺] = 10⁻³ mol/dm³ is", options: ["3", "11", "7", "1"], ans: 0 },
  { q: "The element with the electronic configuration 1s² 2s² 2p⁶ 3s² is", options: ["magnesium", "sodium", "aluminium", "neon"], ans: 0 },
  { q: "The catalyst in the decomposition of H₂O₂ is", options: ["MnO₂", "Fe", "Ni", "Pt"], ans: 0 },
  { q: "The main ore of iron is", options: ["haematite", "bauxite", "galena", "cassiterite"], ans: 0 },
  { q: "The homologous series of alkanes has general formula", options: ["CₙH₂ₙ₊₂", "CₙH₂ₙ", "CₙH₂ₙ₋₂", "CₙH₂ₙ₊₁"], ans: 0 },
  { q: "The gas evolved when dilute HCl reacts with marble is", options: ["CO₂", "H₂", "O₂", "Cl₂"], ans: 0 },
  { q: "The oxidation state of sulphur in H₂SO₄ is", options: ["+6", "+4", "-2", "+2"], ans: 0 },
  { q: "The compound CH₃COOH is", options: ["ethanoic acid", "ethanol", "ethanal", "ethene"], ans: 0 },
  { q: "The process of converting oil to soap is called", options: ["saponification", "esterification", "polymerization", "hydrolysis"], ans: 0 },
  { q: "The most reactive halogen is", options: ["fluorine", "chlorine", "bromine", "iodine"], ans: 0 },
  { q: "The volume occupied by 1 mole of gas at STP is", options: ["22.4 dm³", "11.2 dm³", "44.8 dm³", "1 dm³"], ans: 0 },
  { q: "The test for protein is", options: ["Biuret test", "iodine test", "Benedict's test", "Fehling's test"], ans: 0 },
  { q: "The element with the highest ionization energy in period 3 is", options: ["argon", "chlorine", "sodium", "magnesium"], ans: 0 },
  { q: "The reaction between zinc and dilute H₂SO₄ produces", options: ["H₂", "O₂", "CO₂", "SO₂"], ans: 0 },
  { q: "The shape of methane molecule is", options: ["tetrahedral", "linear", "trigonal planar", "pyramidal"], ans: 0 },
  { q: "The indicator used in titration of strong acid and strong base is", options: ["methyl orange", "phenolphthalein", "litmus", "universal indicator"], ans: 0 },
  { q: "The main product of destructive distillation of coal is", options: ["coal tar", "coke", "coal gas", "all of the above"], ans: 3 },
  { q: "The electronic configuration of sodium ion is", options: ["1s² 2s² 2p⁶", "1s² 2s² 2p⁶ 3s¹", "1s² 2s² 2p⁵", "1s² 2s² 2p⁶ 3s²"], ans: 0 },
  { q: "The compound responsible for the smell of rotten eggs is", options: ["H₂S", "SO₂", "NH₃", "CO₂"], ans: 0 },
  { q: "The atomic number of carbon is", options: ["6", "8", "12", "14"], ans: 0 },
  { q: "The chemical formula for water is", options: ["H₂O", "HO", "H₂O₂", "OH"], ans: 0 },
  { q: "The pH of a neutral solution is", options: ["7", "0", "14", "1"], ans: 0 },
  { q: "The gas commonly used to fill balloons is", options: ["Helium", "Hydrogen", "Oxygen", "Nitrogen"], ans: 0 },
  { q: "The valency of oxygen in most compounds is", options: ["2", "1", "8", "0"], ans: 0 },
  { q: "Acid + base →", options: ["salt + water", "gas", "precipitate", "nothing"], ans: 0 },
  { q: "The symbol for gold is", options: ["Au", "Ag", "Fe", "Cu"], ans: 0 },
  { q: "The number of periods in the modern periodic table is", options: ["7", "18", "8", "32"], ans: 0 },
  { q: "1 mole of any substance contains", options: ["6.022 × 10²³ particles", "1 gram", "22.4 dm³ at STP", "both A and C"], ans: 3 },
  { q: "Organic chemistry is mainly the study of compounds containing", options: ["carbon", "hydrogen", "oxygen", "nitrogen"], ans: 0 },
  { q: "Electrolysis of water produces", options: ["hydrogen and oxygen", "only hydrogen", "only oxygen", "carbon dioxide"], ans: 0 },
  { q: "The most electronegative element is", options: ["fluorine", "chlorine", "oxygen", "nitrogen"], ans: 0 },
  { q: "The functional group in alcohols is", options: ["-OH", "-COOH", "-CHO", "-NH₂"], ans: 0 },
  { q: "The IUPAC name of CH₃CH₂OH is", options: ["ethanol", "methanol", "propanol", "ethanal"], ans: 0 },
  { q: "The gas responsible for the greenhouse effect is", options: ["carbon dioxide", "oxygen", "nitrogen", "helium"], ans: 0 },
  { q: "Hard water contains large amounts of", options: ["calcium and magnesium ions", "sodium ions", "potassium ions", "iron ions"], ans: 0 },
  { q: "The catalyst used in the contact process is", options: ["vanadium(V) oxide", "iron", "platinum", "nickel"], ans: 0 },
  { q: "The oxidation number of chlorine in HClO₄ is", options: ["+7", "+5", "+3", "-1"], ans: 0 },
  { q: "The allotrope of carbon used in making pencil lead is", options: ["graphite", "diamond", "fullerene", "charcoal"], ans: 0 },
  { q: "The reaction between an acid and a metal carbonate produces", options: ["salt + water + CO₂", "salt + H₂", "salt + O₂", "salt only"], ans: 0 },
  { q: "The monomer of polyethene is", options: ["ethene", "propene", "styrene", "vinyl chloride"], ans: 0 },
  { q: "The test for chloride ion is", options: ["white precipitate with AgNO₃ soluble in NH₃", "yellow precipitate", "brown ring", "blue precipitate"], ans: 0 },
  { q: "The shape of ammonia molecule is", options: ["pyramidal", "tetrahedral", "linear", "trigonal planar"], ans: 0 },
  { q: "The main source of aluminium is", options: ["bauxite", "cryolite", "kaolin", "limonite"], ans: 0 },
  { q: "The Haber process is used for the manufacture of", options: ["ammonia", "sulphuric acid", "nitric acid", "fertilizer directly"], ans: 0 },
  { q: "The functional group in carboxylic acids is", options: ["-COOH", "-OH", "-CHO", "-NH₂"], ans: 0 },
  { q: "The gas that turns lime water milky is", options: ["CO₂", "O₂", "H₂", "N₂"], ans: 0 },
  { q: "The atomic radius decreases across a period because of", options: ["increasing nuclear charge", "decreasing shielding", "both A and B", "increasing electrons"], ans: 2 },
  { q: "The compound with the formula C₂H₅OH is", options: ["ethanol", "ethanoic acid", "ethene", "ethyne"], ans: 0 },
  { q: "The number of electrons in the outermost shell of noble gases is", options: ["8", "2", "0", "18"], ans: 0 },
  { q: "The reaction 2H₂ + O₂ → 2H₂O is an example of", options: ["combination", "decomposition", "displacement", "double decomposition"], ans: 0 },
  { q: "The pH of a solution with [H⁺] = 10⁻³ mol/dm³ is", options: ["3", "11", "7", "1"], ans: 0 },
  { q: "The element with the electronic configuration 1s² 2s² 2p⁶ 3s² is", options: ["magnesium", "sodium", "aluminium", "neon"], ans: 0 },
  { q: "The catalyst in the decomposition of H₂O₂ is", options: ["MnO₂", "Fe", "Ni", "Pt"], ans: 0 },
  { q: "The main ore of iron is", options: ["haematite", "bauxite", "galena", "cassiterite"], ans: 0 },
  { q: "The homologous series of alkanes has general formula", options: ["CₙH₂ₙ₊₂", "CₙH₂ₙ", "CₙH₂ₙ₋₂", "CₙH₂ₙ₊₁"], ans: 0 },
  { q: "The gas evolved when dilute HCl reacts with marble is", options: ["CO₂", "H₂", "O₂", "Cl₂"], ans: 0 },
  { q: "The oxidation state of sulphur in H₂SO₄ is", options: ["+6", "+4", "-2", "+2"], ans: 0 },
  { q: "The compound CH₃COOH is", options: ["ethanoic acid", "ethanol", "ethanal", "ethene"], ans: 0 },
  { q: "The process of converting oil to soap is called", options: ["saponification", "esterification", "polymerization", "hydrolysis"], ans: 0 },
  { q: "The most reactive halogen is", options: ["fluorine", "chlorine", "bromine", "iodine"], ans: 0 },
  { q: "The volume occupied by 1 mole of gas at STP is", options: ["22.4 dm³", "11.2 dm³", "44.8 dm³", "1 dm³"], ans: 0 },
  { q: "The test for protein is", options: ["Biuret test", "iodine test", "Benedict's test", "Fehling's test"], ans: 0 },
  { q: "The element with the highest ionization energy in period 3 is", options: ["argon", "chlorine", "sodium", "magnesium"], ans: 0 },
  { q: "The reaction between zinc and dilute H₂SO₄ produces", options: ["H₂", "O₂", "CO₂", "SO₂"], ans: 0 },
  { q: "The shape of methane molecule is", options: ["tetrahedral", "linear", "trigonal planar", "pyramidal"], ans: 0 },
  { q: "The indicator used in titration of strong acid and strong base is", options: ["methyl orange", "phenolphthalein", "litmus", "universal indicator"], ans: 0 },
  { q: "The main product of destructive distillation of coal is", options: ["coal tar", "coke", "coal gas", "all of the above"], ans: 3 },
  { q: "The electronic configuration of sodium ion is", options: ["1s² 2s² 2p⁶", "1s² 2s² 2p⁶ 3s¹", "1s² 2s² 2p⁵", "1s² 2s² 2p⁶ 3s²"], ans: 0 },
  { q: "The compound responsible for the smell of rotten eggs is", options: ["H₂S", "SO₂", "NH₃", "CO₂"], ans: 0 }

    ]);

        addQuestions("biology", [
            {q: "Powerhouse of the cell?", options: ["Mitochondria", "Nucleus", "Ribosome", "Chloroplast"], ans: 0},
            {q: "Photosynthesis occurs in?", options: ["Chloroplast", "Mitochondria", "Nucleus", "Cell membrane"], ans: 0},
        { q: "The powerhouse of the cell is the", options: ["mitochondria", "nucleus", "Golgi apparatus", "endoplasmic reticulum"], ans: 0 },
  { q: "Which organelle is responsible for protein synthesis?", options: ["ribosome", "lysosome", "peroxisome", "centriole"], ans: 0 },
  { q: "The process by which green plants manufacture food is called", options: ["photosynthesis", "respiration", "transpiration", "digestion"], ans: 0 },
  { q: "The excretory organ in earthworm is", options: ["nephridia", "flame cells", "Malpighian tubules", "kidney"], ans: 0 },
  { q: "The host of the parasite Taenia solium is", options: ["pig", "cow", "man", "sheep"], ans: 0 },
  { q: "The mode of nutrition in fungi is", options: ["saprophytic", "autotrophic", "parasitic", "holozoic"], ans: 0 },
  { q: "The blood vessel that carries oxygenated blood from the lungs to the heart is", options: ["pulmonary vein", "pulmonary artery", "aorta", "vena cava"], ans: 0 },
  { q: "The part of the eye that controls the amount of light entering is the", options: ["iris", "cornea", "lens", "retina"], ans: 0 },
  { q: "The process of converting atmospheric nitrogen into nitrates by bacteria is called", options: ["nitrogen fixation", "nitrification", "denitrification", "ammonification"], ans: 0 },
  { q: "The vector for malaria is", options: ["female Anopheles mosquito", "male Anopheles mosquito", "tsetse fly", "housefly"], ans: 0 },
  { q: "The hormone responsible for the development of secondary sexual characteristics in males is", options: ["testosterone", "oestrogen", "progesterone", "insulin"], ans: 0 },
  { q: "The mode of reproduction in Spirogyra is mainly by", options: ["conjugation", "binary fission", "fragmentation", "budding"], ans: 0 },
  { q: "The structure that prevents food from entering the trachea is the", options: ["epiglottis", "uvula", "soft palate", "tongue"], ans: 0 },
  { q: "The type of variation exhibited by blood groups is", options: ["discontinuous", "continuous", "environmental", "acquired"], ans: 0 },
  { q: "The organelle responsible for osmoregulation in Amoeba is", options: ["contractile vacuole", "food vacuole", "nucleus", "pseudopodia"], ans: 0 },
  { q: "The process represented by the equation 6CO₂ + 6H₂O → C₆H₁₂O₆ + 6O₂ is", options: ["photosynthesis", "respiration", "transpiration", "protein synthesis"], ans: 0 },
  { q: "The part of the brain that controls balance and posture is the", options: ["cerebellum", "cerebrum", "medulla oblongata", "hypothalamus"], ans: 0 },
  { q: "The causative organism of sleeping sickness is", options: ["Trypanosoma", "Plasmodium", "Entamoeba", "Schistosoma"], ans: 0 },
  { q: "The type of skeleton in earthworm is", options: ["hydrostatic", "exoskeleton", "endoskeleton", "none"], ans: 0 },
  { q: "The pigment responsible for skin colour in humans is", options: ["melanin", "haemoglobin", "chlorophyll", "carotene"], ans: 0 },
  { q: "The process of shedding the exoskeleton in arthropods is called", options: ["ecdysis", "metamorphosis", "autotomy", "regeneration"], ans: 0 },
  { q: "The enzyme that digests starch in the mouth is", options: ["ptyalin", "pepsin", "lipase", "trypsin"], ans: 0 },
  { q: "The mode of nutrition in tapeworm is", options: ["parasitic", "saprophytic", "autotrophic", "holozoic"], ans: 0 },
  { q: "The blood vessel that carries deoxygenated blood from the body to the heart is", options: ["vena cava", "pulmonary vein", "aorta", "pulmonary artery"], ans: 0 },
  { q: "The part of the flower that develops into fruit is the", options: ["ovary", "stigma", "anther", "petal"], ans: 0 },
  { q: "The theory of natural selection was proposed by", options: ["Charles Darwin", "Gregor Mendel", "Louis Pasteur", "Robert Hooke"], ans: 0 },
  { q: "The genetic material in viruses is", options: ["DNA or RNA", "only DNA", "only RNA", "protein"], ans: 0 },
  { q: "The organelle that packages and modifies proteins is the", options: ["Golgi apparatus", "lysosome", "mitochondrion", "ribosome"], ans: 0 },
  { q: "The process by which water moves from root to leaves is", options: ["transpiration pull", "osmosis", "diffusion", "active transport"], ans: 0 },
  { q: "The type of cell division that produces gametes is", options: ["meiosis", "mitosis", "binary fission", "budding"], ans: 0 },
  { q: "The disease caused by deficiency of vitamin C is", options: ["scurvy", "rickets", "beri-beri", "night blindness"], ans: 0 },
  { q: "The structure that stores urine temporarily is the", options: ["urinary bladder", "ureter", "urethra", "kidney"], ans: 0 },
  { q: "The vector for trypanosomiasis is", options: ["tsetse fly", "female Anopheles", "housefly", "blackfly"], ans: 0 },
  { q: "The hormone that regulates blood sugar level is", options: ["insulin", "adrenaline", "thyroxine", "oestrogen"], ans: 0 },
  { q: "The type of pollination in maize is", options: ["anemophily", "entomophily", "hydrophily", "ornithophily"], ans: 0 },
  { q: "The number of chromosomes in human somatic cells is", options: ["46", "23", "48", "44"], ans: 0 },
  { q: "The process of conversion of ammonia to nitrates is called", options: ["nitrification", "denitrification", "nitrogen fixation", "ammonification"], ans: 0 },
  { q: "The organelle absent in animal cells is", options: ["cell wall", "mitochondrion", "ribosome", "nucleus"], ans: 0 },
  { q: "The part of the brain responsible for memory is the", options: ["cerebrum", "cerebellum", "medulla", "hypothalamus"], ans: 0 },
  { q: "The mode of feeding in Amoeba is", options: ["holozoic", "saprophytic", "autotrophic", "parasitic"], ans: 0 },
  { q: "The disease caused by Treponema pallidum is", options: ["syphilis", "gonorrhoea", "chancroid", "trichomoniasis"], ans: 0 },
  { q: "The pigment in red blood cells is", options: ["haemoglobin", "chlorophyll", "melanin", "carotene"], ans: 0 },
  { q: "The type of variation shown by tongue rolling is", options: ["genetic", "environmental", "continuous", "acquired"], ans: 0 },
  { q: "The organ that detoxifies harmful substances in the body is the", options: ["liver", "kidney", "spleen", "pancreas"], ans: 0 },
  { q: "The process of fusion of male and female gametes is called", options: ["fertilization", "pollination", "germination", "implantation"], ans: 0 },
  { q: "The causative organism of cholera is", options: ["Vibrio cholerae", "Salmonella typhi", "Escherichia coli", "Clostridium tetani"], ans: 0 },
  { q: "The type of fruit in mango is", options: ["drupe", "berry", "nut", "pod"], ans: 0 },
  { q: "The hormone responsible for ovulation is", options: ["luteinizing hormone", "follicle stimulating hormone", "progesterone", "oestrogen"], ans: 0 },
  { q: "The ecological relationship where both organisms benefit is called", options: ["mutualism", "commensalism", "parasitism", "predation"], ans: 0 },
  { q: "The structure that increases surface area for absorption in the small intestine is", options: ["villi", "microvilli", "rugae", "cilia"], ans: 0 }
     ]);  

        addQuestions("government", [
            {q: "Power divided between center and states?", options: ["Federal", "Unitary", "Confederal", "Monarchy"], ans: 0},
            {q: "Rule by the people?", options: ["Democracy", "Dictatorship", "Oligarchy", "Monarchy"], ans: 0},
            {q: "The system of government in which power is shared between central and regional governments is called?", options: ["federalism", "unitary", "confederal", "monarchy"], ans: 0},
              { q: "The supreme law of a country is the", options: ["constitution", "decree", "act", "bill"], ans: 0 },
  { q: "The head of government in a parliamentary system is the", options: ["Prime Minister", "President", "Monarch", "Governor"], ans: 0 },
  { q: "The body responsible for conducting elections in Nigeria is", options: ["INEC", "NASS", "EFCC", "ICPC"], ans: 0 },
  { q: "A government controlled by a few wealthy people is called", options: ["oligarchy", "democracy", "autocracy", "monarchy"], ans: 0 },
  { q: "The principle of checks and balances is associated with", options: ["separation of powers", "rule of law", "federalism", "democracy"], ans: 0 },
  { q: "The Nigerian 1999 Constitution is", options: ["written", "unwritten", "rigid", "flexible"], ans: 0 },
  { q: "The upper chamber of the Nigerian National Assembly is called", options: ["Senate", "House of Representatives", "House of Assembly", "National Conference"], ans: 0 },
  { q: "A citizen's right to vote is known as", options: ["suffrage", "franchise", "electorate", "ballot"], ans: 0 },
  { q: "The concept of 'rule of law' means", options: ["equality before the law", "law made by the ruler", "law without justice", "law for the rich only"], ans: 0 },
  { q: "The Nigerian president can be removed by", options: ["impeachment", "resignation", "death", "all of the above"], ans: 3 },
  { q: "A form of government where the ruler inherits power is", options: ["monarchy", "republic", "democracy", "dictatorship"], ans: 0 },
  { q: "The 1976 Local Government Reforms in Nigeria introduced", options: ["local government autonomy", "military rule", "state creation", "federal character"], ans: 0 },
  { q: "The concept of federal character in Nigeria aims at", options: ["national integration", "regional autonomy", "ethnic domination", "resource control"], ans: 0 },
  { q: "The Nigerian legislature is bicameral at the", options: ["federal level", "state level", "local level", "all levels"], ans: 0 },
  { q: "A major feature of the presidential system is", options: ["separation of powers", "fusion of powers", "parliamentary supremacy", "ceremonial head"], ans: 0 },
  { q: "The oath of allegiance is taken by", options: ["public officers", "voters", "political parties", "judges only"], ans: 0 },
  { q: "The body that interprets the constitution is the", options: ["judiciary", "legislature", "executive", "civil service"], ans: 0 },
  { q: "Pressure groups influence public policy through", options: ["lobbying", "voting", "campaigning", "all of the above"], ans: 0 },
  { q: "The 1963 Republican Constitution made Nigeria a", options: ["republic", "monarchy", "dominion", "colony"], ans: 0 },
  { q: "A major advantage of a one-party system is", options: ["political stability", "free press", "multi-party competition", "opposition strength"], ans: 0 },
  { q: "The Nigerian Senate consists of how many members?", options: ["109", "360", "774", "36"], ans: 0 },
  { q: "The concept of 'political socialization' refers to", options: ["how individuals acquire political values", "how parties are formed", "how elections are conducted", "how laws are made"], ans: 0 },
  { q: "A referendum is used to", options: ["approve major constitutional changes", "elect the president", "appoint ministers", "form political parties"], ans: 0 },
  { q: "The Nigerian Civil Service is expected to be", options: ["neutral", "partisan", "political", "tribal"], ans: 0 },
  { q: "The head of the civil service in Nigeria is the", options: ["Head of Service", "Secretary to the Government", "Chief of Staff", "Permanent Secretary"], ans: 0 },
  { q: "A major feature of democracy is", options: ["periodic elections", "one-party rule", "military rule", "hereditary succession"], ans: 0 },
  { q: "The Nigerian 1979 Constitution introduced", options: ["presidential system", "parliamentary system", "military rule", "unitary system"], ans: 0 },
  { q: "The principle of federalism implies", options: ["division of powers", "concentration of powers", "centralization", "autocracy"], ans: 0 },
  { q: "The Nigerian House of Representatives has how many members?", options: ["360", "109", "774", "36"], ans: 0 },
  { q: "A citizen can participate in politics through", options: ["voting", "paying taxes", "obeying laws", "all of the above"], ans: 3 },
  { q: "The concept of 'separation of powers' was popularized by", options: ["Montesquieu", "Locke", "Rousseau", "Hobbes"], ans: 0 },
  { q: "The Nigerian Independent National Electoral Commission was established in", options: ["1998", "1979", "1960", "1999"], ans: 0 },
  { q: "A major function of political parties is to", options: ["contest elections", "make laws", "interpret laws", "implement policies"], ans: 0 },
  { q: "The Nigerian 1999 Constitution is", options: ["the supreme law", "a military decree", "a colonial law", "a regional law"], ans: 0 },
  { q: "The concept of 'popular sovereignty' means power belongs to", options: ["the people", "the ruler", "the military", "the elite"], ans: 0 },
  { q: "The Nigerian National Assembly can override a presidential veto with", options: ["two-thirds majority", "simple majority", "absolute majority", "one-third majority"], ans: 0 },
  { q: "A major defect of military rule is", options: ["absence of democracy", "free press", "independent judiciary", "free elections"], ans: 0 },
  { q: "The Nigerian Council of State is chaired by the", options: ["President", "Chief Justice", "Senate President", "Speaker"], ans: 0 },
  { q: "The principle of 'collective responsibility' is associated with", options: ["parliamentary system", "presidential system", "monarchy", "dictatorship"], ans: 0 },
  { q: "The Nigerian 1960 Independence Constitution was", options: ["parliamentary", "presidential", "federal", "unitary"], ans: 0 },
  { q: "A citizen's duty includes", options: ["payment of taxes", "voting only", "protesting only", "joining parties only"], ans: 0 },
  { q: "The Nigerian Electoral Act is a/an", options: ["ordinary law", "constitution", "decree", "regulation"], ans: 0 },
  { q: "The concept of 'fundamental human rights' is guaranteed by", options: ["Chapter IV of the 1999 Constitution", "Chapter II", "Chapter III", "Preamble"], ans: 0 },
  { q: "The Nigerian Supreme Court is headed by the", options: ["Chief Justice of Nigeria", "Attorney General", "President", "Senate President"], ans: 0 },
  { q: "A major feature of a confederal system is", options: ["weak central government", "strong central government", "no central government", "equal powers"], ans: 0 },
  { q: "The Nigerian Public Complaints Commission is also known as", options: ["Ombudsman", "EFCC", "ICPC", "Code of Conduct Bureau"], ans: 0 },
  { q: "The Nigerian National Youth Service Corps was established in", options: ["1973", "1960", "1999", "1979"], ans: 0 },
    ])

        // =============== DOM ELEMENTS ===============
        const authSection = document.getElementById('auth-section');
        const mainApp = document.getElementById('main-app');
        const navMenu = document.getElementById('nav-menu');
        const subjectsView = document.getElementById('subjects-view');
        const examSection = document.getElementById('exam-section');
        const analyticsSection = document.getElementById('analytics-section');
        const userGreeting = document.getElementById('user-greeting');
        const authMessage = document.getElementById('auth-message');

        const logoutBtn = document.createElement('button');
        logoutBtn.id = 'logout-btn';
        logoutBtn.textContent = 'Logout';

        // =============== AUTHENTICATION ===============
        // Pre-register demo user
        if (!localStorage.getItem('users')) {
            localStorage.setItem('users', JSON.stringify([
                { username: 'test', email: 'test@example.com', password: 'test123' }
            ]));
        }

        function register() {
            const username = document.getElementById('reg-username').value.trim();
            const email = document.getElementById('reg-email').value.trim();
            const password = document.getElementById('reg-password').value;

            if (!username || !email || password.length < 6) {
                authMessage.textContent = 'Please fill all fields. Password ≥ 6 chars.';
                authMessage.style.color = 'red';
                return;
            }

            const users = JSON.parse(localStorage.getItem('users') || '[]');
            if (users.find(u => u.username === username || u.email === email)) {
                authMessage.textContent = 'Username or email already exists!';
                authMessage.style.color = 'red';
                return;
            }

            users.push({ username, email, password });
            localStorage.setItem('users', JSON.stringify(users));
            authMessage.textContent = 'Registered successfully! Now login.';
            authMessage.style.color = 'green';
            switchToLogin();
        }

        function login() {
            const username = document.getElementById('login-username').value.trim();
            const password = document.getElementById('login-password').value;

            const users = JSON.parse(localStorage.getItem('users') || '[]');
            const user = users.find(u => u.username === username && u.password === password);

            if (user) {
                localStorage.setItem('currentUser', JSON.stringify(user));
                showMainApp(username);
            } else {
                authMessage.textContent = 'Invalid username or password!';
                authMessage.style.color = 'red';
            }
        }

        function logout() {
            localStorage.removeItem('currentUser');
            authSection.classList.remove('hidden');
            mainApp.classList.add('hidden');
            navMenu.classList.add('hidden');
            userGreeting.innerHTML = '';
            authMessage.textContent = '';
        }

        function showMainApp(username) {
            authSection.classList.add('hidden');
            mainApp.classList.remove('hidden');
            navMenu.classList.remove('hidden');
            userGreeting.innerHTML = `Welcome, <strong>${username}</strong>! `;
            userGreeting.appendChild(logoutBtn);
            showView(subjectsView);
            setActiveNav('nav-subjects');
            loadAnalytics(); // Refresh in case
        }

        function switchToRegister() {
            document.getElementById('login-form').classList.add('hidden');
            document.getElementById('register-form').classList.remove('hidden');
            authMessage.textContent = '';
        }

        function switchToLogin() {
            document.getElementById('register-form').classList.add('hidden');
            document.getElementById('login-form').classList.remove('hidden');
            authMessage.textContent = '';
        }

        // Event Listeners
        document.getElementById('login-btn').onclick = login;
        document.getElementById('register-btn').onclick = register;
        document.getElementById('show-register').onclick = switchToRegister;
        document.getElementById('show-login').onclick = switchToLogin;
        logoutBtn.onclick = logout;

        // Check if already logged in
        const currentUser = localStorage.getItem('currentUser');
        if (currentUser) {
            const user = JSON.parse(currentUser);
            showMainApp(user.username);
        }

        // =============== NAVIGATION ===============
        document.getElementById('nav-subjects').onclick = () => {
            showView(subjectsView);
            setActiveNav('nav-subjects');
        };

        document.getElementById('nav-analytics').onclick = () => {
            showView(analyticsSection);
            setActiveNav('nav-analytics');
            loadAnalytics();
        };

        document.getElementById('back-analytics-btn').onclick = () => {
            showView(subjectsView);
            setActiveNav('nav-subjects');
        };

        function setActiveNav(id) {
            document.querySelectorAll('nav button').forEach(b => b.classList.remove('active'));
            document.getElementById(id).classList.add('active');
        }

        function showView(view) {
            [subjectsView, examSection, analyticsSection].forEach(v => v.style.display = 'none');
            view.style.display = 'block';
        }

        // =============== EXAM FUNCTIONALITY ===============
        let timerInterval, timeLeft = 3600, currentSubject = '';

        document.getElementById('search-input').oninput = (e) => {
            const query = e.target.value.toLowerCase();
            document.querySelectorAll('.subject-card').forEach(card => {
                const text = card.textContent.toLowerCase();
                card.style.display = text.includes(query) ? 'block' : 'none';
            });
        };

        document.getElementById('subjects-container').onclick = (e) => {
            const card = e.target.closest('.subject-card');
            if (card) {
                currentSubject = card.dataset.subject;
                startExam(currentSubject);
            }
        };

        function startExam(subject) {
            showView(examSection);
            document.getElementById('exam-title').textContent = `${subject.charAt(0).toUpperCase() + subject.slice(1)} Exam - 50 Questions`;
            document.getElementById('back-btn').classList.add('hidden');
            document.getElementById('score').style.display = 'none';

            const form = document.getElementById('exam-form');
            form.innerHTML = '';
            questions[subject].forEach((q, i) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `<p><strong>${i+1}.</strong> ${q.q}</p>` +
                    q.options.map((opt, j) => `
                        <label class="option">
                            <input type="radio" name="q${i}" value="${j}">
                            ${String.fromCharCode(65 + j)}. ${opt}
                        </label>
                    `).join('');
                form.appendChild(div);
            });

            timeLeft = 3600;
            updateTimer();
            clearInterval(timerInterval);
            timerInterval = setInterval(() => {
                timeLeft--;
                updateTimer();
                if (timeLeft <= 0) submitExam(true);
            }, 1000);
        }

        function updateTimer() {
            const m = String(Math.floor(timeLeft / 60)).padStart(2, '0');
            const s = String(timeLeft % 60).padStart(2, '0');
            document.getElementById('timer').textContent = `Time Left: ${m}:${s}`;
        }

        document.getElementById('submit-btn').onclick = () => submitExam(false);

        function submitExam(timeUp = false) {
            clearInterval(timerInterval);

            let score = 0;
            questions[currentSubject].forEach((q, i) => {
                const selected = document.querySelector(`input[name="q${i}"]:checked`);
                if (selected && parseInt(selected.value) === q.ans) score++;
            });

            const percentage = Math.round((score / 50) * 100);

            // Save result
            const username = JSON.parse(localStorage.getItem('currentUser')).username;
            let results = JSON.parse(localStorage.getItem('examResults') || '{}');
            if (!results[username]) results[username] = {};
            if (!results[username][currentSubject]) results[username][currentSubject] = [];

            results[username][currentSubject].push({
                score, percentage, date: new Date().toLocaleDateString()
            });
            localStorage.setItem('examResults', JSON.stringify(results));

            // Show result
            document.getElementById('score').innerHTML = `
                <h3>Exam Submitted!</h3>
                <p>Your Score: <strong>${score}/50 (${percentage}%)</strong></p>
                ${timeUp ? '<p style="color:red;"><strong>Time Expired!</strong></p>' : ''}
            `;
            document.getElementById('score').style.display = 'block';
            document.getElementById('submit-btn').style.display = 'none';
            document.getElementById('back-btn').classList.remove('hidden');
            document.getElementById('exam-form').style.pointerEvents = 'none';
        }

        document.getElementById('back-btn').onclick = () => {
            showView(subjectsView);
            document.getElementById('submit-btn').style.display = 'block';
        };

        // =============== ANALYTICS ===============
        function loadAnalytics() {
            const username = JSON.parse(localStorage.getItem('currentUser')).username;
            const allResults = JSON.parse(localStorage.getItem('examResults') || '{}');
            const userResults = allResults[username] || {};

            let totalPercent = 0, totalExams = 0;
            const tbody = document.querySelector('#results-table tbody');
            tbody.innerHTML = '';

            Object.keys(questions).forEach(subj => {
                const attempts = userResults[subj] || [];
                if (attempts.length === 0) return;

                const percents = attempts.map(a => a.percentage);
                const best = Math.max(...percents);
                const avg = Math.round(percents.reduce((a,b) => a+b, 0) / percents.length);
                const latest = percents[percents.length - 1];

                totalPercent += percents.reduce((a,b) => a+b, 0);
                totalExams += percents.length;

                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${subj.charAt(0).toUpperCase() + subj.slice(1)}</td>
                    <td>${attempts.length}</td>
                    <td>${best}%</td>
                    <td>${avg}%</td>
                    <td>${latest}%</td>
                    <td><div class="progress-bar"><div class="progress-fill" style="width:${avg}%"></div></div></td>
                `;
                tbody.appendChild(row);
            });

            const overallAvg = totalExams > 0 ? Math.round(totalPercent / totalExams) : 0;
            document.getElementById('avg-score').textContent = overallAvg + '%';
            document.getElementById('exams-taken').textContent = totalExams;
            document.getElementById('overall-progress').style.width = overallAvg + '%';
        }
    </script>


</body>
</html>
