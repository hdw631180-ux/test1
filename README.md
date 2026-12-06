# HAULBOX

Site de vente de colis de vêtements « surprise » : le client choisit la taille de la box, ses marques, sa taille de vêtement, puis son mode de paiement. Boîte 3D (Three.js) qui s'ouvre, pages de paiement dédiées, version mobile optimisée.

**Un seul fichier : `index.html`.** Aucune installation, aucun build.

## Mettre le site en ligne (GitHub Pages)

1. Crée un dépôt sur GitHub et envoie-y ces fichiers.
2. Va dans **Settings → Pages**.
3. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Après une minute, le site est en ligne sur `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.

Pour tester en local : ouvre simplement `index.html` dans ton navigateur (connexion internet requise pour Three.js et les polices).

## Ce que tu dois personnaliser

Tout se trouve dans `index.html` :

| Quoi | Où chercher |
|---|---|
| Prix et tailles des box | `const SIZES=` |
| Marques proposées | `const BRANDS=` |
| Code promo (`BIENVENUE10`, -10 %) | fonction `$('pa').onclick` |
| IBAN, BIC, bénéficiaire | `virement:()=>` |
| Nom, logo, textes | balises `<nav>`, `<footer>` et `.hero` |
| Couleurs | variables CSS au début (`--bg`, `--ink`, `--lime`…) |
| CGV, mentions légales, confidentialité | à rédiger et à lier dans le pied de page |

## Important : le paiement est une démo

- Les pages Carte, PayPal, Apple Pay et Virement **n'encaissent rien** : aucune donnée n'est envoyée ni enregistrée.
- Les commandes ne sont pas enregistrées et aucun e-mail n'est envoyé.
- L'IBAN fourni est **fictif** : remplace-le.
- Le code promo est visible dans le code : ce n'est pas une vraie protection.

Pour encaisser vraiment, il faut un prestataire (par exemple Stripe Checkout) et un petit serveur ou une fonction serverless qui crée la session de paiement et enregistre les commandes. Le bouton « Payer » redirigera alors vers la page de paiement hébergée par le prestataire.

## Avant d'ouvrir au public

- Confirmer les promesses affichées : livraison offerte, retours 14 jours, pièces neuves, délais d'expédition.
- Rédiger les CGV, mentions légales et politique de confidentialité.
- Ne publier que de vrais avis clients.
- Respecter les marques : ne pas utiliser leurs logos sans autorisation.

## Technologies

HTML, CSS, JavaScript pur · [Three.js r128](https://threejs.org) (cdnjs) · polices Google Fonts (Archivo Black, Inter).
