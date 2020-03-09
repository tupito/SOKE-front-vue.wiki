# Ohjelman rakenne (src-kansion sisältö) lyhyesti

CSS-tyylit komponenttikohtaisesti...

Koodi kommentoitu...

## assets
Esim. kuvat, ei käytetä tässä työssä

## components
Harjoitustyötä on refactoroitu helpommin hallittaviin yksittäisiin osiin (komponentteihin).

Rakenne-esimerkkinä etusivu/koulutusalat. Myös muun datan suhteen komponenttirakenne toimii samalla tavalla:

src/App.vue
* src/components/TheHeader.vue		// staattinen teksti
* src/components/TheFooter.vue		// staattinen teksti
* router-view				// https://router.vuejs.org/api/#router-view
* * /views/Home.vue			// näkymä
* * *  /components/TheWelcomeTxt.vue	// staattinen teksti
* * * /components/EducationalFields.vue	// koulutusalojen listaus
* * * * /components/EducationalFieldsData.vue	// koulutusalan tietojen näyttäminen

## mixins

Aikamuodon muuttaminen kotimaiseen muotoon on toteutettu mixin:llä.

## repositories

Helposti skaalattava rakenne api-kutsuille:
* Repository: Axios-yhteyden perusasetukset (url, headers, jne...)
* xxxRepository: Yksittäisen tiedon (esim. koulutusala) endpointin ja siihen kohdistuvien http-pyyntöjen määrittelyt. Tässä työssä ainoastaan get.
* RepositoryFactory: Tämä liitetään komponentteihin, jotka käyttävät api-kutsuja.

## router

RouterLink-määritykset: path ja component. Näkymät importataan Routerille.

## views

Näkymät, jotka kutsuvat komponentteja

## App.vue

ns. root-komponentti, kutsuu headerin, router-view:n ja footerin.