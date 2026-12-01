# QuizTime – Study Made Easy

A modern quiz application built with HTML, CSS, and JavaScript.

**[▶ Try it live](https://messtiso.github.io/QuizTime/)**

This project started as a tutorial-based application and was progressively improved into a more polished, interactive, and reusable quiz experience.

---

## Version 1.0 – Tutorial Implementation

This project was initially created by following a YouTube tutorial to practise core JavaScript concepts such as:

- DOM manipulation
- Event handling  
- Dynamic UI updates  
- Basic application state (score, current question)  

Tutorial followed:  
https://www.youtube.com/watch?v=PBcqGxrr9g8

The goal of this version was to understand how a quiz application works and how JavaScript interacts with the DOM.

---

## Screenshot (v1.0)

![Quiz App v1](images/v1.png)

---

## Version 2.0 – Final Version

Version 2 expands the original tutorial project by improving the code structure, user experience, and quiz logic, transforming it into a complete and reusable application.

---

## Features

- Interactive multiple-choice quiz  
- Randomised question order on each playthrough  
- Randomised answer order to prevent memorisation  
- Progress indicator (e.g. **1 / 4**)  
- Performance feedback based on final score  
- Restart quiz functionality  
- External JSON-based question loading  

---

## Technologies Used

- HTML  
- CSS  
- JavaScript  

---

## Screenshot (v2.0)

![Quiz App v2](images/v2.png)

---

## How to Run

The quiz loads its questions from `questions.json` with `fetch`, so it needs to be served over HTTP; opening `index.html` directly from your file system won't work.

```bash
git clone https://github.com/Messtiso/QuizTime.git
cd QuizTime
python -m http.server 8000     # or use the VS Code Live Server extension
```

Then open http://localhost:8000.

---

## Customising Quiz Questions

You can create your own quiz by editing `questions.json`:

1. Open `questions.json`
2. Delete the existing questions if you want to replace them
3. Add your own questions in the format below, or generate them with an AI tool using the example prompt
4. Save the file and refresh the app

### Question format

```json
[
  {
    "question": "Question here",
    "answers": [
      { "text": "Option 1", "correct": false },
      { "text": "Option 2", "correct": true },
      { "text": "Option 3", "correct": false },
      { "text": "Option 4", "correct": false }
    ]
  }
]
```

### Example AI prompt

```text
Give me (number) multiple-choice quiz questions in JSON format, using the exact
structure above.

Rules:
- Return valid JSON only
- Each question must have 4 answers
- Only 1 answer should be correct
- Do not include explanations

Topic: (your topic)
```

---

## Licence

[MIT](LICENSE)
