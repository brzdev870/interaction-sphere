# Interaction Sphere 🪐

A comprehensive framework for managing dynamic user interactions, state flows, and application component rendering, integrated with advanced testing and notification systems.

This repository provides the architectural foundation necessary to build sophisticated, interactive applications capable of handling complex state transitions, dynamic routing, real-time interactions, and robust status reporting.

## ✨ Features

- **Dynamic UI Components:** A rich collection of modular, Svelte-based components (`.svelte`, `.tsx`) for rendering complex user interfaces, including modals, chat inputs, calendar views, routing components, and bespoke widgets.
- **State & Flow Management:** Core logic focused on handling application state, defining notification preferences, routing events, and managing session flow.
- **API Integration:** Defined modules for handling interactions and communicating outcomes via API definitions (`calendly_api.yaml`, artifacts actions).
- **Core Infrastructure:** Features centralized core utilities (`src/core/`) for managing session selection, error boundaries, configuration flags, and universal data types.
- **Contextual Rendering:** Components dedicated to showing status, routing navigation, and process tracking (e.g., Agent Status Pills, Schedule Buttons, Table Renderers).
- **Extensive Testing Coverage:** Integrated testing suite including e2e tests and scenario testing built on various interaction flows.
- **Utility Tools:** Helpers for cross-functional tasks, such as browser manipulation (`browser_resize_tool`) and dynamic rule rendering.

## 🚀 Getting Started

### Prerequisites

*   Node.js and npm/yarn
*   Docker (for containerized environment)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/brzdev870/interaction-sphere.git
    cd interaction-sphere
    ```

2.  **Build the environment using Docker:**
    This setup uses the provided `Dockerfile` to build the necessary dependencies and application environment.
    ```bash
    docker build -t interaction-sphere .
    docker compose up -d
    ```

## 🛠️ Usage Overview

The framework is designed to orchestrate application behavior through three main layers: Core, API, and Presentation.

1.  **System Core:** Configure and manage the application's essential state and rules via the core modules (`src/core/`):
    *   Manage system preferences, types, and experiment settings (`src/core/experiments_enabled.ts`, `src/core/types.ts`).
    *   Handle routing and session selections (`src/core/session_selector.ts`, `src/core/angular_router_events.ts`).
    *   Implement failure safeguards (`src/core/error_boundary.ts`).

2.  **Data & API Layer:** Define how the application communicates with external services and stores data:
    *   Interact with defined service APIs (`src/api/artifact_actions.ts`).
    *   Manage database sandbox functionality (`src/db/sandbox.module.ts`).
    *   Integrate external services via provider modules (`src/network/jackett_provider.ts`).

3.  **Component Rendering (UI Layer):** Construct the user interface using modular components to manage dynamic interactions:
    *   Use dedicated components for specific tasks (e.g., calendar views via `src/components/calendar_27.tsx`, user input via `src/components/chat_input.tsx`, and UI containers via `src/components/sheet_ui.tsx`).
    *   Define navigational and contextual elements (e.g., `src/components/route_component.ts`, `src/components/logo.tsx`).

## 📄 License

This project is governed by the terms defined in the repository licensing files. See `LICENSE` for details.