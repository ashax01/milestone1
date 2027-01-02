# Ashantini Chelliah Web Developer

View live site: https://ashax01.github.io/milestone1/

## Project Overview

This project is a personal portfolio website created as part of Project 1 for my web development course.

The aim of the website is to provide a simple and professional space where I can introduce myself, show example projects, and demonstrate the skills I have learned so far using HTML and CSS.

The website is designed to be clear, easy to navigate, and responsive on different screen sizes.



## User Experience (UX)

### Target Audience
The main users of this site are:

- Potential employers
- Tutors and assessors
- Anyone wanting to view my beginner web development work

### User Goals
Users should be able to:

- Understand who I am quickly
- View my example projects
- Navigate between pages easily
- Access the site on mobile or desktop without layout issues



## User Stories

1. As a visitor, I want to land on a homepage that clearly explains what the website is.

- A clear introduction is visible on the homepage.
- The purpose of the website is explained.
- The content is easy to read.

![Home page desktop screenshot](images/readme/home.png)
![Home page mobile screenshot](images/readme/home-mobile.png)

2. As a user, I want to move between pages using a navigation menu.

- Navigation links are visible on every page.
- Users can move between Home, About and Portfolio pages.
- The current page is highlighted.

![Navigation menu with active page highlighted](images/readme/home-mobile.png)


3. As an assessor, I want to see that the site uses clean HTML and CSS structure.

- Semantics HTML elements are used.
- CSS is stored in an external stylesheet.
- Code is organised and readable.

![About page top section](images/readme/about.png)
![About page contact form](images/readme/about-2.png)


4. As a recruiter, I want to view projects in a simple portfolio layout.

- Projects are displayed as cards.
- Each project includes information.
- The layout works on different screen sizes.

![Portfolio cards on desktop](images/readme/portfolio.png)
![Portfolio cards on mobile](images/readme/portfolio-mobile.png)

## Design Choices

The website design was kept minimal and clean to ensure readability.

- Dark background (`#0d0d0d`) with dark grey content cards (`#222222`) and high-contrast light text (`#f5f5f5`) was chosen for a clean, modern look
- Bold magenta navigation bar was used to create visual contrast and clearly separate the menu from the page content
- Soft blue accents were used for interactive elements like the contact form submit button

Inspiration for simple layout ideas was taken from:

- Bootstrap documentation
- Awwwards portfolio examples
- MDN Web Docs for HTML structure



## Features

- Multi-page website (Home, About, Portfolio)
- Navigation menu across all pages
- Responsive layout using Flexbox, and CSS Grid
- Simple project card design
- Footer included on every page





## Technologies Used

- HTML5 (semantic page structure)
- CSS3 (styling and layout)
- Visual Studio Code (development environment)
- Git and GitHub (version control and deployment)



## Testing

Testing was completed manually by:

- Opening all pages in Chrome
- Checking navigation links work correctly
- Resizing the browser window to confirm responsive layout
- Ensuring text remains readable on smaller screens

### Manual Testing Table

| Test Scenario | Expected Result | Actual Result | Pass/Fail |
| :--- | :--- | :--- | :--- |
| Navigation links across all pages | Clicking Home, About, and Portfolio loads the correct page and highlights the active tab | All navigation links open the right pages and highlight the current tab | Pass |
| Desktop responsiveness (1440px) | Portfolio cards display side by side in a clean multi-column grid with no overflow | Cards align evenly in a horizontal grid with readable spacing | Pass |
| Tablet responsiveness (768px) | Layout adjusts smoothly to medium screen width without horizontal scrolling | Cards wrap cleanly and all text remains readable | Pass |
| Mobile responsiveness (375px) | Navigation bar and project cards stack vertically to fit narrow phone screens | All elements stack cleanly with zero horizontal scroll | Pass |
| Browser compatibility (Chrome & Edge) | Colours, fonts, grid layout, and hover effects display consistently across browsers | Site looks and behaves identically in both Chrome and Edge | Pass |
| Contact form empty field validation | Clicking Send Message with empty fields blocks submission and prompts the user to fill them in | Browser displays required field warning and prevents empty submission | Pass |
| Contact form email format validation | Entering an email without `@` triggers an invalid email warning | Browser prompts user to enter a valid email address | Pass |
| Contact form valid submission | Filling in Name, Email, and Message and clicking Send Message submits cleanly without errors | Form submits cleanly and reloads the About page without errors | Pass |




### Validators

- CSS tested using W3C CSS Validator

## Validation

- The HTML pages were tested using the W3C Validator.

During validation, a few small errors appeared such as:
![HTML validator results 1](images/readme/validator-1.png)
![HTML validator results 2](images/readme/validator-2.png)
- Incorrect charset formatting
- A typo in the stylesheet link attribute

These were corrected, and all pages now pass validation successfully.

The CSS file was also tested using the W3C Jigsaw Validator with no errors found.

![Home page HTML validation](images/readme/html-validator-home.png)
![About page HTML validation](images/readme/html-validator-about.png)
![Portfolio page HTML validation](images/readme/html-validator-portfolio.png)
![CSS validation](images/readme/css-validator.png)





## Bugs and Fixes

During development, some issues occurred:

- Navigation spacing was uneven at first  
  Was fixed by adjusting flexbox alignment

- Images did not scale properly on mobile  
  Was fixed by using responsive image styling in CSS



## Deployment

The website was deployed using GitHub Pages.

Steps:

1. Push project to GitHub repository
2. Go to Settings → Pages
3. Select Main Branch and save
4. The site becomes available at the GitHub Pages link



## Credits

Helpful resources used:

- Bootstrap Navbar examples  
  https://getbootstrap.com/

- HTML and CSS reference  
  https://developer.mozilla.org/

- Layout inspiration  
  https://www.awwwards.com/

Images were sourced from free stock photography websites:

- https://www.pexels.com
- https://www.unsplash.com
