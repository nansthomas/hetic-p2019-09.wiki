# Construire le contrôleur
`const controller = new ScrollMagic.Controller({
  vertical: false,
});`

# Construire la scène
## Variables
* **triggerElement**: élément concerné (sélecteur CSS)
* **duration**: durée de l'animation en pixels

## Fonctions
* **setPin**: pour mettre l'élément en position fixed

Exemple
`const scene = new ScrollMagic.Scene({
  triggerElement: '#title2', // Start Trigger
  duration: 500, // Distance between start and end
})
  .setPin('#title')
  .addTo(controller);`