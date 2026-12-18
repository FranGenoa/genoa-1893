# Genoa 1893

> **Inspiration.** This project was inspired by the work of **Christopher Su**: [his interactive Claude artifact](https://claude.ai/artifact/71ZmZ1wL6Lr27H72dsuVKR) showed how a single web page can tell a historical story as a cinematic, scene-by-scene experience. *Genoa 1893* borrows that idea and applies it to the history of Genoa CFC. Thank you, Christopher, for the inspiration.

**An interactive, browser-based short film about how Genoa Cricket and Football Club began, from its founding at the British Consulate in 1893 to the first Italian football championship in 1898.**

▶ **Experience it live:** https://frangenoa.github.io/genoa-1893/

## Watch the film

<p align="center">
  <a href="https://frangenoa.github.io/genoa-1893/media/genoa-1893-the-beginnings.mp4">
    <img src="media/genoa-1893-poster.jpg" alt="Genoa 1893: The Beginnings. Click to play the video" width="100%">
  </a>
</p>

<p align="center">
  <b>▶ <a href="https://frangenoa.github.io/genoa-1893/media/genoa-1893-the-beginnings.mp4">Play “Genoa CFC: The Beginnings” (1:52)</a></b>
  &nbsp;·&nbsp;
  <a href="media/genoa-1893-the-beginnings.mp4">MP4 in this repo</a>
</p>

---

## The story

The film has 13 scenes, each built from historical records:

| # | Year | Scene |
|---|------|-------|
| 1 | 1893 | **Europe:** the sea routes that brought British trade and coal to Genoa |
| 2 | 1893 | **The port of Genoa:** the city's English community |
| 3 | 1893 | **The British Consulate, 7 September:** the *Genoa Cricket and Athletic Club* is founded under consul Charles Alfred Payton |
| 4 | 1894 | **The Campasso, Sampierdarena:** the club's first playing field |
| 5 | 1896 | **The coal quay:** Dr James Richardson Spensley arrives, and the Football Section forms |
| 6 | 1897 | **The club meeting, 10 April:** Hermann Bauer becomes president, and membership opens to up to fifty Italians (interactive slider) |
| 7 | 1897 | **Ponte Carrega, by the Bisagno:** a cycle track becomes a football ground |
| 8 | 1898 | **Ponte Carrega, 6 January:** the first match against a Turin side |
| 9 | 1898 | **Genoa to Turin:** the journey to the first championship |
| 10 | 1898 | **Velodromo Umberto I, 8 May:** the semi-final against Ginnastica Torino |
| 11 | 1898 | **The final:** Genoa beat Internazionale Torino 2–1 after extra time |
| 12 | 1898 | **The first champions of Italy:** the Duke of the Abruzzi Cup |
| 13 | Today | **Genoa:** an epilogue |

## Controls

| Action | Keyboard | Mouse / touch |
|---|---|---|
| Start | `Enter` / `Space` | Click **Begin** |
| Next beat / scene | `→`, `Space`, `Enter` | Click / tap |
| Previous scene | `←` | — |
| Mute / unmute | `M` | Sound button |
| English / Italiano | — | **EN · IT** switch, top right |

Best experienced with sound on, on a desktop or tablet.

### Language

The film is available in **English** and **Italian**. Use the **EN · IT** switch at the top right, on the start screen or at any point during the film; the captions, places and labels change immediately. Your choice is remembered on that device. Without a saved choice, the film follows the browser's language. To link to a specific language, add `?lang=it` or `?lang=en` to the address, for example https://frangenoa.github.io/genoa-1893/?lang=it.

## How it's built

- **One self-contained file:** everything is in `index.html`, with no build step, no dependencies to install and no external requests (apart from the Instagram link).
- **3D:** [Three.js](https://threejs.org/), embedded inline. Scenes, lighting, weather and figures are generated in code.
- **Sound:** a procedural score and ambience (sea, gulls, bells, crowd, mandolin, accordion and brass) synthesised live with the Web Audio API. No audio files are used.
- **Typography:** Libre Caslon Text, Instrument Sans and IBM Plex Mono, embedded as WOFF2.
- **Hosting:** GitHub Pages from the `main` branch.

### Run locally

```bash
git clone https://github.com/FranGenoa/genoa-1893.git
cd genoa-1893
python -m http.server 8000
# open http://localhost:8000
```

(You can also open `index.html` directly in a browser. A local server avoids autoplay and file-access quirks in some browsers.)

## Historical sources

The narrative was checked against:

- [Fondazione Genoa 1893](https://www.fondazionegenoa.com/), including its club history and *Genova e gli Inglesi* itinerary
- Museo della Storia del Genoa: the *Atto Costitutivo* and *Libro dei Conti* (1893)
- [Genoa CFC: official history](https://www.genoacfc.it/)
- FIGC records of the 1898 championship

Corrections are welcome. Please open an issue and include a source.

## Credits

- **Inspiration:** [Christopher Su](https://claude.ai/artifact/71ZmZ1wL6Lr27H72dsuVKR)
- **Concept, history and production:** [FranGenoa](https://github.com/FranGenoa)

## License

The code and original text are released under the [MIT License](LICENSE).

### Third-party components

- **Three.js:** © 2010–2021 Three.js Authors, MIT License
- **Libre Caslon Text, Instrument Sans, IBM Plex Mono:** SIL Open Font License 1.1

### Trademarks and disclaimer

This is an independent, non-commercial fan project. It is not affiliated with or endorsed by Genoa Cricket and Football Club S.p.A. or Fondazione Genoa 1893. The Genoa CFC name and crest are trademarks of their respective owners. They are used here only for commemorative purposes and are **not** covered by the MIT License.

*Forza Genoa. ❤️💙*
