# CAPTCHA Solver UI

This project provides a simple, single-page web application (SPA) built with HTML and Tailwind CSS to serve as a user interface for solving CAPTCHA challenges. It supports loading CAPTCHA images either from a default local file or from a URL provided as a query parameter.

## Features

- **Responsive Design:** Built with Tailwind CSS for a modern, mobile-first, and responsive user experience.
- **Dynamic Image Loading:** Loads CAPTCHA images from a `?url=` query parameter or defaults to `sample.png`.
- **User Input:** Provides an input field for users to enter the CAPTCHA text.
- **Basic Validation:** Includes client-side JavaScript for validating user input against a known CAPTCHA solution (for `sample.png`) or providing a generic submission message for external images.

## Setup and Usage

1.  **Open `index.html`:**
    Simply open the `index.html` file in your web browser.

    ```bash
    open index.html # On macOS
    start index.html # On Windows
    xdg-open index.html # On Linux
    ```

2.  **Default CAPTCHA:**
    By default, the application will display `sample.png` as the CAPTCHA image. The correct solution for this image is `ADCR3`.

3.  **Custom CAPTCHA URL:**
    To load a CAPTCHA image from a specific URL, append the `?url=` query parameter to your `index.html` path.

    **Example:**
    If your `index.html` is hosted at `http://localhost:8000/index.html`, you can use:
    `http://localhost:8000/index.html?url=https://example.com/path/to/your/captcha.png`

    When using a custom URL, the application will display the image, and any text entered will result in a generic "CAPTCHA Submitted" message as no programmatic validation is performed for external images.

## Technologies Used

-   **HTML5:** Structure of the web page.
-   **Tailwind CSS:** For styling and responsive design.
-   **JavaScript:** For dynamic content loading and client-side interaction.

## Project Structure

```
.
├── index.html          # The main application file
├── README.md           # This documentation file
├── LICENSE             # Project license (MIT)
└── sample.png          # Default CAPTCHA image
```