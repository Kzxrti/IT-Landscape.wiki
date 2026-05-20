# Inleiding CI/CD
***

### Wat betekent CI/CD?
**CI = Continuous Integration**

Bij Continuous Integration voegen ontwikkelaars hun code regelmatig samen in een gedeelde codebase. Elke wijziging wordt automatisch getest en gecontroleerd.

Typische stappen:

1. Ontwikkelaar schrijft code
1. Code wordt naar een repository gestuurd (bijv. Github)
1. Automatische build start
1. Tests draaien automatisch
1. Problemen worden direct gemeld

Doel:
* fouten vroeg ontdekken
* conflicten tussen codewijzigingen verminderen
* stabiele software behouden

**CD = Continuous Delivery of Continuous Deployment**

`Continuous Delivery`

De software wordt automatisch voorbereid voor release, maar een mens beslist nog wanneer de productie-release gebeurt.

`Continuous Deployment`

Elke succesvolle wijziging wordt automatisch live gezet zonder handmatige tussenkomst.

Hier het verschil tussen Delivery en Deployment:

<img width="870" height="457" alt="Schermafbeelding 2026-05-20 112923" src="https://github.com/user-attachments/assets/954a248e-f46a-41d1-b9b5-ae463aa695e7" />

In de **bovenste pipeline** zie je bij Deploy to Production een groen label “Manual”.

Dat betekent:

* alles tot aan productie gebeurt automatisch;
* maar een mens moet nog goedkeuring geven voordat de software live gaat.

Waarom kiezen bedrijven hiervoor?
* meer controle over releases
* handig in banken, overheid, zorg
* extra veiligheidscontrole mogelijk

In de **onderste pipeline** staat overal “Auto”.

Dat betekent:

* zodra alle tests slagen,
* wordt de software automatisch live gezet.

Er is dus géén handmatige goedkeuring meer.

# Aanpak Deel 1
***

**1. Eerst heb ik een nieuwe repo gemaakt op Github en daarna heb ik die lokaal gecloned.**
<img width="936" height="294" alt="Schermafbeelding 2026-05-19 142311" src="https://github.com/user-attachments/assets/e874d38b-c837-4c18-bdfe-f60568aa9211" />

De repo was met hoofdletters maar toen merkte ik problemen dus heb ik alles naar kleine letters omgezet.

**2. Daarna heb ik een app.js en een package.json aangemaakt met volgende inhoud:**
<img width="742" height="522" alt="image" src="https://github.com/user-attachments/assets/793e8636-f3dd-47d3-a3fa-456784f392bc" />
<img width="551" height="318" alt="image" src="https://github.com/user-attachments/assets/dbc42731-51ed-4d99-bac0-adbe3a4e1108" />

**3. Vervolgens heb ik een dockerfile gemaakt met volgende inhoud:**

<img width="296" height="287" alt="image" src="https://github.com/user-attachments/assets/d87b1d46-1d11-4995-bda7-7a9babee7004" />

**4. Ik heb de image gebuild en de container gerunt.**
<img width="1545" height="808" alt="Schermafbeelding 2026-05-19 143858" src="https://github.com/user-attachments/assets/5cf8740b-5a6f-46af-a61b-2e545efec924" />
<img width="873" height="204" alt="Schermafbeelding 2026-05-19 144112" src="https://github.com/user-attachments/assets/38ac359e-e144-4da2-8f0e-039e732e7599" />
<img width="1573" height="534" alt="Schermafbeelding 2026-05-19 144138" src="https://github.com/user-attachments/assets/3e515875-0221-4470-b941-f988b0b6959d" />

Dit was het resultaat: 
<img width="1919" height="369" alt="image" src="https://github.com/user-attachments/assets/0dd46636-bf21-41bf-a9b9-3a7027944442" />

**5. Dan heb ik deze bestanden gepusht naar github:**

<img width="807" height="207" alt="Schermafbeelding 2026-05-19 150432" src="https://github.com/user-attachments/assets/68f7fb08-35bc-44f0-89dd-fe46d003649d" />

<img width="777" height="275" alt="Schermafbeelding 2026-05-19 150441" src="https://github.com/user-attachments/assets/9e701aa4-e76c-4bb4-ae16-9e9a18ea4561" />

En was het ook effectief op github: 
<img width="1919" height="906" alt="Schermafbeelding 2026-05-19 150509" src="https://github.com/user-attachments/assets/278a52d0-6c7b-49c2-ba50-d5a8f58cc895" />

**6. Hierna heb ik een .yml file gemaakt in de folder .github/workflows. De Github Actions start enkel als de .yml in deze folder staat.**
<img width="867" height="813" alt="image" src="https://github.com/user-attachments/assets/6d3a24b2-8ab7-4b0d-8b7b-a0397f1efa68" />

Op lijn 29 en 33 zie je dat ik kzxrti heb geschreven. Dit komt omdat hij telkens een error gaf bij het feit dat mijn username met een hoofdletter K begint: Kzxrti. 
<img width="1142" height="170" alt="image" src="https://github.com/user-attachments/assets/745abf9a-2ec5-41a5-abca-b942daf69737" />

**7. Volgende commandos zijn uitgevoerd geweest:**
<img width="924" height="495" alt="Schermafbeelding 2026-05-19 161148" src="https://github.com/user-attachments/assets/4334fbcd-7265-4054-b404-9978b7fbc2b2" />

En stond het weer op github:
<img width="1916" height="915" alt="image" src="https://github.com/user-attachments/assets/34f87291-e66d-43a9-8550-c05faefdf8e7" />

Je ziet bij de repository/actions dat het succesvol gebeurt is:
<img width="1604" height="546" alt="image" src="https://github.com/user-attachments/assets/55b0f92a-0517-46c6-9778-da8c9154bff8" />

Bij de packages zie je de image die ik had aangemaakt: 

<img width="397" height="567" alt="image" src="https://github.com/user-attachments/assets/e86c7b7d-7dbf-4758-b71a-fc69da4246a6" />
<img width="1338" height="635" alt="Schermafbeelding 2026-05-19 170050" src="https://github.com/user-attachments/assets/d3bae230-c7a2-45e7-b315-c7b1eb8a6b7e" />

Ik had nu iets aangepast in de app.js en zie je dat hij een nieuwe image had aangemaakt:
<img width="1499" height="696" alt="Schermafbeelding 2026-05-19 170434" src="https://github.com/user-attachments/assets/4134849b-ba5a-46cf-9def-fee32e15f2c3" />

<img width="1814" height="554" alt="image" src="https://github.com/user-attachments/assets/45513ba1-8414-4bc5-a6f9-cb170498e60c" />


Bij de actions staat hij tevens genoteerd: 

<img width="854" height="481" alt="image" src="https://github.com/user-attachments/assets/6e4236ff-9d05-432c-b9ff-aaf3f75810ea" />

<img width="1050" height="462" alt="image" src="https://github.com/user-attachments/assets/43ba9059-56fa-4230-a1d6-cac17a456b07" />

