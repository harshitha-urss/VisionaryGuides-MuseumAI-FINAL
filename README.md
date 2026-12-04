# Visionary Guides – AI-Powered Virtual Museum Guide

### Your Personal Guide to Culture, Art & History

An interactive museum guide that helps visitors explore museum exhibits, ask questions in natural language, and discover information through a curated knowledge base and intelligent fuzzy matching.

[**Live Application**](https://visionaryguides-ai-museum-final.netlify.app/) · [**Source Code**](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL) · [**Question Bank**](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL/blob/master/question-bank.md)

---

## 1. Project Overview

Traditional digital museum experiences often rely on static descriptions and predefined information. Visitors may have questions that are not directly addressed by the available exhibit descriptions.

**Visionary Guides** addresses this challenge through an interactive virtual museum guide that allows visitors to select an exhibit and ask questions using their own words.

The application uses a curated museum question bank and fuzzy matching techniques to identify relevant questions and retrieve corresponding information. When a suitable answer is unavailable, the system provides a fallback response rather than presenting an unsupported answer as fact.

The project demonstrates the integration of frontend development, backend APIs, structured knowledge resources and intelligent text matching to create an accessible educational experience.

## 2. Problem Statement

Most digital museum platforms primarily provide static information without interactive question-answering capabilities.

Visitors may want to:
- Ask questions beyond the displayed exhibit descriptions.
- Explore historical objects and artworks in their own words.
- Receive relevant information without navigating multiple pages.
- Understand exhibits through a more engaging learning experience.

Visionary Guides aims to make museum information more accessible through an interactive, question-driven interface supported by a curated knowledge base.

## 3. Key Features

### Interactive Museum Q&A
Visitors can ask questions about selected museum exhibits using natural language.

### Fuzzy Matching
The application uses fuzzy matching techniques to identify relevant questions, supporting variations in wording, rephrasing and common typing differences.

### Curated Knowledge Base
Answers are retrieved from a structured museum question bank containing exhibit-related information.

### Responsible Fallback Responses
When the system cannot identify a suitable answer, it provides a fallback response instead of presenting an unsupported answer as verified information.

### Accessible Interface
The application is designed to provide a straightforward experience across desktop and mobile devices.

### Extensible Knowledge Base
New museum exhibits and questions can be incorporated by extending the existing question bank.

## 4. Demo – How It Works

1. Open the live museum guide application.
2. Choose a museum exhibit from the curated list.
3. Enter a question about the selected exhibit.
4. The application processes the question using fuzzy matching.
5. A relevant answer is retrieved from the museum question bank.
6. The application displays the response or provides a fallback when a suitable match is unavailable.

### Example Questions

Try asking:

- Who painted the Mona Lisa?
- What is the Rosetta Stone?
- Give me a fun fact about the Dancing Girl.
- Which museum has the Veiled Rebecca?
- Tell me more about Tipu Sultan's Sword.
- When was the Ashokan Lion Capital built?

You can also try alternative phrasings of these questions.

## 5. System Architecture

The application follows a frontend–backend architecture supported by a curated question bank.

### High-Level Workflow

```text
       Visitor
          |
          v
   React Web Interface
          |
          v
   Select Museum Exhibit
          |
          v
    Enter a Question
          |
          v
   Backend API Request
          |
          v
   Node.js + Express.js
          |
          v
     Fuzzy Matching
          |
          v
  Curated Question Bank
          |
          v
   Matching Answer Found?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
  Retrieve   Fallback
   Answer    Response
      |       |
      +---+---+
          |
          v
    Display Response
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | Provides the interactive museum interface |
| Node.js Backend | Handles application-side processing |
| Express.js API | Manages communication between frontend and backend |
| Fuzzy Matching | Identifies relevant questions from user input |
| Question Bank | Stores curated museum questions and answers |
| Fallback Handling | Responds when a suitable answer cannot be identified |
| Netlify | Hosts the deployed web application |

## 6. Example Museum Knowledge

The curated question bank includes questions relating to museum exhibits, artworks, historical objects and cultural heritage.

Examples include:

- Mona Lisa
- Rosetta Stone
- Dancing Girl
- Veiled Rebecca
- Tipu Sultan's Sword
- Ashokan Lion Capital

The question bank is available in the public repository.

[**Explore the Complete Question Bank**](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL/blob/master/question-bank.md)

## 7. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js |
| AI / Text Processing | Fuzzy Matching |
| Knowledge Resource | Curated Museum Question Bank |
| Data Format | Structured question-and-answer content |
| Deployment | Netlify |
| Version Control | Git, GitHub |

## 8. Results and Project Outcomes

Visionary Guides demonstrates an interactive approach to accessing museum information through natural-language questions and curated knowledge resources.

The application provides:

- Interactive question-answering for museum exhibits.
- Flexible question matching through fuzzy search.
- Retrieval of information from a curated dataset.
- Fallback handling for queries without suitable matches.
- A responsive interface for exploring museum information.

The project highlights practical applications of intelligent text matching, API integration, full-stack development and knowledge-based information retrieval.

## 9. Scalability and Future Roadmap

The project provides a foundation that can be extended into a broader digital museum experience.

Potential future improvements include:

- **Multilingual Support:** Allow visitors to interact with museum information in different languages.
- **Voice Interaction:** Introduce speech-based questions and audio responses.
- **Image-Based Exploration:** Enable visitors to explore exhibits using image input.
- **Expanded Museum Collections:** Add more museums, exhibitions and cultural resources.
- **Analytics and Feedback:** Study visitor interactions to improve the knowledge base.
- **Educational Partnerships:** Adapt the platform for museums, schools and educational institutions.

These are proposed extensions rather than claims about the current implementation.

## 10. Project Resources

| Resource | Link |
|---|---|
| Live Application | [Open Museum Guide](https://visionaryguides-ai-museum-final.netlify.app/) |
| GitHub Repository | [View Source Code](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL) |
| Complete Question Bank | [Explore Dataset](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL/blob/master/question-bank.md) |
| Project Presentation | [View Museum Guide PDF](https://github.com/harshitha-urss/VisionaryGuides-MuseumAI-FINAL/blob/master/Museum%20guide%20(2).pdf) |
| Demo Video | [Watch Project Demonstration](https://www.youtube.com/watch?v=Knkr9M0EXOU) |

## 11. Team and Contribution

**Project:** Visionary Guides – AI-Powered Virtual Museum Guide

**Project Lead:** Harshitha M V

**Team:** Visionary Guides

This project was developed as a collaborative effort to explore how intelligent information retrieval and interactive web technologies can improve digital museum experiences.

## 12. Author

**Harshitha M V**

AI & ML Engineer

Areas of Interest:
- Artificial Intelligence
- Machine Learning
- Natural Language Processing
- Full-Stack AI Applications
- Intelligent Information Retrieval

**Contact:** harshithamv2642004@gmail.com

---

*Visionary Guides – Making culture, art and history more interactive and accessible through technology.*
