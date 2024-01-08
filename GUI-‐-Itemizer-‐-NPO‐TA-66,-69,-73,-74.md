### Error-omschrijving

Knop `segment toevoegen met speler` wordt niet meer getoond in beide omgevingen

### Stappen

- Open https://poms-acc.omroep.nl/#/edit/WO_VPRO_043878 (acceptatie-omgeving) of [https://poms-test.omroep.nl/#/edit/WO_VPRO_043878](https://poms-acc.omroep.nl/#/edit/WO_VPRO_043878) (testomgeving)

- Foutmelding verschijnt

![GUI_Itemizer_Foutmelding](https://github.com/npo-poms/functional-tests/assets/30461412/458afb17-1f78-417b-a768-c0d4436a63fb)

- In sectie ‘Segmenten’ staat nu de link 'Segmenten toevoegen zonder speler’ waar voorheen de link ‘Segment toevoegen met speler' stond.

![GUI_Itemizer_SegmentenToevoegenZonderSpeler](https://github.com/npo-poms/functional-tests/assets/30461412/1ea711eb-a3b8-4861-bc4c-2401b1e68c25)

- Itemizer scripts NPO-TA 66+69+73+74 maken gebruik van de link ‘Segment toevoegen met speler', maar falen nu omdat deze link ontbreekt.



