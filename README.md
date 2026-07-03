**NCC Air Wing Study Portal**

**Overview**

NCC Air Wing Study Portal is a modern, responsive Progressive Web Application (PWA) developed to support NCC Air Wing cadets in their study and examination preparation.

The portal provides a centralized digital learning platform where cadets can access study materials, read books, practice question papers, generate AI-assisted examination papers from selected study materials, take practice tests, maintain personal notes, bookmark important topics, and monitor their learning progress. The application is fully client-side, ensuring privacy, fast performance, and offline accessibility.

---

**Features**

* Official NCC Air Wing study materials
* Integrated PDF reader with zoom, search, bookmarks, and reading progress
* Book-wise and chapter-wise question papers
* AI-assisted question paper generation based on selected study material
* Practice tests with automatic evaluation
* Learning dashboard with progress tracking
* Personal notes with auto-save
* Bookmarks for books, chapters, and questions
* Global search across study materials
* Responsive design for desktop, tablet, and mobile
* Light and Dark mode
* Progressive Web App (PWA) with offline support
* Import and Export of locally stored data

---

**Study Materials**

The portal includes dedicated sections for:

* Special Book
* Common Book – Tech
* Common Book
* NCC Book

Each study material includes:

* Embedded PDF Viewer
* Reading Progress
* Bookmark Support
* Question Papers
* Practice Questions

---

**AI Question Paper Generator**

The application includes an AI-assisted question paper generator that creates examination questions strictly from the selected NCC study material.

Supported options include:

* Current Topic
* Current Chapter
* Entire Book

Question Types:

* One Mark Questions
* Five Mark Questions
* Mixed Question Papers

The generated questions preserve textbook terminology for objective questions and generate descriptive questions only from the selected material.

---

**Technology Stack**

* HTML5
* CSS3
* JavaScript (ES6+)
* IndexedDB
* LocalStorage
* Service Worker
* Cache API
* PDF.js
* Progressive Web App (PWA)

---

**Project Structure**

```text
NCC-Air-Wing-Study-Portal/
├── assets/
├── books/
├── css/
├── js/
├── pages/
├── icons/
├── manifest.json
├── service-worker.js
├── index.html
└── README.md
```

---

**Getting Started**

Clone the repository:

```bash
git clone https://github.com/your-username/ncc-air-wing-study-portal.git
```

Navigate to the project directory and open it using a local development server such as VS Code Live Server.

---

**Privacy**

This application does not require a backend server or cloud database. All user data, including notes, bookmarks, reading progress, and settings, is stored locally using IndexedDB and LocalStorage.

---

**Future Improvements**

* Additional study materials
* More practice question papers
* Chapter-wise flashcards
* Enhanced AI question generation
* Performance improvements
* Accessibility enhancements

---

**License**

This project is developed for educational and personal learning purposes. Users should ensure that any study materials shared through the application comply with applicable copyright and distribution policies.
