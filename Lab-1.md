# Setup

1. [Fork](https://github.com/gmcgibbon/just_chew#fork-destination-box) this project.
2. Install prerequisites outlined in the [README](https://github.com/gmcgibbon/just_chew#prerequisites).
3. Get the app running following the steps in the [README](https://github.com/gmcgibbon/just_chew#getting-started).

# Lab

## Header

1. Open `app/views/layouts/_header.html.slim`.
2. Replace the `.navbar-brand` link text with an image:
  - Use the provided Just Chew logo (`app/assets/images/logo.png`).
  - Specify a width of `80` and a height `40` for the logo image.
  - The image should have an alt attribute value of `Logo`.
3. Add another nav item to the `.navbar-nav` list:
  - Make the nav item float to the right with the `.float-xs-right` class.
  - The nav item link href should be an empty hash (`#`).
  - The nav item text should be `Log In`.

## Footer

1. Open `app/views/layouts/_footer.html.slim`.
2. Replace the `.navbar` div with the following:
  - Create a div with an ID of `#copyleft`.
  - Inside the copyleft div, create another div with a class of `.navbar.nav-inline`.
  - Inside the navbar div, render a copyleft icon with the current year.
3. Above the copyleft div, add the following:
  - Create a div with an ID of `#social-media`.
  - Inside the social media div, create another div with a class of `.navbar.nav-inline`.
  - Inside the navbar div, add the following links:
    - Create 3 links with icons for `twitter`, `facebook`, and `google-plus`.
    - Make sure these links have a class of `nav-link`.
    - Make sure these link icons have a class of `fa-2x`.
