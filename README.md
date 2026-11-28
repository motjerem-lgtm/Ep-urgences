# Check-list EP urgences

Web app (PWA) d'aide à la prise en charge de l'embolie pulmonaire aux urgences.

- **Suspicion d'EP** : probabilité clinique, score PERC, YEARS + D-dimères, indication d'angioscanner.
- **EP diagnostiquée** : classification AHA/ACC 2026 (A → E), sPESI, VD et biomarqueurs, conduite à tenir, ordonnance de sortie (apixaban / rivaroxaban), observation à copier.

Fonctionne hors ligne et s'installe sur l'écran d'accueil du téléphone.

## Mise en ligne avec GitHub Pages

1. Dans le dépôt : **Settings → Pages**.
2. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. L'app est disponible à l'adresse `https://<utilisateur>.github.io/<dépôt>/`.

## Installer sur le téléphone

- iPhone (Safari) : Partager → **Sur l'écran d'accueil**.
- Android (Chrome) : menu ⋮ → **Installer l'application**.

## Mise à jour

Après une modification de `index.html`, augmenter la version dans `sw.js` (`ep-urgences-v2` → `v3`) pour que les téléphones récupèrent la nouvelle version.

---

Outil d'aide à la décision à visée pédagogique. Il ne remplace pas le jugement clinique ni les protocoles du service.
Références : 2026 AHA/ACC Guideline for the Evaluation and Management of Acute Pulmonary Embolism in Adults (Circulation 2026;153:e977–e1051).
