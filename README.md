# 🛒 ShopCart Game – A Budgeting Adventure for Kids

Welcome to **ShopCart**, a fun and educational web-based game where kids learn how to budget by completing missions using a shopping cart!

This project was built using:
- **Python (Flask)** for the backend
- **HTML + CSS + JavaScript** for the frontend
- 🎨 Emoji-friendly visuals and missions tailored for child-friendly interaction

---

## 🎮 How to Play

1. Click **"Start Mission"** to receive a shopping challenge (e.g., build a healthy breakfast).
2. Browse the **inventory**, categorized by emoji (🥚 Protein, 🍎 Fruit, etc.).
3. Add items to your **cart**, but stay **within budget**!
4. When ready, press **"Check Mission"** ✅ to validate your cart.
5. Earn **stars** ⭐ for each completed mission.

---

## Local setup

The browser game runs entirely in the browser. It does not need Python, an API key, or the Flask backend.

```sh
git clone https://github.com/mblystad/ShoppingCartBudgetGame.git
cd ShoppingCartBudgetGame
```

Open `frontend/index.html` in a browser. Alternatively, serve the folder locally:

```sh
python -m http.server --bind 127.0.0.1 --directory frontend 8000
```

Visit http://127.0.0.1:8000/. Google Fonts is optional; the game uses a fallback font when offline.

### Optional Flask API prototype

The API is separate from the browser game and does not store your progress. From the repository root, install Flask and Flask-CORS and start the API:

```sh
python -m pip install Flask Flask-Cors
python -m flask --app backend.app run
```

Check it at http://127.0.0.1:5000/inventory. Use it only as a local development demo.

## Project structure

- `frontend/`: playable game, styles and artwork.
- `backend/`: optional Flask API prototype.
- `inventory.py`, `item.py`, `shopping_cart.py`: Python models from the original implementation.
