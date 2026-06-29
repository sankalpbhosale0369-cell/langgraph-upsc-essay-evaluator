# LangGraph UPSC Essay Evaluator

This project is a simple implementation of a multi-node AI workflow using **LangGraph**. The application evaluates UPSC-style essays by analyzing different aspects of writing in parallel and then generates a final evaluation with an overall score.

The main goal of this project was to understand how LangGraph manages **state**, **parallel execution**, **reducers**, and **graph-based workflows** while building an Agentic AI application.

---

## Features

* Evaluate UPSC essays using Google Gemini
* Separate evaluation for:

  * Language Quality
  * Depth of Analysis
  * Clarity of Thought
* Parallel execution using LangGraph
* Structured outputs using Pydantic
* Shared state management with TypedDict
* Automatic average score calculation
* Final combined feedback

---

## Workflow

```text
                START
                / | \
               /  |  \
              /   |   \
 Language   Analysis   Clarity
 Evaluation Evaluation Evaluation
      \        |        /
       \       |       /
        \      |      /
      Final Evaluation
              |
             END
```

The three evaluation nodes run independently and update the shared state. After all evaluations are completed, the final node combines the feedback and calculates the overall score.

---

## Tech Stack

* Python
* LangGraph
* LangChain
* Google Gemini
* Pydantic
* Python Dotenv

---

## Concepts Practiced

This project helped me understand the following LangGraph concepts:

* State
* State Schema
* Nodes
* Edges
* Reducers
* Parallel Execution
* Graph Execution
* Structured Output
* Multi-node Agent Workflows

---

## Project Structure

```text
langgraph-upsc-essay-evaluator/

│── app.ipynb
│── requirements.txt
│── .env
│── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/sankalpbhosale0369-cell/langgraph-upsc-essay-evaluator.git
```

Go to the project folder

```bash
cd langgraph-upsc-essay-evaluator
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file and add your Gemini API key.

```env
GOOGLE_API_KEY=YOUR_API_KEY
```

---

## Run

Start Jupyter Notebook

```bash
jupyter notebook
```

Open

```text
app.ipynb
```

Run all the notebook cells.

---

## Future Improvements

Some features I plan to add in the future:

* Streamlit interface
* PDF essay upload
* RAG-based evaluation
* Essay history
* Multiple LLM support
* Better scoring rubric

---

## Author

**Sankalp Bhosale**

GitHub: https://github.com/sankalpbhosale0369-cell

---

If you have any suggestions or improvements, feel free to open an issue or submit a pull request.
