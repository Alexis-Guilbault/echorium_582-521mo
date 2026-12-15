# Echorium
## Séparation des tâches
- Guilbault, Alexis : Conception, Documentation, Technicien de la communication entre logiciels
- Laliberté, Olivier : Conception, Programmation de l'interactivité - Mode veille
- Vital, Stanley Olivier : Conception, Configuration de la réactivité - Audio (sortie sonore réactive à l'entrée sonore)
- Pereira Calderon, Pablo : Conception, Installation
- Veuilleux, Amélie : Conception, Installation
- Raymond-Janvier, Vicky : Conception, Programmation de l'interactivité - Visuelle
- Rodriguez Fontaine, Mateo : Conception, Programmation de l'interactivité - Sonore et visuel (sortie visuelle réactive à l'entrée sonore)
- Boustany, Kye : Création et animation des médias visuels
- Hadzic, Albin : Conception, Configuration de la sortie vidéo, Connexion aux lumières
- Sirois-Tanguay, Cédric : Configuration de la sortie vidéo, Connexion aux lumières

## Runbook des interactions
### Mode veille
On voit de l'eau sombre se déplacer. Il n'y a pas de poissons.

### Mode actif
- Automatique -> Effets de caustique / l'eau se déplace
- Automatique -> Les poissons se déplacent dans l'eau
- Détection de la main -> L'eau se déforme où la main est placée
- Détection de la main -> Les poissons se dirigent vers la main
- Détection de voix -> Voix modifiée pour donner un ambiance sous-marin
- Détection de son dans le microphone -> Fait vibrer l'eau

## Plan de l'espace
![plan de haut](./maquettes/maquette_haut.png)
![plan de face](./maquettes/maquette_face.png)

## Médias
`poisson.gif` - Animation - Réalisée par Kye Boustani
![gif du poisson](poisson.gif)

## Documentation technique
### Logiciels
- Reaper
- TouchDesigner 2023.12480
- OBS Studio

### Matériel physique
- Microphone (interactif)
- Rasperry Pi
- Webcam (interactif)
- Support à microphone x2
- Projecteur x 3
- Bâtons RGB x3
- Ordinateur central
- Carte Son