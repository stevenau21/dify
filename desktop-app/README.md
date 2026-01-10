# Dify Desktop App Wrapper

## Project Overview
This project provides a lightweight Electron-based desktop application to run the Dify LLM development platform locally via Docker. It offers a native app experience, wrapping the local web interface and handling external links appropriately.

## Features
- **Native Experience:** Runs Dify in a standalone window, separate from your web browser.
- **Docker Integration:** Connects seamlessly to your local Dify Docker instance.
- **Icon Support:** Features the Dify branding in the taskbar and window.
- **Link Handling:** Smartly routes external documentation and OAuth links to your default system browser.

## Requirements
- Node.js (v16+)
- Docker Desktop
- Dify Source Code (Docker Compose)

## Project Structure
- `main.js`: Core Electron process handling window creation and navigation.
- `package.json`: Dependency and script management.
- `icon.png`: Application icon.

## Quick Start
1.  **Start Dify Server:**
    ```bash
    cd ../docker
    docker compose up -d
    ```
2.  **Install Dependencies:**
    ```bash
    npm install
    ```
3.  **Run App:**
    ```bash
    npm start
    ```
