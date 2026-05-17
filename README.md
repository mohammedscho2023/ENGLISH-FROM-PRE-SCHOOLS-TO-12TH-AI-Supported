<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>English Hub | Preschool + Grades 1-12</title>
    <style>
        * { box-sizing: border-box; user-select: none; }
        body {
            font-family: 'Segoe UI', 'Comic Neue', system-ui, sans-serif;
            background: #fef9e6;
            margin: 0;
            padding: 20px;
            transition: 0.3s;
        }
        body.dark {
            background: #0f172a;
            color: #e2e8f0;
        }
        .app {
            max-width: 1400px;
            margin: 0 auto;
        }
        header {
            background: #ffb347;
            padding: 1rem 2rem;
            border-radius: 2rem;
            color: #1f3e48;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 1.5rem;
        }
        .logo { font-size: 1.8rem; font-weight: bold; }
        .controls { display: flex; gap: 1rem; align-items: center; flex-wrap: wrap; }
        button, select, input {
            padding: 0.5rem 1rem;
            border-radius: 2rem;
            border: none;
            background: white;
            font-weight: bold;
            cursor: pointer;
        }
        button { background: #2c7da0; color: white; }
        .search-box { display: flex; gap: 0.5rem; align-items: center; }
        .search-box input { width: 250px; border: 1px solid #ccc; }
        .stats { font-weight: bold; background: white; padding: 0.5rem 1rem; border-radius: 2rem; }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 1.2rem;
        }
        .card {
            background: white;
            border-radius: 1.5rem;
            padding: 1rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            transition: 0.2s;
            border: 1px solid #e2e8f0;
        }
        body.dark .card { background: #1e293b; border-color: #334155; }
        .card:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,0.15); }
        .card h3 { margin: 0 0 0.5rem 0; font-size: 1.2rem; }
        .card p { margin: 0.3rem 0; font-size: 0.85rem; color: #4a5568; }
        body.dark .card p { color: #cbd5e1; }
        .card .category { display: inline-block; background: #e2e8f0; border-radius: 2rem; padding: 0.2rem 0.7rem; font-size: 0.7rem; margin-top: 0.5rem; }
        body.dark .card .category { background: #334155; }
        .card a { text-decoration: none; display: inline-block; margin-top: 0.8rem; color: #2c7da0; font-weight: bold; }
        .favorite-btn { background: none; border: none; font-size: 1.2rem; cursor: pointer; padding: 0; margin-left: 0.5rem; }
        .interactive-area, .grade-area {
            background: white;
            border-radius: 1.5rem;
            padding: 1.2rem;
            margin-bottom: 2rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        body.dark .interactive-area, body.dark .grade-area { background: #1e293b; }
        .letter-grid { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.5rem; margin: 1rem 0; }
        .letter-btn {
            width: 60px;
            height: 60px;
            background: #ffb347;
            border-radius: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
            transition: 0.1s;
            color: #1f3e48;
        }
        .letter-btn:hover { transform: scale(1.05); background: #ff9f1a; }
        .word-builder { margin-top: 1rem; text-align: center; }
        .word-builder input { width: 200px; margin-right: 0.5rem; }
        .grade-selector { margin-bottom: 1rem; text-align: center; }
        .grade-selector select { font-size: 1rem; padding: 0.3rem 1rem; }
        .lesson-card { background: #f8fafc; border-radius: 1rem; padding: 1rem; margin-top: 1rem; }
        body.dark .lesson-card { background: #0f172a; }
        .exercise-option { display: block; margin: 0.5rem 0; }
        .quiz-question { margin: 1rem 0; padding: 0.5rem; background: #e2e8f0; border-radius: 1rem; }
        body.dark .quiz-question { background: #334155; }
        @media (max-width: 700px) { .grid { grid-template-columns: 1fr; } .letter-btn { width: 45px; height: 45px; font-size: 1.5rem; } }
    </style>
</head>
<body>
<div class="app">
    <header>
        <div class="logo">🇬🇧 English Hub | Preschool + Grades 1-12</div>
        <div class="controls">
            <div class="search-box">
                <input type="text" id="searchInput" placeholder="Search sites...">
            </div>
            <div class="category-filter">
                <select id="categorySelect">
                    <option value="all">All Categories</option>
                    <option value="Interactive Games">🎮 Interactive Games</option>
                    <option value="Storybooks">📚 Storybooks</option>
                    <option value="Listening & Songs">🎧 Listening & Songs</option>
                    <option value="Phonics & Alphabet">🔤 Phonics & Alphabet</option>
                    <option value="Writing & Letter Formation">✏️ Writing & Letter Formation</option>
                    <option value="Printable Resources">🎨 Printable Resources</option>
                    <option value="Content & Subjects">🌍 Content & Subjects</option>
                    <option value="Official Portals">🏫 Official Portals</option>
                    <option value="Ethiopian Resources (English)">🇪🇹 Ethiopian Resources</option>
                    <option value="Hands‑On Activities">🖍️ Hands‑On Activities</option>
                    <option value="Educational Videos">📺 Educational Videos</option>
                </select>
            </div>
            <div class="stats">
                <span id="resultCount">0</span> resources
            </div>
            <button id="darkModeToggle">🌓 Dark Mode</button>
        </div>
    </header>

    <!-- Preschool Interactive Area -->
    <div class="interactive-area">
        <h2>🔤 Preschool: Learn Letters & Build Words</h2>
        <div class="letter-grid" id="letterGrid"></div>
        <div class="word-builder">
            <input type="text" id="wordInput" placeholder="Type a word..." />
            <button id="submitWord">✨ Earn a Star</button>
            <div id="wordMessage" style="margin-top: 0.5rem;"></div>
            <div>⭐ Stars: <span id="starCount">0</span> | 🧱 Building Points: <span id="pointCount">0</span></div>
        </div>
    </div>

    <!-- Grades 1-12 Section -->
    <div class="grade-area">
        <h2>📚 Grades 1-12 English Lessons</h2>
        <div class="grade-selector">
            <label>Select Grade: </label>
            <select id="gradeSelect">
                <option value="1">Grade 1</option><option value="2">Grade 2</option><option value="3">Grade 3</option>
                <option value="4">Grade 4</option><option value="5">Grade 5</option><option value="6">Grade 6</option>
                <option value="7">Grade 7</option><option value="8">Grade 8</option><option value="9">Grade 9</option>
                <option value="10">Grade 10</option><option value="11">Grade 11</option><option value="12">Grade 12</option>
            </select>
            <button id="refreshLesson">Refresh Lesson</button>
        </div>
        <div id="lessonContainer"></div>
        <div id="quizContainer"></div>
        <div id="gradeFeedback"></div>
        <div>🏆 Grade Points: <span id="gradePoints">0</span> | 🎓 Lessons Completed: <span id="lessonsCompleted">0</span></div>
    </div>

    <!-- Resource Library Grid -->
    <div class="grid" id="sitesGrid"></div>
</div>

<script>
    // ======================= SITES DATA (ENGLISH ONLY) =======================
    const sitesData = [
        // Ethiopian Resources
        { name: "National Academic Digital Library of Ethiopia", url: "http://www.ndl.ethernet.edu.et/", category: "Ethiopian Resources (English)", desc: "Thousands of free English textbooks, articles, and learning materials." },
        { name: "Atenu E‑Learning (Ethiopia)", url: "https://atenu.org/", category: "Ethiopian Resources (English)", desc: "English courses for preschool to grade 12, plus exam prep." },
        { name: "Afaan Oromo English Dictionary", url: "https://www.afaanoromoenglish.com/", category: "Ethiopian Resources (English)", desc: "Bilingual English‑Afaan Oromo dictionary for vocabulary building." },
        { name: "Ethiopian English Kids (YouTube)", url: "https://www.youtube.com/channel/UC7rM6C1s8eH7hQZbJgDv8nQ", category: "Ethiopian Resources (English)", desc: "Bilingual Amharic‑English lessons, songs, and stories." },
        { name: "Speak English for Ethiopians (App)", url: "https://play.google.com/store/apps/details?id=com.ethio.english", category: "Ethiopian Resources (English)", desc: "Free app to learn English with Amharic support." },
        { name: "Ethiopian English Bot (Telegram)", url: "https://t.me/EthiopianEnglishBot", category: "Ethiopian Resources (English)", desc: "AI‑powered Telegram bot for English learning with translations." },
        { name: "Ethiopian Folktales in English", url: "https://www.worldoftales.com/Asian_folktales/Ethiopian_folktales.html", category: "Ethiopian Resources (English)", desc: "Traditional Ethiopian stories in English." },
        // Hands-On Activities
        { name: "ABCmouse Worksheets", url: "https://www.abcmouse.com/learn/printables-and-worksheets", category: "Hands‑On Activities", desc: "80+ free printable English worksheets." },
        { name: "123 Kids Fun Arts & Crafts", url: "https://123kidsfun.com", category: "Hands‑On Activities", desc: "Creative drawing, coloring, and craft activities." },
        { name: "Twinkl Crafts", url: "https://www.twinkl.com", category: "Hands‑On Activities", desc: "English instructions for handprint crafts, coloring pages." },
        // Educational Videos
        { name: "Cocomelon", url: "https://www.youtube.com/channel/UCbCmjCuTUZos6Inko4u57UQ", category: "Educational Videos", desc: "English nursery rhymes & songs." },
        { name: "Super Simple Songs", url: "https://www.youtube.com/user/SuperSimpleSongs", category: "Educational Videos", desc: "Clear, slow pronunciation English songs." },
        { name: "Alphablocks", url: "https://www.youtube.com/@officialalphablocks", category: "Educational Videos", desc: "Phonics learning through songs." },
        { name: "National Geographic Kids", url: "https://www.youtube.com/@natgeokids", category: "Educational Videos", desc: "English science, nature, and animal videos." },
        // Interactive Games
        { name: "Starfall", url: "https://www.starfall.com", category: "Interactive Games", desc: "Phonics and reading activities." },
        { name: "PBS Kids", url: "https://pbskids.org", category: "Interactive Games", desc: "English games with favorite characters." },
        { name: "ABCmouse", url: "https://www.abcmouse.com", category: "Interactive Games", desc: "8,500+ English activities." },
        { name: "ABCya", url: "https://www.abcya.com", category: "Interactive Games", desc: "Teacher‑developed English games for pre‑K to 2nd grade." },
        { name: "Khan Academy Kids", url: "https://learn.khanacademy.org/khan-academy-kids/", category: "Interactive Games", desc: "100% free, ad‑free English learning app." },
        { name: "Duolingo ABC", url: "https://www.duolingo.com/abc", category: "Interactive Games", desc: "English letter formation and early reading." },
        // Storybooks
        { name: "Storyline Online", url: "https://www.storylineonline.net", category: "Storybooks", desc: "Actors read English children's books." },
        { name: "Oxford Owl", url: "https://www.oxfordowl.co.uk", category: "Storybooks", desc: "Free English e‑books (register)." },
        { name: "Storyberries", url: "https://www.storyberries.com", category: "Storybooks", desc: "Free English picture books with audio." },
        { name: "Free Kids Books", url: "https://freekidsbooks.org", category: "Storybooks", desc: "Free downloadable English books." },
        // Listening & Songs
        { name: "Super Simple Songs", url: "https://supersimple.com/songs", category: "Listening & Songs", desc: "Animated English music videos." },
        { name: "Dream English Kids", url: "https://www.dreamenglish.com", category: "Listening & Songs", desc: "Catchy English songs for vocabulary." },
        { name: "The Singing Walrus", url: "https://www.thesingingwalrus.com", category: "Listening & Songs", desc: "Upbeat English learning songs." },
        // Official Portals
        { name: "BBC Learning English – Kids", url: "https://www.bbc.co.uk/learningenglish", category: "Official Portals", desc: "Animated English stories and songs." },
        { name: "British Council – LearnEnglish Kids", url: "https://learnenglishkids.britishcouncil.org", category: "Official Portals", desc: "English grammar, vocabulary, listening." },
        { name: "Oxford Owl", url: "https://www.oxfordowl.co.uk", category: "Official Portals", desc: "Free English e‑books and phonics." },
        { name: "Reading Rockets", url: "https://www.readingrockets.org", category: "Official Portals", desc: "PBS English literacy resources." },
        { name: "CommonLit", url: "https://www.commonlit.org", category: "Official Portals", desc: "Free English reading passages (grades K‑1)." }
    ];

    // ========== PRESCHOOL LETTER & WORD BUILDER ==========
    let stars = 0, points = 0;
    const letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split('');
    function updateStats() {
        document.getElementById("starCount").innerText = stars;
        document.getElementById("pointCount").innerText = points;
        localStorage.setItem("hubStars", stars);
        localStorage.setItem("hubPoints", points);
    }
    function loadStats() {
        stars = parseInt(localStorage.getItem("hubStars") || "0");
        points = parseInt(localStorage.getItem("hubPoints") || "0");
        updateStats();
    }
    function speakLetter(letter) {
        const utterance = new SpeechSynthesisUtterance(letter);
        utterance.lang = "en-US";
        utterance.rate = 0.7;
        speechSynthesis.cancel();
        speechSynthesis.speak(utterance);
    }
    function renderLetters() {
        const container = document.getElementById("letterGrid");
        container.innerHTML = letters.map(letter => `<div class="letter-btn" data-letter="${letter}">${letter}</div>`).join('');
        document.querySelectorAll(".letter-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                const l = btn.dataset.letter;
                speakLetter(l);
                const key = `letter_hub_${l}`;
                if(!localStorage.getItem(key)) {
                    localStorage.setItem(key, "true");
                    stars++; points++;
                    updateStats();
                    document.getElementById("wordMessage").innerHTML = `🎉 You learned letter ${l}! +1 star, +1 block.`;
                    setTimeout(() => document.getElementById("wordMessage").innerHTML = "", 2000);
                }
            });
        });
    }
    document.getElementById("submitWord").addEventListener("click", () => {
        const word = document.getElementById("wordInput").value.trim().toUpperCase();
        if(!word || word.length < 2) { document.getElementById("wordMessage").innerHTML = word ? "Please enter at least 2 letters." : "Type a word."; return; }
        const wordKey = `word_hub_${word}`;
        if(!localStorage.getItem(wordKey)) {
            localStorage.setItem(wordKey, "true");
            const pointsEarned = Math.min(word.length, 20);
            stars += Math.floor(pointsEarned / 5) + 1;
            points += pointsEarned;
            updateStats();
            document.getElementById("wordMessage").innerHTML = `✅ "${word}" submitted! +${pointsEarned} points, +${Math.floor(pointsEarned/5)+1} stars.`;
        } else {
            document.getElementById("wordMessage").innerHTML = `⚠️ You already submitted "${word}". Try a new word!`;
        }
        document.getElementById("wordInput").value = "";
        setTimeout(() => document.getElementById("wordMessage").innerHTML = "", 3000);
    });

    // ========== GRADES 1-12 CONTENT (FULL CURRICULUM) ==========
    const gradeLessons = {
        1: [
            { topic: "Nouns (People, Places, Things)", content: "A noun names a person, place, or thing. Example: teacher, school, pencil.", exercise: { type: "mc", question: "Which word is a noun?", options: ["run", "happy", "dog"], correct: 2 } },
            { topic: "Verbs (Action Words)", content: "A verb shows action. Example: jump, eat, play.", exercise: { type: "mc", question: "Which word is a verb?", options: ["cat", "slow", "run"], correct: 2 } },
            { topic: "Capital Letters", content: "Always capitalize the first letter of a sentence and names.", exercise: { type: "fill", question: "Capitalize: 'i like apples.'", correct: "I like apples." } }
        ],
        2: [
            { topic: "Adjectives", content: "Adjectives describe nouns. Example: big dog, red apple.", exercise: { type: "mc", question: "Which word is an adjective?", options: ["run", "beautiful", "tree"], correct: 1 } },
            { topic: "Sentence Structure", content: "Every sentence needs a subject and a verb. Example: The cat sleeps.", exercise: { type: "mc", question: "What is the subject in 'The dog barks.'?", options: ["dog", "barks", "the"], correct: 0 } },
            { topic: "Punctuation", content: "Use a period for statements and a question mark for questions.", exercise: { type: "fill", question: "Add punctuation: 'What is your name'", correct: "What is your name?" } }
        ],
        3: [
            { topic: "Present Tense Verbs", content: "Present tense shows action happening now. Example: I walk, she walks.", exercise: { type: "mc", question: "Which is correct: She ___ to school.", options: ["go", "goes", "going"], correct: 1 } },
            { topic: "Past Tense Verbs", content: "Past tense shows action already happened. Add -ed for regular verbs. Example: walked, jumped.", exercise: { type: "fill", question: "Change 'play' to past tense.", correct: "played" } },
            { topic: "Compound Sentences", content: "Join two sentences with 'and' or 'but'. Example: I like cats, but I don't like dogs.", exercise: { type: "mc", question: "Which is a compound sentence?", options: ["I ran fast.", "I ran fast and I won.", "Running is fun."], correct: 1 } }
        ],
        4: [
            { topic: "Irregular Verbs", content: "Some verbs don't follow the -ed rule. Example: go→went, eat→ate.", exercise: { type: "mc", question: "What is the past tense of 'go'?", options: ["goed", "went", "gone"], correct: 1 } },
            { topic: "Adverbs", content: "Adverbs describe verbs. Example: runs quickly, speaks softly.", exercise: { type: "fill", question: "Add an adverb: 'She sings ___'", correct: "beautifully" } },
            { topic: "Pronouns", content: "Pronouns replace nouns (he, she, it, they, we).", exercise: { type: "mc", question: "Replace 'Mary' with a pronoun: Mary is happy.", options: ["He", "She", "It"], correct: 1 } }
        ],
        5: [
            { topic: "Prepositions", content: "Prepositions show position (in, on, under, between).", exercise: { type: "fill", question: "Fill in: The book is ___ the table.", correct: "on" } },
            { topic: "Conjunctions", content: "Conjunctions join words or sentences (and, but, or, so).", exercise: { type: "mc", question: "Which conjunction fits? I wanted to play, ___ it was raining.", options: ["and", "but", "so"], correct: 1 } },
            { topic: "Subject-Verb Agreement", content: "Singular subjects take singular verbs. Example: He runs. They run.", exercise: { type: "mc", question: "Correct: The dog ___ barking.", options: ["is", "are", "am"], correct: 0 } }
        ],
        6: [
            { topic: "Active and Passive Voice", content: "Active: subject does action. Passive: action done to subject.", exercise: { type: "mc", question: "Which is passive voice?", options: ["The boy kicked the ball.", "The ball was kicked by the boy.", "The boy is kicking."], correct: 1 } },
            { topic: "Direct and Indirect Speech", content: "Direct speech quotes exact words. Indirect reports without quotes.", exercise: { type: "fill", question: "Change to indirect: He said, 'I am tired.'", correct: "He said he was tired." } },
            { topic: "Figurative Language", content: "Similes (like/as) and metaphors (is/are) compare things.", exercise: { type: "mc", question: "Which is a simile?", options: ["Time is a thief.", "Her smile is bright like the sun.", "The wind howled."], correct: 1 } }
        ],
        7: [
            { topic: "Clauses and Phrases", content: "A clause has a subject and verb; a phrase does not.", exercise: { type: "mc", question: "Which is a clause?", options: ["running fast", "when she arrived", "under the table"], correct: 1 } },
            { topic: "Complex Sentences", content: "A complex sentence has an independent and dependent clause.", exercise: { type: "fill", question: "Add a dependent clause: '___ I will call you.'", correct: "If I finish early" } },
            { topic: "Tenses Review", content: "Simple, continuous, perfect tenses.", exercise: { type: "mc", question: "Which sentence is present perfect?", options: ["I ate.", "I have eaten.", "I am eating."], correct: 1 } }
        ],
        8: [
            { topic: "Conditional Sentences", content: "If…then statements (zero, first, second conditional).", exercise: { type: "fill", question: "Complete: If it rains, we ___ stay inside.", correct: "will" } },
            { topic: "Modal Verbs", content: "can, could, may, might, must, should, would.", exercise: { type: "mc", question: "Which modal shows ability?", options: ["must", "can", "should"], correct: 1 } },
            { topic: "Reported Speech (Advanced)", content: "Reporting questions and commands.", exercise: { type: "fill", question: "Report: 'Where do you live?' He asked ___", correct: "where I lived" } }
        ],
        9: [
            { topic: "Essay Structure", content: "Introduction, body paragraphs, conclusion. Thesis statement.", exercise: { type: "mc", question: "Where is the thesis usually found?", options: ["Conclusion", "Introduction", "Body paragraph"], correct: 1 } },
            { topic: "Literary Devices", content: "Alliteration, personification, hyperbole.", exercise: { type: "fill", question: "Identify device: 'The wind whispered.'", correct: "personification" } },
            { topic: "Summarizing and Paraphrasing", content: "Restate main ideas in your own words.", exercise: { type: "mc", question: "Paraphrasing means:", options: ["Copying word for word", "Rewriting in your own words", "Shortening a text"], correct: 1 } }
        ],
        10: [
            { topic: "Argumentative Writing", content: "Claim, evidence, counterclaim, rebuttal.", exercise: { type: "mc", question: "What is a counterclaim?", options: ["Opposing viewpoint", "Supporting evidence", "Conclusion"], correct: 0 } },
            { topic: "Citation and Plagiarism", content: "Give credit to sources. Use quotation marks and citations.", exercise: { type: "fill", question: "Using someone else's words without credit is called ___", correct: "plagiarism" } },
            { topic: "Tone and Mood", content: "Tone = author's attitude; mood = reader's feeling.", exercise: { type: "mc", question: "A story about a haunted house likely has a ___ mood.", options: ["joyful", "frightening", "boring"], correct: 1 } }
        ],
        11: [
            { topic: "Advanced Grammar: Subjunctive", content: "Expresses wishes or hypotheticals. Example: I wish I were taller.", exercise: { type: "fill", question: "Correct: I wish I ___ there.", correct: "were" } },
            { topic: "Rhetorical Devices", content: "Ethos, pathos, logos – persuasion techniques.", exercise: { type: "mc", question: "Which appeals to emotion?", options: ["Ethos", "Pathos", "Logos"], correct: 1 } },
            { topic: "Literary Analysis", content: "Analyze theme, character, plot, symbolism.", exercise: { type: "fill", question: "The underlying message of a story is its ___.", correct: "theme" } }
        ],
        12: [
            { topic: "SAT/ACT Prep: Reading Comprehension", content: "Strategies for standardized tests.", exercise: { type: "mc", question: "When taking a reading test, you should:", options: ["Read questions first", "Read passage first then questions", "Skim everything"], correct: 0 } },
            { topic: "College Application Essays", content: "Personal narrative, unique voice, authentic story.", exercise: { type: "fill", question: "A good college essay should be ___ and ___.", correct: "authentic personal" } },
            { topic: "Research Papers", content: "Thesis, outline, literature review, citations.", exercise: { type: "mc", question: "Which citation style is common for humanities?", options: ["APA", "MLA", "Chicago"], correct: 1 } }
        ]
    };

    let gradePoints = 0, lessonsCompleted = 0, currentLesson = null;
    let currentQuiz = null;

    function loadGradeData() {
        const grade = document.getElementById("gradeSelect").value;
        const lessons = gradeLessons[grade];
        if(!lessons) return;
        const completedKey = `grade_${grade}_lessons`;
        lessonsCompleted = parseInt(localStorage.getItem(completedKey) || "0");
        gradePoints = parseInt(localStorage.getItem(`grade_${grade}_points`) || "0");
        document.getElementById("gradePoints").innerText = gradePoints;
        document.getElementById("lessonsCompleted").innerText = lessonsCompleted;
        const lessonIndex = lessonsCompleted % lessons.length;
        currentLesson = lessons[lessonIndex];
        renderLesson();
        generateQuiz(grade);
    }

    function renderLesson() {
        const container = document.getElementById("lessonContainer");
        if(!currentLesson) return;
        let exerciseHtml = "";
        if(currentLesson.exercise.type === "mc") {
            exerciseHtml = `
                <div><strong>Exercise:</strong> ${currentLesson.exercise.question}</div>
                <div class="exercise-option">${currentLesson.exercise.options.map((opt, idx) => `<label><input type="radio" name="lessonEx" value="${idx}"> ${opt}</label><br>`).join('')}</div>
                <button id="checkLessonBtn">Check Answer</button>
            `;
        } else if(currentLesson.exercise.type === "fill") {
            exerciseHtml = `
                <div><strong>Exercise:</strong> ${currentLesson.exercise.question}</div>
                <input type="text" id="fillAnswer" placeholder="Type your answer" style="width:80%">
                <button id="checkLessonBtn">Check Answer</button>
            `;
        }
        container.innerHTML = `
            <div class="lesson-card">
                <h3>📖 Topic: ${currentLesson.topic}</h3>
                <p>${currentLesson.content}</p>
                ${exerciseHtml}
                <div id="lessonFeedback"></div>
            </div>
        `;
        document.getElementById("checkLessonBtn")?.addEventListener("click", () => checkLessonExercise());
    }

    function checkLessonExercise() {
        let userAnswer = "", isCorrect = false;
        if(currentLesson.exercise.type === "mc") {
            const selected = document.querySelector('input[name="lessonEx"]:checked');
            if(!selected) { document.getElementById("lessonFeedback").innerHTML = "Please select an answer."; return; }
            const idx = parseInt(selected.value);
            userAnswer = currentLesson.exercise.options[idx];
            isCorrect = (idx === currentLesson.exercise.correct);
        } else if(currentLesson.exercise.type === "fill") {
            userAnswer = document.getElementById("fillAnswer").value.trim().toLowerCase();
            isCorrect = (userAnswer === currentLesson.exercise.correct.toLowerCase());
        }
        if(isCorrect) {
            const grade = document.getElementById("gradeSelect").value;
            const completedKey = `grade_${grade}_lessons`;
            lessonsCompleted = parseInt(localStorage.getItem(completedKey) || "0") + 1;
            localStorage.setItem(completedKey, lessonsCompleted);
            gradePoints += 10;
            localStorage.setItem(`grade_${grade}_points`, gradePoints);
            document.getElementById("gradePoints").innerText = gradePoints;
            document.getElementById("lessonsCompleted").innerText = lessonsCompleted;
            document.getElementById("lessonFeedback").innerHTML = "✅ Correct! +10 grade points. Lesson completed!";
            setTimeout(() => loadGradeData(), 1500);
        } else {
            document.getElementById("lessonFeedback").innerHTML = `❌ Incorrect. Correct answer: ${currentLesson.exercise.correct}`;
        }
    }

    function generateQuiz(grade) {
        const gradeNum = parseInt(grade);
        let questions = [];
        if(gradeNum <= 2) {
            questions = [
                { text: "What is a noun?", options: ["Action word", "Person/place/thing", "Describing word"], correct: 1 },
                { text: "Which word is a verb?", options: ["cat", "run", "happy"], correct: 1 },
                { text: "Choose the correct sentence:", options: ["i like dogs", "I like dogs", "I like dogs."], correct: 1 }
            ];
        } else if(gradeNum <= 4) {
            questions = [
                { text: "Past tense of 'eat'?", options: ["eated", "ate", "eaten"], correct: 1 },
                { text: "Which is an adverb?", options: ["quickly", "beautiful", "table"], correct: 0 },
                { text: "Correct: She ___ to school every day.", options: ["go", "goes", "going"], correct: 1 }
            ];
        } else if(gradeNum <= 6) {
            questions = [
                { text: "Active voice: 'The cake was baked by mom.' – change to active.", options: ["Mom baked the cake.", "The cake baked mom.", "Baked cake mom."], correct: 0 },
                { text: "Identify the simile: 'Her eyes sparkled like diamonds.'", options: ["eyes", "sparkled", "like diamonds"], correct: 2 },
                { text: "Which conjunction shows contrast?", options: ["and", "but", "so"], correct: 1 }
            ];
        } else if(gradeNum <= 8) {
            questions = [
                { text: "Conditional: 'If I ___ you, I would study.'", options: ["was", "were", "am"], correct: 1 },
                { text: "Reported speech: 'I am happy.' He said ___", options: ["he is happy", "he was happy", "I am happy"], correct: 1 },
                { text: "Modal for advice:", options: ["must", "can", "should"], correct: 2 }
            ];
        } else {
            questions = [
                { text: "Literary device: 'The stars danced in the sky.'", options: ["simile", "personification", "hyperbole"], correct: 1 },
                { text: "What is a counterclaim?", options: ["Supporting evidence", "Opposing viewpoint", "Conclusion"], correct: 1 },
                { text: "Which citation style is used in humanities?", options: ["APA", "MLA", "Chicago"], correct: 1 }
            ];
        }
        currentQuiz = questions;
        let quizHtml = `<h3>📝 Quick Quiz (${questions.length} questions)</h3>`;
        questions.forEach((q, idx) => {
            quizHtml += `
                <div class="quiz-question">
                    <p><strong>${idx+1}. ${q.text}</strong></p>
                    ${q.options.map((opt, optIdx) => `<label><input type="radio" name="quiz${idx}" value="${optIdx}"> ${opt}</label><br>`).join('')}
                </div>
            `;
        });
        quizHtml += `<button id="submitQuizBtn">Submit Quiz</button><div id="quizFeedback"></div>`;
        document.getElementById("quizContainer").innerHTML = quizHtml;
        document.getElementById("submitQuizBtn").addEventListener("click", () => submitQuiz());
    }

    function submitQuiz() {
        let score = 0;
        currentQuiz.forEach((q, idx) => {
            const selected = document.querySelector(`input[name="quiz${idx}"]:checked`);
            if(selected && parseInt(selected.value) === q.correct) score++;
        });
        const grade = document.getElementById("gradeSelect").value;
        const quizKey = `grade_${grade}_quiz_score`;
        const bestScore = Math.max(parseInt(localStorage.getItem(quizKey) || "0"), score);
        localStorage.setItem(quizKey, bestScore);
        const pointsGained = score * 5;
        gradePoints += pointsGained;
        localStorage.setItem(`grade_${grade}_points`, gradePoints);
        document.getElementById("gradePoints").innerText = gradePoints;
        document.getElementById("quizFeedback").innerHTML = `You scored ${score}/${currentQuiz.length}. Best: ${bestScore}/${currentQuiz.length}. +${pointsGained} grade points!`;
    }

    // ========== RESOURCE LIBRARY ==========
    let favoriteUrls = JSON.parse(localStorage.getItem("favSitesHub") || "[]");
    function saveFavorites() { localStorage.setItem("favSitesHub", JSON.stringify(favoriteUrls)); }
    function toggleFavorite(url, btnElement) {
        const idx = favoriteUrls.indexOf(url);
        if(idx === -1) { favoriteUrls.push(url); btnElement.textContent = "❤️"; }
        else { favoriteUrls.splice(idx, 1); btnElement.textContent = "🤍"; }
        saveFavorites();
        renderSites();
    }
    function renderSites() {
        const searchTerm = document.getElementById("searchInput").value.toLowerCase();
        const category = document.getElementById("categorySelect").value;
        const filtered = sitesData.filter(site => {
            const matchSearch = site.name.toLowerCase().includes(searchTerm) || site.desc.toLowerCase().includes(searchTerm);
            const matchCategory = category === "all" || site.category === category;
            return matchSearch && matchCategory;
        });
        document.getElementById("resultCount").innerText = filtered.length;
        const container = document.getElementById("sitesGrid");
        container.innerHTML = filtered.map(site => {
            const isFav = favoriteUrls.includes(site.url);
            return `
                <div class="card">
                    <h3>${site.name} <button class="favorite-btn" data-url="${site.url}">${isFav ? "❤️" : "🤍"}</button></h3>
                    <p>${site.desc}</p>
                    <span class="category">${site.category}</span>
                    <div><a href="${site.url}" target="_blank" rel="noopener noreferrer">Visit Website →</a></div>
                </div>
            `;
        }).join('');
        document.querySelectorAll(".favorite-btn").forEach(btn => {
            const url = btn.dataset.url;
            btn.addEventListener("click", (e) => { e.stopPropagation(); toggleFavorite(url, btn); });
        });
    }

    // ========== DARK MODE & EVENT LISTENERS ==========
    document.getElementById("darkModeToggle").addEventListener("click", () => {
        document.body.classList.toggle("dark");
        localStorage.setItem("darkModeHub", document.body.classList.contains("dark"));
    });
    if(localStorage.getItem("darkModeHub") === "true") document.body.classList.add("dark");
    document.getElementById("searchInput").addEventListener("input", renderSites);
    document.getElementById("categorySelect").addEventListener("change", renderSites);
    document.getElementById("gradeSelect").addEventListener("change", () => loadGradeData());
    document.getElementById("refreshLesson").addEventListener("click", () => loadGradeData());

    // ========== INITIALIZE ==========
    loadStats();
    renderLetters();
    renderSites();
    loadGradeData();
</script>
</body>
</html>
