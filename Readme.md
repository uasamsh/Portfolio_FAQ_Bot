# Portfolio FAQ Chatbot — Uzma Ejaz

An interactive, recruiter-friendly **Portfolio FAQ Chatbot** built with **HTML, CSS, JavaScript, and JSON**, deployed live on GitHub Pages. A floating **`Live Chat`** widget lets recruiters ask about Uzma's background, target roles, work authorization, skills, projects, resume, and contact details.

![Portfolio website](Portfolio_Website.png)

## Live Demo

* [**Open Live Chat**](https://uasamsh.github.io/Portfolio_FAQ_Bot/)

## Features

* **Clickable Skill Badges:** Every core skill badge (`Python`, `SQL`, `Power BI`, `Tableau`, `MS Excel`, `Machine Learning`, `HTML / CSS / JS`, `Git & GitHub`) links directly to Uzma's practice work and repositories on GitHub.
* **Floating Toggle Widget:** Clean bottom-right `Live Chat` button that opens and closes the chat window.
* **Quick-Action Buttons:** One click for **About**, **Target Roles**, **Education**, **Skills**, **Projects**, **Experience**, **Certifications**, **Resume**, and **Contact**.
* **72 Ready Answers:** profile, hiring (including no-relocation policy), education, experience (including current role), skills, projects, certifications, capabilities (what Uzma can do), achievements, career timeline, industry experience, and behavioral questions.
* **Keyword Scoring:** each question is matched against keywords in `portfolio_data.json` and the best match wins, so recruiters can type natural questions.
* **Clickable Topic Menus:** type `help` to see topics and click a suggested question.
* **Dynamic JSON Knowledge Base:** all answers live in `portfolio_data.json`, so updates do not require changing the chatbot logic.
* **Responsive Design:** Works on desktop and mobile browsers.

## Project Structure

```text
Portfolio_FAQ_Bot/
├── index.html             # Page, clickable skill badges, chat widget, and matching logic
├── portfolio_data.json    # All answers and keywords (single source of truth)
├── Uzma_Ejaz_Resume.pdf   # Resume linked from the page and the chatbot
├── Portfolio_Website.png  # Screenshot used in this README
├── LICENSE
└── README.md
```

## Updating the resume

Replace `Uzma_Ejaz_Resume.pdf` with the new file and keep the same file name. The **Resume** button on the page and the chatbot's resume answer both open this file.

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

* `keywords`: words or phrases a visitor might type (lowercase). Longer phrases score higher than single words.
* `priority` (optional): a number added to the score so a more specific answer wins over a general one.
* After adding an entry, type its `question` in the chat to check that it returns its own answer.

## Run locally

Browsers block `fetch` for local files, so start a small web server in the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## License

All rights reserved. See the `LICENSE` file.
