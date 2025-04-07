## Description
In this wiki page, we will analyze the project's instruction and pull the different components in order to efficiently divide them among us and ensure proper and efficient team work.

<details><summary>Recall the objective of the project, given in the instructions:</summary>

```You need to design and implement a multi-agent chatbot system that leverages Ollama for intelligent conversations across multiple domains. The chatbot will adapt dynamically based on context, past interactions, and external knowledge sources. ```
</details>

## Project Component List

* System Infrastructure - Setting up loggers for specific functionalities
* System Infrastructure - Set up the Expected End Points Including a Health Check Endpoint ("/") that checks if all components are up and running correctly
* General Questions Agent
* Admission to Concordia Agent
* AI Related Questions Agent
* Chatbot Infrastructure - Handling Input / Output from User
* Chatbot Infrastructure - Routing Messages to Correct Agent + Bridge (Cleaning User Input, IO Formatting/Processing for Agents) + Fallback Scenario
* Chatbot Infrastructure - Context Tracker (History)
* Chatbot Infrastructure - Conversation Flow Manager (Continue convo, Topic Switch, or End Convo)
