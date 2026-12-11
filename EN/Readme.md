# Forget Frequency Response: Phase Linearity, Psychoacoustics, and the Secret Behind "Technically Broken" Loudspeakers

> **"Forget frequency response and dB curves. A flat frequency response does not create good sound. All of my systems have a miserable frequency response – broken!"**  
> — *Udo Petscher, P-HiFi / PETechnology, Weißenburg, Germany (early 1990s)*

## Contents

1. Why This Article Exists
2. The "Ohrenbahrung" in Weißenburg – My First Inspiration
3. Looking Into Psychoacoustics: How Human Hearing Actually Works
4. The Design Principle: The 5 Pillars
5. From SPICE to AkAbak 1.00: The Mathematical Proof
6. Hardware Implementation: Conical Cylinders, Air-Core Coils, and Soft Clipping
7. Real-World Verification: "Thriller" in a 100 m² Attic and the T-Rex in "Jurassic Park"
8. Practical Guide: How to Modify Modern Hi-Fi and DSP Systems for This Sound
9. References & Tools

---

## 1. Why This Article Exists

In the 1980s and 1990s, a ruler-flat magnitude frequency response ($\pm 1\text{ dB}$) was treated as the untouchable dogma of the entire audio and hi-fi industry. Magazine test winners were decided with a dB ruler.

