# Vergiss den Frequenzgang: Phasenlinearität, Psychoakustik und das Geheimnis hinter „messtechnisch kaputten“ Lautsprechern

> **„Vergiss den Frequenzgang und die dB-Kurven. Ein sauberer Frequenzgang macht keinen guten Klang. Alle meine Systeme haben einen miserablen Frequenzgang – kaputt!“**  
> — *Udo Petscher, P-HiFi / PETechnology, Weißenburg (Anfang der 1990er)*

## Inhalt

1. Warum dieser Artikel existiert
2. „Ohrenbahrung“ im Sudio von Udo Petscher, Weißenburg
3. Der Blick in die Psychoakustik: Wie das Gehör wirklich arbeitet
4. Das Konstruktionsprinzip: Die 5 Säulen
5. Von SPICE zu AkAbak 1.00: Der mathematische Beweis
6. Die Umsetzung in Hardware: Kegelzylinder, Luftspulen und Soft-Clipping
7. Der Praxistest: „Thriller“ auf 100 m² und der T-Rex in „Jurassic Park“
8. Anleitung: Wie man heutige HiFi- und DSP-Systeme auf diesen Klang trimmt
9. Literatur & Werkzeuge

---

## 1. Warum dieser Artikel existiert

In den 1980er- und 1990er-Jahren galt ein schnurgerader Amplitudenfrequenzgang ($\pm 1\text{ dB}$) als das unantastbare Dogma der gesamten Audio- und HiFi-Welt. Testsiege in Fachzeitschriften wurden am dB-Lineal entschieden.

Gleichzeitig gab es in Weißenburg (Bayern) einen eigenwilligen Entwickler – **Udo Petscher** –, dessen Lautsprecher und modifizierte Zuspieler auf jedem klassischen Messschrieb „kaputt“ aussahen, im direkten A/B-Hörvergleich jedoch konventionelle High-End-Anlagen deklassierten und selbst bei extremen Diskotheken-Pegeln völlig schmerzfrei klangen. In seinem eigenen Buch (*Ohrenbahrung in HiFi*) wie auch in späteren Foren-Diskussionen wurde zwar viel über das Hörerlebnis geschrieben, aber **kein einziges Wort darüber verloren, wie es schaltungstechnisch und akustisch tatsächlich funktioniert**.

Dieser Artikel dokumentiert die vollständige, nachrichtentechnische und psychoakustische Herleitung dieses Prinzips – so wie wir es Anfang der 1990er-Jahre als bereits erfahrene Lautsprecher-Hobbybastler (Nachrichtentechniker & Schreiner) aus den Hinweisen in Udo Petschers Labor, der Psychoakustik-Literatur und hundertfachen Simulationen in **SPICE** und **AkAbak 1.00** rekonstruiert und in eigenen Lautsprechersystemen bewiesen haben.

## 2. Die „Ohrenbahrung“ in Weißenburg – Meine erste Inspiration

Anfang der 1990er-Jahre besuchten wir – damals Anfang 20 und bereits aktive Lautsprecher-Hobbybastler – **Udo Petscher** in seinem Studio in Weißenburg, weil wir seine Systeme unbedingt selbst hören wollten. Diese Begegnung wurde zu einer echten „Ohrenbahrung“ und meiner entscheidenden ersten Inspiration im Lautsprecherbau überhaupt. Uns gegenüber, er hielt uns für begeisterte junge Bastler, sprach er deutlich offener als gegenüber gestandenen Branchen-Ingenieuren.

Seine Vorführung war ein echte 'Ohrenbahrung':
* **Direkter Live-Umschaltvergleich:** Er schaltete während laufender Musik (u. a. Michael Jacksons *Thriller* im direkten Vergleich CD vs. Schallplatte sowie Standard-Anlage vs. seine Modifikation) hin und her.
* **Die räumliche Ablösung:** Auf seinen Systemen klebte der Klang nicht an den Gehäusen. Eine akustische Gitarre stand körperhaft und dreidimensional mitten im Raum; die Raumauflösung brach selbst bei komplexen Passagen oder hohen Lautstärken nicht zusammen.
* **Schmerzfreie Lautstärke:** Eine von ihm ausgerüstete Diskothek in Weißenburg spielte mit brachialem Schalldruck – aber völlig ohne das stechende, schmerzhafte „Geschrei“, das normale PA-Anlagen bei hohen Pegeln verursachen.

