[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · **Ελληνικά** · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Κόμβος Πλαισίου

Ένα μόνο plugin που ενώνει τη συμπίεση πλαισίου, τη μνήμη και τις γνώσεις σε ένα πακέτο για το DeepSeek Harness (DSH): μία εγκατάσταση, καθαρό ESM JavaScript στην πλευρά του οικοδεσπότη χωρίς δημιουργία, δεδομένα σε τοπική SQLite.

## Κύρια χαρακτηριστικά

- Μνήμη: στο turn/end το τρέχον μοντέλο εξάγει δομημένες αναμνήσεις που περνούν 5 κριτήρια ποιότητας πριν αποθηκευτούν στη SQLite
- Ανάκτηση: υβριδική βαθμολόγηση λέξεις-κλειδιά + FTS5 trigram με επέκταση συνωνύμων, βάρη πεδίου και χρονική φθίση, προαιρετικά με ομοιότητα διανυσμάτων· εισάγεται στο επόμενο βήμα ως 'μόνο για αναφορά'
- Συμπίεση: χρησιμοποιεί την εγγενή συμπίεση του DSH· με compactor: hub τυλίγει το summarize() και αποθηκεύει περιλήψεις ως αναζητήσιμες αναμνήσεις
- Επαναφορά: αναζήτηση στο πλήρες αρχείο καταγραφής συμπεριλαμβανομένων συνεσταλμένων τμημάτων, επαναφορά κατά εύρος seq, κατά περίληψη ή αναστρέψιμο unfold για N βήματα
- Γνώσεις και έλεγχος: κατανάλωση token, υδατογράφημα, σύνθεση μνήμης, μαλακή διαγραφή, αλυσίδα ελέγχου, εξαγωγή JSON, γράφος σχέσεων και ευρετήριο μηνυμάτων
- Αυστηρός προϋπολογισμός: όριο 1200 token και 4000 ms ανά ανάκτηση· πίνακας 7 γλωσσών με άμεση αλλαγή

## Γρήγορη εκκίνηση

Εγκατάσταση (npm, slim πακέτο): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ή μέσω Marketplace → Add Index → Context Hub· υποστηρίζεται επίσης τοπικός φάκελος ή .tgz με εξαρτήσεις.
Επαναφόρτωση μετά από επεξεργασία πηγαίου κώδικα χωρίς επανεγκατάσταση: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Εντολές: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Απαιτήσεις συστήματος

DeepSeek Harness με υποστήριξη πακέτων· Node.js/npm για εγκατάσταση· τα τοπικά διανύσματα απαιτούν `cd embed && npm install --ignore-scripts`.

## Σημειώσεις

- Τα `parameters` / `output.schema` στο ctx.tools.register πρέπει να είναι τυπικό JSON Schema (πίνακας `required: [...]`).
- Πλήρης τεκμηρίωση και προδιαγραφές στα κινεζικά και αγγλικά στους φακέλους docs/ και docs/i18n/.

## Άδεια και ευχαριστίες

Δείτε το LICENSE στο αποθετήριο· δημοσιεύτηκε στο npm ως dsh-context-hub.

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](../../../README.md)

