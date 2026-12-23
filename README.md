# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> ArabWatch

<!-- film -->
![Ten seconds of ArabWatch with invented channels: one screen, then four, then nine, then the headlines, the weather and the rate of the dinar](docs/about/flow.gif)

Nine Arabic channels on one screen, with headlines, weather and exchange rates.

**[Open it](https://siteq8.github.io/ArabWatch/)** | [How it works](https://siteq8.github.io/ArabWatch/about/en/) | [بالعربية](#بالعربية)
<!-- /film -->

The page is in Arabic, and it is for anyone who follows more than one Arabic channel at a time. Everything in the film is invented, from the channels to the weather.

## What is on it

- **The screens**: 1, 2, 4, 6 or 9 channels together, played from YouTube without sound until you turn it on. Nothing is asked of YouTube before you press the start button, and the page remembers that you did.
- **The guide**: news channels, channels of the Arabian Gulf and business channels, all with a live stream on YouTube. Choosing a group fills the screens with it, and pressing a channel puts it on or takes it off. Kuwait's own channels are not on YouTube, so they open on [51](https://51.com.kw/), the platform of the Ministry of Information.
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
{ name: 'تلفزيون قطر', from: 'قطر', group: 'الخليج العربي', id: 'uuV5y63SY_s', at: 'QatarTelevision' },
```

`id` is the last part of the address of the live stream on YouTube, and `at` is the name of the channel there. A station that restarts its stream gets a new `id`. The screen then says that the stream has stopped and opens the channel's own page, where the new number is in the address of the live stream. `FEEDS` holds the three news feeds in the same way.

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
## The author

ArabWatch is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait and the author of [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). [My other tools](https://github.3li.info/)

<div dir="rtl">

## بالعربية

<!-- film-ar -->
تسع قنوات عربية على شاشة واحدة، ومعها العناوين والطقس وأسعار العملات.

**[افتحها](https://siteq8.github.io/ArabWatch/)** | [شرحها](https://siteq8.github.io/ArabWatch/about/)
<!-- /film-ar -->

يبدأ كل بث بلا صوت، ولا تطلب الصفحة من YouTube شيئا قبل أن تضغط «شغل البث»، وكل ما في الفيلم من قنوات وصور وعناوين وأسعار مخترع.

إذا أعادت قناة تشغيل بثها أخذت رقما جديدا في YouTube، فتقول شاشتها إن البث متوقف وتفتح صفحة القناة هناك إلى أن يبدل سطرها في `docs/index.html` بالرقم الجديد، أما قنوات الكويت فتفتح في [منصة 51](https://51.com.kw/) التابعة لوزارة الإعلام.

&rlm;ArabWatch من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت ومؤلف [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/)، و[هذه بقية أدواتي](https://github.3li.info/ar/).

</div>
<!-- /about -->

## Licence

MIT, see [LICENSE](LICENSE). The streams, the news and the names of the channels belong to their owners. The fonts of the pages are Righteous and Fustat, both under the SIL Open Font License.
