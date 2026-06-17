# ESA — Tableau de bord Google Ads · Omnigo

Site one-page présentant l'analyse de performance des campagnes Google Ads **ESA**, pour la période du **9 mai au 7 juin 2026**. Brandé aux couleurs d'[Omnigo](https://omnigo.ca).

## Contenu

- **Vue d'ensemble** — KPI globaux (coût, clics, CTR, conversions, CPA, taux de conversion)
- **Campagnes** — comparaison BOFU vs MOFU (coût, conversions, recommandations)
- **Zones géographiques** — coût vs conversions, CPA et CTR par ville (Ontario)
- **Audiences & persona croisé** — âge, sexe, revenu, géo + performance par jour
- **Termes de recherche & mots-clés** — coût par requête, mot-clé convertissant

7 graphiques interactifs ([Chart.js](https://www.chartjs.org/)), tableaux détaillés et recommandations par section.

## Utilisation locale

Le site est un fichier `index.html` autonome (CDN pour Chart.js et la police). Il suffit de l'ouvrir dans un navigateur, ou de lancer un serveur local :

```bash
python3 -m http.server 8765
# puis ouvrir http://localhost:8765
```

## Déploiement GitHub Pages

1. Pousser ce dossier sur un dépôt GitHub.
2. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/ (root)`.
3. Le site sera publié à `https://<utilisateur>.github.io/<dépôt>/`.

## Source des données

Toutes les données proviennent du rapport `Analyse ESA - mai_juin.pdf`. Aucune donnée n'a été inventée ou extrapolée ; la performance par jour (Section Audiences) est une représentation **qualitative** des tendances décrites dans le rapport.

---

Préparé par **Omnigo** — votre copilote digital.
