CI CD

# Aanpak Deel 1
**1. Eerst heb ik een nieuwe repo gemaakt op Github en daarna heb ik die lokaal gecloned.**
<img width="936" height="294" alt="Schermafbeelding 2026-05-19 142311" src="https://github.com/user-attachments/assets/e874d38b-c837-4c18-bdfe-f60568aa9211" />

De repo was met hoofdletters maar toen merkte ik problemen dus heb ik alles naar kleine letters omgezet.

**2. Daarna heb ik een app.js en een package.json aangemaakt met volgende inhoud:**
<img width="767" height="486" alt="image" src="https://github.com/user-attachments/assets/78530941-dc26-4cb3-81f8-ad5caceb8554" />
<img width="551" height="318" alt="image" src="https://github.com/user-attachments/assets/dbc42731-51ed-4d99-bac0-adbe3a4e1108" />

**3. Vervolgens heb ik een dockerfile gemaakt met volgende inhoud:**

<img width="296" height="287" alt="image" src="https://github.com/user-attachments/assets/d87b1d46-1d11-4995-bda7-7a9babee7004" />

**4. Ik heb de image gebuild en de container gerunt.**
<img width="1545" height="808" alt="Schermafbeelding 2026-05-19 143858" src="https://github.com/user-attachments/assets/5cf8740b-5a6f-46af-a61b-2e545efec924" />
<img width="873" height="204" alt="Schermafbeelding 2026-05-19 144112" src="https://github.com/user-attachments/assets/38ac359e-e144-4da2-8f0e-039e732e7599" />
<img width="1573" height="534" alt="Schermafbeelding 2026-05-19 144138" src="https://github.com/user-attachments/assets/3e515875-0221-4470-b941-f988b0b6959d" />

Dit was het resultaat: 
<img width="1919" height="951" alt="Schermafbeelding 2026-05-19 144431" src="https://github.com/user-attachments/assets/429558d3-e091-48cd-9b03-001a21c53ede" />

**5. Dan heb ik deze bestanden gepusht naar github:**

<img width="807" height="207" alt="Schermafbeelding 2026-05-19 150432" src="https://github.com/user-attachments/assets/68f7fb08-35bc-44f0-89dd-fe46d003649d" />

<img width="777" height="275" alt="Schermafbeelding 2026-05-19 150441" src="https://github.com/user-attachments/assets/9e701aa4-e76c-4bb4-ae16-9e9a18ea4561" />

En was het ook effectief op github: 
<img width="1919" height="906" alt="Schermafbeelding 2026-05-19 150509" src="https://github.com/user-attachments/assets/278a52d0-6c7b-49c2-ba50-d5a8f58cc895" />

**6. Hierna heb ik een .yml file gemaakt in de folder .github/workflows. De Github Actions start enkel als de .yml in deze folder staat.**
<img width="867" height="813" alt="image" src="https://github.com/user-attachments/assets/6d3a24b2-8ab7-4b0d-8b7b-a0397f1efa68" />

Op lijn 29 en 33 zie je dat ik de repository naam gehardcoded heb. Dit komt omdat hij telkens een error gaf bij het feit dat mijn username met een hoofdletter begint: Kzxrti. 
<img width="1142" height="170" alt="image" src="https://github.com/user-attachments/assets/745abf9a-2ec5-41a5-abca-b942daf69737" />