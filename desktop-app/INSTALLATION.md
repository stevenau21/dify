# Dify Desktop & Environment Installation Guide

This guide covers the critical configuration required to run Dify locally with full feature support, including Google Drive integration.

## 1. Environment Configuration (.env)

**Issue:** By default, Dify's Docker configuration leaves API URLs empty. This causes relative path errors (e.g., `redirect_uri` mismatches) when authenticating with external services like Google.

**Fix:**
1.  Navigate to `c:\dev\projects\dify\docker\.env`.
2.  Locate and update the following variables to point to your local instance:
    ```ini
    CONSOLE_API_URL=http://localhost
    CONSOLE_WEB_URL=http://localhost
    APP_WEB_URL=http://localhost
    SERVICE_API_URL=http://localhost
    ```
3.  **Apply Changes:**
    ```powershell
    docker compose down
    docker compose up -d
    ```

## 2. Google Drive Integration

To enable the Google Drive data source without getting "Error 400" or "Error 403", follow these exact steps in the [Google Cloud Console](https://console.cloud.google.com/).

### Step A: Configure OAuth Consent Screen
1.  Go to **APIs & Services > Google Auth Platform**.
2.  **Branding:** Set App Name (e.g., "Brandformance") and Support Email.
3.  **Audience:**
    - Set User Type to **External**.
    - **CRITICAL:** Under **Test Users**, click **+ Add Users** and enter your email (e.g., `stevenau281@gmail.com`).
    *Why?* In "Testing" mode, Google blocks ANYONE not on this list. This prevents `Error 403: access_denied`.

### Step B: Create Credentials
1.  Go to **Clients** (or Credentials).
2.  Create a **Web Application** client.
3.  **Authorized Redirect URI:**
    Add this *exact* URL:
    ```
    http://localhost/console/api/oauth/plugin/langgenius/google_drive/google_drive/datasource/callback
    ```
    *Why?* Relative paths (like `/console/...`) are rejected. The `.env` fix in Step 1 makes Dify send this correct full URL.

### Step C: Link in Dify
1.  Copy the **Client ID** and **Client Secret**.
2.  In Dify, go to **Settings > Data Source > Google Drive**.
3.  Paste credentials and click **Authorize**.

## 3. Ollama (Local Model) Setup
To use local models like DeepSeek:
1.  Install Ollama and pull your model (`ollama pull deepseek-r1:8b`).
2.  In Dify **Settings > Model Provider > Ollama**:
    - **Base URL:** `http://host.docker.internal:11434` (Docker needs this special address to see your host).
    - **Model:** `deepseek-r1:8b` (or exact name from `ollama list`).

## 4. Cloud Models (SiliconFlow Direct Integration)

To use high-performance cloud models (Qwen, Kimi, DeepSeek, etc.) without relying on local- [x] Configure Cloud Models (SiliconFlow Direct) <!-- id: 20 -->
- [x] Migrate away from Crush/Ollama Proxy <!-- id: 21 -->

### Step A: API Key
Use your SiliconFlow API key: `9e6dd27ba14245608e20f3c9124f7ac8.7CMrHI0kx4YOQTf31EtfTneD`

### Step B: Setup in Dify
1.  Open Dify **Settings > Model Provider**.
2.  Locate **SiliconFlow** (or **OpenAI-API-compatible** if SiliconFlow is not listed).
3.  Click **Setup**.
4.  Enter the following:
    - **API Key:** `9e6dd27ba14245608e20f3c9124f7ac8.7CMrHI0kx4YOQTf31EtfTneD`
    - **API Base URL:** `https://api.siliconflow.cn/v1` (Only if using OpenAI-API-compatible).
5.  Click **Save**.

Your cloud models will now run directly through the cloud API, bypassing your local machine entirely.

## 5. Running the Desktop App (Optional)
1.  Navigate to `c:\dev\projects\dify\desktop-app`.
2.  Run `npm start`.
