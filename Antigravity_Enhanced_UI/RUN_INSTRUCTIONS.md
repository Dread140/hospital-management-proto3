# How to Run Sankara Eye Hospital App

Follow these steps to run the application locally.

## Prerequisites
-   Node.js installed
-   Terminals (Command Prompt, PowerShell, or VS Code Terminal)

## 1. Start the Server (Backend)
1.  Open a terminal.
2.  Navigate to the server directory:
    ```bash
    cd "c:/Users/Navin R/Downloads/Antigravity_Enhanced_UI/sankara-source-code/server"
    ```
3.  Install dependencies (if you haven't already):
    ```bash
    npm install
    ```
4.  Start the server:
    ```bash
    npm run dev
    ```
    *You should see "Sankara Eye Hospital Server running on http://localhost:5000"*

## 2. Start the Client (Frontend)
1.  Open a **new** terminal window.
2.  Navigate to the client directory:
    ```bash
    cd "c:/Users/Navin R/Downloads/Antigravity_Enhanced_UI/sankara-source-code/client"
    ```
3.  Install dependencies (if you haven't already):
    ```bash
    npm install
    ```
4.  Start the client:
    ```bash
    npm run dev
    ```
    *You should see "Local: http://localhost:5173/"*

## 3. Open in Browser
1.  Open your web browser (Chrome, Edge, etc.).
2.  Go to [http://localhost:5173](http://localhost:5173)

## 4. Verify Features
-   **Login**: Use `admin@sankara.local` / `Admin@123` (or register a new user).
-   **Screening**: Check the new queue cards and timer.
-   **Billing**: Generate bills and view the printable invoice.
-   **WhatsApp**: Check the server terminal for "WhatsApp queued" logs when starting tests or generating bills.
