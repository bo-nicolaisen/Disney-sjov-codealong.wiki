# kode dokumentation
   ## globale variabler
       myPage: number: current side for vis alle funktionen
## CSS id classes
    id: showAllButton

## setUpShowAllButton
    find vis alle kanppen i DOM med id=showAllButton
    reset myPage til 1
    addEventListner skal kalde fetchCaracterPage()

## fetchCaracterPage()
    kald loadinScreen()
    fetch fra api baseret på myPage  URI https://api.disneyapi.dev/characters?page= myPage husk at bygge som template string
    hvis vi har data så kald showCharacterPage(data) med det data vi har fået.
    kald setupNavButtons()
    hvis vi ikke har data så vis bruger at der gik noget galt kald showError("fejl 40")

## setupNavButtons()
    


