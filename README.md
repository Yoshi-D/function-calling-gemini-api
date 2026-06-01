This document provides a comprehensive overview of the `function_calling_using_gemini.py` codebase, detailing its purpose, architectural design, and instructions for setup and execution.

---

## 1. What the codebase does

This codebase demonstrates the powerful capability of **Function Calling using the Google Gemini API** to create an intelligent agent that can interact with external services based on natural language queries.

At its core, the script configures a Gemini chat model (`gemini-2.5-flash`) with a set of custom tools (Python functions) that enable it to:

1.  **Retrieve Movie Data:** Query a cinema API (Chalchitra IIT Jammu) to fetch details about movie screenings, including title, date, venue, price, and category.
2.  **Fetch User Details:** Access a mock user API (JSONPlaceholder) to get information about users, such as their ID, name, username, email, and address.

The Gemini model acts as an orchestrator, intelligently deciding which function (tool) to call and with what arguments, based on the user's natural language input. It then processes the function's output to generate a coherent and relevant response back to the user.

**Key features include:**

*   **Natural Language Interaction:** Users can ask questions about movies or users in plain English.
*   **Intelligent Tool Selection:** The Gemini model automatically identifies the correct API (tool) to use for a given query.
*   **Dynamic API Calling:** Parameters for API calls (e.g., `movie_name`, `user_id`) are extracted from the user's prompt.
*   **Contextual Responses:** The model synthesizes information retrieved from the APIs into user-friendly answers.
*   **System Instruction Guidance:** The Gemini model is provided with a "system instruction" to guide its behavior, ensuring it stays focused on movie and user-related queries and acts as an assistant for a local cinema.

---

## 2. Architecture

The codebase is structured to facilitate seamless integration between a large language model (LLM) and external API services through a function-calling mechanism.

**Core Components and Their Interactions:**

1.  **Google Gemini API Client (`google-genai`):**
    *   This library serves as the interface for communicating with Google's Gemini models.
    *   It's initialized with an API key (`GEMINI_API_KEY`).

2.  **External API Interaction Functions (Tools):**
    *   `get_chalchitra_movie_data(movie_name: str)`:
        *   **Purpose:** Fetches movie screening details.
        *   **Mechanism:** Makes an HTTP GET request to `https://www.chalchitraiitjammu.in/api/movies`.
        *   **Filtering:** Filters the returned JSON data to find movies matching the `movie_name` (case-insensitive substring match) and returns relevant details (id, title, date, venue, price, category, special_message).
        *   **Error Handling:** Includes basic error handling for network issues and non-200 HTTP status codes.
    *   `get_user_details(user_id: int | None = None)`:
        *   **Purpose:** Retrieves user information.
        *   **Mechanism:** Makes an HTTP GET request to `https://jsonplaceholder.typicode.com/users/`. Appends `user_id` to the endpoint if provided.
        *   **Data Cleaning:** Extracts specific fields (id, name, username, email, address street/city) from the JSON response.
        *   **Error Handling:** Includes basic error handling for network issues and non-200 HTTP status codes.

3.  **Gemini Chat Configuration:**
    *   A `gemini-2.5-flash` model is instantiated as a chat agent.
    *   **`tools`:** Both `get_chalchitra_movie_data` and `get_user_details` functions are registered as available tools for the Gemini model. This allows the LLM to "see" and "call" these functions.
    *   **`system_instruction`:** A crucial part that defines the LLM's persona and operational guidelines. It instructs the model to act as a local cinema assistant with access to movie and user APIs, and to guide users back to these topics if they deviate.
    *   **`temperature`:** Set to `0.2` for more deterministic and focused responses, suitable for an API-driven agent.

4.  **Query Interface (`ask_query`):**
    *   This function wraps the interaction with the configured Gemini chat model.
    *   It takes a `query` string (the user's natural language input) and sends it to `movie_chat.send_message()`.
    *   The `response.text` from the Gemini model (which might involve intermediate tool calls) is returned.

**Execution Flow:**

1.  A user initiates a query via the `ask_query` function.
2.  The query is sent to the Gemini chat instance (`movie_chat`).
3.  The Gemini model analyzes the query:
    *   If it determines that information from an external API is needed, and a registered tool (function) can provide that information, it generates a "function call" request, including the function name and inferred arguments.
    *   The Gemini client then executes the specified Python function (e.g., `get_chalchitra_movie_data("Titanic")`).
4.  The Python function executes its logic, makes an HTTP request to the external API, and returns its result (e.g., movie details, user data, or an error message).
5.  This result is fed back to the Gemini model.
6.  The Gemini model processes the function's output and generates a natural language response for the user, incorporating the retrieved data.
7.  The final natural language response is returned by `ask_query` to the caller.

---

## 3. How to Setup

To get this codebase up and running, follow these steps. The original context suggests a Google Colab environment, but instructions are provided for a general Python environment as well.

### Prerequisites

*   **Python 3.8+** installed on your system.
*   **Google Account** to obtain a Gemini API key.
*   **Internet Connectivity** to access the Gemini API and the mock external APIs.

### Step-by-Step Installation and Configuration

#### 1. Install Required Libraries

Open your terminal or command prompt and run the following command to install the necessary Python packages:

```bash
pip install google-genai requests
```
*Note: `requests` is often pre-installed or pulled as a dependency, but it's good practice to include it explicitly if directly used.*

#### 2. Obtain Your Google Gemini API Key

1.  Navigate to the [Google AI Studio](https://aistudio.google.com/app/apikey) or the [Google Cloud Console](https://console.cloud.google.com/) if you prefer.
2.  Generate a new API key for the Gemini API.
3.  Keep this key secure and accessible.

#### 3. Configure Your Gemini API Key

If you are running this in Google Colab, you can store your API key in Colab's "Secrets" tab (🔑 icon on the left sidebar) under the name `GEMINI_API_KEY`. The provided line will then automatically retrieve it:

```python
from google.colab import userdata
GEMINI_API_KEY = userdata.get('GEMINI_API_KEY')
```

#### 4. Save the Codebase

Save the provided source code into a file named `function_calling_using_gemini.py` in your desired directory.

#### 5. Run the Script

Once the API key is configured and dependencies are installed, you can execute the script.

```bash
python function_calling_using_gemini.py
```

The script will initialize the Gemini chat model and execute the example query:

```python
ask_query("Give user details for a person named Kurtis.")
```

You can modify the `ask_query` call at the end of the script to experiment with different natural language prompts, such as:

*   `ask_query("What movies are showing?")`
*   `ask_query("Can you give me the details of user with ID 5?")`
*   `ask_query("Who is user Kurtis?")`
