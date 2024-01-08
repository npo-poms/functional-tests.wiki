Hier staat het originele script: http://localhost:9090/NpoPoms.TestScripts.E2E_original.Episode

### Foutomschrijving

Deze stappen falen:
- Aanmaken program 1 in backend
- Omwisselen afleveringen
- Verwijderen afleveringen van seizoen in backend
- Verwijderen afleveringen en seizoen in backend

### Aanmaken program 1 in backend

Oorspronkelijke stappen:
- Update program 1 in backend: Change media type to 'broadcast'
- Set program 1 as episode of season in backend

Laatste stap faalt, omdat program 1 geen aflevering (episode) is, maar een onderdeel.

![Program 1 is onderdeel ipv aflevering](https://github.com/npo-poms/functional-tests/assets/30461412/1b10a2ce-1853-4b0c-bf37-aa0d925566eb)

Stappen tijdelijk vervangen door deze stap (zoals program 2):
- Update program 1 in backend: Change media type to 'broadcast' and set program as episode of season

### Verwijderen afleveringen van seizoen in backend

Na het uitvoeren van de delete-call zijn de afleveringen (episodes) nog steeds niet verwijderd van het seizoen.
('Remove episodes from season in backend' is tijdelijk vervangen door 'Remove episodes from season in gui')

### Verwijderen afleveringen en seizoen in backend

Na het uitvoeren van de delete-call zijn de afleveringen en seizoen nog steeds niet verwijderd.
('Delete episodes and season in backend' is tijdelijk vervangen door 'Delete episodes and season in gui')
