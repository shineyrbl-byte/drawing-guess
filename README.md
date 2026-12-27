# Drawing Guess

One friend draws a pressure cooker. Everybody else sees a rocket.

**Play it: https://shineyrbl-byte.github.io/drawing-guess/**

![Drawing Guess](screenshot.png)

## How to play

Open a room and send the four letters to your friends. One person gets a secret word and draws it, and the others type what they see. The faster somebody understands, the more points for both. Two to eight people, each on their own phone or laptop.

## How it works

The game runs on a small server, so nobody can find the word by looking into the page. A drawing travels as short lines of whole numbers, not as a picture. A room and the names in it are deleted some time after the last move, when somebody opens a new room a day or more later.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `rules.js`, the rooms in `rooms.js` and the screen in `app.js`. `npm run dev` runs the whole game on your computer. The public page uses a small function on Vercel with a Turso database, in the [raja-mantri](https://github.com/shineyrbl-byte/raja-mantri) project.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
