Mi aplicación ya consulta PubMed, openFDA, ClinicalTrials.gov y RxNorm (api/app/fuentes.py).

Quiero añadir una fuente pública más, siguiendo el ciclo de AGENTS.md: [ELIJA UNA DE LA LISTA].

Fuentes gratuitas y sin clave, comprobadas por los docentes (diciembre de 2026):
- Europe PMC (artículos con texto completo abierto): www.ebi.ac.uk/europepmc/webservices/rest/search
- DailyMed (fichas técnicas de EE. UU., NLM): dailymed.nlm.nih.gov/dailymed/services/v2/spls.json
- MedlinePlus Connect (información para pacientes EN ESPAÑOL): connect.medlineplus.gov/service
- openFDA retiradas del mercado: api.fda.gov/drug/enforcement.json
- openFDA desabastecimientos: api.fda.gov/drug/shortages.json
- RxClass (clase ATC de un fármaco): rxnav.nlm.nih.gov/REST/rxclass/class/byDrugName.json
- PubChem (propiedades de la molécula): pubchem.ncbi.nlm.nih.gov/rest/pug
- CIMA de la AEMPS (medicamentos autorizados en España): cima.aemps.es/cima/rest/medicamentos
- Clinical Tables NLM (CIE-10-CM y LOINC): clinicaltables.nlm.nih.gov/api
- PERÚ (comprobar primero que responde): Plataforma Nacional de Datos Abiertos (datosabiertos.gob.pe, API CKAN: /api/3/action/package_search?q=...) para catálogos del MINSA, DIGEMID, SISMED, PNUME y RENIPRESS. Si sólo hay CSV, cárgalo en una tabla de referencia (por ejemplo medicamento_peru) que el MCP pueda consultar.

Reglas:
- Lee la documentación oficial de la fuente antes de programar y dime qué límites de uso tiene.
- Añádela en api/app/fuentes.py, como herramienta en api/app/herramientas.py (así la usan el MCP y el asistente) y con una prueba.
- A estas fuentes sólo se les envían nombres de fármacos o enfermedades, NUNCA datos de un paciente.
- Al final, pregunta al asistente de la pantalla algo que use la fuente nueva y enséñame la respuesta.
