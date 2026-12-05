# 🎯 Accordeur & Piano Studio

Application web progressive (PWA) légère, installable sur smartphone, tablette et ordinateur, conçue pour **accorder des instruments à cordes** avec précision et **donner les notes ou accords à une chorale**.

Version actuelle : **`v1.03`**

---

## ✨ Fonctionnalités principales

### 1. Accordeur chromatique et par instrument
* **Détection anti-sous-harmoniques (algorithme YIN / CMNDF) :** évite les sauts d'octave et les confusions avec les harmoniques graves (par exemple le $Mi_4$ aigu de la guitare).
* **Filtrage passe-bande intégré :** atténue les bruits graves parasites et les harmoniques très aiguës pour stabiliser l'aiguille.
* **Diapason réglable :** ajustement fin du $La_4$ de **$415\text{ Hz}$ à $466\text{ Hz}$** avec préréglages rapides ($432$, $440$, $442$, $444\text{ Hz}$).
* **Notes de référence audibles :** possibilité d'écouter chaque corde à vide d'un simple clic pour accorder à l'oreille.

#### Instruments et accordages inclus
| Instrument | Accordage | Notes (du grave à l'aigu) |
| :--- | :--- | :--- |
| **Chromatique** | Toutes notes | Détection automatique |
| **Guitare 6 cordes** | Standard (`EADGBE`) | $E_2 - A_2 - D_3 - G_3 - B_3 - E_4$ |
| **Guitare 6 cordes** | `DADGAD` | $D_2 - A_2 - D_3 - G_3 - A_3 - D_4$ |
| **Guitare 6 cordes** | Open G (`DGDGBD`) | $D_2 - G_2 - D_3 - G_3 - B_3 - D_4$ |
| **Guitare 5 cordes** | Grave Do (`CGDAE`) | $C_2 - G_2 - D_3 - A_3 - E_4$ |
| **Banjo irlandais** | Standard (`GDAE`) | $G_3 - D_4 - A_4 - E_5$ |
| **Bouzouki irlandais** | Standard (`GDAE`) | $G_2 - D_3 - A_3 - E_4$ |
| **Violon** | Standard (`GDAE`) | $G_3 - D_4 - A_4 - E_5$ |
| **Basse 4 cordes** | Standard (`EADG`) | $E_1 - A_1 - D_2 - G_2$ |
| **Basse 5 cordes** | Standard (`BEADG`) | $B_0 - E_1 - A_1 - D_2 - G_2$ |

---

### 2. Piano virtuel pour chorale et pratique
* **Étendue complète :** clavier de **$Do_1$ à $Do_8$** avec repère visuel sur le **$La_4$ (Alti)** et navigation rapide par octave ou curseur.
* **Zoom sur les touches (`🔍−` / `🔍+`) :** permet d'élargir les touches sur petit écran ou de les resserrer pour jouer des écarts importants (basses / sopranes).
* **Mode Sustain maintenu :** les notes enclenchées restent tenues jusqu'à un nouvel appui sur la touche ou sur le bouton **Stop**, idéal pour faire écouter un accord à plusieurs voix.
* **Sons hybrides (hors ligne & en ligne) :**
  * *Hors ligne :* synthèse locale sans clic (Piano, Orgue, Pincé, Nappe).
  * *En ligne :* échantillons instrumentaux (Grand piano, Violon, Alto, Guitare).

---

## 📱 Installation & Mode hors ligne (PWA)

L'application fonctionne sans connexion Internet après une première ouverture en ligne grâce à son Service Worker (`sw.js`) en stratégie **réseau d'abord, puis cache** :
1. Ouvrez l'adresse GitHub Pages de l'application dans votre navigateur (**Chrome**, **Edge** ou **Safari**).
2. Appuyez sur le bouton **📲** en haut à droite (ou via le menu du navigateur : *Installer l'application* / *Sur l'écran d'accueil*).
3. Lors des mises à jour publiées sur GitHub Pages, l'application se met à jour automatiquement à la prochaine ouverture en ligne.

---

## 📁 Structure du dépôt

* `index.html` — Application complète (interface, moteur audio Web Audio API, accordeur YIN, clavier de piano).
* `sw.js` — Service Worker assurant le fonctionnement hors ligne et la mise à jour automatique du cache.
* `manifest.json` — Configuration de l'application installable (nom, thème, icônes).
* `icon-192.png` / `icon-512.png` — Icônes d'installation sur mobile et bureau.
* `README.md` — Présentation et documentation du projet.

---

## 📝 Historique des versions

* **`v1.03`** — Passage de l'accordeur à l'algorithme YIN (CMNDF) + filtrage passe-bande pour supprimer les sauts d'octave (notamment sur le $Mi_4$ aigu) et stabiliser l'aiguille.
* **`v1.02`** — Ajout du Bouzouki en `GDAE` ($G_2–D_3–A_3–E_4$) et ajustement du Banjo irlandais en `GDAE` ($G_3–D_4–A_4–E_5$).
* **`v1.01`** — Affichage des accordages à 6 cordes sur une seule rangée.
* **`v1.00`** — Suppression des clics audio (rampes douces `setTargetAtTime`), ajout du numéro de version dans l'aide, du zoom sur les touches du piano et du Service Worker hors ligne.