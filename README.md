# ai-thon
new website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CODE LEARNING ASSISTANT</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Fira+Code:wght@400&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-bg: #1e1e1e;
            --secondary-bg: #2d2d2d;
            --font-color: #f0f0f0;
            --accent-color: #4CAF50; /* Green */
            --success-color: #28a745;
            --error-color: #dc3545;
            --border-color: #555;
            --subtle-font: #999;
        }

        body {
            font-family: 'Roboto', sans-serif;
            background-color: var(--primary-bg);
            color: var(--font-color);
            margin: 0;
            padding: 0;
            min-height: 100vh;
        }

        .header {
            background-color: var(--secondary-bg);
            padding: 1rem;
            text-align: center;
            border-bottom: 2px solid var(--accent-color);
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
        }

        .header h1 {
            margin: 0;
            font-weight: 700;
        }

        .container {
            display: flex;
            padding: 2rem;
            gap: 2rem;
        }

        .panel {
            background-color: var(--secondary-bg);
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            flex: 1;
        }
        
        .left-panel {
            flex: 2;
        }

        .code-editor {
            width: 100%;
            height: 400px;
            background-color: var(--primary-bg);
            border: 1px solid var(--border-color);
            color: var(--font-color);
            font-family: 'Fira Code', monospace;
            padding: 1rem;
            resize: vertical;
            border-radius: 4px;
            outline: none;
            font-size: 1rem;
        }
        
        .button-container {
            text-align: right;
            margin-top: 1rem;
        }
        
        .run-button {
            padding: 0.75rem 1.5rem;
            background-color: var(--accent-color);
            color: var(--primary-bg);
            border: none;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .run-button:hover {
            background-color: #66bb6a;
        }

        .feedback-section {
            margin-top: 1.5rem;
        }

        .feedback-section h3 {
            border-bottom: 2px solid var(--border-color);
            padding-bottom: 0.5rem;
            margin-top: 0;
        }

        .feedback-section pre, .feedback-section ul {
            background-color: var(--primary-bg);
            padding: 1rem;
            border-radius: 4px;
            white-space: pre-wrap;
            word-wrap: break-word;
            font-family: 'Fira Code', monospace;
            margin: 0;
            font-size: 0.9rem;
        }

        .feedback-section ul {
            list-style-type: none;
            padding-left: 0;
        }

        .feedback-section li {
            margin-bottom: 0.5rem;
            padding-left: 1rem;
            position: relative;
            color: var(--subtle-font);
        }
        
        .feedback-section li::before {
            content: '→';
            color: var(--accent-color);
            position: absolute;
            left: 0;
        }
        
        .status-badge {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 12px;
            font-size: 0.8rem;
            font-weight: bold;
            margin-left: 1rem;
        }
        
        .status-passed {
            background-color: var(--success-color);
            color: white;
        }
        
        .status-failed {
            background-color: var(--error-color);
            color: white;
        }
    </style>
</head>
<body>
    <header class="header">
        <h1 style="color: #dc3545;">CODE LEARNING ASSISTANT</h1>
    </header>

    <main class="container">
        <div class="panel left-panel">
            <h2>{{ exercise.title }}</h2>
            <p>{{ exercise.description }}</p>
            <textarea id="code-editor" class="code-editor">{{ exercise.template_code }}</textarea>
            <div class="button-container">
                <button class="run-button" onclick="runCode()">Run Code & Get Feedback</button>
            </div>
        </div>

        <div class="panel right-panel">
            <div class="feedback-section">
                <h3>Execution Status<span id="status-badge" class="status-badge"></span></h3>
                <pre id="runtime-output"></pre>
            </div>
            
            <div class="feedback-section">
                <h3>Debugging Suggestions</h3>
                <ul id="suggestions-list"></ul>
            </div>

            <div class="feedback-section">
                <h3>Detailed Analysis (Pylint)</h3>
                <pre id="pylint-output"></pre>
            </div>
        </div>
    </main>

    <script>
        async function runCode() {
            const code = document.getElementById('code-editor').value;
            const statusBadge = document.getElementById('status-badge');
            const runtimeOutput = document.getElementById('runtime-output');
            const suggestionsList = document.getElementById('suggestions-list');
            const pylintOutput = document.getElementById('pylint-output');
            
            // Clear previous results
            statusBadge.textContent = "Running...";
            statusBadge.className = "status-badge";
            runtimeOutput.textContent = "";
            suggestionsList.innerHTML = "";
            pylintOutput.textContent = "";

            try {
                const response = await fetch('/analyze_and_run', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ code: code, exercise_id: "1" })
                });
                const data = await response.json();

                // Update status badge
                statusBadge.textContent = data.execution_status;
                statusBadge.classList.add(data.execution_status === "Passed" ? "status-passed" : "status-failed");

                // Display runtime output or errors
                if (data.execution_status === "Failed") {
                    runtimeOutput.textContent = "Error: " + data.runtime_error;
                } else {
                    runtimeOutput.textContent = "Solution Passed! Check out the analysis for more tips.";
                }
                
                // Display debugging suggestions
                if (data.debugging_suggestions.length > 0) {
                    data.debugging_suggestions.forEach(suggestion => {
                        const li = document.createElement('li');
                        li.textContent = suggestion;
                        suggestionsList.appendChild(li);
                    });
                } else {
                    const li = document.createElement('li');
                    li.textContent = "No specific issues detected. Great job!";
                    suggestionsList.appendChild(li);
                }
                
                // Display detailed Pylint output
                pylintOutput.textContent = data.pylint_output;
                
            } catch (error) {
                statusBadge.textContent = "Failed";
                statusBadge.classList.add("status-failed");
                runtimeOutput.textContent = `An error occurred: ${error.message}`;
            }
        }
    </script>
</body>
</html>