# Release Checklist

Not needed for the Phase 0 prototype. Open this page when a build is going to real people.

## Before submission
- [ ] Everything in [[Verification Protocol]] passes on a real low-end Android device, not just the Editor
- [ ] Android build target set and package name chosen (it can never change after release)
- [ ] Version number and version code bumped
- [ ] CI green on the release commit

## Keystore
- [ ] Release keystore generated and backed up in two places. Losing it means the app can never be updated.
- [ ] Keystore and passwords are never committed to the repo

## Store listing (Google Play)
- [ ] Title, short and full description, screenshots, feature graphic, icon
- [ ] Privacy policy URL

## Families and children's data
The game appeals to children, so the Google Play Families programme and COPPA likely apply. Check before the first submission:
- [ ] Target age groups declared correctly
- [ ] Rewarded video uses only certified family-safe ad networks
- [ ] No collection of personal data beyond what the policy allows
- [ ] In-app purchases (Embers, skins) comply with the programme rules

## Monetisation
Embers (soft currency), skins and rewarded video only.

## After release
- [ ] Release tag pushed (the Android build runs in CI on tags only)
- [ ] Build archived
- [ ] Feel Tuning Log and Playtest Notes updated with what was learned
