# 🐦 Twimba

A Twitter/X-inspired social feed built with vanilla JavaScript, as part of the Scrimba Frontend Developer Career Path.

**🔗 Live demo:** https://faris471.github.io/twimba/

## Features

- Post new tweets with your own handle
- Like / unlike and retweet / undo retweet
- Reply to tweets and show or hide replies
- Delete tweets
- Everything is saved in **Local Storage**, so your feed survives a page refresh

## Built with

- HTML5 & CSS3
- JavaScript (ES6+ modules)
- Local Storage API
- [uuid](https://www.npmjs.com/package/uuid) for unique tweet IDs
- [Vite](https://vitejs.dev/) dev server

## Run it locally

```bash
git clone https://github.com/Faris471/twimba.git
cd twimba
npm install
npm run dev
```

## What I learned

- DOM manipulation and rendering a feed from an array of objects
- Event delegation with `data-*` attributes
- Updating state immutably and re-rendering
- Saving and loading data with `localStorage` and `JSON.stringify` / `JSON.parse`
- Generating unique IDs with `uuid`
