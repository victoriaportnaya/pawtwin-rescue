# PawTwin

[Try the public app](https://victoriaportnaya.github.io/pawtwin-rescue/) · [Meet Mochi](https://victoriaportnaya.github.io/pawtwin-rescue/#pet-0) · [Download the source](PawTwin_Source.zip) · [Notebook](PawTwin.ipynb)

PawTwin turns a playful match into a small recurring sponsorship. A guardian can follow a pet’s photo diary, see what their pledge covers and request a visit. Visits and adoption inquiries are free and independent of sponsorship.

## Replay the $10 story

[English replay](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en#replay) · [Українською](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk#replay) · [Virtual shelter](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=shelter#lab) · [Allocation experiment](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=optimizer#lab)

Use the isolated guest replay to follow a fictional $10 pledge from a zero balance to a matched payment ($19.20 after fees and reserve), approve an $18 receipt, then record Mochi’s adoption. The shortlist suggests Pearl, Bear and Pepper. Scroll to Sunny to make a different choice. The transfer charge is $0. The replay uses a fixed demo campaign and keeps the original plans intact.

## Simulated allocation and capacity

The research panels below use synthetic offers only. The experiment does not send gifts, query user profiles or silently redirect pledges. In the demo the sponsor always decides. The algorithms evaluate scenarios where a sponsor has explicitly allowed any of the listed alternatives.

| Panel | Protocol | Result and limitation |
|---|---|---|
| [Optimizer](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=optimizer#lab) | 10,000 paired months with the same 50 offers, USD 475 gross, USD 638 demand and indivisible gifts. Reorder only within the allowed set. | Mean net with one, two and three choices is USD 343.55, 390.73 and 407.18. Adaptive ordering reaches USD 413.90. The USD 431.25 pooled ceiling ignores individual budgets. On the first **32** months only, offline integer optimization averages USD 431.11 vs USD 416.96 online. |
| [Virtual Shelter](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=shelter#lab) | 100 paired years, 12 beds, 50 starting offers, six new per cycle, two monthly arrival attempts, 5% churn, 8% adoption and 60% transfer consent. | Mean annual net is USD 4,583.78 without transfers, 4,999.02 with first feasible and 5,018.56 with adaptive ordering. Adaptive minus first feasible has 5th and 95th percentiles of −266.24 and +252.60. Try zero consent. The transfer curves should coincide with the baseline. |
| [Arena](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=arena#lab) | Six policies and three ablations, 100,000 synthetic draws. | In the mixed scenario the blend scores 35.68% vs 34.40% for the hybrid. A change to the assumed choice process can change the winner. |
| [Fairness](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=fairness#lab) | Rebalance first appearances among tied winners for 729 standard quiz profiles after changes to open budgets or adoption status. | After a pledge the min–max count moves from 25–110 to 56–64. After adoption it moves from 27–110 to 62–69. This measures exposure across quiz profiles, without evidence of real visitor preferences. |
| [Stress tests](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en&study=stress#lab) | Eight local workers, SQLite, no payment provider. | Of 1,000 identical requests one was accepted, three were duplicates and 996 rate-limited. Under contention 17 of 100 offers fit, 83 hit the cap. This is a local concurrency test only. |

Funding below is a separate fixed-pool experiment. The Virtual Shelter models individual budgets, arrivals, exits and new offers. These experiments have different starting populations and cost bases. Compare policies within an experiment.

## Research Lab

[English](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en#lab) · [Українською](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk#lab) · [Kaggle v7, executed](https://www.kaggle.com/code/viktoriiaportnaia/pawtwin-matching-for-monthly-shelter-care/notebook?scriptVersionId=388083113)

**Start with Transfers.** Replay what happens after the first match goes home, then change filters. The lab uses the original 12 fictional profiles, precomputed offline audits, aggregate model results and an in-browser simulation. It never imports account activity, private rescue submissions or participant responses. No survey or payment is required.

| Panel | Evidence | How to interpret it |
|---|---|---|
| Transfers | 729 quizzes, 13,851 candidate trios. Both best quiz fit and greatest unmet budget fraction were represented in 388 original trios and 729 new ones. | Both comparisons restore the species filter. Keeping both goals is a design guarantee. Mean resemblance to the previous pet falls from 65.76 to 60.79. Transfer acceptance remains unknown. |
| Matching | 100,000 synthetic draws with replacement, seed 1731. Fit 79.27/100 vs 58.76 for random eligible choices. A one-step answer change retains the winner 49.49% of the time. | An internal consistency check. In a separate household stress test, 49,587 queries have no result. All known exclusions hold. |
| Visibility | At 50% middle answers, a weighted integer program reduces the ratio of largest to smallest first-place share from 2.57 to 2.32, preserving the best score on every quiz. | This scenario-specific optimization is an experiment. The initial roster uses a lookup. The app can rebalance ties when available pets or budgets change. |
| Adoption | 14,993 historical listings, 5,595 rescuers. Five-fold Brier loss for mean, smoothed groups, CatBoost is 0.201779, 0.193519, 0.169885. Average precision is 0.53077 with 0.27993 prevalence. | Review calibration and mean absolute held-out SHAP. The demo lookup is a smoothed group reference. It does not decide placement or model Ukrainian outcomes. |
| Photos | 8,264 Pawpularity records marked Human = 0. RMSE 20.61506, 20.61080 and 20.63776 respectively. | CatBoost did not beat smoothed groups. The separate cover tool compares 144 px crops locally using 65% edge contrast capped at 14 and 35% usable light. A busy background can mislead it. |
| Funding | 1,000 paired 12-month paths starting with 50 pledges at USD 10. At 5% monthly churn, 8% adoption and 60% transfer consent, simulated net is USD 3,580 vs USD 2,872 without transfers. | Vary the assumptions. All rates are illustrative. This is neither observed revenue nor a causal estimate. |

The browser and Python share the financing seed and draw order. Each path uses a constant USD 638 monthly pool, a 3% fee plus USD 0.30 per charge, 2% reserve and USD 5 monthly hosting. No new sponsors enter. Each renewal is independent. Costs omit staff and refunds. The displayed interval spans the 5th to 95th percentiles of simulated annual net amounts.

To refresh the site, build offline with evaluate.py, then compare the two aggregate branches in Kaggle’s pawtwin-lab.json with src/lab-kaggle.json and update the version field. Retain only aggregate metrics and group summaries. The Lab uses no raw contest files. Model comparisons use the same GroupKFold partitions for all three estimators within each task. The older seeded grouping audit in section 4 uses different splits. Individual CatBoost predictions and SHAP values stay in memory.

## Run a shelter shift

[Coordinator](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter) · [Care volunteer](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter-care) · [Veterinarian](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter-vet) · [Adoption lead](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter-adoption) · [Finance](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter-finance)

**Local walkthrough.** Open a practice shift. A coordinator sees all six starter tasks, with urgent or overdue work first. Choose **Veterinarian**, open Bear’s exam, start it and log a check-up with a follow-up in 24 hours. The new task appears in the same role. Switch to **Care volunteer**, open Oreo, check the three daily items and save. The checklist resets on the next day in the shelter’s time zone. Mark a task as needing help to flag it for the coordinator. Complete and hand off a task to choose the next role, action, deadline and priority. Both tasks keep a link to each other. The animal’s care file shows its history. A completed adoption retires unfinished local tasks.

Practice roles help guests try each part of the product. They share the same local demo data within one browser profile. They grant no additional permissions in Firebase. Only sample information belongs in this walkthrough.

### Shared team board

[Open the board](https://victoriaportnaya.github.io/pawtwin-rescue/#team) · [Дошка команди](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk#team)

1. Sign in with Google. From **Team board**, share only the PawTwin profile code privately with the owner. No email invitation or automatic enrollment occurs.
2. The owner opens the board, selects **Give access**, checks the exact code with the recipient and chooses a role. Only the owner can grant and revoke roles or create and remove assignments.
3. Select the teammate, task, sample pet, priority and deadline. All roles have two specific task types. The shared board accepts only the 12 original sample pets. Private requests, images, notes, contact details, receipts and local practice cards cannot be attached.
4. The teammate opens their board, refreshes and starts a task. Mark it done or ask for help, then resume when ready. Refresh to see changes. Filters and counters apply to the current page. Deadlines use the viewer’s local time.
5. Select a team member to revoke access. Membership changes issue a fresh grant, so an old assignment cannot be retrieved by a returning teammate. An already viewed copy cannot be recalled. The owner can remove old tasks and inactive records. An owner’s own role is separate from owner permissions.

The team board uses the existing private Firebase project. It stores the assigned Firebase account ID, role and grant identifier, fixed task and pet IDs, priority, deadline, status and timestamps. Firestore checks the assignee, active grant, allowed state transitions and field list on the server. `team` and `teamJobs` are separate from `intakes`. Selecting a practice role cannot reveal a private submission. Shared task statuses are independent of the local walkthrough and never change the public gallery. No veterinary care, payment, messaging or placement happens through the board.

## English and Ukrainian

[Українською](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk) · [Евакуйовані собаки](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk#ukraine) · [Guardian](https://victoriaportnaya.github.io/pawtwin-rescue/#mine) · [Shelter](https://victoriaportnaya.github.io/pawtwin-rescue/#shelter) · [Replay the video example](https://victoriaportnaya.github.io/pawtwin-rescue/#replay)

Use the header to switch language. The Ukraine filter includes dogs with a fictional evacuation history. The profile photos illustrate sample stories. [Suspilne reports on evacuated dogs in Ukraine](https://suspilne.media/odesa/1330328-kinceva-meta-znajti-rodinu-v-odesi-pracue-centr-adopcii-sobak-vratovanih-z-vijni/). No affiliation or real rescue claim is implied. We show the current demo shelter city only. A volunteer can change the status under Shelter → Animals → Status before activity has been recorded. This changes the demo shelter and meeting time zone. No visual model infers displacement. The original quiz schedule still applies to the original three species filters. Ukraine-only queries use the filtered pool without a schedule.

Visitors in both languages can search by name, breed or city. Individual appointments use Kyiv or Malaysian time. Group tours and monthly accounting use the common Malaysia schedule. The guardian dashboard shows plan details, upcoming meetings and an exportable demo ledger. The shelter dashboard combines funding, requests, reports and placement controls. The video replay starts from a fresh example and leaves the stored demo untouched. Exit it to return to your account.

### Google sign-in

Visitors can use the demo as guests. The published site uses the Firebase web SDK for optional Google sign-in and tab-scoped authentication. Firebase handles the account identifier and Google profile for sign-in. Guest activity and each signed-in profile use separate browser storage. Practice profiles, matching photos, diary entries, pledge amounts, mock adoption applications and visit requests stay in that browser profile. Anyone using that browser profile may be able to see them. The offline download works as a guest.

## Field rescue and private review

[Military & volunteers](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=en#field) · [Військові й волонтери](https://victoriaportnaya.github.io/pawtwin-rescue/?lang=uk#field) · [Dog intake](https://victoriaportnaya.github.io/pawtwin-rescue/#intakes)

**Guest walkthrough.** Choose **Try a sample**. Check Runa’s example, confirm photo permission and submit to the practice queue. Switch to shelter review, open Runa, compare three similar gallery dogs and check the photo. Set the five traits, walking time, time alone and budget. Confirm your review and add her to the demo gallery. Try a $10 pledge and open her care report. Only local demo profiles enter this matching pool. Historical metrics refer to the original gallery. The 16-feature comparison suggests possible duplicates for human inspection. It cannot establish a dog’s identity.

**Private pilot.** Sign in with Google, choose **Add a dog**, inspect the preview and explicitly consent before sending. Only show the dog. Leave out people, unit markings, landmarks, location, personal information and routes. The app sends a square JPEG re-encoded in the browser, a nickname, selected answers, consent, review status and server time. The Firestore document is associated with the Firebase account ID. The client discards original photo metadata but cannot detect identifying details visible in the picture. Submitted cards are stored in Warsaw until withdrawn. In **My private requests**, refresh to see a decision, make requested changes or withdraw and delete the card. The pilot does not dispatch help or arrange a placement.

**Moderator.** The role switch opens the interface. Firestore enforces permissions separately. Verified Google users may submit up to three concurrent cards, read or withdraw their own and resubmit after a revision request. The designated moderator can list requests in pages of twelve, inspect submitted photos and approve, request changes or decline. Decisions are checked against the current submission in a transaction. Approval keeps the record private. No public directory, ledger, adoption or checkout uses these records.

For a separate deployment, use your own Firebase web configuration and allowed host in `src/auth.js`. Enable Google Auth and create Firestore in production mode. Set the moderator email privately in a copy of `src/firestore.rules` and deploy it before use. The template in this archive omits the live address. Client-side image processing is not a server validation service. Before expanding the pilot, add abuse prevention, server image validation, retention limits and a consent workflow for any public listing.

## Follow a gift in two minutes

[My impact](https://victoriaportnaya.github.io/pawtwin-rescue/#impact) · [Shelter dashboard](https://victoriaportnaya.github.io/pawtwin-rescue/#dashboard) · [Cost calculator](https://victoriaportnaya.github.io/pawtwin-rescue/#calculator) · [Ranking audit](https://victoriaportnaya.github.io/pawtwin-rescue/#exposure) · [Blind comparison](https://victoriaportnaya.github.io/pawtwin-rescue/#pilot)

1. Meet Mochi and confirm a $10 Buddy pledge. The simulated ledger starts at zero. Select **Simulate this month’s payment**. While the fictional $5,000 Meadow Fund campaign is open, a first $10 payment with enough room in the pet’s budget gets a $10 match. Processing takes $0.60 and the reserve takes $0.20, leaving $19.20 for care. The sandbox has no card form, automatic charges or bank transfers.
2. In **Shelter → Review receipts**, select Mochi and use the sample receipt. Review the extracted fields, submit it and approve it. Open his diary and care report. The $18 expense stays separate from planned spending. Paste fictional text or load a small text receipt. A human must review it. The app checks duplicate references and budget limits but cannot verify authenticity.
3. Mark Mochi adopted in **Shelter desk → Share a homecoming**. Move his pledge to Sunny or end it. Open **My impact** to see the history. A transfer cannot trigger another payment in the same calendar month or a second partner match for that chain. A simulated reversal stays visible and releases the partner amount.
4. The dashboard shows open goals after personal commitments, net demo receipts, expected renewals, transfers, volunteer time and first quiz results in the current browser. The calculator starts with 1,000 visitors and 5% sponsorship. At 25 Friends, 15 Buddies and 10 Guardians, the estimated monthly net is $431.25 before staffing and compliance. Six individual slots cover one hour. The demo offers a [Saturday group visit](https://victoriaportnaya.github.io/pawtwin-rescue/#groups) as well.

## Who gets seen?

Across all 729 equally weighted quiz and species combinations, 238 have a tie at the highest score. The notebook solves an integer assignment problem. It maximizes the mean fraction still needed by each winner while keeping first appearances per animal between 50 and 75. Previously the range was 25 to 110. The mean best score remains 78.01/100. Average unmet share among winners moves from 61.50% to 60.50%. Actual traffic can differ. The lookup only applies to the original roster and initial funding levels.

## When a pet goes home

[Read Bean’s story and try a transfer](https://victoriaportnaya.github.io/pawtwin-rescue/#homecoming). This walkthrough uses a fictional $10 Buddy pledge and leaves existing plans unchanged.

1. For the full local demo, open a sponsored pet’s diary and select **Try the adoption demo**. Volunteers can also open **Shelter desk → Share a homecoming**. An invitation to meet a pet never counts as an adoption.
2. Edit the farewell note and confirm the completed adoption. PawTwin removes the pet from search and matching, closes local applications, visits and calls, and stops the old pledge. Shared meeting links may still work. The story, diary and three prior sample reports remain in **My pets**.
3. Choose **Move my pledge**, **Decide later** or **End pledge**. No new pledge starts until the sponsor chooses a recipient and confirms the amount. A paused pledge stays paused.
4. The pledge keeps its species or evacuation filter and, when present, five quiz answers in local storage. Transfers retain the closest companion first. The top three also include a best quiz match and a pet with the greatest unfunded share. A pet can cover multiple roles. Without an attached quiz, the menu uses shared habits and need. You can change the filter before confirming. It excludes adopted pets and pets the sponsor already supports. If the new pet needs less, the confirmation screen shows the reduced amount and resulting tier.

All adoption stories are fictional. These actions only affect the demo in this browser. Do not enter identifying details. Resetting demo data clears the current profile only.

## Choose a sponsorship

[Compare plans](https://victoriaportnaya.github.io/pawtwin-rescue/#plans) · [Preview a report](https://victoriaportnaya.github.io/pawtwin-rescue/#report-0) · [Manage demo pledges](https://victoriaportnaya.github.io/pawtwin-rescue/#mine)

| Monthly plan | What the sponsor can try |
| --- | --- |
| Friend · $5 | Photo diary, this month’s planned allocation and three completed sample months |
| Buddy · $10 | Friend features plus four weekly entries, a three-month activity chart and a printable offline HTML report |
| Guardian · $20 | Buddy features plus one scheduled 10-minute volunteer video check-in per calendar month |

Custom contributions from $1 through $9 unlock Friend. Buddy starts at $10 and Guardian at $20. The remaining pet budget caps every amount. Existing demo pledges pick up the corresponding level automatically. Pausing keeps the sample history and sets the current share to zero. Pausing, ending or leaving Guardian clears that pet’s check-in request. A sponsor never receives adoption priority.

Each of 12 profiles has three fictional month-end reports with an activity count, a volunteer observation and an itemized budget. These 36 examples and 48 weekly notes roll with the shelter calendar. They illustrate the experience without claiming previous payments or live shelter reporting.

## Try a video check-in

1. Choose Guardian for a pet. Open **My pets → Video → Schedule a video check-in**.
2. Choose a shelter date, time and topic. Review your local time, then choose **Request demo check-in → Try the volunteer view → Confirm demo check-in**. Alternatively, review requests under the cat avatar and **Shelter desk**.
3. Copy the meeting link, save the calendar file or select **Open Jitsi Meet**. The host signs in on Jitsi to start a real call. Share the link manually with a consenting test guest. The fictional shelter will never join. Scheduling, queues and approvals run in this browser only.
4. A free 30-minute video introduction is also available under **Plan a visit**. Choose **Video introduction** and confirm from **Shelter desk**. Visits and check-ins cannot share a slot in this browser.

The application generates a random link locally and contacts no meeting service until a user opens that link. Jitsi requires a network connection. PawTwin never requests a camera or microphone. The advertised durations are scheduling slots. Jitsi does not enforce these limits for the demo. Rescheduling requires a new approval. Removing an appointment from this demo cannot revoke a link already shared. Keep links private. A production pilot would need authenticated roles, a shared calendar, volunteer capacity controls and revocable meeting access.

## Try a selfie in under a minute

Choose **Find my twin → My lookalike → Try a sample selfie**. The home page offers three real sample portraits. Use its arrows to switch portraits and select the pair to inspect a live result. Scores are computed with the same in-browser matcher used for uploads. Select **Find my twin**, open **Why this match?** to see how the ranking reacts to a change in lighting, then select **Tune my match**. Compare up to three pairs, skip ties, and reset your picks at any time. With a real upload, close the match to release the image. No remote image API, facial identity matching or personality inference is involved.

## Try a complete journey

1. Choose **Find my twin → Full match**. Try the five answers for Mochi. Pick a slow morning, greet everyone, take a quick peek, choose hugs and speak up when it counts.
2. Set activity to 30 minutes, time alone to 3 hours, and choose a resident cat. Select Adult, Small, Walks and Cuddles. Include a photo and choose the pug example or use a new upload. Tap the subject to center the crop.
3. Open **Why this match?** and **Compare pets**. Change the activity allowance to 15 minutes to see how an empty shortlist is handled.
4. Sponsor Mochi for $5 monthly. Open **Care report** to see the $2.50 food, $1.50 vet and $1 supplies shares. Change, pause or end the pledge under **My pets**.
5. Open a profile and select **Plan a visit** or **Apply to adopt**. Review your request under **My pets**. Use the cat avatar → **Shelter desk** to switch roles, invite a visitor or post a diary update. Both roles run in the same browser.
6. Read **How matching works** in the footer. **Project files** contains both offline downloads.

## What drives the order

First apply species and known household constraints. The full score is a weighted average over available sections. The five ordinal characteristics get 50%, image similarity 25%, selected preferences 15%, and IDF-weighted keyword coverage 10%. Unknown compatibility is flagged. Stronger similarity can only be displaced by a very close candidate. Photo-only results use the photo score alone. For full matches and quizzes with changed funding or availability the ordering adds three times the unfunded share of each monthly goal and shows the bonus separately.

In Full match, choose a priority trait to give it triple weight. With a photo, you can switch the personality/photo weights from 50/25 to 65/10 or 30/45. A visitor’s visual choices independently shift the weights of 16 signals for the duration of the match. For each chosen image and alternative, add 0.9 times their clipped difference in scaled distances (alternative minus chosen) to the log weights. Cap the cumulative change at ±1.4, then normalize. Choosing a pet never relaxes a home constraint. The percentages describe the scoring rule, not a probability of adoption.

## Real photo audit

We used PetFinder.my Adoption Prediction training images supplied through AI Fur Good. One single-animal profile per rescuer, two distinct views per listing, 600 profiles for fitting and 600 held out. A query competes against 12 reference photos of the same species. This tests retrieval across views. It cannot validate person–pet resemblance or prospective outcomes.

| Retrieval among 12 | Previous 8 signals | New 16 signals |
|---|---:|---:|
| First choice | 272/600 (45.3%) | 312/600 (52.0%) |
| Top three | 397/600 (66.2%) | 416/600 (69.3%) |
| Dogs first | 138/300 | 152/300 |
| Cats first | 134/300 | 160/300 |
| Mean reciprocal rank | 0.598 | 0.645 |

The first-choice difference is +6.67 percentage points. The paired 95% bootstrap interval is +3.33 to +10.17 points, resampling whole galleries. Similar scenery can make retrieval easier. Photos from different rescuer IDs may share backgrounds. The app also uses a funding tie-breaker which is excluded from this benchmark.

The camera stress test uses 480 Pawpularity images marked Human = 0. With a fixed gallery of 12 animals, mirroring and adjusting brightness retained 269 first results with the old metric and 328 with the new one. Mean top-three overlap rose from 72.78% to 80.14%. Photo tags may be imperfect. No people were recruited, no face detection was run and no visitor data was used.

## Compare offline methods

[See all six methods in the app](https://victoriaportnaya.github.io/pawtwin-rescue/#evidence). Each method used the same single-pet holdout, pairing photo two with photo one in groups of twelve. All inputs were cropped to 64 × 64 before model preprocessing. This can put larger encoders at a disadvantage. Scores below concern repeated views of the same pet. There are no ground-truth person–pet preferences in these data.

| Method | Ranked first | Top three | Mean reciprocal rank |
| --- | ---: | ---: | ---: |
| Centered 8 × 8 RGB | 112/600 | 229/600 | 0.3664 |
| Color histogram | 196/600 | 335/600 | 0.4956 |
| Previous eight features | 272/600 | 397/600 | 0.5984 |
| PawTwin in the browser | 312/600 | 416/600 | 0.6448 |
| MobileNetV3 Small | 376/600 | 496/600 | 0.7484 |
| CLIP ViT-B/32 vision token | 360/600 | 463/600 | 0.7119 |

MobileNet beat the browser model by 10.67 percentage points on top-one retrieval, with a paired 95% interval of +6.50 to +15.00 points. Its checkpoint is 10.3 MB. The CLIP preset is 605.9 MB and includes the text encoder. The browser model uses 16 learned weights and 16 scales. We retained this small, local, explainable score for the demo.

## Reproduce the results

Unpack the source archive. Use Python 3.10+ with Pillow (WebP enabled), NumPy and SciPy 1.9+ plus Node 20+.

```sh
python3 -m pip install numpy Pillow "scipy>=1.9"
python3 assemble.py
python3 evaluate.py
node build.mjs
node test_impact.cjs
node test_ui.cjs
node test_lab.cjs
node test_scenarios.cjs
python3 test_data.py --fixture
```

The last command exercises both historical ingestion paths on invented fixtures, the 729 quiz combinations, home constraints and the request and pledge flows. It compares 144 default and 144 personalized visual scores and 216 combined scores across Python and JavaScript. A browser may resample an uploaded crop slightly differently.

The optional neural comparison on Kaggle reads the mounted timm tf-mobilenetv3-small-100 checkpoint and Keras clip_vit_base_patch32 preset with internet off. The two neural feature extractors are offline benchmarks only. They receive the same 64 px crops as the other methods. Skipped models have no reported score.

The public notebook runs offline with fictional examples and the frozen coefficients. For the real photo audit, attach AI Fur Good in Kaggle with the original training JPEG directories. The optional full historical evaluation uses pandas, scikit-learn, CatBoost and matplotlib. The code writes aggregate model, retrieval and stability results to pawtwin-visual.json. To use both optional historical studies, attach AI Fur Good data on Kaggle and run the notebook. It discovers training CSVs under /kaggle/input, including ZIP members. For private local runs set PAWTWIN_INPUT and PAWTWIN_OUTPUT. The historical branch evaluates adoption class 4 by rescuer group and photo score by image ID. It exports pawtwin-study.json for private use with **Shelter desk → Listing lab**. Historical studies are separate from matching. The public demo includes the small learned model and aggregate evaluation. It contains no competition images, CSV rows or live PetFinder.my profiles. Build public releases without mounting restricted data.

## Limits and next experiment

The public gallery uses real photographs to illustrate fictional profiles. Names, rescue affiliations, diary stories, budgets and appointments are invented. No pictured animal is offered for adoption here. No endorsement by any photographer or person shown is implied. Demo sponsors, requests and volunteer posts live in this browser only. Image matching runs in memory. Uploads are excluded from project exports. There is no payment processing, animal reservation, automatic messaging or automatic placement decision. The only external calling step is the optional Jitsi link.

Before a live pilot, verify partners and invoices, reconcile signed payment events, cap funding atomically, keep a refund ledger, protect volunteer access and re-confirm consent when a pet leaves care. The scenario notebook measures simulated pledges only.

The locally embedded Archivo font is distributed with the SIL Open Font License in src/assets/OFL.txt.


## Photo credits

The [Unsplash License](https://unsplash.com/license) covers the photographs used for illustration in this demo. The browser compares a manually framed crop of each portrait. Eight pets have a second photograph from the same photographer for the diary and sample search. The other four have text updates. No sample search compares a picture with itself. The archive retains the original synthetic test pairs separately to reproduce the notebook baseline. They are excluded from the live gallery.

| Demo profile | Portrait | Diary |
| --- | --- | --- |
| Bean (adoption story only) | [Dušan Tizić](https://unsplash.com/photos/ar_Dloa9ZsU) | — |
| Mochi | [charlesdeluvio](https://unsplash.com/photos/K4mSJ7kc0As) | [charlesdeluvio](https://unsplash.com/photos/Mv9hjnEUHR4) |
| Sunny | [Diana Parkhouse](https://unsplash.com/photos/xoWPGpGrE7c) | [Diana Parkhouse](https://unsplash.com/photos/AVi_h_8PChc) |
| Oreo | [Alvan Nee](https://unsplash.com/photos/lZ9ujVfP3nw) | Text only |
| Luna | [Osman İçli](https://unsplash.com/photos/J0L4pjI7BS4) | [Osman İçli](https://unsplash.com/photos/9O7bW0ZZ8Wo) |
| Maple | [Jacob Walker](https://unsplash.com/photos/_tbRnsDSQEo) | [Jacob Walker](https://unsplash.com/photos/QoG09AP1nGY) |
| Pepper | [Nathan Riley](https://unsplash.com/photos/_ir1D49PRqM) | Text only |
| Bear | [Reba Spike](https://unsplash.com/photos/FnMh0z-IeBY) | Text only |
| Pearl | [zhang kaiyv](https://unsplash.com/photos/-sGgMOXlNks) | [zhang kaiyv](https://unsplash.com/photos/M9RgBeZPOUo) |
| Pip | [Rob Fuller](https://unsplash.com/photos/u9GEK0AuOU8) | [Rob Fuller](https://unsplash.com/photos/WieC7XlYOTo) |
| Miso | [Kristin Kenney](https://unsplash.com/photos/ysJzrqMrYHQ) | [Kristin Kenney](https://unsplash.com/photos/JWueda_SUEQ) |
| Scout | [Nenad Radojčić](https://unsplash.com/photos/8G26rwxtHHU) | Text only |
| Cleo | [Niall Smith](https://unsplash.com/photos/rKeWBCuD6EA) | [Niall Smith](https://unsplash.com/photos/K3cw8TSOXRY) |

Sample portraits by [Nolan Manning](https://unsplash.com/photos/Ll9YOG20UFI), [Michael Mims](https://unsplash.com/photos/fWWiaDox0BU), [Vitaly Gariev](https://unsplash.com/photos/zkukqMAgiUM).
