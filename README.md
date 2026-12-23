# LPG Receipt Generator

A mobile-first LPG receipt generator by **CM AUTOMATIONS** (Okezie Chinomso Michael).

This public portfolio edition is a demonstration of a real business digitisation project. It uses fictional station branding, illustrative prices and clearly marked sample receipts; it is not a payment processor or accounting system.

## The problem

An LPG station needed a simple way to calculate the price of gas sold and issue thermal receipts without the complexity of a full point-of-sale system.

## The solution

A static, browser-based application that works without a backend or user accounts.

- Sales by kilogram or naira amount, with automatic calculation.
- Device-local price preference and receipt numbering.
- Cash, transfer and POS payment labels.
- Nigerian local date and 12-hour time.
- 58 mm receipt preview and print stylesheet.
- Android RawBT integration using ESC/POS raster and text data.
- Receipt image sharing/downloading and browser print/PDF.
- Offline support via service worker, plus an exportable HTML copy.

## Technologies

HTML, CSS, JavaScript, Canvas API, LocalStorage, Service Worker API, Web Share API, ESC/POS and RawBT.

## Run locally

No dependencies or build step are required. Open `index.html` directly, or serve the project folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000. For Android RawBT integration, install RawBT and configure a compatible thermal printer. Service workers require HTTPS or localhost.

## Test

1. Set price to NGN 1,200/kg and enter 12.5 kg. Expected total: NGN 15,000.00.
2. Select sale by amount and enter NGN 5,000. Expected quantity: approximately 4.167 kg.
3. Select Transfer and verify the receipt preview.
4. Try Print / PDF or Share / Save and verify that the demo notice appears.
5. Start a new receipt and confirm that the price is retained and the number changes.

Direct RawBT hardware printing depends on the Android device and compatible printer; it should be tested before operational use.

## Development approach

AI-assisted development, including requirements definition, iterative prompting, implementation review, browser testing and deployment. The production application and this demonstration are separate.

## Author

Okezie Chinomso Michael — CM AUTOMATIONS.
