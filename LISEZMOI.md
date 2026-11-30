# Arc · Sport du matin

Ton appli perso : programme de 30 min chaque matin, lecteur de séance avec minuteur, voix et bips, suivi (calendrier, minutes, tests, poids) et envoi sur Strava.

## 1. La mettre en ligne (gratuit, une seule fois, ~5 min)

L'appli doit être hébergée sur une adresse https pour s'installer sur Android et parler à Strava. Le plus simple et durable : GitHub Pages.

1. Crée un compte sur github.com si tu n'en as pas.
2. Nouveau dépôt (bouton "New"), nom : `arc`, en Public, coche "Add a README".
3. Dans le dépôt : "Add file" → "Upload files", glisse les 6 fichiers du zip (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, ce fichier). Valide ("Commit changes").
4. Settings → Pages → Source : "Deploy from a branch", branche `main`, dossier `/ (root)` → Save.
5. Après 1-2 min, ton appli est sur `https://TON-PSEUDO.github.io/arc/`.

## 2. L'installer sur ton téléphone

Ouvre l'adresse dans Chrome sur ton Android → menu ⋮ → "Ajouter à l'écran d'accueil" / "Installer l'application". Elle s'ouvre en plein écran comme une vraie appli et marche hors connexion.

## 3. Brancher Strava

1. Va sur https://www.strava.com/settings/api et crée une application : nom "Arc", catégorie "Training", site web : ton adresse GitHub Pages.
2. **Authorization Callback Domain** : `TON-PSEUDO.github.io` (juste le domaine, sans https ni /arc).
3. Dans l'appli → Réglages → colle le Client ID et le Client Secret → "Se connecter avec Strava" → autorise.
4. À la fin de chaque séance : "Enregistrer + Strava" (ou active l'envoi auto dans Réglages). Les séances déjà faites peuvent être envoyées depuis Suivi → Historique.

Le secret reste uniquement sur ton téléphone. Comme l'appli est pour toi seul, c'est OK.

## Le programme

- **Lun, mer, sam · Circuit HICT** : réveil 3 min, puis le circuit de Klika & Jordan (ACSM's Health & Fitness Journal, 2013), 12 exercices 30 s / 10 s, 2 tours puis 3, retour au calme.
- **Mar, ven · Mobilité coureur** : douce, pour arriver frais à ta course de 11h.
- **Jeu, dim · Souplesse** : étirements statiques (recos ACSM), 2 séries, focus ischios.
- Progression automatique selon la date de début (réglable) : sem. 1-2, 3-6, 7+.
- Test toutes les 4 semaines : pompes max, gainage max, assis jambes tendues.

Tu peux toujours choisir une autre séance que celle prévue depuis l'accueil.

## Mettre à jour

Si je te refais une version, remplace juste `index.html` sur GitHub. L'appli récupère la nouvelle version à la prochaine ouverture avec du réseau. Tes données ne bougent pas (pense quand même à "Exporter" de temps en temps).
