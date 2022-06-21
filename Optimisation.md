## Lazy Loading

Lazy Loading

Wanneer je gebruik maakt van Lazy Loading, wacht je met het laden van bronnen totdat ze nodig zijn. Voordat de gebruiker bij dit deel van de site komt is de image er nog niet, of staat er een placeholder. 

De voordelen van lazy loading zijn dat het de laadtijd verkort en de bandbreedte verkleint. Het is vooral ideaal voor grotere websites, of websites met veel foto’s en video’s. 

In je HTML kun je bij de componenten waaraan je lazy loading wilt toevoegen, een loading attribuut geven. Deze zet je dan neer als loading = ‘lazy’. 

Waar je wel op moet letten als je deze methode gebruikt, is de vormgeving van de site. Wanneer je lazy loading toepast, is de source van de foto eerst leeg. Hierdoor kan deze dus ook geen hoogte of breedte hebben. Wanneer de foto dan wel ingeladen wordt, verspringt alle content weer en dit is niet fijn voor de gebruiker. 

Om dit op te lossen moet je de afbeeldingen een vaste hoogte/breedte geven. Zo kan de pagina al rekening houden met de grootte van de afbeelding en verspringt er niks. 

Lazy loading wordt toegepast op elke pagina, omdat elke pagina afbeeldingen bevat.


Door: Chelsey.

## Sources


https://www.imperva.com/learn/performance/lazy-loading/#:~:text=Lazy%20loading%20is%20the%20practice,performance%20and%20save%20system%20resources. 

https://css-tricks.com/preventing-content-reflow-from-lazy-loaded-images/

