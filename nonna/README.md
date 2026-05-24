# Nonna Nancy — Site refonte

Concept de refonte pour la trattoria **Nonna** (Nancy) / **Nonno** (Épinal).

Site one-page, scroll animations (GSAP + ScrollTrigger), vidéo en hero, palette éditoriale italienne (crème / terracotta / vin / or).

## Stack

- HTML / CSS / JS vanilla
- [GSAP](https://gsap.com/) + ScrollTrigger via CDN
- Fonts: Fraunces (serif éditoriale) + Inter

## Lancer en local

Aucune dépendance, ouvrir `index.html` directement, ou servir le dossier :

```bash
python3 -m http.server 8000
```

Puis http://localhost:8000

## Structure

- **Hero** — vidéo plein écran + parallaxe
- **Marquee** — bandeau défilant italien
- **Histoire** — texte révélé mot par mot au scroll
- **Cucina di stagione** — section pinnée, scroll horizontal des plats
- **Famiglia** — photo équipe + parallaxe + ticker
- **Trovaci** — deux adresses (Nancy & Épinal)
- **Final CTA** — réservation

## Assets

- `NONNA Nancy NONNO Épinal.mp4` — vidéo hero officielle
- `photo1.png` — photo de l'équipe
- Photos plats : placeholders Unsplash (à remplacer par les vraies)
