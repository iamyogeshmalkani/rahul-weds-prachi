# Rahul weds Prachi

Wedding e-invitation. Open `index.html`, tap the wax seal, then scroll through the invitation, Haldi, Mehendi & Sangeet, Shubh Vivah and RSVP pages.

## Pahadi (Kumaoni) template: `pahadi/`

A fully Kumaoni version of the cartoon invitation that anyone can reuse. Every name, date, time and the venue live in the `WEDDING` block at the top of the script in `pahadi/index.html`. Edit that block and nothing else. The names in it (Kartik & Gauri, Joshi & Pant families) are samples.

What's Kumaoni in it:
- **Groom:** yellow kurta over a white dhoti. He wears an Uttarakhandi pahadi topi with a Brahmakamal pin for the Haldi and Sangeet, and the conical mukut with Ganesha and a suwa (parrot) for the baraat and pheras.
- **Bride:** red ghagri, angra (full-sleeved blouse), rangwali pichhoda (saffron, red bandhani dots, swastik motif, gota border), Kumaoni nath, galobandh, hansuli, a long gold chain, and her own mukut for the pheras.
- **Ceremonies:** Suwal Pathai & Haldi (suwal drying on soop baskets, phyoli flowers), Mehendi & Jhoda-Chanchari (a line of Jhoda dancers, a hurkiya with his hurka, temple bells), the baraat (red and white nishan flags, masakbeen, ransingha, dhol, a chholiya dancer, dhuli arghya at a Kumaoni house), then Kanyadaan & Saat Phere in the courtyard of a Kumaoni home (watercolour peaks and coloured bunting above, a slate eave hung with marigold strings, a carved blue door frame around a red door, a stone angan with a geru plinth striped in white vasudhara, a square havan vedi, brass samai lamps, and a thali and kalash marked with a swastik). For the pheras the groom wears an ivory lattice sherwani with a red-and-gold stole.
- **Everywhere:** Aipan art, ghughuti birds, deodar and buransh trees, Himalayan peaks, and *शकुना दे* from the Shakunakhar songs.

After changing the names, retake `pahadi/preview.jpg` (the link preview image) with a 1200 × 630 screenshot of the cover.

## Cartoon template: `cartoon/`

The simple cartoon invitation (the same art as `caricature/`) as a reusable template. As with `pahadi/`, every name, date, time and the venue live in the `WEDDING` block at the top of the script in `cartoon/index.html`. The names in it (Aarav & Anaya, Sharma & Gupta families, Jaipur) are samples.

## Photo template: `photo/`

The photo card (the envelope that opens on a wax seal, then the palace-arch pages) as a reusable template. Every name, date, time, the venue and the WhatsApp number live in the `WEDDING` block at the top of the script in `photo/index.html`. The names in it (Aarav & Anaya, Sharma & Gupta families, Jaipur) are samples. The photos, opening video and music are shared with the original from `img/` and `audio/`. The page title, description and link preview at the top of the file are written by hand, so change them to match.

The envelope shows a tapping hand on the seal instead of the "Tap the seal" line, and the Ganesha medallion uses `images/ganesha.png`.

The Mehendi & Sangeet and Vivah pages carry a medallion with a real photograph, cut out from its background and set on the same cream medallion: a dholak, and a brass Kamatchi lamp. The Haldi and RSVP pages have no medallion. Each picture is a PNG in `images/`, so you can swap either. The photos come from Wikimedia Commons; keep this credit with the files:

- `images/dholak.png`: "Dholak dhol drum, one of many percussion instruments of South Asia" by adil113, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0), cropped and cut out
- `images/diya.png`: "Kamatchi Vilakku" by Saral Shots, [CC0](https://creativecommons.org/publicdomain/zero/1.0/), cropped and cut out

On every page the medallion arrives first, then the lines of text appear one after another.

What guests can do on each page:

- **Envelope:** tapping the seal plays a paper letter being opened (`audio/envelope.mp3`), and phones that support it give a short buzz.
- **Mehendi & Sangeet:** tap anywhere to hear 1.5 seconds of a fast dhol beat (`audio/dholak.mp3`). The lanterns flash with it. Tapping again while it plays does nothing, so the beat never overlaps itself.
- **Every page:** a faint gold sheen passes once across the gilt frame as the page arrives.
- **Shubh Vivah:** tap and rose petals and rice drift down from the top of the screen over the mandap. The sacred fire flares as they settle. This one is silent on purpose.
- **Join Us:** the palace is shown at dusk, with lit lanterns and a few stars. Guests tick which ceremonies they will attend, and "Reply on WhatsApp" writes the message for them (for example "We would be delighted to attend… for Sangeet and Vivah"). If no ceremony is ticked, the message becomes a polite regret. "Save the dates" downloads one calendar file with all three ceremonies, which works on iPhone and Android. "Share to Status" makes a 9:16 picture of the card with the names and date, ready for WhatsApp Status or Instagram Stories. The calendar file and the picture both come from the `WEDDING` block.

The Sangeet and Vivah pages show the same small tapping finger until the guest first taps. The two sound effects were supplied by the couple's side: "Dhol beat fast" by pluggedinrecords (cut to its first 1.5 seconds) and "Open paper letter envelope" by audioartist. Both files are the stock sites' preview versions, so check the licence on each site, or buy the full sound, before the invite goes out publicly. The mute button silences them along with the music.

In both templates the tap prompts carry no words. An animated hand taps each interactive spot. On the Haldi page guests tap or rub the couple's faces. The phera count appears once the guest starts the pheras.

Both templates open with a baby Ganesha picture (`images/ganesha.png`) at the top of the first page. To use a different one, replace that file. The RSVP page has no tracing game.

Both templates also use the photo template's sounds: opening the card plays `audio/envelope.mp3`, and tapping the Sangeet page plays the 1.5-second `audio/dholak.mp3` (a tap while it is still playing is ignored, so it never overlaps).

On the Baraat page of both templates the crackers play `audio/fireworks.mp3`, a firework-show recording from Freesound (freesound_community). It fades out a few seconds after the last rocket.
