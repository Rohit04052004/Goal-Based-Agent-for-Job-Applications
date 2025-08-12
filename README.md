
# Goal-Based Agent for Job Applications

**Author:** Rohit Chigatapu

## Overview

This project implements a Goal-Based Agent using Python, Streamlit, and LangChain. The agent's primary goal is to assist users in completing a job application by collecting essential information: their full name, email address, and skills.

The agent interacts with the user through a chat interface. It intelligently extracts the required information from the conversation or from an uploaded resume (PDF). Once all the necessary details are collected, the agent confirms that the user's profile is complete and ready for a job application.

This implementation uses the Ollama and the `llama2` model to power the conversational AI. The agent is designed to be intuitive and user-friendly, guiding the user through the information-gathering process seamlessly.

## Features

- **Conversational Data Collection:** Gathers user information through natural language conversation.
- **Resume Parsing:** Can extract name, email, and skills from an uploaded PDF resume.
- **Goal Tracking:** Continuously checks if all required information has been collected.
- **Interactive UI:** Built with Streamlit for a user-friendly web interface.
- **Ollama Integration:** Utilizes a local LLM (`llama2` via Ollama) for language understanding and generation, ensuring privacy and control over the AI.
- **Downloadable Summary:** Allows users to download a summary of their collected information.

## How to Run

1.  **Install Dependencies:**

    ```bash
    pip install streamlit langchain langchain-community langchain-openai openai python-dotenv PyMuPDF
    ```

2.  **Set up Ollama:**

    - Make sure you have [Ollama](https://ollama.ai/) installed and running.
    - Pull the `llama2` model:

      ```bash
      ollama pull llama2
      ```

3.  **Run the Streamlit App:**

    ```bash
    streamlit run goal_based_agent_v3.py
    ```

## Goal

The primary objective for the agent is to collect the following three pieces of information from the user:

-   Full Name
-   Email Address
-   Skills

Once all details are collected, the agent will confirm completion.