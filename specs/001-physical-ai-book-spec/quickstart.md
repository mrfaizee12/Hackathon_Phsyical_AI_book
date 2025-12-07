# Quickstart Guide: Physical AI Book

This guide provides the steps to set up the development environment and run the Physical AI Book Docusaurus site locally.

## Prerequisites

- **Node.js**: Version 18.x or higher.
- **npm** (or **yarn**): Comes with Node.js.
- **Python**: Version 3.11 or higher.

## Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Navigate to the project folder**:
    All subsequent commands should be run from inside the `physical-ai-book` directory.
    ```bash
    cd physical-ai-book
    ```

3.  **Install Docusaurus dependencies**:
    From the `physical-ai-book` directory, run:
    ```bash
    npm install
    ```
    or if you are using yarn:
    ```bash
    yarn install
    ```

4.  **Install Python dependencies**:
    It is recommended to use a virtual environment.
    ```bash
    # Create a virtual environment
    python -m venv .venv

    # Activate the virtual environment
    # On Windows
    .venv\Scripts\activate
    # On macOS/Linux
    source .venv/bin/activate

    # Install the required Python packages
    pip install -r requirements.txt
    ```
    *Note: The `requirements.txt` file is located in the `physical-ai-book` directory.*
    *Also note: The `pybullet` library may fail to install on some systems. This is a known issue tracked in `technical_debt.md`.*

## Running the Development Server

Once the setup is complete, you can run the Docusaurus development server from the `physical-ai-book` directory:

```bash
npm start
```
or if you are using yarn:

```bash
yarn start
```

This will start a local development server and open up a browser window. Most changes are reflected live without having to restart the server.

The site will be available at `http://localhost:3000`.

## Building the Site

To create a static build of the site for production, run the following command from the `physical-ai-book` directory:

```bash
npm run build
```
or if you are using yarn:

```bash
yarn run build
```

The build output will be in the `physical-ai-book/build` directory.