At the same time, an unconventional developer in Weißenburg (Bavaria, Germany) named **Udo Petscher** built loudspeakers and modified source components that looked completely "broken" on every conventional frequency-response plot, yet outperformed high-end systems in direct A/B listening comparisons and played at extreme nightclub volumes without causing ear fatigue or pain. While his own book (*Ohrenbahrung in HiFi*) and later forum discussions described the listening experience, 
Not once did he utter the word **"phase"** (I didn't know it back then – though I am certain he did).

This article documents the complete communications-engineering and psychoacoustic derivation of this principle—reconstructed in the early 1990s by two already active DIY loudspeaker hobbyists (a communications/electronics engineer and a master woodworker) from clues gathered in Udo Petscher's lab, standard psychoacoustic literature, and hundreds of simulations in **SPICE** and **AkAbak 1.00**, and proven in our own loudspeaker builds.

## 2. The "Ohrenbahrung" in Weißenburg – My First Inspiration

In the early 1990s, when we were in our early twenties and already active DIY loudspeaker builders, we visited **Udo Petscher** at his studio in Weißenburg because we wanted to hear his systems firsthand. That encounter became a true "Ohrenbahrung" (aural revelation) and my decisive first inspiration in loudspeaker design. Seeing us simply as two enthusiastic young hobbyists, he spoke far more openly with us than he ever would have with established industry engineers.

His demonstration was a revelation:
* **Direct Live A/B Switching:** He switched live while music was playing (including Michael Jackson's *Thriller* comparing CD vs. vinyl, as well as conventional hi-fi systems vs. his modified setups).
* **Effortless Spatial Separation:** Sound did not stick to the speaker cabinets. An acoustic guitar stood three-dimensional and lifelike in the middle of the room, and spatial resolution never collapsed even during complex passages or high playback levels.
* **Pain-Free High SPL:** A nightclub in Weißenburg equipped by him played at massive sound pressure levels—completely free of the piercing, painful harshness typical of conventional PA systems at high volume.

From his conversations and hints, I reconstructed four seemingly contradictory core statements:
1. *"Forget frequency response and dB curves – all of my systems have a miserable frequency response."*
2. *"I never invert midrange drivers by 180 degrees (swapping $+ / -$) and then attenuate the overdriven signal with series resistors."*
3. *"All of my systems have a dip between 3 and 4 kHz – that doesn't hurt; it makes the entire system sound smoother."*
4. *"CD is way too accurate; that is the problem."*

Not once did he utter the word **"phase"** (I didn’t know it back then—and to this day, I believe he didn’t either.).


## 3. Looking Into Psychoacoustics: How Human Hearing Actually Works

The answer to why a "broken" frequency response outperforms a ruler-flat one was not found in hi-fi magazines, but in classic **psychoacoustic textbooks** (including Eberhard Zwicker, Hugo Fastl, and Jens Blauert). A conventional magnitude plot displays only \(\vert{}H(j\omega)\vert{}\) of the transfer function \(H(j\omega) = \vert{}H(j\omega)\vert{} \cdot e^{j\varphi(\omega)}\), discarding all **phase information \(\varphi(\omega)\)** and **time-domain behavior**. Human hearing, however, operates in the time domain and exhibits three crucial physiological characteristics:

| Frequency Band | Human Hearing Characteristic | Loudspeaker Design Consequence |
| :--- | :--- | :--- |
| **< 300 Hz** | **No Directional Localization:** Wavelengths exceed \(1.1\text{ m}\); the ear barely localizes direction via interaural time or phase differences here. | Low frequencies can be cleanly crossed over around ~300 Hz and separated without degrading spatial imaging. |
| **300 Hz – 3.5 kHz** | **Core Speech Band & Maximum Phase/Time Sensitivity:** Human vocal formants as well as the fundamentals and primary harmonics of nearly all acoustic instruments. | This band must **not be sliced apart by crossovers** and requires a **linear phase response** (constant group delay). |
| **3.5 kHz – 4.5 kHz** | **Phase Blindness Combined with Amplitude Hypersensitivity:** Loss of neural *phase locking* in the inner ear, while the **\(\lambda/4\) resonance of the ear canal** (~2.5–3 cm) boosts sound pressure by **+10 to +15 dB**. | This is the exact region where the acoustic handoff to the tweeter should occur. A dip compensates for the ear-canal resonance and keeps high SPL smooth and fatigue-free. |

> **Self-Test with an Equalizer:** Take any standard multi-band equalizer and attenuate the band between \(3.5\) and \(4.5\text{ kHz}\) by a few dB—the harsh, aggressive edge at high listening volumes disappears immediately.

## 4. The Design Principle: The 5 Pillars

1. **Move Crossover Frequencies Out of the Speech Band (300 Hz & 3.5–4.0 kHz):** Conventional 3-way systems crossed over at 800 Hz and 4–5 kHz right in our ear's most sensitive region. Our partitioning: **Woofer** up to 300 Hz, **Mid-Woofer** from **300 Hz to 3.5 kHz** (a single driver reproduces the entire vocal range as a coherent point source), and **Tweeter** above **3.5–4.0 kHz** (well above its mechanical resonance \(f_s\)).
2. **Zero 180° Driver Polarity Inversion:** In 2nd-order (12 dB/octave) crossovers, almost every designer inverted the midrange or tweeter (\(+ / -\) swapped) to fill the null at the crossover frequency. As a result, on an impulse, one diaphragm moves inward while others push outward. **Solution:** All drivers remain wired **strictly in-phase**.
3. **The Natural Crossover Dip at 3.5–4.5 kHz as a Feature:** Because mid-woofer and tweeter are not inverted, the crossover's phase relationship creates a distinct dip in the transition window (3.5–4.5 kHz). Since the ear is phase-blind here, phase rotation does not smear imaging—and the dip acts as a passive counter-equalizer to the ear canal's **+15 dB hypersensitivity**.
4. **Optimize for Linear Phase Instead of Flat Amplitude:** The target is a **linear phase response \(\varphi(\omega)\)** (constant group delay \(\tau_g = -\frac{d\varphi}{d\omega}\)) across **300 Hz to 3.5 kHz**. The unavoidable phase non-linearity of a passive network is deliberately shifted into the phase-blind \(3.5\text{–}4.5\text{ kHz}\) window.
5. **No Series Resistors, No Iron Cores, No Over-Stuffing:** Without L-pads, full amplifier damping factor controls the voice coil directly. Air-core inductors only eliminate magnetic saturation and hysteresis, while minimal cabinet damping preserves transient energy.

## 5. From SPICE to AkAbak 1.00: The Mathematical Proof

Circuit simulations in **SPICE** stop at the voice-coil terminals—the electro-mechano-acoustic transmission path (cabinet, baffle step, acoustic-center offset, radiation impedance) is missing. The breakthrough came with **AkAbak 1.00** by **Jörg Panzer** 
* Comparing standard textbook crossovers (with inverted midrange drivers) side-by-side against our topology in the simulator immediately made the principle visible on screen.
* Across hundreds of iterative runs, I varied component values—and then real-world E12/E24 parts including actual air-core DC resistance (\(R_{DC}\))—until **phase across 300 Hz – 3.5 kHz was completely linear** and the **dip sat squarely at 3.5–4.5 kHz**—a response that would have failed every hi-fi magazine lab test of that era.

## 6. Hardware Implementation: Conical Cylinders, Air-Core Coils, and Soft Clipping

```text
          _______________________
         /   Woofer (< 300 Hz)   \     <-- Large elliptical top surface
        /                         \        (free placement, far from floor)
       /   Mid-Woofer              \   <-- Uncut speech band
      /    (300 Hz - 3.5 kHz)       \      (in-phase, zero inversion)
     /                               \
    /      Tweeter (> 4.0 kHz)        \ <-- Sloped baffle = mechanical time alignment
   /___________________________________\
```

* **Angled Conical Cylinder:** A tapered round frustum cut diagonally from top to bottom:
  * **No Parallel Walls & No Edge Diffraction:** Internal standing waves never form (damping only at top cap and bottom base), and the round outer profile eliminates baffle-step diffraction edges.
  * **Mechanical Time Alignment & Top-Mounted Woofer:** The tilted front baffle aligns the acoustic centers of mid-woofer and tweeter onto one time plane; the diagonal cut creates an elongated elliptical surface at the top for the woofer (< 300 Hz), well away from floor reflections.
* **Analog Soft Clipping Ahead of the Power Amp:** Wired directly across the amplifier's volume potentiometer, a fast **Schottky diode** ($U_F \approx 0.2\text{–}0.4\text{ V}$) gently rounds extreme peaks from digital sources ("CD is way too accurate") before the power stage clips hard.

## 7. Real-World Verification: "Thriller" in a 100 m² Attic and the T-Rex in "Jurassic Park"

* **100 m² Attic & "Thriller" Moment:** Placed according to the rule of thirds, the sound detached completely from the cabinets. During the intro of Michael Jackson's *Thriller* (creaking door and footsteps), both of us instinctively spun around toward the attic door behind us because the binaural phase and timing cues placed the sound physically behind our heads.
* **Comparison Against 10,000 DM Systems:** Skeptical hi-fi friends who first auditioned 10,000 DM reference speakers in commercial studios confirmed that those flagship systems could match neither the spatial realism nor the effortless dynamics.
* **Dolby Surround Adaptation (*Jurassic Park*):** A multi-channel system built to the exact same rules generated sub-bass pressure waves so clean and authoritative during the T-Rex scene that you physically felt the vibrations in your trouser legs before you even heard the T-Rex or saw it on screen—while mids and highs remained completely fatigue-free.

## 8. Practical Guide: How to Modify Modern Hi-Fi and DSP Systems for this Sound

* **Option A – Modern DSP (FIR + PEQ):**
  1. **Crossover Frequencies:** Subwoofer $\leftrightarrow$ mid-woofer at **250–300 Hz**; mid-woofer $\leftrightarrow$ tweeter at **3.5–4.0 kHz**.
  2. **Linear Phase in the Speech Band:** Linear-phase **FIR filters** across **300 Hz – 3.5 kHz** for constant group delay $\tau_g$.
  3. **In-Phase Polarity & Delay:** Do not invert any driver; align voice-coil offsets via channel delay for a unified step response.
  4. **Targeted "Ear-Canal Dip":** Apply a gentle PEQ cut of **$-3$ to $-6\text{ dB}$** at **3.2–4.2 kHz** ($Q \approx 1.5\text{–}2.0$).
  5. **Soft-Knee Limiter:** Enable a soft limiter just below the amplifier's clipping threshold.
* **Option B – Passive Crossover Modification:** Undo polarity inversion ($+ / -$) on midrange/tweeter; remove series padding resistors (full damping factor); replace cored inductors with low-$R_{DC}$ **air-core coils**; use shallow 6/12 dB slopes tuned around 3.5–4 kHz; remove excessive polyfill/wool from the enclosure.

* **Bonus Wiring Tip – Thin, Twisted-Pair Conductors:** Instead of garden-hose-thick "high-end" cables, use thin twisted single wires (an approach Udo Petscher pioneered early on). Minimal conductor spacing and tight twisting drastically lower series inductance and eliminate skin-effect phase shifts in the audible band—allowing the optimized phase to reach the tweeter without added cable inductance.

## 9. References & Tools

* **Udo Petscher (P-HiFi / PETechnology, Weißenburg, Germany):** *Ohrenbahrung in HiFi*, along with his studio demonstrations and prototypes of the early 1990s—the foundational inspiration and practical proof that time coherence and psychoacoustics matter far more than a flat magnitude frequency response.
* **Jörg Panzer:** *Die Konstruktion von Basslautsprechergehäusen – Der Entwurf von Basslautsprechergehäusen mit Hilfe der Filtertheorie.* Franzis-Verlag (RPB Taschenbuch), Munich 1987 (Thiele-Small alignments, B4, QB3, **QB6 filters**, and coefficient tables).
* **Jörg Panzer:** *Frequenzweichen für Lautsprecher – Entwurf und Berechnung von aktiven und passiven Filtern.* Franzis-Verlag (RPB Taschenbuch), Munich 1987 (network synthesis, all-pass, constant-voltage, and constant-power crossovers, plus lossy inductor calculations).
* **Jörg Panzer:** *AkAbak – Electroacoustic Network Simulator* (Version 1.00).
* **Eberhard Zwicker, Hugo Fastl:** *Psychoacoustics – Facts and Models.* Springer-Verlag (critical bands / Bark scale, masking thresholds, equal-loudness contours).
* **Jens Blauert:** *Spatial Hearing (Räumliches Hören).* S. Hirzel Verlag / MIT Press (law of the first wavefront, interaural time and phase differences).
