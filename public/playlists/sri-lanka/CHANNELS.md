# Sri Lanka TV channels

All 91 Sri Lankan channels in the [iptv-org channel database](https://github.com/iptv-org/database),
with the status of their publicly known live streams.

- **Working** streams are in [`lk.m3u`](lk.m3u) (the site's Sri Lanka preset).
- Every stream URL ever listed for a Sri Lankan channel in iptv-org's
  `streams/lk.m3u` is in [`sources/candidates.m3u`](sources/candidates.m3u)
  (91 URLs for 33 channels).
- Channels marked *official YouTube live* play through YouTube's embedded
  player, straight from the broadcaster's own YouTube channel.
- Status is from the *Check Sri Lanka streams* workflow, which runs on a
  GitHub-hosted runner outside Sri Lanka. A stream that is geo-restricted to
  Sri Lanka, or not on air 24/7, can show as not working here.
- **Sri Lanka only**: iptv-org lists SLT PEOTV streams
  (`str001.peotv.lk/ndrm/live/...`) for TV Derana, Sirasa, Hiru, ITN,
  Rupavahini, Siyatha, Swarnavahini and TNL. They are geo-blocked to Sri
  Lanka (HTTP 403 elsewhere, including GitHub's test runners), so they are
  in `lk.m3u` tagged *Sri Lanka only* and cannot be tested automatically.
- **Radio**: 28 Sri Lankan FM and online radio stations from
  [radio-browser.info](https://www.radio-browser.info/) that play in a browser
  are in [`radio.m3u`](radio.m3u) (the site's Sri Lanka Radio preset).
  Stations that only stream over plain `http://` (SLBC's national services,
  Sirasa FM, Yes FM, V FM and others) cannot play on an HTTPS site.

| Channel | Category | Stream | Website |
|---|---|---|---|
| A Plus Kids TV | kids | — No public stream known |  |
| A/L Kuppiya Television | education | — No public stream known |  |
| Ada Derana 24x7 | news | ✅ Working (official YouTube live) | [www.adaderana.lk](http://www.adaderana.lk/) |
| Ahasa TV | general | ❌ Stream (ahasatv.lk) blocks browsers (CORS) | [ahasatv.lk](https://ahasatv.lk/) |
| Aksharaya TV | general | — No public stream known |  |
| ART Television | general | — No public stream known | [iwsholdings.com](http://iwsholdings.com/) |
| Asia TV | entertainment, family, general | ❌ Current stream (stream.asiatvnet.com) blocks browsers (CORS) | [www.asiatvnet.com](https://www.asiatvnet.com/) |
| Athavan TV | general | ❌ No working stream (5 tested) | [athavantv.com](https://athavantv.com/) |
| Beauty TV | lifestyle | — No public stream known | [beautytv.lk](https://beautytv.lk/) |
| Capital TV | entertainment | — No public stream known | [capitaltv.lk](https://capitaltv.lk/) |
| Channel C | music | — No public stream known | [www.channelc.lk](http://www.channelc.lk/) |
| Channel Eye | general | ❌ No working stream (3 tested) | [www.channeleye.lk](http://www.channeleye.lk/) |
| Channel One | general | — No public stream known | [www.dialog.lk/television-channel-one-tv](https://www.dialog.lk/television-channel-one-tv/) |
| Charana TV | education, entertainment | ❌ No working stream (1 tested) | [charanatv.lk](https://charanatv.lk) |
| Citi Hitz | entertainment | — No public stream known |  |
| Colombo TV | general | — No public stream known |  |
| Damsathara TV | religious | — No public stream known |  |
| DAN Comedy | comedy | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| DAN Music | music | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| DAN News | news | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| DAN Tamil Oli | general | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Dharmavahini TV | religious | — No public stream known |  |
| ETV | general | — No public stream known |  |
| Gaja TV | sports | — No public stream known | [gajatv.lk](https://gajatv.lk/) |
| Guru TV | education | — No public stream known | [guru.lk](https://guru.lk/) |
| Haritha TV | entertainment | ❌ No working stream (2 tested) | [harithanetwork.com](https://harithanetwork.com/) |
| Hi TV |  | — No public stream known | [hitv.dailymirror.lk](http://hitv.dailymirror.lk/) |
| Hiru TV | entertainment | ✅ Working | [www.hirutv.lk](https://www.hirutv.lk/) |
| Holy Mary | religious | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Imai TV | culture | ✅ Working, but has been offline at times (marked Not 24/7) | [imaitv.com](https://imaitv.com/) |
| ITN | entertainment | 🟡 Official YouTube live, only when the channel is broadcasting on YouTube (not 24/7) | [www.itntv.lk](https://www.itntv.lk/) |
| Jaya TV | religious | ✅ Working | [www.jayatv.lk](https://www.jayatv.lk/) |
| Kalvi TV-1 | education | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Kalvi TV-2 | education | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Kalvi TV-3 | education | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Kalvi TV-4 | education | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Karma TV | religious | — No public stream known |  |
| Knowledge TV | entertainment | — No public stream known | [www.hirutv.lk](https://www.hirutv.lk/) |
| Lankasri TV | news | — No public stream known | [lankasri.com](https://lankasri.com/) |
| Meth TV | religious | ❌ No working stream (2 tested) | [methtv.lk](https://methtv.lk/) |
| Methmaga TV | religious | — No public stream known |  |
| Monara TV | entertainment | ❌ No working stream (1 tested) | [monaratv.lk](https://monaratv.lk/) |
| Music TV | music | — No public stream known | [musictv.lk](https://musictv.lk/) |
| NDTV LANKA | entertainment | ❌ No working stream (1 tested) | [www.ndtvlanka.lk](https://www.ndtvlanka.lk/) |
| Nenasa Sinhala A/L | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Sinhala Grade 1-5 | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Sinhala Grade 6-9 | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Sinhala O/L | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Tamil A/L | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Tamil Grade 1-5 | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Tamil Grade 6-9 | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa Tamil O/L | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nenasa TV | education | — No public stream known | [nenasa.lk](http://nenasa.lk/) |
| Nethra TV | general | 🟡 Official YouTube live, only when the channel is broadcasting on YouTube (not 24/7) | [nethratv.lk](https://nethratv.lk/) |
| News1st | news | — No public stream known | [www.newsfirst.lk/live](https://www.newsfirst.lk/live/) |
| Ohm TV | religious | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Parliament of Sri Lanka | legislative | — No public stream known | [www.parliament.lk/en/business-of-parliament/webcast/parliament-live](https://www.parliament.lk/en/business-of-parliament/webcast/parliament-live) |
| Pirai TV | religious | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Pragna TV |  | ✅ Working (official YouTube live) |  |
| Rangiri Sri Lanka TV |  | — No public stream known | [www.rangirisrilanka.lk/tv/home.html](http://www.rangirisrilanka.lk/tv/home.html) |
| Ridee TV |  | — No public stream known |  |
| Rupavahini (Jathika Rupavahini) | general | ✅ Working (720p HLS), plus the official YouTube live (not 24/7) | [www.rupavahini.lk](http://www.rupavahini.lk/) |
| Santhora TV |  | ❌ No working stream (4 tested) |  |
| Sathi TV | religious | ✅ Working (official YouTube live) |  |
| SBC TV | entertainment | — No public stream known | [sbc.lk](https://sbc.lk/) |
| Shakthi TV |  | ✅ Working | [shakthitv.lk](https://shakthitv.lk/) |
| Shraddha TV |  | ❌ No working stream (3 tested) | [www.shraddha.lk](https://www.shraddha.lk/) |
| Sindu TV | music | — No public stream known | [www.sindutv.com](https://www.sindutv.com/) |
| Sirasa TV |  | 🟡 Official YouTube live, only when Sirasa is broadcasting on YouTube (not 24/7) | [sirasatv.lk](http://sirasatv.lk/) |
| Siyasa TV | general | — No public stream known |  |
| Siyatha TV |  | ✅ Working | [siyathatv.lk](http://siyathatv.lk/) |
| Sooriyan TV |  | ❌ No working stream (2 tested) |  |
| Sri Sankara TV | religious | ❌ No working stream (1 tested) | [www.srisankaratv.com](https://www.srisankaratv.com/) |
| Star Tamil Television | movies | ❌ No working stream (2 tested) |  |
| Supreme TV |  | — No public stream known | [www.supremetv.lk](https://www.supremetv.lk/) |
| Swarga TV |  | — No public stream known | [swargatv.com](http://swargatv.com/) |
| Swarnavahini |  | ⚠️ Stream works, but Chrome blocks its CORS header; plays only with the proxy on | [swarnavahini.lk](https://swarnavahini.lk/) |
| Swarnavahini France | general | — No public stream known | [liveat8.lk/LIVESS](https://liveat8.lk/LIVESS/) |
| Swarnavahini UAE | general | — No public stream known | [liveat8.lk/LIVESS](https://liveat8.lk/LIVESS/) |
| Talent TV | sports | ✅ Working | [talenttv.lk](https://talenttv.lk/) |
| The Buddhist |  | ✅ Working (official YouTube live) | [www.thebuddhist.tv](https://www.thebuddhist.tv/) |
| ThePapare TV | news | — No public stream known | [www.thepapare.com](https://www.thepapare.com/) |
| Three Vision TV | religious | — No public stream known | [3vision.lk](https://3vision.lk/) |
| TNL TV | general | ❌ No working stream (2 tested) | [tnltv.lk](https://tnltv.lk/) |
| TV 1 | entertainment | ❌ No working stream (2 tested) | [tv1.lk](http://tv1.lk/) |
| TV Derana |  | ✅ Working (official YouTube live) | [www.derana.lk](http://www.derana.lk/) |
| TV Didula |  | — No public stream known | [www.tvdidula.lk](https://www.tvdidula.lk/) |
| UTV | general | — No public stream known | [www.utv.lk](https://www.utv.lk/) |
| VAPA TV | education | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
| Vasantham TV | general | 🟡 Official YouTube live, only when the channel is broadcasting on YouTube (not 24/7) | [www.vasantham.lk](https://www.vasantham.lk/) |
| Verbum TV | religious | ✅ Working, but did not start in Chrome on some checks (marked Not 24/7) | [www.verbumtv.com](https://www.verbumtv.com/) |
| Yarl TV | entertainment | — No public stream known | [www.dantv.lk](https://www.dantv.lk/) |
