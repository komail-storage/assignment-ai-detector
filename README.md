# 🔍 Assignment AI Detector

A first-semester ICAT project that gives a rough estimate of whether assignment text looks AI-written. It runs in the browser.

**[▶️ Try it live](https://zafarikomail-cmd.github.io/assignment-ai-detector/)**

![Analysis results](screenshots/results.png)

> ⚠️ **This is a guess, not proof.** It uses simple writing patterns and can be wrong. Don't use it to accuse anyone.

## ✨ What it does
- Reads TXT, DOCX and PDF files, up to 30 at once
- Scores how AI-like the writing looks
- Compares uploaded documents with each other for similar wording
- Highlights sentences in a file preview
- Lets you download a report

## 📸 File preview
![File preview with highlighted sentences](screenshots/details.png)

## ⚙️ How it works

```mermaid
flowchart LR
    A[Upload a file or paste text] --> B[Analyze in the browser] --> C[Scores and details]
```

It looks at patterns such as repeated words and how predictable the sentences are. It does not use an AI model.

## ▶️ Run it
Download the project and open `index.html` in a browser. An internet connection is needed for the file-reading libraries.

## 🛠️ Built with
HTML, CSS, JavaScript, Mammoth.js, PDF.js

## 📚 What I learned
_Add two or three things in your own words._
