# Blogify API

## About The Project

Blogify API is a complete backend service for a blogging platform, built with Python and the high-performance FastAPI framework. This project provides a robust, scalable, and secure RESTful API that handles all core functionalities, including user management, blog post creation, and authentication.

It serves as a practical demonstration of modern backend development principles, including data validation, database integration with an ORM, and secure authentication using industry-standard protocols.

### Key Features:

- **Full CRUD Functionality**: Create, Read, Update, and Delete operations for both blog posts and users.
- **Secure User Authentication**: Implements OAuth2 with JWT tokens for secure user login and endpoint protection. Passwords are securely hashed using bcrypt.
- **Database Integration**: Uses SQLAlchemy ORM to seamlessly interact with a relational database (SQLite), managing data models and relationships.
- **Data Validation**: Leverages Pydantic for robust data validation, defining clear request and response schemas to ensure data integrity.
- **Automatic Interactive Documentation**: Generates interactive API documentation on the fly with Swagger UI and ReDoc, making the API easy to explore and test.

### Built With:

- **Python**
- **FastAPI**
- **SQLAlchemy**
- **Pydantic**
- **Uvicorn**

---

## Getting Started

Follow these instructions to get a local copy of the project up and running on your machine for development and testing purposes.

### Prerequisites

- Python 3.8+
- pip (Python package installer)

### Installation & Setup

1.  **Clone the repository:**

    ```sh
    git clone [https://github.com/your-username/blogify-api.git](https://github.com/your-username/blogify-api.git)
    cd blogify-api
    ```

2.  **Create and activate a virtual environment:**

    - **Windows:**
      ```sh
      python -m venv venv
      .\venv\Scripts\activate
      ```
    - **macOS / Linux:**
      ```sh
      python3 -m venv venv
      source venv/bin/activate
      ```

3.  **Install the required packages:**
    ```sh
    pip install -r requirements.txt
    ```
    _(Note: You will need to create a `requirements.txt` file by running `pip freeze > requirements.txt` after installing your dependencies like `fastapi`, `uvicorn`, `sqlalchemy`, etc.)_

### Running the Application

1.  **Start the server:**
    Once the installation is complete, run the following command from the project's root directory:

    ```sh
    uvicorn main:app --reload
    ```

    - `main`: Refers to the main Python file (e.g., `main.py`).
    - `app`: The FastAPI instance created within `main.py`.
    - `--reload`: Enables hot-reloading for development.

2.  **Access the API:**
    The API will now be running locally.
    - **API URL**: `http://127.0.0.1:8000`
    - **Interactive Docs (Swagger UI)**: `http://127.0.0.1:8000/docs`
    - **Alternative Docs (ReDoc)**: `http://127.0.0.1:8000/redoc`

You can now use the interactive documentation to test all the API endpoints directly from your browser.
