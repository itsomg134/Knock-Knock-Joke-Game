#  Knock Knock Joke Game

An interactive, classic “Knock Knock” joke game built with **HTML, CSS, and vanilla JavaScript**.  
Test your wit, choose the correct punchline setup, and enjoy a collection of silly door jokes — all with a playful wooden-door interface.

<img width="1877" height="954" alt="image" src="https://github.com/user-attachments/assets/47062bf8-19e7-49fc-80a9-cc86ab11c59b" />

---

<img width="1882" height="1064" alt="image" src="https://github.com/user-attachments/assets/f796e556-90ee-4624-a752-9e887bb14f9b" />


---

##  How to Play

1. **Knock on the door** – Click the wooden door panel or the **KNOCK** button.
2. **Who’s there?** – After the knock, you’ll see `"Knock knock!"` and then `"Who's there?"`.  
   Choose the correct name from the multiple-choice buttons.
3. **Complete the setup** – If you pick the right name, the game will ask you to say `"[Name] who?"`.
4. **Get the punchline** – Click the reveal button to hear (read) the funny punchline.
5. **Play again** – After each joke, you can start a new round with a random joke from the library.

>  The game includes **10+ unique knock-knock jokes** that are randomly selected each round.  
>  If you pick the wrong name, you’ll get a playful hint and can try again.

---

##  Features

- **Fully interactive** – No backend, no dependencies. Runs in any modern browser.
- **Classic joke flow** – Faithful to the real “Knock Knock” call-and-response structure.
- **Randomized jokes** – Each round picks a random joke from a curated set.
- **Multiple-choice challenge** – Test your memory or just have fun guessing the correct name.
- **Visual & sound-like feedback** – Knock animation, door shake effect, and lively status messages.
- **Responsive design** – Works on desktop, tablet, and mobile devices.
- **Clean, playful UI** – Wood textures, speech bubbles, and smooth transitions.

---

##  Technologies Used

- **HTML5** – Semantic structure, accessible markup.
- **CSS3** – Custom gradients, animations (`@keyframes`), flexbox layout, responsive units.
- **Vanilla JavaScript (ES6)** – State machine logic, DOM manipulation, event handling, random joke selection.

No frameworks, no external libraries — just pure frontend fun.

---

##  Project Structure

```
knock-knock-game/
├── index.html          # Complete game (HTML, CSS, JS included)
└── README.md           # Project documentation
```

>  The entire game is contained in a **single HTML file** – easy to deploy, share, or modify.

---

##  Getting Started

To run the game locally:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/your-username/knock-knock-game.git
   cd knock-knock-game
   ```

2. **Open `index.html`**  
   Double-click the file or use a local dev server:
   ```bash
   npx serve .
   ```

3. **Start knocking** – Click the door and enjoy!

---

##  Game State Machine (for developers)

The game uses a simple finite state machine with four states:

| State                    | Description                                      |
|--------------------------|--------------------------------------------------|
| `IDLE`                   | Waiting for first knock                          |
| `WAITING_WHO`            | After knock – waiting for user to pick the name |
| `WAITING_WHO_RESPONSE`   | Waiting for user to ask `"[Name] who?"`          |
| `DELIVER_PUNCHLINE`      | Punchline revealed, ready to restart             |

Each state updates the UI and available actions dynamically.

---

##  Adding More Jokes

Edit the `JOKE_SET` array inside the `<script>` tag in `index.html`:

```javascript
const JOKE_SET = [
  { name: "Lettuce", punchline: "Lettuce in, it's freezing out here! " },
  { name: "Boo", punchline: "Don't cry, it's just a joke! " },
  // Add your own:
  { name: "Harry", punchline: "Harry up, it's cold outside! " },
];
```

Keep the `name` short and the `punchline` funny.

---

##  Deployment

Deploy instantly with **GitHub Pages**:

1. Push the repository to GitHub.
2. Go to **Settings > Pages**.
3. Select the `main` branch and `/ (root)` folder.
4. Your game will be live at:  
   `https://your-username.github.io/knock-knock-game/`

Or use any static hosting service (Netlify, Vercel, etc.).

---

##  License

This project is licensed under the **MIT License** – feel free to use, modify, and distribute.

---

##  Contact

Om Gedam

GitHub: [https://github.com/itsomg134](https://github.com/itsomg134)

Email: [omgedam123098@gmail.com](mailto:omgedam123098@gmail.com)

Twitter (X): [https://twitter.com/omgedam](https://twitter.com/omgedam)

LinkedIn: [https://linkedin.com/in/omgedam](https://linkedin.com/in/omgedam)

Portfolio: [https://ogworks.lovable.app](https://ogworks.lovable.app)