Aus seinen Gesprächen und Andeutungen rekonstruierte ich vier scheinbar widersprüchliche Kernaussagen:
1. *„Vergiss den Frequenzgang und die dB-Kurven – alle meine Systeme haben einen miserablen Frequenzgang. - kapput“*
2. *„Ich drehe keine Mitteltöner um 180 Grad ($+ / -$ vertauscht) und dämpfe dann das übersteuernde Signal mit Vorwiderständen ab.“*
3. *„Meine Systeme haben alle einen Einbruch zwischen 3 und 4 kHz – das stört nicht, das macht das ganze System weicher.“*
4. *„CD ist viel zu genau, das ist das Problem.“*

Das Wort **„Phase“** nahm er dabei nicht ein einziges Mal in den Mund (ich wusste es damals noch nicht – ich glaube bis heute, er auch nicht).

## 3. Der Blick in die Psychoakustik: Wie das Gehör wirklich arbeitet

Die Antwort auf die Frage, warum ein „kaputter“ Frequenzgang besser klingt als ein glattgebügelter, fand sich nicht in HiFi-Magazinen, sondern in den Standardwerken der **Psychoakustik** (u. a. Eberhard Zwicker, Hugo Fastl, Jens Blauert). Ein klassischer Amplitudenfrequenzgang zeigt ausschließlich den Betrag \(\vert{}H(j\omega)\vert{}\) der Übertragungsfunktion \(H(j\omega) = \vert{}H(j\omega)\vert{} \cdot e^{j\varphi(\omega)}\) und wirft die gesamte **Phaseninformation φ(ω)** sowie das **Zeitverhalten** weg. Unser Gehör arbeitet jedoch im Zeitbereich und besitzt drei entscheidende physiologische Eigenschaften:

| Frequenzbereich | Eigenschaft des menschlichen Gehörs | Konsequenz für den Lautsprecherbau |
| :--- | :--- | :--- |
| **< 300 Hz** | **Keine Richtungsortung:** Wellenlänge > 1,1 m; kaum Ortung über Laufzeit- oder Phasendifferenzen. | Der Tieftonbereich lässt sich bei ~300 Hz sauber abtrennen und auslagern, ohne die räumliche Abbildung zu stören. |
| **300 Hz – 3,5 kHz** | **Kern-Sprachband & maximale Phasen-/Zeitsensibilität:** Formanten der Stimme sowie Grund- und Hauptobertöne fast aller akustischen Instrumente. | Dieser Bereich darf **nicht durch Frequenzweichen zerschnitten** werden und erfordert einen **linearen Phasengang** (konstante Gruppenlaufzeit). |
| **3,5 kHz – 4,5 kHz** | **Phasenblindheit bei gleichzeitiger Amplituden-Überempfindlichkeit:** Verlust des *Phase Locking* im Innenohr, während die **λ/4-Resonanz des Gehörgangs** (~2,5–3 cm) den Schalldruck um **+10 bis +15 dB** anhebt. | Genau hier darf die akustische Übergabe zum Hochtöner stattfinden. Ein Pegel-Einbruch entschärft die Gehörgangsresonanz und macht hohe Pegel weich und schmerzfrei. |

> **Selbsttest mit dem Equalizer:** Senkt man an einem Mehrband-Equalizer das Band zwischen 3,5 und 4,5 kHz um einige dB ab, verschwindet sofort die typische Härte und Aggressivität bei hohen Lautstärken.

## 4. Das Konstruktionsprinzip: Die 5 Säulen

