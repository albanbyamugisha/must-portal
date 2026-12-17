# MUST Online Application Portal (Login and Create Account)

My redesign of the Login and Create Account screens of the Mbarara University of Science and Technology (MUST) online application portal, built with plain HTML, CSS and JavaScript.

**Name:** Byamugisha Alban  
**Programme:** Bachelor of Science in Software Engineering (BSE)  
**Course unit:** Internet Technology and Web Design

## What it does

It has two screens, Login and Create Account. I followed how the real portal works, but I came up with my own design. The forms check the input in the browser and show error messages.

## What I followed from the MUST portal

- Login with an email address and a password.
- Create Account asks for a surname, other names, a phone number with a country code, and an email address.
- No password is typed at sign up, because the portal sends a temporary password.
- A helper for applicants who have no email address.
- The university name and crest.
- The four application steps: create an account, log in, fill in and submit the form, then pay the fee at the bank.
- The admissions email address from the official application guide.

## My own design ideas

- A split screen layout: a navy brand panel on the left and the form on the right.
- The application steps shown next to the forms so applicants know what comes next.
- A navy and amber colour scheme, with Poppins and Inter fonts.
- A show/hide button on the password field.
- Form checking with JavaScript and clear error messages under each field.
- A responsive layout that stacks into one column on phones.

## Tech stack

<table>
  <tr>
    <td align="center"><img src="docs/icons/html5.svg" width="36" height="36" alt=""><br>HTML</td>
    <td align="center"><img src="docs/icons/css.svg" width="36" height="36" alt=""><br>CSS</td>
    <td align="center"><img src="docs/icons/javascript.svg" width="36" height="36" alt=""><br>JavaScript</td>
  </tr>
</table>

- HTML5, CSS3 and plain JavaScript, with no framework and no build step
- Poppins and Inter fonts loaded from Google Fonts, so the page needs an internet connection to show them

## HTML5 practices used

- Semantic elements: header, nav, main, section, aside, footer.
- Meta tags: charset, viewport, description, author and Open Graph tags.
- Every image has alt text and width and height.
- Every input has a label linked with matching for and id.
- Descriptive link text, mailto link and a link that opens in a new tab.
- Ordered list for the application steps.

## Project structure

    must-portal/
    ├── index.html        (login screen)
    ├── signup.html       (create account screen)
    ├── css/style.css     (styles for both pages)
    ├── js/script.js      (form checking for both pages)
    ├── images/           (MUST crest)
    └── README.md

## How to run it

Download or clone the repository and open `index.html` in a web browser. No installation is needed.

## Known limits

This is a front end design only. There is no server behind the forms, so no accounts are really created. The sign in and create account forms only check the input in the browser.
