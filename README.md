# LlanquihueTourApp

## 📌 Descripción
Este proyecto corresponde a la actividad de la **Semana 7 - Desarrollo Orientado a Objetos I**.  
El objetivo es aplicar **polimorfismo y colecciones genéricas** en una jerarquía de clases que representa los servicios turísticos de la agencia **Llanquihue Tour**.

Se implementa:
- Superclase `ServicioTuristico` con método polimórfico `mostrarInformacion()`.
- Subclases (`RutaGastronomica`, `PaseoLacustre`, `ExcursionCultural`) que sobrescriben el método.
- Colección polimórfica `List<ServicioTuristico>` con al menos 5 objetos.
- Recorrido de la colección usando polimorfismo.
- Organización en paquetes: `model`, `data`, `ui`.

---

## 📂 Estructura del proyecto

LlanquihueTourApp/
├── data/
│    └── GestorServicios.java
├── model/
│    ├── ExcursionCultural.java
│    ├── PaseoLacustre.java
│    ├── RutaGatronomica.java
│    └── ServicioTuristico.java
└── ui/
└── Main.java

## Ejemplo de salida por consola

=== Servicios Turísticos Llanquihue Tour ===
🍽 Ruta Gastronómica: Paladar del sur | Precio: $22320.0 | Especialidad: Pastel de Choclo
🚤 Paseo Lacustre: Viajando por Llanquihue | Precio: $50000.0 | Lago: Lago Llanquihue
🏛 Excursión Cultural: Los Mapuches y su origen | Precio: $24500.0 | Museo: museo
🍽 Ruta Gastronómica: Delicias de LLanquihue | Precio: $28340.0 | Especialidad: Cordero asado con navegado
🚤 Paseo Lacustre: Aventura en Jeep | Precio: $35000.0 | Lago: Lago Chile

--- Modificando un servicio ---
🍽 Ruta Gastronómica: Lo rico de los lagos | Precio: $23400.0 | Especialidad: Pastel de Choclo
