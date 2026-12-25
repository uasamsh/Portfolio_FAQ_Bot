# Portfolio FAQ Chatbot — Uzma Ejaz

An interactive, recruiter-friendly **Portfolio FAQ Chatbot** built with **HTML, CSS, JavaScript, and JSON**, deployed live on GitHub Pages. A floating **`Live Chat`** widget lets recruiters ask about Uzma's background, target roles, work authorization, skills, projects, resume and contact details, and even practice **technical interview questions** (SQL, Python, statistics, machine learning, Power BI, Tableau, Excel).

![Portfolio website](Portfolio Website.png)

## Live Demo
- **[Open Live Chat](https://uasamsh.github.io/Portfolio_FAQ_Bot/)**

## Features
- **Floating Toggle Widget:** Clean bottom-right `Live Chat` button that opens and closes the chat window.
- **Quick-Action Buttons:** One click for **About**, **Target Roles**, **Education**, **Skills**, **Projects**, **Experience**, **Certifications**, **Resume**, **Technical Q&A** and **Contact**.
- **118 Ready Answers:** profile, hiring and skills questions (target roles, work authorization, location, availability, salary, references, certifications, tools), plus technical interview Q&A: 12 SQL, 7 Python/pandas, 10 statistics, 19 machine learning, 9 Power BI/Tableau/Excel, 6 data-analysis process and 10 behavioral questions.
- **Keyword Scoring:** each question is matched against keywords in `portfolio_data.json` and the best match wins, so recruiters can type natural questions.
- **Clickable Topic Menus:** type `help` or `technical questions` and click a suggested question.
- **Dynamic JSON Knowledge Base:** all answers live in `portfolio_data.json`, so updates do not require changing the chatbot logic.
- **Responsive Design:** Works on desktop and mobile browsers.

## Project Structure
```text
Portfolio_FAQ_Bot/
├── index.html             # Page, chat widget, styling and matching logic
├── portfolio_data.json    # All answers and keywords (single source of truth)
├── Uzma_Ejaz_Resume.pdf   # Resume linked from the page and the chatbot
├── portfolio_website.png  # Screenshot used in this README
├── LICENSE
└── README.md
```

## How to add or edit a question
Open `portfolio_data.json` and add an entry to the `faq` list:
```json
{
  "id": "my_new_question",
  "category": "profile",
  "question": "Do you have a driver's license?",
  "keywords": ["driver", "driving license", "driver's license"],
  "answer": "Your answer here. HTML such as <b>bold</b> and <br> is allowed."
}
```
- `keywords`: words or phrases a visitor might type (lowercase). Longer phrases score higher than single words.
- `priority` (optional): a number added to the score so a more specific answer wins over a general one.
- Put the same `question` text in a test by asking it in the chat: it should return its own answer.

## Run locally
Browsers block `fetch` for local files, so start a small web server in the project folder:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## License
All rights reserved. See the `LICENSE` file.
