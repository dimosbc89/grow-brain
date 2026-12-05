---
type: project
title: "Tagora (Google CSS)"
aliases: [Tagora, tagora.online, hello@tagora.online]
status: ενεργός
updated: 2026-12-05
---
# Tagora
> Ελληνική υπηρεσία σύγκρισης τιμών της GROW (tagora.online) που μπαίνει στο πρόγραμμα CSS της Google, ώστε οι Shopping καμπάνιες των πελατών να τρέχουν με έως 20% φθηνότερα κλικ.

## Σε μια ματιά
- **Τι είναι:** Comparison Shopping Service της GROW· τα καταστήματα συνδέονται με XML feed ή plugin, auto-update κάθε 6 ώρες ([[2026-11-03-tagora-launch]]).
- **Όροι για πελάτες:** δωρεάν για συνεργάτες της GROW ([[2026-11-03-tagora-launch]]).
- **Domain/email:** tagora.online (GoDaddy + Cloudflare, 2026-11-03)· hello@tagora.online → dimos@ μέσω Cloudflare Email Routing ([[2026-11-03-admin-eidopoiiseis]], [[2026-11-03-tagora-launch]]).
- **Κώδικας:** repo dimosbc89/pazari, branch claude/tagora-rebrand (WooCommerce plugin) ([[2026-11-03-tagora-launch]]).
- Σχετικό: [[pricespot]] (💭 Υπόθεση: η ίδια ιδέα).

## Τρέχουσα κατάσταση
Στις 2026-12-03:
- Ο sync αποτυγχάνει ακόμα για **Danaos Stores και LeatherBrands** — ειδοποιήσεις 2026-11-29 22:10, 2026-12-02 22:30, 2026-12-03 22:30· Danaos από 2026-11-04 (**~30 ημέρες**), LeatherBrands από 2026-11-16· διόρθωση δεν φαίνεται ([[2026-11-30-admin-eidopoiiseis]], [[2026-12-03-admin-eidopoiiseis]], [[2026-12-04-admin-eidopoiiseis]]).
- Καταστήματα στις πηγές: [[danaos]] (feed 6.280 προϊόντα), LeatherBrands, [[nomud]] και [[tandem-concept]] (plugin, 0 προϊόντα) ([[2026-11-03-tagora-launch-update-2026-11-06]], [[2026-11-03-tagora-launch]]).
- Έγκριση CSS από τη Google: θέλει καταστήματα με πραγματικά προϊόντα· ανοιχτά Merchant Center store ratings και Shopping API (tagora-css-2026) ([[2026-11-03-tagora-launch]], [[2026-11-10-admin-omada-mikra]]).

## Ανοιχτά & επόμενα βήματα
- [ ] ⚠️ Διόρθωση sync **Danaos Stores** (από 2026-11-04) και **LeatherBrands** (από 2026-11-16) — τελευταία αποτυχία 2026-12-03 — Δήμος ([[2026-12-04-admin-eidopoiiseis]], [[2026-11-26-admin-eidopoiiseis]], [[2026-11-16-danaos-pre-black-friday]], [[2026-11-03-tagora-launch-update-2026-11-06]])
- [ ] Plugin: NOMUD/Tandem βρίσκει 0 προϊόντα — Δήμος ([[2026-11-03-tagora-launch-update-2026-11-06]], [[2026-11-03-tagora-launch]])
- [ ] CI «WooCommerce plugin» απέτυχε (pazari, claude/tagora-rebrand) — Δήμος ([[2026-11-03-tagora-launch]])
- [x] ✓ Εγγραφή/feed από Danaos — Φιόλα Σκράκι — μπήκε 2026-11-04 με skroutz.xml (6.280 προϊόντα) ([[2026-11-03-tagora-launch]], [[2026-11-03-tagora-launch-update-2026-11-06]])

## Αποφάσεις
- —

