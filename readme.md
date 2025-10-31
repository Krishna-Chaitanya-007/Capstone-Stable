# 🚀 Capstone-Stable: Liveness & Emotion AI

This project uses Python and AI libraries to perform real-time liveness detection and emotion analysis.

This guide provides the complete, step-by-step instructions to get the project running on a new Windows machine using the **Anaconda method**, which is the most reliable way to handle the complex C++ dependencies.

---

### Part 1: Install Prerequisites

1.  **Install Anaconda**
    * Go to the Anaconda distribution page: `https://www.anaconda.com/download`
    * Download and run the installer for Python 3.x. You can leave all settings as their default. This will install Python, Conda, and the "Anaconda Prompt."

2.  **Install Git**
    * Go to the Git website: `https://git-scm.com/downloads/`
    * Download and run the installer. You can safely accept all default settings.

---

### Part 2: Get the Project Code & Model

1.  **Open Anaconda Prompt**
    * Go to your Start Menu and search for "**Anaconda Prompt**".
    * **Important:** Do *not* use the regular `cmd` or PowerShell. You must use the Anaconda Prompt for these steps.

2.  **Clone the Repository**
    * In the Anaconda Prompt, navigate to where you want to save the project (e.g., your Desktop) and clone the code:
        ```bash
        cd Desktop
        git clone [https://github.com/Krishna-Chaitanya-007/Capstone-Stable.git](https://github.com/Krishna-Chaitanya-007/Capstone-Stable.git)
        ```

3.  **Enter the Project Folder**
    * Move into the new folder you just downloaded:
        ```bash
        cd Capstone-Stable
        ```

4.  **Download the Dlib Facial Model**
    * The project needs a pre-trained model file to work.
    * **Download Link:** `http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2`
    * This will download a `.bz2` file. Use a tool like **7-Zip** or **WinRAR** to **unzip it**.
    * After unzipping, you will have a file named `shape_predictor_68_face_landmarks.dat`.
    * Move this `.dat` file directly into the `Capstone-Stable` folder, right next to `app.py`.

Your folder must look like this:
```
Capstone-Stable/
├── app.py 
├── index.html
├── requirements.txt 
├── readme.md 
├── .gitignore 
└── shape_predictor_68_face_landmarks.dat <-- (The file you just moved)
```
---

### Part 3: Create the Environment & Install Libraries

1.  **Create a New Conda Environment**
    * In your Anaconda Prompt (which should still be inside the `Capstone-Stable` folder), run this to create a new, clean environment for the project:
        ```bash
        conda create -n faceguard-env python=3.10
        ```
    * It will ask you to proceed (`[y]/n?`). Type `y` and press **Enter**.

2.  **Activate the Environment**
    * Now, "enter" that new environment:
        ```bash
        conda activate faceguard-env
        ```
    * Your prompt's prefix will change from `(base)` to `(faceguard-env)`.

3.  **Install All Libraries**
    * This is the most important step. Run this single command. Conda will find all the correct, pre-compiled versions of the libraries, including the complex ones.
        ```bash
        conda install -c conda-forge dlib opencv-python deepface flask numpy
        ```
    * This will take a few minutes. It will again ask you to proceed (`[y]/n?`). Type `y` and press **Enter**.

---

### Part 4: Run the Application

1.  **Run the Server**
    * Make sure you are still in the `Capstone-Stable` folder and your `(faceguard-env)` is active.
    * Run the Python script:
        ```bash
        python app.py
        ```

2.  **Open in Browser**
    * The server will start. You will see text ending with:
        `* Running on http://127.0.0.1:5000`
    * Open your web browser (like Chrome) and go to that address: `http://127.0.0.1:5000`

3.  **Allow Camera**
    * The site will load and your browser will ask for **permission to use your camera**. You **must click "Allow"**.

You can now click the "Start Liveness Check" button and test the application.

---

### 🚨 Troubleshooting

* **Error: `FATAL ERROR: Dlib landmark model not found`**
    * **Solution:** You did not place the `shape_predictor_68_face_landmarks.dat` file in the correct folder. Make sure it is in the `Capstone-Stable` folder, next to `app.py`.

* **Error: `'conda' is not recognized as an internal or external command...`**
    * **Solution:** You are using the standard Windows Command Prompt (`cmd`). You must close it and open the "**Anaconda Prompt**" from your Start Menu.