1. **Trennfrequenzen raus aus dem Sprachband (300 Hz & 3,5–4,0 kHz):** Konventionelle 3-Wege-Boxen trennten bei 800 Hz und 4–5 kHz mitten im empfindlichsten Bereich. Unsere Aufteilung: **Tieftöner** bis 300 Hz, **Tiefmitteltöner** von **300 Hz bis 3,5 kHz** (ein einziges Chassis überträgt das gesamte Sprachband als Punktschallquelle) und **Hochtöner** ab **3,5–4,0 kHz** (weit oberhalb seiner Resonanzfrequenz \(f_s\)).
2. **Keine 180°-Verpolung der Chassis:** Bei Weichen 2. Ordnung (12 dB/Oktave) verpolten fast alle Entwickler den Mittel- oder Hochtöner (+ / - vertauscht), um das Loch an der Trennfrequenz zu schließen. Dadurch schwingt bei einem Impuls eine Membran nach innen, während andere nach außen drücken. **Lösung:** Alle Chassis bleiben **strikt gleichphasig**.
3. **Der natürliche Weicheneinbruch bei 3,5–4,5 kHz als Segen:** Weil Tiefmitteltöner und Hochtöner nicht verpolt werden, entsteht im Übergangsfenster (3,5–4,5 kHz) ein deutlicher Einbruch im Amplitudengang. Da das Ohr hier phasenblind ist, stört die Phasendrehung nicht – und der Einbruch wirkt wie ein natürlicher Gegen-Equalizer zur **+15-dB-Überempfindlichkeit des Gehörgangs**.
4. **Optimierung auf linearen Phasengang statt glatter Amplitude:** Zielgröße ist ein **linearer Phasengang φ(ω)** (konstante Gruppenlaufzeit \(\tau_g = -\frac{d\varphi}{d\omega}\)) über **300 Hz bis 3,5 kHz**. Die unvermeidliche Phasen-Nichtlinearität einer passiven Weiche wird gezielt in das phasenblinde Fenster bei 3,5–4,5 kHz verschoben.
5. **Keine Vorwiderstände, keine Eisenkerne, kein Überstopfen:** Ohne Spannungsteiler greift der volle Dämpfungsfaktor des Verstärkers direkt an der Schwingspule. Ausschließlich eisenlose **Luftspulen** verhindern Sättigung und Hysterese, und minimale Gehäusedämpfung bewahrt die Impulsenergie.

## 5. Von SPICE zu AkAbak 1.00: Der mathematische Beweis

Schaltungssimulationen mit **SPICE** enden an den Schwingspulenklemmen – die akustische Übertragungsstrecke (Gehäuse, Baffle-Step, Versatz der akustischen Zentren, Strahlungsimpedanz) fehlt. Der Durchbruch gelang mit **AkAbak 1.00** von **Jörg Panzer** #
* Im direkten Vergleich zwischen klassischen Lehrbuch-Weichen (mit verpoltem Mitteltöner) und unserem Entwurf wurde das Prinzip am Bildschirm sofort sichtbar.
* Über hunderte iterative Läufe variierte ich Bauteilwerte (und anschließend real kaufbare E12/E24-Normwerte inklusive realem \(R_{DC}\) der Luftspulen), bis der **Phasengang von 300 Hz bis 3,5 kHz quasi linear** verlief und der **Einbruch exakt bei 3,5–4,5 kHz** lag – ein Frequenzgang, mit dem man jeden damaligen HiFi-Test verloren hätte.

## 6. Die Umsetzung in Hardware: Kegelzylinder, Luftspulen und Soft-Clipping

```text
          _______________________
         /   Tieftöner (<300Hz)  \     <-- Große elliptische Fläche oben
        /                         \        (freie Aufstellung, weit weg vom Boden)
       /   Tiefmitteltöner         \   <-- Unzerschnittener Sprachbereich
      /    (300 Hz - 3,5 kHz)       \      (gleichphasig, keine Verpolung)
     /                               \
    /      Hochtöner (>4,0 kHz)       \ <-- Schräge Front = mechanisches Time-Alignment
   /___________________________________\
```

* **Schräg angeschnittener Kegelzylinder:** Ein nach oben schmäler werdender, runder Kegelstumpf, von oben nach unten schräg angeschnitten:

  * **Keine parallelen Wände & keine Kantendiffraktion:** Stehende Wellen im Inneren entstehen nicht (Dämmung nur an Boden und Deckel), und die runde Kontur verhindert Baffle-Step-Abrisskanten.
  * **Mechanisches Time Alignment & Bass oben:** Die geneigte Schallwand bringt Tiefmitteltöner und Hochtöner auf eine Zeitebene; der schräge Schnitt schafft oben die elliptische Fläche für den Bass (< 300 Hz), weit weg von Bodenreflexionen.
* **Analoges Soft-Clipping vor der Endstufe:** Direkt am Lautstärkepoti des Verstärkers rundet eine schnelle **Schottky-Diode** ($U_F \approx 0{,}2\text{–}0{,}4\text{ V}$) extreme Spitzen digitaler Quellen („CD ist viel zu genau“) sanft ab, bevor die Endstufe hart clippt.

## 7. Der Praxistest: „Thriller“ auf 100 m² und der T-Rex in „Jurassic Park“

