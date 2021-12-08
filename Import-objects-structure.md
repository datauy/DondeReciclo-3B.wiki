# Estructura de Objetos para importación
Todas las estructuras geográficas serán bajo la especificación [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946)]
## Rutas
### Ejemplo
`{  
  "type": "Feature",  
  "properties":
    { 
      "Telefono": string,
      "Ciudad": string,
      "Hora_inici": "8:12 a.m",
      "Hora_fin": "8:14: a.m",
      "label": "Ruta 4 APV",
      "Dirección": string,
      "Correo": string,
      "Materiales": string(materiales o residuos separados por comas),
      "Frecuencia": "Lunes, Martes, Miércoles, Jueves, Viernes, Sábad",
      "Cobertura": "Centro",
      "Reciclador": 1,
      "Organizaci": "Asociación de Recuperadores PUNTO VERDE",
      "InPoly_FID": 8,
      "SimPgnFlag": 0,
      "MaxSimpTol": 0.000027,
      "MinSimpTol": 0.000027
  },
  "geometry": Geometry Object (Moltipolygon)
}`