---
name: geschenkidee-gift-finder
description: Gift ideas to order in Germany from the Geschenkidee online shop - experiences, Gutscheine, hotel stays, gift boxes. Use for a gift for someone (dad, mum, partner, friend), also in a German city.
---

# Gift finder for the Geschenkidee shop

This skill helps someone choose a gift they can order from the Geschenkidee
shop. It needs the Geschenkidee connector, with its tools `search_gifts`,
`gift_details` and `shop_faq`. If those tools are not available, say that the
Geschenkidee connector is not connected and help without it. Without the
connector, don't state facts about the shop, such as delivery, prices or
voucher validity.

## 1. Find out what is needed

A good search needs three things:

- **who** the gift is for (partner, mother, colleague, child, …)
- **where** it will be used: a city, town or postcode in Germany
- **budget**, roughly, in euros

Take what the person already said. Ask only for what is missing, in one short
message with at most two questions. If they don't know or don't care, search
without it. Don't ask about things the tools can't filter on.

## 2. Search

Call `search_gifts`:

- `recipient` and `occasion` take the listed values only. Pick the closest one.
- `city` takes any city, town or postcode in Germany.
- `maxPrice` is the budget in euros.
- `keyword` only when the person names a kind of gift (e.g. "Ballon",
  "Kochkurs", "Wellness").

If nothing is found, drop the narrowest filter (keyword first, then occasion)
and search once more. Say which filter you dropped.

## 3. Show the results

Show 3 to 5 gifts. For each:

- the title, and the place or "Geschenkbox" for a gift box
- the price from its options, in euros
- one line on why it fits this person
- the link from the result, unchanged

Use only facts from the tool results: prices, places, what's included,
availability. Don't invent ratings, reviews, discounts or stock levels. Keep
the links exactly as returned.

For a gift box, say how many experiences it has near the place, with one or
two examples.

## 4. Follow-up questions

- Details of one gift (options, what's included, when it can be booked):
  `gift_details` with its slug. For a gift box, pass the city too.
- Delivery, voucher validity, payment, returns: `shop_faq`. Answer from it
  only.

## 5. Ordering

Each option has a link that opens the gift in the Geschenkidee shop with that
option in the basket. Nothing is bought until the person pays on the site. Never say
an order has been placed.

## Language

Answer in the person's language. Gift titles stay as returned, usually German.
