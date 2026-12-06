# CLOTHES FOR ALL

A clothes shop app: yellow, gold, white and orange, prices in Malawi kwacha, delivered worldwide.

## Screens
Splash, sign in (Google, Facebook, Apple, email), sign up, Home, New Product, Latest, Cheap,
Expensive, AI Assistant, Premium, Profile.

## Premium
30% off every product. MWK 2,000 a month, MWK 10,000 a year, MWK 20,000 forever.

## Run the checks
    python3 -m http.server 8124
    node cfa.test.js

## What is demo and what is real
* Products are sample stock in `catalog.js`. Replace the names, prices and photos with yours.
* Sign in is a demo: no account is created and nothing leaves the phone. Real Google,
  Facebook and Apple sign in needs app IDs from those companies.
* The assistant answers from this shop's own catalogue and works offline. A hosted AI model
  can be connected later through `CFA.assistant.setBrain()`.
* Premium turns on the 30% prices without taking money. Real payment needs a mobile money
  or card merchant account.
