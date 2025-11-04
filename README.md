<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Everyday English Words & Expressions</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        .translation {
            color: #4a6fa5;
            font-weight: bold;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Everyday English Words & Expressions</h1>
            <p>Test your knowledge of these English terms!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>unique</h3>
                    <p><strong>Definition:</strong> Being the only one of its kind; unlike anything else.</p>
                    <p><strong>Usage:</strong> Describes something that is special, original, or one-of-a-kind.</p>
                    <p class="example"><strong>Example:</strong> "Each snowflake has a unique pattern that is different from all others."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>argue</h3>
                    <p><strong>Definition:</strong> To exchange opposing viewpoints; to dispute or debate.</p>
                    <p><strong>Usage:</strong> Can refer to both constructive discussions and heated disagreements.</p>
                    <p class="example"><strong>Example:</strong> "The couple would often argue about how to spend their money."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>share</h3>
                    <p><strong>Definition:</strong> To have or use something jointly with others; to divide and distribute.</p>
                    <p><strong>Usage:</strong> Can refer to physical objects, information, or experiences.</p>
                    <p class="example"><strong>Example:</strong> "Good friends share both happy moments and difficult times."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>enormous</h3>
                    <p><strong>Definition:</strong> Very large in size, quantity, or extent.</p>
                    <p><strong>Usage:</strong> Emphasizes exceptional size or scale.</p>
                    <p class="example"><strong>Example:</strong> "The elephant was an enormous animal, towering over the other creatures."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>hard</h3>
                    <p><strong>Definition:</strong> Solid, firm, and resistant to pressure; difficult to do or understand.</p>
                    <p><strong>Usage:</strong> Can describe physical properties or level of difficulty.</p>
                    <p class="example"><strong>Example:</strong> "The math test was so hard that many students struggled to complete it."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>treat</h3>
                    <p><strong>Definition:</strong> To behave toward or deal with in a certain way.</p>
                    <p><strong>Italian Translation:</strong> <span class="translation">trattare</span></p>
                    <p><strong>Usage:</strong> Describes how someone interacts with others or handles situations.</p>
                    <p class="example"><strong>Example:</strong> "You should always treat others with kindness and respect."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>confident</h3>
                    <p><strong>Definition:</strong> Feeling or showing certainty about something; self-assured.</p>
                    <p><strong>Usage:</strong> Describes a person's belief in their abilities or a positive outcome.</p>
                    <p class="example"><strong>Example:</strong> "She felt confident about her presentation after practicing for weeks."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>from now on</h3>
                    <p><strong>Definition:</strong> Starting at this moment and continuing into the future.</p>
                    <p><strong>Usage:</strong> Indicates a change in behavior or situation that will persist.</p>
                    <p class="example"><strong>Example:</strong> "From now on, I'm going to exercise every morning before work."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>how did it go</h3>
                    <p><strong>Definition:</strong> A question asking about the outcome or success of an event or activity.</p>
                    <p><strong>Usage:</strong> Informal way to inquire about someone's experience.</p>
                    <p class="example"><strong>Example:</strong> "You had your job interview today? How did it go?"</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>few</h3>
                    <p><strong>Definition:</strong> A small number of; not many.</p>
                    <p><strong>Usage:</strong> Used with countable nouns to indicate a small quantity.</p>
                    <p class="example"><strong>Example:</strong> "Only a few people showed up to the meeting because of the bad weather."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>hometown</h3>
                    <p><strong>Definition:</strong> The town or city where a person was born or grew up.</p>
                    <p><strong>Usage:</strong> Refers to one's place of origin or childhood residence.</p>
                    <p class="example"><strong>Example:</strong> "Even though I live in a big city now, I still visit my hometown every summer."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>reason</h3>
                    <p><strong>Definition:</strong> A cause, explanation, or justification for an action or event.</p>
                    <p><strong>Usage:</strong> Explains why something happened or why someone did something.</p>
                    <p class="example"><strong>Example:</strong> "The reason I'm late is that my car wouldn't start this morning."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">unique</span>
                    <span class="word-option">argue</span>
                    <span class="word-option">share</span>
                    <span class="word-option">enormous</span>
                    <span class="word-option">hard</span>
                    <span class="word-option">treat</span>
                    <span class="word-option">confident</span>
                    <span class="word-option">from now on</span>
                    <span class="word-option">how did it go</span>
                    <span class="word-option">few</span>
                    <span class="word-option">hometown</span>
                    <span class="word-option">reason</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="unique" onclick="selectMatch(this)">unique</div>
                    <div class="match-item" data-word="argue" onclick="selectMatch(this)">argue</div>
                    <div class="match-item" data-word="share" onclick="selectMatch(this)">share</div>
                    <div class="match-item" data-word="enormous" onclick="selectMatch(this)">enormous</div>
                    <div class="match-item" data-word="hard" onclick="selectMatch(this)">hard</div>
                    <div class="match-item" data-word="treat" onclick="selectMatch(this)">treat</div>
                    <div class="match-item" data-word="confident" onclick="selectMatch(this)">confident</div>
                    <div class="match-item" data-word="from now on" onclick="selectMatch(this)">from now on</div>
                    <div class="match-item" data-word="how did it go" onclick="selectMatch(this)">how did it go</div>
                    <div class="match-item" data-word="few" onclick="selectMatch(this)">few</div>
                    <div class="match-item" data-word="hometown" onclick="selectMatch(this)">hometown</div>
                    <div class="match-item" data-word="reason" onclick="selectMatch(this)">reason</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "unique" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Common and ordinary</div>
                    <div class="option" onclick="selectOption(this, true)">One of a kind; unlike anything else</div>
                    <div class="option" onclick="selectOption(this, false)">Very large in size</div>
                    <div class="option" onclick="selectOption(this, false)">Difficult to understand</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: What does "argue" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To agree completely</div>
                    <div class="option" onclick="selectOption(this, true)">To exchange opposing viewpoints</div>
                    <div class="option" onclick="selectOption(this, false)">To share something equally</div>
                    <div class="option" onclick="selectOption(this, false)">To ignore someone's opinion</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: What does "share" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To keep something for yourself</div>
                    <div class="option" onclick="selectOption(this, true)">To have or use something with others</div>
                    <div class="option" onclick="selectOption(this, false)">To argue about something</div>
                    <div class="option" onclick="selectOption(this, false)">To hide something</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: What does "enormous" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Very small</div>
                    <div class="option" onclick="selectOption(this, true)">Very large in size or extent</div>
                    <div class="option" onclick="selectOption(this, false)">Ordinary size</div>
                    <div class="option" onclick="selectOption(this, false)">Difficult to measure</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What does "hard" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Easy and simple</div>
                    <div class="option" onclick="selectOption(this, true)">Difficult to do or understand</div>
                    <div class="option" onclick="selectOption(this, false)">Soft to touch</div>
                    <div class="option" onclick="selectOption(this, false)">Quick to complete</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: What does "treat" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To ignore someone</div>
                    <div class="option" onclick="selectOption(this, true)">To behave toward in a certain way</div>
                    <div class="option" onclick="selectOption(this, false)">To argue with someone</div>
                    <div class="option" onclick="selectOption(this, false)">To avoid someone</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: What does "confident" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Unsure and hesitant</div>
                    <div class="option" onclick="selectOption(this, true)">Self-assured and certain</div>
                    <div class="option" onclick="selectOption(this, false)">Nervous and anxious</div>
                    <div class="option" onclick="selectOption(this, false)">Confused and lost</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: What does "from now on" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">In the distant past</div>
                    <div class="option" onclick="selectOption(this, true)">Starting at this moment and continuing</div>
                    <div class="option" onclick="selectOption(this, false)">Only for a short time</div>
                    <div class="option" onclick="selectOption(this, false)">Occasionally</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: What does "how did it go" ask about?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Future plans</div>
                    <div class="option" onclick="selectOption(this, true)">The outcome of an event</div>
                    <div class="option" onclick="selectOption(this, false)">Directions to a place</div>
                    <div class="option" onclick="selectOption(this, false)">The price of something</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: What does "few" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A large number</div>
                    <div class="option" onclick="selectOption(this, true)">A small number</div>
                    <div class="option" onclick="selectOption(this, false)">Exactly one</div>
                    <div class="option" onclick="selectOption(this, false)">None at all</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 11: What is a "hometown"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A place you want to visit</div>
                    <div class="option" onclick="selectOption(this, true)">Where you were born or grew up</div>
                    <div class="option" onclick="selectOption(this, false)">A famous city</div>
                    <div class="option" onclick="selectOption(this, false)">A vacation destination</div>
                </div>
                <div class="feedback" id="mc-feedback-11" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 12: What is a "reason"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A random occurrence</div>
                    <div class="option" onclick="selectOption(this, true)">A cause or explanation for something</div>
                    <div class="option" onclick="selectOption(this, false)">A type of season</div>
                    <div class="option" onclick="selectOption(this, false)">A mathematical formula</div>
                </div>
                <div class="feedback" id="mc-feedback-12" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "unique", text: "One of a kind; unlike anything else" },
            { meaning: "argue", text: "To exchange opposing viewpoints" },
            { meaning: "share", text: "To have or use something with others" },
            { meaning: "enormous", text: "Very large in size or extent" },
            { meaning: "hard", text: "Difficult to do or understand" },
            { meaning: "treat", text: "To behave toward in a certain way" },
            { meaning: "confident", text: "Self-assured and certain" },
            { meaning: "from now on", text: "Starting now and continuing" },
            { meaning: "how did it go", text: "Asking about an event's outcome" },
            { meaning: "few", text: "A small number" },
            { meaning: "hometown", text: "Where one was born or grew up" },
            { meaning: "reason", text: "A cause or explanation" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "Each snowflake has a <input type='text' class='fill-blank' data-answer='unique' placeholder='answer'> pattern that is different from all others.", answer: "unique" },
            { text: "The couple would often <input type='text' class='fill-blank' data-answer='argue' placeholder='answer'> about how to spend their money.", answer: "argue" },
            { text: "Good friends <input type='text' class='fill-blank' data-answer='share' placeholder='answer'> both happy moments and difficult times.", answer: "share" },
            { text: "The elephant was an <input type='text' class='fill-blank' data-answer='enormous' placeholder='answer'> animal, towering over the other creatures.", answer: "enormous" },
            { text: "The math test was so <input type='text' class='fill-blank' data-answer='hard' placeholder='answer'> that many students struggled to complete it.", answer: "hard" },
            { text: "You should always <input type='text' class='fill-blank' data-answer='treat' placeholder='answer'> others with kindness and respect.", answer: "treat" },
            { text: "She felt <input type='text' class='fill-blank' data-answer='confident' placeholder='answer'> about her presentation after practicing for weeks.", answer: "confident" },
            { text: "<input type='text' class='fill-blank' data-answer='From now on' placeholder='answer'>, I'm going to exercise every morning before work.", answer: "From now on" },
            { text: "You had your job interview today? <input type='text' class='fill-blank' data-answer='How did it go' placeholder='answer'>?", answer: "How did it go" },
            { text: "Only a <input type='text' class='fill-blank' data-answer='few' placeholder='answer'> people showed up to the meeting because of the bad weather.", answer: "few" },
            { text: "Even though I live in a big city now, I still visit my <input type='text' class='fill-blank' data-answer='hometown' placeholder='answer'> every summer.", answer: "hometown" },
            { text: "The <input type='text' class='fill-blank' data-answer='reason' placeholder='answer'> I'm late is that my car wouldn't start this morning.", answer: "reason" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
