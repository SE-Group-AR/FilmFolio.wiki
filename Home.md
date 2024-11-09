
---

## Steps for Setting Up the Repository and Running the Web App

### Step 1: Git Clone the Repository
Clone the repository by running the following command in your terminal:
```bash
git clone https://github.com/SE-Group-AR/FilmFolio.git
```
Alternatively, you can download the repository's `.zip` file from this [link](https://github.com/tanmaypardeshi/PopcornPicks).

### Step 2: Install Required Packages
Navigate to the cloned repository directory, then install the required packages by running:
```bash
pip install -r requirements.txt
```

### Step 3: Get a TMDB API Key
To get an API Key from TMDB:

1. Go to the [TMDB Website](https://www.themoviedb.org/signup) and sign up.
2. Under your account icon, click **Settings**.
3. Go to the **API** section, and under the **Request an API Key** section, click on the link.
4. Register for an API key, agree to the terms of use, and fill in the required information.

### Step 4: Create a `.env` File with Your TMDB API Key
Create a `.env` file in the `src` folder with the following content:

```
# .env
TMDB_API_KEY=YOUR_TMDB_API_KEY
```

Replace `YOUR_TMDB_API_KEY` with the actual API key you obtained from TMDB.

### Step 5: Set Up the Database
Navigate to the `app` folder and run the following command to initialize the database:

```bash
cd app
python init_db.py
```

### Step 6: Start the Web App
Inside the `app` directory, start the application by running:

```bash
python run.py
```

### Step 7: Open the Application in Your Browser
After starting the server, open the following URL in your browser:

```
http://127.0.0.1:8000/
```

---

This raw format should be ready for copy-pasting directly into your project's wiki page!