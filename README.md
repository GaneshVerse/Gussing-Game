# Gussing-Game

Features

-   **Random Number Generation**: A random number between 1 and 100 is generated automatically for each new session.
-   **User Input**: A clear input field for the player to enter their guess.
-   **Instant Feedback**: The application immediately tells the player if their guess is too high, too low, or correct. ✅
-   **Visual Cues**: The background color of the result message changes to provide a quick visual indication of the outcome (e.g., green for a correct guess).
-   **Responsive Design**: The layout is fully responsive and works well on different screen sizes.

---

## Technologies Used

-   **HTML5**: For the structure and content of the web page.
-   **CSS3**: For custom styling, fonts, and colors.
-   **JavaScript**: For the core game logic, including number generation, input handling, and DOM manipulation.
-   **Bootstrap**: For responsive design and pre-styled components like buttons.

---

## How to Run Locally

To run this project on your local machine, simply follow these steps:

1.  **Clone the repository** or download the project files (`index.html`, `index.css`, `index.js`).
    ```sh
    git clone <repository-url>
    ```
2.  **Navigate to the project directory**.
    ```sh
    cd <project-directory>
    ```
3.  **Open the `index.html` file** in your favorite web browser (e.g., Chrome, Firefox, or Edge).

That's it! The game will be up and running in your browser.

---

## Code Overview

-   **`index.html`**: Contains the basic HTML structure of the game, including the images, input field, button, and the paragraph element where the result is displayed. It links to the CSS and JavaScript files.
-   **`index.css`**: Provides the custom styling for the game, such as background colors, font sizes, and element positioning.
-   **`index.js`**: Holds the entire game logic.
    -   A random number is generated and stored in the `randomNumber` variable.
    -   The `checkGuess()` function is triggered when the "Check" button is clicked.
    -   This function reads the value from the user input, compares it to the `randomNumber`, and updates the `gameResult` element's text content and background color accordingly.
