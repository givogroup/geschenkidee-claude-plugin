# geschenkidee.de gift finder for Claude

Helps you find a gift you can order on [geschenkidee.de](https://geschenkidee.de),
an online gift shop in Germany run by GIVO Group B.V.: experience gifts
(Erlebnisgeschenke), gift vouchers (Gutscheine), hotel stays and gift boxes.

## What's inside

- **Skill `geschenkidee-gift-finder`**: asks at most two short questions (who
  the gift is for, where in Germany, budget), searches the shop and shows 3 to 5
  gifts with their price and why they fit.
- **Connector geschenkidee.de** (`https://mcp.geschenkidee.de/mcp`): searches
  gifts, shows the details of one gift and answers questions about delivery,
  validity and returns. All tools only read data. No account is needed.

## Install

- **Claude (web and desktop):** Customize → Plugins → Add → Add marketplace →
  `givogroup/geschenkidee-claude-plugin`, then add **geschenkidee-gift-finder**.
- **Claude Code:**

  ```
  /plugin install geschenkidee-gift-finder --marketplace givogroup/geschenkidee-claude-plugin
  ```

## Ordering

Each gift has a link that puts it in your basket on geschenkidee.de. Nothing is
bought in Claude: you check the basket and pay on the website.

## Example prompts

- I am looking for gifts for my dad in Berlin
- Erlebnisgeschenk für zwei in Hamburg
- Wie lange ist ein Gutschein von geschenkidee.de gültig?

## Privacy and support

- Privacy policy: https://geschenkidee.de/datenschutz (section "Claude (KI-Assistent)")
- Terms: https://geschenkidee.de/agb
- Help: https://geschenkidee.de/ki-assistent · https://geschenkidee.de/kontakt

## License

The files in this repository are under the MIT license (see `LICENSE`). The
names "geschenkidee.de" and "GIVO" and the logo are trademarks of GIVO Group
B.V. and are not covered by that license.
