# Shopping Routes

Turn a shopping list into the best routes through nearby shops

## Why it could work

In Sweden, I found price comparison but no route planning. None of the services below seems to combine any type of product, public transport, and how likely each item is to be in stock.

## How it works

Write a list of what you want to buy. Each item is either:

- **A group**: anything matching "sauna hat" and similar words
- **A specific product**: a perfume's exact brand, name and size

Add your starting point and how you travel: on foot, by bike, by public transport or by car.

You get a few routes to compare: the cheapest within a time and distance limit, the fastest, and up to two in between if their price or time differs enough. Each shows product prices, travel cost, total time, order of stops and how likely the items are to be in stock.

It would start in one city: Stockholm.

## Hard problems

- **Prices and stock data** (open): read shops' websites, or use existing product data services. Unknown how many shops publish stock per store, and whether their terms allow using it.
- **Is it in stock?** (partly solved): there is no guarantee. Every stop is labelled, for example "in stock online", "probably has it" or "call first". How to judge "probably" is open.
- **Identifying products** (idea, untested): match specific products on barcode, or on brand, name and size. Let a language model decide what belongs in a group. Matching is hardest when shops describe the same product differently.
- **Calculating routes** (solvable): get travel times from an existing maps or public transport service, then compare combinations of shops and stop orders. Long lists may need a limit on items or stops.

## First test

Take 20 varied products in Stockholm and count how many can be found with a price and a believable stock status.

## Competitors

Services solving the same problem:

- [offerhopper.ai](https://offerhopper.ai/)
- [Grocery Routes](https://www.groceryroutes.com/)
- [CartLens](https://www.cartlens.co/)
- [ShopSmart](https://www.shop-smart.store/)

In Sweden, [Matpriskollen](https://matpriskollen.se/), [Foodrunners](https://www.foodrunners.se/), [Matprisguiden](https://matprisguiden.se/) and [Matkollen](https://matkollen.nu/) compare grocery prices. [Prisjakt](https://www.prisjakt.nu/) covers most other products and has shopping lists.
