Portfolio
=========

A simple multi-page portfolio organized for Lab 3 with external CSS and floats.

Structure
---------

```
portfolio/
├── index.html
├── hobbies.html
├── contact.html
├── gallery.html
├── skills.html
├── css/
│   └── style.css
├── images/
│   ├── image1.jpg
│   ├── image2.jpeg
│   ├── image3.jpg
│   ├── image4.webp
│   ├── image5.webp
│   └── image6.webp
└── README.md
```

Notes
-----
- All styling is in `css/style.css`.
- Navigation links are horizontal via floats.
- Layout uses float and clear; `.row`, `.col-6`, `.col-4`, `.clearfix` utilities provided.
- Gallery uses floats with `.gallery .item` and clears using `.clearfix`.
- No JavaScript or CSS frameworks are used.

Run locally
----------
Open `index.html` in your browser.

Version control
---------------
1. Initialize Git in the project folder
   ```bash
   git init
   git add .
   git commit -m "Lab 3: structure + external CSS + floats"
   ```
2. Create a new repository on GitHub (e.g., `portfolio`).
3. Add remote and push
   ```bash
   git remote add origin https://github.com/<username>/portfolio.git
   git branch -M main
   git push -u origin main
   ```

Deploy (GitHub Pages)
---------------------
1. On GitHub, open the repository Settings → Pages.
2. Set Source to `Deploy from a branch`, pick `main` and `/ (root)`.
3. Save. After a minute, your site will be live at `https://<username>.github.io/portfolio/`.

Credits
-------
Images are in `images/` and used for educational purposes.


