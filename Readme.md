# Phase Dominance in High-Fidelity Audio: Frequency Response Is a Mythos

> *"Phase dominance is all and everywhere — frequency response is a mythos."*  
> *"A flat frequency response by itself has never ruined sound — forcing it at the expense of phase and time coherence has."*  
> *"Forget frequency response and dB curves. A flat frequency response does not create good sound. All of my systems have a miserable frequency response – broken!"* — **Udo Petscher** (early 1990s)

---

## Why This Repository Exists (A Missing Link in Audio Engineering) / Warum dieses Repository einzigartig ist

In digital signal processing (Oppenheim & Lim, MIT, 1981), it has long been proven that **phase carries the structural intelligence of both images and speech**, while magnitude alone is unintelligible. Yet in loudspeaker and Hi-Fi engineering, this fundamental truth was almost universally ignored in favor of a ruler-flat magnitude curve. **A comprehensive Google web search and AI literature analysis (as of November 2026) confirms zero prior public matches worldwide** connecting DSP phase-dominance theory, human ear-canal psychoacoustics, and uninverted linear-phase crossover topology into one unified, reproducible framework.

In der digitalen Signalverarbeitung (Oppenheim & Lim, MIT, 1981) ist seit Jahrzehnten bewiesen, dass **die Phase der eigentliche Informationsträger von Bildern und Sprache ist**, während die Amplitude allein unverständlich bleibt. Im Hi-Fi- und Lautsprecherbau wurde diese Erkenntnis jedoch fast vollständig zugunsten eines glatten Amplituden-Lineals ignoriert. **Eine umfassende Google-Websuche sowie eine KI-gestützte Literatur- und Webanalyse (Stand: November 2026) liefern weltweit null Treffer** für ein öffentliches Dokument, Fachbuch oder Forum, das DSP-Phasendominanz, Psychoakustik der Gehörgangsresonanz und ungedrehte, phasenlineare Weichentopologie zu einem geschlossenen, nachbaubaren Gesamtkonzept verbindet.

---

## The Proof: Phase–Magnitude Swap / Der Beweis: Phase-Magnitude-Swap

Combine the **magnitude spectrum $\vert{}A(\omega)\vert{}$** of Song A with the **phase spectrum $\varphi_B(\omega)$** of Song B ($Y(\omega) = \vert{}A(\omega)\vert{} \cdot e^{j\varphi_B(\omega)}$):
* **You hear Song B (the phase donor):** Rhythm, transients, speech intelligibility, and spatial structure come from **phase**, while Song A's magnitude acts merely as a static EQ filter.
* **The Hi-Fi consequence:** Forcing a flat magnitude curve by scrambling phase across the vocal band (**300 Hz – 3.5 kHz**) destroys spatial realism.

Kombiniert man den **Amplitudengang $\vert{}A(\omega)\vert{}$** von Song A mit dem **Phasengang $\varphi_B(\omega)$** von Song B ($Y(\omega) = \vert{}A(\omega)\vert{} \cdot e^{j\varphi_B(\omega)}$), passiert Folgendes:
* **Man hört Song B (den Phasen-Spender):** Rhythmus, Transienten, Sprachverständlichkeit und Raumstruktur stecken in der **Phase**; Song A wirkt nur wie ein statischer Equalizer.
* **Die Hi-Fi-Konsequenz:** Jedes gewaltsame Glattbügeln der Amplitude auf Kosten der Phase im Sprachband (**300 Hz – 3,5 kHz**) zerstört die räumliche Realität.

---

## Read the Full Story & Practical Guide / Lies die ganze Geschichte & Bauanleitung

**Curious how I discovered this in practice back in the 1990s — inspired by two legends of audio engineering, Udo Petscher and Jörg Panzer — and how you can apply it to your own loudspeakers and DSPs today?**  
**Neugierig, wie ich genau das Anfang der 1990er-Jahre in der Praxis herausgefunden habe – inspiriert von zwei Legenden der Audiotechnik, Udo Petscher und Jörg Panzer – und wie du es heute selbst in deinen Lautsprechern und DSPs umsetzt?**

* 🇩🇪 **[Weiterlesen auf Deutsch (`DE/README.md`)](./DE/README.md)** – *Vergiss den Frequenzgang: Phasenlinearität, Psychoakustik und das Geheimnis hinter „messtechnisch kaputten“ Lautsprechern*
* 🇬🇧 **[Continue reading in English (`EN/README.md`)](./EN/README.md)** – *Forget Frequency Response: Phase Linearity, Psychoacoustics, and the Secret Behind "Technically Broken" Loudspeakers*
