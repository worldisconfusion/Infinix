# INFINIX - Solar System Quiz and Visualization

INFINIX is a web application that combines an interactive 3D model of the solar system with a fun and educational quiz. Users can explore the planets and then test their knowledge through a series of questions.

## Features

- **User Authentication:** Secure user registration and login system.
- **Interactive Solar System:** A 3D visualization of the solar system built with HTML, CSS, and JavaScript.
- **Planet Quizzes:** Quizzes for the Sun and each planet in the solar system.
- **Score Tracking:** The application saves quiz scores for registered users.

## Technologies Used

- **Frontend:**
  - HTML5
  - CSS3 (with SCSS)
  - JavaScript (with jQuery)
- **Backend:**
  - PHP
- **Database:**
  - MySQL

## Project Structure

The project is divided into two main components:

- `Login/`: Contains the PHP backend for user authentication, quizzes, and database interaction.
- `Solar/`: Contains the frontend assets for the 3D solar system visualization.

```
.
├── Login/                # User authentication and quiz logic
│   ├── login.php
│   ├── register.php
│   ├── config.php
│   ├── *.sql             # Database schemas
│   └── *_quiz.php        # Quiz pages
├── Solar/                # 3D Solar System visualization
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── img/
└── README.md
```

## Setup and Installation

To run this project locally, you will need a local server environment like XAMPP or WAMP.

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    ```

2.  **Database Setup:**

    - Open phpMyAdmin or any MySQL client.
    - Create a database named `login`.
    - Import the `Login/login.sql` file into the `login` database. This will create the `users` table.
    - Create another database named `quizdb`.
    - Import the `Login/quizdb.sql` file into the `quizdb` database. This will set up the tables for quizzes.

    **Note:** The project uses two separate databases. The user authentication system (`login.php`, `register.php`) connects to the `login` database as configured in `Login/config.php`. The quiz system appears to be designed to work with the `quizdb` database, but the quiz PHP files (`*_quiz.php`) do not contain database connection logic. You may need to modify the PHP files to connect to the correct database.

3.  **Place the project in your server's web directory:**

    - Copy the entire project folder to the `htdocs` directory (for XAMPP) or `www` directory (for WAMP).

4.  **Start the application:**
    - Open your web browser and navigate to `http://localhost/<project-folder-name>/Login/first_page.html`.

## Usage

1.  From the welcome page, click on "Register Now".
2.  Create an account.
3.  Log in with your new credentials.
4.  After logging in, you will be redirected to the quiz welcome page where you can select a quiz for any planet.
5.  To see the 3D Solar System, navigate to `http://localhost/<project-folder-name>/Solar/index.html`.
