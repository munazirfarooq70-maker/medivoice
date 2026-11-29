# MediVoice — Voice-first medicine guide for India

**Scaler × Wispr Flow "India Runs on Voice" Hackathon — Round 2 · Healthcare Access**

MediVoice helps people who cannot read the small print on medicine strips.
Snap a photo of a medicine strip or box, and the app tells you — out loud, in
Hindi — what the medicine is for, when to take it, for how many days, and what
precautions to take. No typing needed.

## The problem

In every Indian home there are medicines, but many people — especially elderly
and less-literate people — do not know what a medicine is for, whether to take
it before or after food, or for how many days. Forgetting a dose or taking it
at the wrong time can cause allergies, worsening illness, and in serious cases
much worse.

## How it works

1. **Photo** — take a photo of the medicine strip or box.
2. **Choose or speak** — confirm the medicine name by tapping it, or say it
   into the mic (e.g. "Crocin").
3. **Listen** — the app shows the full information on one card and speaks it
   aloud with the "Speak" button.

Saved medicines are stored offline on the device, so you can hear their
details again later.

## Run it

No build step, no server, no API keys. Open `index.html` in Chrome on a phone
or computer and it works. `index-hi.html` is the same app with a Hindi
interface.

## Demo data

The prototype ships with a built-in database of 10 common Indian medicines
(Paracetamol/Crocin, Azithromycin, Amoxicillin, Metformin, Pantoprazole,
Cetirizine, ORS, Vitamin D3, Omeprazole, low-dose Aspirin). In the demo, the
medicine is confirmed by tapping its name or by voice; the full version will
identify it from the photo itself.

## Important

This is information only, not a substitute for a doctor's advice. Always ask
a doctor or pharmacist before taking any medicine. Handwriting reading is
deliberately out of scope — it is unreliable, and a wrong dose is dangerous.

## Author

Munazir Farooq (solo entry)
