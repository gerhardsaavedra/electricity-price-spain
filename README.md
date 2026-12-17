# Electricity Price Spain ⚡

Web app that shows today's hourly electricity prices in Spain, to help you find the cheapest time to use your appliances.

![Screenshot](images/screenshot.jpeg)

## Live demo

[Open the app](https://gerhardsaavedra.github.io/electricity-price-spain/)

## Features

- Today's 24 hourly prices (PVPC), loaded automatically from the Red Eléctrica de España API
- Summary cards with the cheapest hour, the most expensive hour and the average price
- Traffic-light colors: green for cheap, red for expensive
- Responsive design: works on mobile and desktop
- Friendly error message if the prices can't be loaded

## Tech stack

- HTML
- CSS (Flexbox, CSS variables)
- JavaScript (fetch, async/await, DOM)
- Red Eléctrica de España API
- GitHub Pages

## Technical decisions

- **Checking `response.ok`:** `fetch` only fails when there is no network. A 404 or 500 response must be detected manually, so the app throws an error and shows a friendly message.
- **`textContent` instead of `innerHTML`:** to prevent XSS. The text is always treated as plain text, never as HTML.
- **Dividing by `prices.length`, not by 24:** on daylight saving days, a day has 23 or 25 hours, so a fixed 24 would give a wrong average.
- **3 decimals:** with 2 decimals, prices like 0.129 and 0.131 would both show as 0.13, and users couldn't tell which one is cheaper.
- **Formatting only when displaying:** prices stay as numbers so they can be compared and calculated. They are formatted only when rendered.
- **Accessible colors:** I measured the color contrast with WebAIM and darkened the green until it passed the 4.5:1 minimum.

## Next steps

- Bar chart with the day's prices
- Highlight the current hour in the list
- Show tomorrow's prices (published around 20:15)
- Custom dark mode

## Author

Gerhard Saavedra · [LinkedIn](https://www.linkedin.com/in/gerhardsaavedra/) · [Portfolio](https://gerhardsaavedra.github.io/portfolio/)
