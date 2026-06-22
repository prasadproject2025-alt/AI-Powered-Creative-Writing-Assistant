# AI-Powered Creative Writing Assistant

## Overview

AI-Powered Creative Writing Assistant is a web application designed to help writers generate, refine, and improve creative content using Artificial Intelligence. The platform assists users with content generation, tone analysis, genre detection, sentiment evaluation, and writing enhancement suggestions.

## Features

* AI-assisted creative content generation
* Tone consistency analysis
* Genre detection and classification
* Sentiment analysis of written content
* Writing improvement suggestions
* User-friendly and responsive interface
* Real-time feedback and recommendations

## Tech Stack

### Frontend

* React.js
* Vite
* JavaScript
* CSS

### Backend

* Node.js
* Express.js

### APIs & AI Models

* Hugging Face Inference API
* NLP-based sentiment and genre classification models

## Project Structure

```text
Autopen/
├── autopen/                 # Frontend
├── autopen-backend/         # Backend
├── .gitignore
└── README.md
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/prasadproject2025-alt/AI-Powered-Creative-Writing-Assistant.git
cd AI-Powered-Creative-Writing-Assistant
```

### Install Frontend Dependencies

```bash
cd autopen
npm install
```

### Install Backend Dependencies

```bash
cd ../autopen-backend
npm install
```

## Environment Variables

Create a `.env` file and add:

```env
VITE_HF_TOKEN=your_huggingface_token
```

## Run the Frontend

```bash
cd autopen
npm run dev
```

## Run the Backend

```bash
cd autopen-backend
npm start
```

## Future Enhancements

* Multi-language support
* Story plot generation
* Character development assistant
* Grammar and readability analysis
* User authentication and project saving
* AI-powered content recommendations

## Authors

Prasad and Team

## License

This project is developed for educational and research purposes.