* **100-m²-Dachboden & „Thriller“-Moment:** Aufgestellt nach der Drittel-Regel löste sich der Klang völlig von den Boxen. Beim Intro von Michael Jacksons *Thriller* (türknarrende Schritte) drehten wir uns instinktiv zur Dachbodentür hinter uns um, weil die binaurale Phasen- und Laufzeitinformation das Geräusch real hinter unseren Köpfen abbildete.
* **Vergleich mit 10.000-DM-Systemen:** Skeptische HiFi-Freunde, die zuvor 10.000-DM-Referenzboxen im Studio gehört hatten, bestätigten, dass diese weder räumlich noch dynamisch mithalten konnten.
* **Dolby-Surround-Set (*Jurassic Park*):** Ein nach denselben Regeln gebautes Mehrkanalsystem erzeugte bei der T-Rex-Szene so trockene Subbass-Druckwellen, dass man zuerst die Vibrationen an den Hosenbeinen spürte, noch bevor man den T-Rex überhaupt hörte oder im Bild sah – bei gleichzeitig völlig stressfreien Mitten und Höhen.

## 8. Anleitung: Wie man heutige HiFi- und DSP-Systeme auf diesen Klang trimmt

* **Option A – Moderner DSP (FIR + PEQ):**
  1. **Trennfrequenzen:** Subwoofer $\leftrightarrow$ Tiefmitteltöner bei **250–300 Hz**; Tiefmitteltöner $\leftrightarrow$ Hochtöner bei **3,5–4,0 kHz**.
  2. **Linearphase im Sprachband:** Linearphasige **FIR-Filter** über **300 Hz – 3,5 kHz** für konstante Gruppenlaufzeit $\tau_g$.
  3. **Gleichphasigkeit & Delay:** Keinen Treiber invertieren; Schwingspulen-Versatz per Kanal-Delay auf deckungsgleiche Sprungantwort abgleichen.
  4. **Gezielter „Gehörgangs-Dip“:** Per PEQ eine sanfte Senke von **$-3$ bis $-6\text{ dB}$** bei **3,2–4,2 kHz** ($Q \approx 1{,}5\text{–}2{,}0$) setzen.
  5. **Soft-Knee-Limiter:** Weichen Limiter knapp vor der Clipping-Grenze aktivieren.
* **Option B – Passive Weichen-Modifikation:** Verpolung ($+ / -$) von Mittel-/Hochtöner aufheben; Vorwiderstände entfernen (voller Dämpfungsfaktor); Kernspulen durch niederohmige **Luftspulen** ersetzen; flache 6/12-dB-Filter mit Übergabe bei 3,5–4 kHz wählen; übermäßige Dämmwolle aus dem Gehäuse entfernen.

* **Bonus-Tipp Verkabelung – Dünne, verdrillte Einzeldrähte (Twisted Pair):** Statt fingerdicker „High-End“-Kabel lohnt sich der Griff zu dünnen verdrillten Einzeldrähten (ein Prinzip, das bereits Udo Petscher früh einsetzte). Durch den minimalen Leiterabstand und das Verdrillen sinkt die Serieninduktivität drastisch, der Skin-Effekt im Hörbereich entfällt – und die optimierte Phase erreicht den Hochtöner ohne zusätzliche Kabel-Induktivität.


## 9. Literatur & Werkzeuge

* **Udo Petscher (P-HiFi / PETechnology, Weißenburg):** *Ohrenbahrung in HiFi* sowie seine Studio-Vorführungen und Prototypen der frühen 1990er-Jahre – die entscheidende erste Inspiration und praktische Demonstration dafür, dass Zeitrichtigkeit und Psychoakustik wichtiger sind als jeder lineare Amplitudenfrequenzgang.
* **Jörg Panzer:** *Die Konstruktion von Basslautsprechergehäusen – Der Entwurf von Basslautsprechergehäusen mit Hilfe der Filtertheorie.* Franzis-Verlag (RPB Taschenbuch), München 1987 (Thiele-Small-Systeme, B4, QB3, **QB6-Filter** und Koeffiziententabellen).
* **Jörg Panzer:** *Frequenzweichen für Lautsprecher – Entwurf und Berechnung von aktiven und passiven Filtern.* Franzis-Verlag (RPB Taschenbuch), München 1987 (Netzwerksynthese, Allpass-, Konstantspannungs- und Konstantleistungsfilter, Berechnung verlustbehafteter Spulen).
* **Jörg Panzer:** *AkAbak – Electroacoustic Network Simulator* (Version 1.00).
* **Eberhard Zwicker, Hugo Fastl:** *Psychoacoustics – Facts and Models.* Springer-Verlag (Frequenzgruppen / Bark-Skala, Mithörschwellen, Kurven gleicher Lautstärkepegel).
* **Jens Blauert:** *Räumliches Hören.* S. Hirzel Verlag (Gesetz der ersten Wellenfront, interaurale Laufzeit- und Phasendifferenzen).
