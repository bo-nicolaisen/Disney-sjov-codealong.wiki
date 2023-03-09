# JavaScript dokumentation
   ## globale variabler
       myPage: number: current side for vis alle funktionen
       myAppElement: indeholde dom element med id= myApp
## CSS id classes
    id: showAllButton
    id: myApp
    id: searchInput
    id: searchButton

## setUpShowAllButton
    find vis alle kanppen i DOM med id=showAllButton
    reset myPage til 1
    addEventListner skal kalde fetchCaracterPage()

## setupSearchForm()
    find input element med id=searchInput
    find søge knap med id=searchButton
    Add event listner der validerer value på searchInput og kalder fetchByName( name string) eller alerter bruger om indtastning

## loadinScreen()
    vis loading tekst i dom elementet myApp

## fetchCaracterPage()
    kald loadinScreen()
    fetch fra api baseret på myPage  URI https://api.disneyapi.dev/characters?page= myPage husk at bygge som template string
    hvis vi har data så kald showCharacterPage(data) med det data vi har fået.
    
    hvis vi ikke har data så vis bruger at der gik noget galt kald showError("fejl 40")

## setupNavButtons()
    create DOMelement for begge knapper
    add event listner til elementer, der enten lægger 1 til eller trækker 1 fra myPage og kald fetchCaracterPage()
    append knapper til myApp
    
## showCharacterPage(array)
    kald setupNavButtons()
    kræver array med dataobjekter
    map array vis navn og billede med template string

## fetchByName(mySearchString)
    kald loadinScreen()
    kræver en string
    bruger API endpoint filter character med URI https://api.disneyapi.dev/character?name= mySearchString

## showSearchResult(array)
    kræver array med dataobjekter
    map array vis navn og billede med template string

# HTML documentation
## html til siden
    husk at loade script med defer
    header med h1 Disney sjov
    footer med link til API

    form element med:
    * input felt med id searchInput
    * button element med id searchButton

    button til vis alle med id showAllButton
    section element med id myApp til appen


    

    


