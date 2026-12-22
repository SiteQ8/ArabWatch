<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="ArabWatch">
  </picture>
</p>
<!-- /logo -->

# ArabWatch

A page for watching Arabic television channels live, one or several at a time, with the latest news under them. The page is in Arabic.

Open it at [siteq8.github.io/ArabWatch](https://siteq8.github.io/ArabWatch/).

<p align="center"><img src="docs/about/shot-ar.webp" width="760" alt="The page: a large screen beside the guide of 29 channels"></p>

## What is on it

- **The screens**: 1, 2, 4, 6 or 9 channels together, played from YouTube without sound until you turn it on. Nothing is asked of YouTube before you press the start button, and the page remembers that you did.
- **The guide**: 29 channels in seven groups, for news, Kuwait, Saudi Arabia, the UAE, the rest of the Arabian Gulf, Egypt and sport. Choosing a group fills the screens with it, and pressing a channel puts it on or takes it off.
- **The news**: headlines from Al Jazeera, BBC Arabic and France 24, newest first. Each one opens on its own site.
- **The day**: the weather in Kuwait, what one Kuwaiti dinar is worth in eight currencies, and the time in eight cities.
- **A map** of the region and links to fifteen other newspapers and news sites.

## Run it

It is one HTML file with no build and no dependencies.

```bash
git clone https://github.com/SiteQ8/ArabWatch.git
cd ArabWatch/docs
python3 -m http.server 8000     # http://localhost:8000
```

## Change a channel

The channels are the `CHANNELS` list in `docs/index.html`, one line for each:

```js
{ name: 'تلفزيون الكويت', from: 'الكويت', group: 'الكويت', id: 'b3XwOlbEVBU' },
```

`id` is the last part of the address of the live stream on YouTube. A station that restarts its stream gets a new one, and the old one stops playing. The link under a screen searches YouTube for the channel, which is the quickest way to find the new number. It is hidden when six or nine channels are shown, so that their names fit. `FEEDS` holds the three news feeds in the same way.

## Where the data comes from

| Part | Source |
| --- | --- |
| Channels | YouTube, through its own player |
| News | The feeds of the three sites, read through [rss2json](https://rss2json.com/) |
| Weather | [Open-Meteo](https://open-meteo.com/) |
| Currencies | [ExchangeRate-API](https://www.exchangerate-api.com) |
| Map | Google Maps, only after you open it |

The browser asks these services directly. When one of them does not answer, its part of the page says so and shows no figure in its place.

<!-- about -->
## About

A page for anyone who follows more than one Arabic channel at a time. It shows up to nine of them together from YouTube, with the latest news, the weather in Kuwait and exchange rates. It is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. Each channel has a stream number on YouTube that changes when the station starts its stream again, so one line of the page is updated and the rest stay as they are.

<div dir="rtl">

## عن الأداة

صفحة لمن يتابع أكثر من قناة عربية في وقت واحد، تعرض له حتى 9 قنوات معا من YouTube، وبجانبها آخر الأخبار والطقس في الكويت وأسعار العملات.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت.

لكل قناة رقم بث في YouTube يتغير إذا بدأت القناة بثا جديدا، فيبدل الرقم في سطر واحد من الصفحة وتبقى بقية القنوات كما هي.

</div>
<!-- /about -->

## Licence

MIT, see [LICENSE](LICENSE). The streams, the news and the names of the channels belong to their owners.
