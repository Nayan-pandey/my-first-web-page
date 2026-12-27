# My First Web Page

A one-page personal profile built with semantic HTML and an external CSS stylesheet.

## Preview

![Full profile page](profile-screenshot.png)

## Files

- `index.html` — page structure, navigation, and contact form
- `styles.css` — colors, typography, spacing, and responsive layout
- `avatar.svg` — local profile illustration
- `profile-screenshot.png` — full-page browser screenshot
- `box-model.png` — Chrome DevTools Computed panel for the About Me heading

## Run locally

Open `index.html` in a browser. The About, Skills, and Contact links jump to their sections. The contact form uses browser validation for required text, email, and number fields. It is a static practice form and does not deliver or store messages.

## HTML and CSS used

The page uses `header`, `nav`, `main`, `section`, and `footer` elements. The main heading is an `h1`, followed by section headings using `h2`. The illustration has alternative text, and each form field has a connected label. The stylesheet uses element selectors such as `body`, class selectors such as `.hero`, and the ID selector `#contact`. Padding, margins, and borders provide box-model spacing. The color palette uses purple, white, and dark navy with an Arial font stack.

## DevTools box model

I inspected the About Me heading in Chrome DevTools and opened the Computed tab to view its content, padding, border, and margin.

![DevTools box model](box-model.png)

## Reflection

When I enter a website address, the browser looks up the server's IP address using DNS if it needs to. It connects to the server and sends an HTTP request for the page. The server returns HTML, and the browser can request additional files such as CSS and images. The browser reads the HTML and CSS to work out the page structure and styles. It then calculates the layout and paints the page on the screen.
