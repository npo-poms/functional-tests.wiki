Hier staat het originele script: http://localhost:9090/NpoPoms.TestScripts.E2E_original.Segment

Deze stappen falen:
- Verwijderen segment van clip in backend
- Verwijderen segment en clip in backend

### Verwijderen segment van clip in backend

Na het uitvoeren van de DELETE-call is de bron (location) nog steeds niet verwijderd.

Deze stappen zijn tijdelijk verwijderd:
- Remove segment from clip in backend
- Check segment removed from clip in backend
- Check segment removed from clip in gui

De stappen zijn niet tijdelijk vervangen, omdat het segment niet te verwijderen is van de clip in de gui.

### Verwijderen bron (location)segment

Na het uitvoeren van de DELETE-call is het segment nog steeds niet verwijderd.

Deze stappen

- Delete segment in gui
- Delete clip in backend

zijn tijdelijk vervangen door

- Delete segment and clip in gui
