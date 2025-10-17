# 🎬 Flask Movie App

A simple Flask web app that lets you search, add, rate, and manage your favorite movies using the TMDB API.

## Features
- Add movies from TMDB
- Rate & review them
- Delete movies
- Responsive UI with Bootstrap 5

## Tech Stack
- Flask
- SQLAlchemy
- Flask-Bootstrap
- TMDB API

## Setup Instructions
1. Clone the repo:
```bash
   git clone
```
2. Install dependencies:
```bash
   pip install -r requirements.txt
```
3. Get a TMDB API key from [TMDB](https://www.themoviedb.org/documentation/api).
4. Set the TMDB API key as an environment variable:
```bash
   export TMDB_API_KEY='your_api_key_here'
```
5. Run the app:
```bash
   python app.py
```
6. Open your browser and go to `http://127.0.0.1:5000` 
7. Enjoy managing your movie collection!
8. To deploy on Heroku, follow the instructions in `Procfile` and `requirements.txt`.
9. Make sure to set the TMDB API key in Heroku config vars.
10. Happy Watching! 🍿

---
## License
This project is licensed under the MIT License. See the `LICENSE` file for details. 
Feel free to modify and distribute it as you like!
