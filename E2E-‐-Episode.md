Hier staat het originele script: http://localhost:9090/NpoPoms.TestScripts.E2E_original.Episode

### Foutomschrijving

Deze stappen falen:
- Aanmaken program 1 in backend
- Omwisselen afleveringen in backend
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

### Omwisselen afleveringen in backend

Na het uitvoeren van de PUT-call zijn de afleveringen nog steeds niet omgewisseld.

Ook in de GUI blijkt het niet mogelijk te zijn om de afleveringen om te wisselen:

[Omwisselen afleveringen in GUI](https://github.com/npo-poms/functional-tests/assets/30461412/cb212fab-e30b-4a63-883e-b32cdb844c0d)

Deze stappen zijn tijdelijk verwijderd:
- Switch episode 1 and 2 in backend
- Check episode 1 and 2 have switched places in backend
- Check episode 1 and 2 have switched places in gui

### Verwijderen afleveringen van seizoen in backend

Na het uitvoeren van de delete-call zijn de afleveringen (episodes) nog steeds niet verwijderd van het seizoen.
('Remove episodes from season in backend' is tijdelijk vervangen door 'Remove episodes from season in gui')

### Verwijderen afleveringen en seizoen in backend

Na het uitvoeren van de delete-call zijn de afleveringen en seizoen nog steeds niet verwijderd.
('Delete episodes and season in backend' is tijdelijk vervangen door 'Delete episodes and season in gui')
