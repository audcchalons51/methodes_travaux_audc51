<style>
.slideshow { position: relative; width: 100%; aspect-ratio: 1200 / 330; overflow: hidden; }
.slideshow img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0; animation: fondu 15s infinite; }
.slideshow img:nth-child(1) { animation-delay: 0s; }
.slideshow img:nth-child(2) { animation-delay: 5s; }
.slideshow img:nth-child(3) { animation-delay: 10s; }
@keyframes fondu {
  0%   { opacity: 0; }
  6%   { opacity: 1; }
  33%  { opacity: 1; }
  39%  { opacity: 0; }
  100% { opacity: 0; }
}
</style>

<div class="slideshow">
  <img src="assets/banniere1.png" alt="Expertise technique">
  <img src="assets/banniere2.png" alt="Cartographie et analyse spatiale">
  <img src="assets/banniere3.png" alt="Webmapping et serveurs">
</div>

<h1 align="center">Toute la géomatique en un seul endroit : guides, méthodes et retours d'expérience.</h1>

---

## Auteur:

**GUENE Abdou Lahat**  
Géomaticien - AUDC Châlons-en-Champagne  

<p align="center">
  📍 <strong>Adresse :</strong> <a href="https://www.google.com/maps/search/?api=1&query=26+rue+Joseph-Marie+Jacquard+51000+Ch%C3%A2lons-en-Champagne" target="_blank" rel="noopener">26 rue Joseph-Marie Jacquard, 51000 Châlons-en-Champagne</a>
</p>
<p align="center">
  ✉️ <strong>Mail :</strong> <a href="mailto:guenelahad@gmail.com">guenelahad@gmail.com</a>
</p>

Site développé dans le cadre de l’amélioration continue des outils en géomatique.
Ce site rassemble l’ensemble des ressources, méthodes et bonnes pratiques utilisées pour la production, la gestion et l’analyse des données géomatiques intéressantes.  
Il a été conçu pour offrir un cadre clair, structuré et facilement accessible aux agents et partenaires travaillant sur des projets SIG.

## Objectifs du site

- Centraliser les connaissances et outils géomatique.
- Améliorer l’accès aux données, aux procédures et aux référentiels.
- Garantir la qualité, la traçabilité et la cohérence des traitements.
- Faciliter le partage d’informations entre les différents projets.
- Servir de guide aux nouveaux utilisateurs des outils SIG.

**Autres sites:**

[🔗 LinkedIn](https://www.linkedin.com/in/abdouguene/ )  

[🔗 RPubs](https://rpubs.com/abdou96 )  

[🔗 Partage de données avec Chalons 360](https://audc-portail-donnees-supabase.onrender.com)  

[🔗 Hackathon 2026 - Groupe D Toulouse](https://abdou123-guene.github.io/hackathon_portail/)  

## Queleques contenus disponibles

Le site s’organise en différentes thématiques essentielles :

- **Accueil** - Présentation générale de la démarche et des objectifs.

- **Interopérabilité des données en géomatique** - Comprendre l’échange de données entre logiciels, formats SIG et environnements techniques.

- **Sources de données en agence d'urbanisme** - Exemple des sources de données utilisées à l’AUDC de Châlons-en Champagne

- *D’autres rubriques seront ajoutées progressivement : Base de données, GDAL, télédétection, traitements Python, métadonnées, etc.*

