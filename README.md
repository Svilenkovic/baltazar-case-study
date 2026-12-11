<a href="https://baltazar-rijeka.hr/"><img src="media/cover.jpg" alt="Rođendaonica Baltazar, home page on a laptop and a phone" width="100%"></a>

# Rođendaonica Baltazar

A brighter website for a children's party venue in Rijeka, with base prices, a CSV price list, a photo gallery and click-to-edit on their own hosting.

**[baltazar-rijeka.hr](https://baltazar-rijeka.hr/)** · [Case study](https://svilenkovic.com/portfolio/baltazar) · [Srpski](README.sr.md)

> [!NOTE]
> Client project. The source code belongs to the client and stays in a private repository. This page describes what I built and how.

<table>
  <tr><td><b>Client</b></td><td>Rođendaonica Baltazar</td></tr>
  <tr><td><b>Industry</b></td><td>Children's birthday parties and playroom</td></tr>
  <tr><td><b>Location</b></td><td>Rijeka, Croatia</td></tr>
  <tr><td><b>Type</b></td><td>Multi-page website with click-to-edit</td></tr>
  <tr><td><b>My role</b></td><td>Redesign and development</td></tr>
  <tr><td><b>Stack</b></td><td>PHP, SQLite, WebP, CSV price list, JSON-LD</td></tr>
</table>

## About the project

Baltazar in Potok, Rijeka hosts children's birthday parties with entertainers, mascots and a bouncy castle. They wanted a more modern website that keeps the layout and content of the old one: home, party prices, photo gallery and contact. They also wanted it faster on a phone and easy to change themselves.

Since November 2026 Croatian law requires a base price next to every consumer price and a machine-readable price list, so the prices page shows the base price from 10 September 2026 for both packages and all eleven extras. When the venue changes a price in the editor, the site writes a new CSV price list on its own, at the same permanent address. Everything else, from texts and photos to reviews, is changed with a click on the page itself, and the site runs on the hosting the venue already had.

## What I built

- A brighter look on the old page layout, with the name in rainbow letters as on their logo
- Prices with the base price and a CSV price list that updates on every price change
- Click-to-edit for texts, prices, photos and reviews, with a history to restore earlier versions
- A gallery of 56 party photos, each in three WebP sizes
- An inquiry form with date, number of children and package, sent to their mailbox
- Redirects from the old .html addresses to the new pages

## Results

| | Performance | Accessibility | Best practices | SEO |
| :-- | :-: | :-: | :-: | :-: |
| Mobile | 100 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

Lighthouse, lab test of the live site, December 2026.

## Screenshots

<table>
  <tr>
    <td width="68%" valign="top"><img src="media/desktop.webp" alt="Rođendaonica Baltazar, home page on a 1440 px screen"></td>
    <td width="32%" valign="top"><img src="media/mobile.webp" alt="Rođendaonica Baltazar, home page on a phone"></td>
  </tr>
</table>

---

<sub>Built by [D. Svilenković](https://svilenkovic.com).</sub>
