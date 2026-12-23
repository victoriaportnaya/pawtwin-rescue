# PawTwin

[Try the public app](https://victoriaportnaya.github.io/pawtwin-rescue/) · [Meet Mochi](https://victoriaportnaya.github.io/pawtwin-rescue/#pet-0) · [Download the source](PawTwin_Source.zip) · [Notebook](PawTwin.ipynb)

PawTwin turns a playful match into a small recurring sponsorship. A guardian can follow a pet’s photo diary, see what their pledge covers and request a visit. Visits and adoption inquiries are free and independent of sponsorship.

## Try a complete journey

1. Choose **Find my twin → Full match**. Try the five answers for Mochi. Pick a slow morning, greet everyone, take a quick peek, choose hugs and speak up when it counts.
2. Set activity to 30 minutes, time alone to 3 hours, and choose a resident cat. Select Adult, Small, Walks and Cuddles. Include a photo and choose the pug example or use a new upload. Tap the subject to center the crop.
3. Open **Why this match?** and **Compare pets**. Change the activity allowance to 15 minutes to see how an empty shortlist is handled.
4. Sponsor Mochi for $5 monthly. Open **Care report** to see the $2.50 food, $1.50 vet and $1 supplies shares. Change, pause or end the pledge under **My pets**.
5. Open a profile and select **Plan a visit** or **Apply to adopt**. Review your request under **My pets**. Use the cat avatar → **Shelter desk** to switch roles, invite a visitor or post a diary update. Both roles run in the same browser.
6. Read **How matching works** in the footer. **Project files** contains both offline downloads.

## What drives the order

First apply species and known household constraints. The full score is a weighted average over available sections. The five ordinal characteristics get 50%, image similarity 25%, selected preferences 15%, and IDF-weighted keyword coverage 10%. Unknown compatibility is flagged. Stronger similarity can only be displaced by a very close candidate. The ordering adds three times the unfunded share of each monthly goal and shows the bonus separately.

The photo metric uses eight nonnegative weights fitted by pairwise logistic ranking on two views per synthetic animal. For each test, both views of the query animal are held out from training. The gallery has one reference per animal. First-place hits rose from 5 to 9 of 12 manually framed queries. Top-three hits rose from 10 to 11. Default framing gave 4 and 7 first-place hits. These are development results with synthetic animals. There is no validation of human lookalikes, pet placement, sponsor willingness or donation conversion.

## Reproduce the results

Unpack the source archive. Use Python 3.10+ with Pillow (WebP enabled) and NumPy, and Node 18+.

```sh
python3 -m pip install numpy Pillow
python3 assemble.py
python3 evaluate.py
node build.mjs
python3 test_data.py --fixture
```

The last command exercises both historical ingestion paths on invented fixtures, the 729 quiz combinations, home constraints and the request and pledge flows. It compares 144 Python and JavaScript photo scores on identical pixel arrays. A browser may resample an uploaded crop slightly differently.

The public notebook has no external data dependency. To use both optional historical studies, attach AI Fur Good data on Kaggle and run the notebook. It discovers training CSVs under /kaggle/input, including ZIP members. For private local runs set PAWTWIN_INPUT and PAWTWIN_OUTPUT. The historical branch evaluates adoption class 4 by rescuer group and photo score by image ID. It exports pawtwin-study.json for private use with **Shelter desk → Listing lab**. Historical studies are separate from matching. No competition records or live PetFinder.my listings are bundled. Build public releases without mounting restricted data.

## Limits and next experiment

Every animal, rescue, diary image, budget and appointment here is fictional. Demo sponsors, requests and volunteer posts live in this browser only. Image matching runs in memory. Uploads are excluded from project exports. There is no payment processing, animal reservation, external messaging or automatic placement decision.

Before a live pilot, verify partners and invoices, reconcile signed payment events, cap funding atomically, keep a refund ledger, protect volunteer access and re-confirm consent when a pet leaves care. The notebook specifies a controlled test of net funds per visitor, first renewal and volunteer effort.

The locally embedded Archivo font is distributed with the SIL Open Font License in src/assets/OFL.txt.

