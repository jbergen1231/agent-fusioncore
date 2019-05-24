# agent-fusioncore

A platform for managing and executing multi-agent workflows, facilitating cross-system communication, and providing high-level operational orchestration.

## Description

`agent-fusioncore` is a comprehensive software platform designed to manage complex, multi-agent workflows in a distributed environment. It acts as the core orchestration layer, providing mechanisms for agents to communicate seamlessly, execute pipelines, interact with external systems, and perform specialized tasks based on defined objectives.

The platform is built around robust services for workflow management, message passing (Event Bus), system transport, agent execution choreography, and high-level configuration management. It simplifies the process of chaining complex computational tasks across multiple autonomous agents, ensuring cohesive and synchronized execution.

## Features

*   **Multi-Agent Workflow Orchestration:** Facilitates the design, execution, and management of complex workflows involving multiple autonomous agents.
*   **Cross-System Communication:** Provides robust internal mechanisms (via Event Bus and Transport Abstractions) for agents to communicate and exchange state information reliably.
*   **Operational Execution:** Includes dedicated modules for orchestrating the execution phase of pipelines, handling agent scheduling, and monitoring complex multi-stage processes.
*   **System Integration:** Offers abstracted interfaces (`mcp_multi_client`) for interfacing with diverse external systems and applications.
*   **Core Utilities:** Provides essential utilities for specialized agent tasks, such as weight conversion, file manipulation, email client integration, and small talk functionalities.
*   **API Middleware:** Manages the layer between the external operational system and the internal agent fusion core.
*   **Observability & Metrics:** Includes modules for tracking operational metrics, such as image comparison metrics.
*   **Pipeline Management:** Defines structured pipelines to manage the sequence of steps undertaken by an agent system.

## Setup and Installation

### Prerequisites

*   Python environment (minimum 3.8+ recommended)
*   Configuration management setup (YAML files)

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jbergen1231/agent-fusioncore.git
    cd agent-fusioncore
    ```

2.  **Environment Setup:**
    Setup a virtual environment and install dependencies if external libraries are utilized (refer to `requirements.txt` if present, or use the core Python modules directly).
    ```bash
    python -m venv venv
    source venv/bin/activate
    ```

3.  **Configuration:**
    Configuration for deploying and setting up services is managed through YAML files:
    *   Use `deployment.yaml` for core deployment instructions.
    *   Use setup files like `indexa_capital_setup.yaml` and `deploy_website.yml` to initialize necessary system states.

4.  **Execution Layer:**
    The core logic is executable via the orchestration framework, leveraging scripts like `orchestrator_executor.py` and workflow definitions like `multi_agent_pipeline.py`.

## Core Architecture Overview

The `agent-fusioncore` platform is structured around a modular system where specialized components interact through a central fusion layer.

| Component | Role | Core Functionality |
| :--- | :--- | :--- |
| **Orchestrator & Execution** | Controls the full lifecycle of workflows. | `orchestrator_executor.py`, `multi_agent_pipeline.py` |
| **Communication** | Manages cross-system message delivery. | `event_bus.py`, `transport_abc.py` |
| **Agent Services** | Contains specialized agent tools and logic. | `src/multi_agent_pipeline.py`, `src/fusioncore_gcs.py`, `src/mcp_multi_client.py` |
| **Core Utilities** | Handles foundational operations and data conversion. | `src/utils/weights_converter.py`, `src/file_operations.py` |
| **API Middleware** | Exposes secure and structured access to the system. | `src/api_middleware.py`, `gdb_api.py` |
| **System Interaction** | Defines communication clients for external systems. | `src/email_client.py`, `src/small_talk_tool.py` |
| **Internal Core** | Defines the structural patterns for agent design. | `src/architecture.py`, `src/core/injector.py` |
| **Monitoring** | Tracks performance and health of the system. | `src/metrics/image_comparison_metrics.py` |