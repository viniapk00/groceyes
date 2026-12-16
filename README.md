# GrocEyes · Shopper dashboard

Is this food OK for my restrictions, and why? GrocEyes checks 1.57 M Korean consumer foods against eight
restrictions (halal, vegan, gluten-, dairy-, egg-, nut-, soy- and seafood-free) and 32 ingredient groups you can
avoid, by the ingredient list or also by what the same factory makes.

Open it: https://viniapk00.github.io/groceyes/

- **Product check**: a verdict for your profile, the ingredient behind it, and a product you can buy instead.
- **Scan & add product**: scan a barcode (camera or photo) among the registry's barcodes, or add a product by typing
  its ingredient list; it is labelled in the page with the same dictionary and rules as the database.
- **My inventory**: + Add (and − to take one out) on every product and recommendation; edit the quantity and a note; checked again whenever you apply a new profile. Your own added products can be edited too.
- **Ingredient filter** and **Eligible catalog**: what your profile leaves you, exact over all products; every list shows only what passes it.

`index.html` holds the dashboard and its data; `scan.json` (barcodes) and `words.json` (ingredient dictionary) load
when you first scan or add a product. Barcode reading: ZXing (`zxing-0.21.3.min.js`, Apache License 2.0).
Data: MFDS Food Safety Korea Open API and data.go.kr; Open Food Facts (ODbL 1.0).
Data Engineering, POSTECH, Fall 2026 · Vinia Permata Kusuma.
