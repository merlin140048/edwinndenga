# Edwin Ndenga Personal Business Website

A clean one-page website for Edwin Ndenga, a freelance social media manager based in Kenya.

## Files

- `index.html` contains the page structure and website content.
- `styles.css` contains the visual design and responsive layout.
- `script.js` controls the mobile navigation menu.

## Replacing the Profile Photo

The hero section currently uses an image file called `edwin-profile.jpeg`.

To replace it with a real profile photo:

1. Add your photo to this project folder. A square image works best.
2. Rename the photo to something clear, such as `edwin-profile-new.jpg`.
3. Open `index.html`.
4. Find this line:

```html
<img class="profile-image" src="edwin-profile.jpeg" alt="Portrait of Edwin Ndenga">
```

5. Replace `edwin-profile.jpeg` with your photo file name:

```html
<img class="profile-image" src="edwin-profile-new.jpg" alt="Portrait of Edwin Ndenga">
```

The website CSS will keep the photo displayed as a circle.

## Publishing With GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html`, `styles.css`, `script.js`, `README.md`, and your profile image.
3. In the repository, open **Settings**.
4. Go to **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the root folder.
7. Save the settings.
8. GitHub will provide a public website link after the site is published.

## Publishing With Netlify

1. Go to [Netlify](https://www.netlify.com/).
2. Sign in or create an account.
3. Choose **Add new site**.
4. Drag and drop the project folder into Netlify, or connect your GitHub repository.
5. Netlify will publish the site and provide a public website link.

No build step is required because this is a static HTML, CSS, and JavaScript website.
