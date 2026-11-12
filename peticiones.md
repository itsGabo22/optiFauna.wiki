



## 11. Demo en vivo: guion con JSON listos para copiar

En Swagger, para cada endpoint: **"Try it out" → pegar el cuerpo → "Execute"**. Ve copiando
los `id` que devuelve cada paso.

**1) Crear finca — `POST /farms`** (copiar el `id` → será `FARM_ID`)
```json
{ "name": "Finca La Esperanza", "location": "Pasto, Nariño", "sizeHectares": 12 }
```

**2) Crear animal — `POST /animals`** (usar `FARM_ID`; copiar el `id` → `ANIMAL_ID`)
```json
{ "tagId": "BOV-2026-001", "species": "Bovino", "breed": "Holstein", "birthDate": "2022-05-15", "farmId": "FARM_ID" }
```

**3) Buscar por chapeta — `GET /animals/BOV-2026-001`** (muestra la trazabilidad por `tagId`)

**4) Registrar vacuna — `POST /health/vaccines`**
```json
{ "vaccineName": "Aftosa", "date": "2026-11-01", "animalId": "ANIMAL_ID", "farmId": "FARM_ID" }
```

**5) Reporte ICA — `GET /health/reports/ica?farmId=FARM_ID`** (muestra `coveragePercentage`)

**6) Inseminación — `POST /reproduction/insemination`** (muestra `estimatedDueDate` = +283 días)
```json
{ "animalId": "ANIMAL_ID", "date": "2026-11-05", "bullIdOrSemen": "HOL-7781", "inseminationType": "ARTIFICIAL" }
```

**7) Confirmar preñez — `POST /reproduction/pregnancy-check`**
```json
{ "animalId": "ANIMAL_ID", "date": "2026-11-20", "isPregnant": true }
```

**8) Estado reproductivo — `GET /reproduction/status/ANIMAL_ID`** (muestra `PREGNANT`)

**9) Asignar dieta — `POST /nutrition/diets`**
```json
{ "animalId": "ANIMAL_ID", "farmId": "FARM_ID", "dietName": "Concentrado 16%", "dailyAmountKg": 4, "costPerKg": 2100, "startDate": "2026-11-01" }
```

**10) Costo de alimentación — `GET /nutrition/cost/ANIMAL_ID`** (muestra `dailyFeedCost` y `periodFeedCost`)

**11) Registrar leche — `POST /finance/milk`**
```json
{ "animalId": "ANIMAL_ID", "date": "2026-11-10", "liters": 18, "pricePerLiter": 1800, "farmId": "FARM_ID" }
```

**12) Costo por litro — `GET /finance/cost-per-liter/ANIMAL_ID`** (muestra `costPerLiter` y
`marginPerLiter`: el cierre de la historia).

> Este flujo recorre los 6 módulos y termina en el indicador económico. Si el margen sale
> negativo, explica: el costo real (gastos + alimentación) supera el precio de venta, así que
> esa vaca está dando pérdidas.

---