## Χρονολόγιο
- **2026-12-03 22:30** — Ξανά αποτυχία sync Danaos Stores, LeatherBrands ([[2026-12-04-admin-eidopoiiseis]]).
- **2026-12-02 22:30** — Ξανά αποτυχία sync Danaos Stores, LeatherBrands ([[2026-12-03-admin-eidopoiiseis]]).
- **2026-11-29 22:10** — Ξανά αποτυχία sync για Danaos Stores, LeatherBrands ([[2026-11-30-admin-eidopoiiseis]]).
- **2026-11-26 21:40** — Ξανά αποτυχία sync Danaos Stores & LeatherBrands ([[2026-11-26-admin-eidopoiiseis]]).
- **2026-11-24 21:30** — Sync Danaos/LeatherBrands απέτυχε ξανά ([[2026-11-24-tagora-danaos-sync-apotyxia]]).
- **2026-11-23 21:20** — Αποτυχία sync για Danaos Stores & LeatherBrands ([[2026-11-23-tagora-danaos-sync-apotyxia]]).
- 2026-11-19 — Sync απέτυχε ξανά: Danaos Stores + LeatherBrands ([[2026-11-19-tagora-danaos-leatherbrands-sync]]).
- 2026-11-16 — Sync απέτυχε: Danaos Stores + LeatherBrands ([[2026-11-16-danaos-pre-black-friday]]).
- 2026-11-14/15 — Sync Danaos Stores απέτυχε ξανά και τις δύο μέρες ([[2026-11-14-tagora-danaos-sync-apetyxe]]).
- 2026-11-10 — Sync Danaos Stores απέτυχε ξανά (5η μέρα) ([[2026-11-10-asana-omada-mikra]]).
- 2026-11-09 — Ο sync Danaos Stores απέτυχε 4η μέρα · Shopping API support: να γραφτεί το project tagora-css-2026 με το parent CSS group account ID ([[2026-11-10-admin-omada-mikra]]).
- 2026-11-06/07/08 — Ο συγχρονισμός Danaos Stores απέτυχε ξανά και τις 3 μέρες ([[2026-11-09-admin-eidopoiiseis]]).
- 2026-11-04/05 — Αιτήσεις Danaos (6.280, skroutz.xml) και NOMUD (0, plugin)· 2 αποτυχημένα sync Danaos· το Merchant Center ζητά store ratings ([[2026-11-03-tagora-launch-update-2026-11-06]]).
- 2026-11-04 — Η Google χρειάζεται καταστήματα με πραγματικά προϊόντα για έγκριση CSS → ο Δήμος μαζεύει πελάτες GROW· pitch προς Danaos· αίτηση Tandem (0 προϊόντα)· CI fail ([[2026-11-03-tagora-launch]]).
- 2026-11-03 — Αγορά tagora.online, Cloudflare, δοκιμή email routing ([[2026-11-03-admin-eidopoiiseis]], [[2026-11-03-tagora-launch]]).

## Οικονομικά
- Δωρεάν για πελάτες GROW. Μοντέλο εσόδων: ασαφές.

## Σημειώσεις
- LeatherBrands: κατάστημα στο Tagora — αν είναι πελάτης GROW ή ποιος είναι: ασαφές (καμία σελίδα στο repo) ([[2026-11-16-danaos-pre-black-friday]]).
- Την εβδομάδα 23–27/11 ήρθαν 3 ειδοποιήσεις αποτυχίας (23, 24, 26/11), πάντα για τα ίδια δύο καταστήματα, χωρίς καμία ενέργεια διόρθωσης στις πηγές ([[2026-11-23-tagora-danaos-sync-apotyxia]], [[2026-11-24-tagora-danaos-sync-apotyxia]], [[2026-11-26-admin-eidopoiiseis]]).
- Την εβδομάδα 2026-11-29 → 12-03 ήρθαν άλλες 3 ειδοποιήσεις (29/11, 2/12, 3/12) για τα ίδια δύο καταστήματα — ~4 εβδομάδες συνεχούς αποτυχίας (από 2026-11-04) χωρίς ενέργεια στις πηγές ([[2026-11-30-admin-eidopoiiseis]], [[2026-12-03-admin-eidopoiiseis]], [[2026-12-04-admin-eidopoiiseis]]).
- Η ειδοποίηση αποτυχίας sync στέλνεται το πολύ μία φορά τη μέρα και τα καταστήματα παίρνουν email αυτόματα — άρα η Danaos βλέπει την αποτυχία κάθε μέρα από 2026-11-04 ([[2026-11-19-tagora-danaos-leatherbrands-sync]]).
