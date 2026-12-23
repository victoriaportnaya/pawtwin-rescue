# PawTwin

PawTwin pairs a visitor with a fictional shelter pet by personality or photo. A guardian can try a monthly pledge, view a diary, and see how much of a sample care budget the pledge would cover.

## Try it

[Open the live demo](https://victoriaportnaya.github.io/pawtwin-rescue/) or open the standalone HTML file in a modern browser. No keys, API calls or package installation are needed for the app.

1. Select **Find my twin**. Try the quiz or a sample photo. In photo mode, tap to move the focus area and adjust the frame size.
2. Choose a pet, try a $5 monthly sponsorship, then open **My pets**. Change or pause a pledge and see the effect on the care budget.
3. Select the cat avatar, then **Shelter desk**. Add a note and an optional pet photo for the sponsored pet. Return to the diary in the same browser.
4. Open **Project files** in the footer for the standalone app and the reproducible Python notebook.

## Reproducibility

The notebook contains 12 fictional profiles and two synthetic images per profile. It runs without internet in Python with NumPy and Pillow with WebP support. Its 729 quiz cases cover all combinations of five answers and three pet filters. The 12 paired photo checks use a development set, including explicit, human-supplied crops. A similarity score is not an adoption or donation probability.

To build from the source package with Python 3.10+ and Node.js 18+, run these commands from the project directory.

```sh
python3 -m pip install numpy Pillow
python3 evaluate.py
node build.mjs
node test.cjs
```

The output is in `release/`. The build reads the executed notebook, checks that its pictures match the web gallery and includes it with the app. The test uses a mock document to exercise the ranking audit, pledge state, text escaping and exports.

## Demo boundaries

All profiles, shelters, photos and budget data are fictional or AI-generated. No real payments are taken and no messages are sent. Pledges, favorites and shelter posts are local to one browser. Match photos remain in memory during the matching session. The downloadable files exclude user photos and entries. A live deployment would require verified shelter accounts, secure ledger and payout processing, permissions, and a study with consenting participants.

Archivo is distributed with its SIL Open Font License. The app includes the license text in its style block.
