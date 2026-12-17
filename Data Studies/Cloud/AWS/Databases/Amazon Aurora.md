---
created: 2026-12-17
modified: 2026-12-17
area: Cloud
tipo_nota: tecnica
status: semilla
nivel-comprension: duda
proxima-revision: 2026-12-25
tiempo-repaso: 10min
prioridad: alta
---

# Amazon Aurora

> [!abstract] Objetivo
> Entender **Amazon Aurora** (base de datos relacional propietaria de AWS **compatible con MySQL y PostgreSQL** con almacenamiento autoescalable) y diferenciarla de **Amazon RDS** estándar y **Amazon Redshift** (*Q36, Q54*).

---

## ⚙️ Características clave de Amazon Aurora

- Base de datos **relacional gestionada** creada por AWS para la nube, **100% compatible con MySQL y PostgreSQL** (no con SQL Server ni Oracle).
- **Rendimiento:** hasta **5x más rápida que MySQL** estándar y hasta **3x más rápida que PostgreSQL** estándar, a una fracción del coste de bases comerciales.
- **Almacenamiento autoescalable automáticamente:** crece de forma automática según demanda (desde 10 GB hasta **128 TB**) sin intervención manual.
- **Alta disponibilidad nativa:** guarda **6 copias de tus datos distribuidas en 3 Availability Zones** de forma automática y soporta hasta 15 réplicas de lectura de baja latencia.
- **Aurora Serverless:** escala automáticamente la capacidad de cómputo (sube, baja o pausa) según demanda impredecible o intermitente.

---

## ⚠️ No confundir: Aurora vs. RDS vs. Redshift vs. DynamoDB vs. Neptune

| Servicio | Tipo de Base de Datos | Motores / Modelo | Cuándo elegirlo en el examen |
| :--- | :--- | :--- | :--- |
| **Amazon Aurora** | **Relacional (OLTP)** cloud-native de AWS | Solo **MySQL** y **PostgreSQL** | *"MySQL/PostgreSQL-compatible relational database that scales capacity automatically"* *(Q36)*, máximo rendimiento y 6 copias en 3 AZs. |
| **[[Amazon RDS]]** | **Relacional (OLTP)** gestionada | MySQL, PostgreSQL, MariaDB, **Oracle, SQL Server**, Db2 | Cuando necesitas motores comerciales (**SQL Server / Oracle**) o una BD relacional gestionada estándar. |
| **[[Amazon Redshift]]** | **Data Warehouse (OLAP / Analítica)** | Columnar SQL (petabytes) | *"Data warehousing"*, BI, informes analíticos masivos *(Q54)*. |
| **[[Amazon DynamoDB]]** | **NoSQL** (Clave-valor / Documentos) | Serverless, latencia de milisegundos de un dígito | Apps web/móviles con escala masiva sin esquema fijo. |
| **Amazon Neptune** | **Grafos (Graph DB)** | Relaciones complejas (redes sociales, detección de fraude) | Datos altamente conectados (nodos y aristas). |

---

## 🎴 Flashcards

¿Qué motores relacionales son compatibles con Amazon Aurora?::Únicamente MySQL y PostgreSQL (no SQL Server ni Oracle). #aws #clf-c02 #card

¿Qué hace a Amazon Aurora destacar frente a Amazon RDS estándar?::Es hasta 5x más rápida que MySQL y 3x más rápida que PostgreSQL, autoescala almacenamiento automáticamente hasta 128 TB y replica 6 copias de los datos en 3 AZs. #aws #clf-c02 #card

¿Cuándo elegir Amazon Aurora vs. Amazon Redshift?::Aurora es para bases de datos relacionales transaccionales (OLTP, compatible con MySQL/PostgreSQL); Redshift es un Data Warehouse para consultas analíticas complejas a escala de petabytes (OLAP). #aws #clf-c02 #card

---

## 🧪 Autoevaluación rápida (Tipo examen)

1. **¿Qué servicio de AWS es una base de datos relacional compatible con MySQL que puede escalar capacidad automáticamente según demanda?**
   - A) Amazon RDS for SQL Server
   - B) Amazon Aurora
   - C) Amazon Neptune
   - D) Amazon RDS for PostgreSQL

> [!success]- Ver respuesta
> **B.** **Amazon Aurora** es compatible con MySQL/PostgreSQL y ofrece escalado automático de almacenamiento y capacidad (Aurora Serverless).

2. **¿Qué servicio está diseñado específicamente para Data Warehousing en la nube de AWS?**
   - A) Amazon RDS
   - B) Amazon Aurora
   - C) Amazon Redshift
   - D) Amazon EFS

> [!success]- Ver respuesta
> **C.** Data Warehouse = **Amazon Redshift**.

---

## 🔗 Conexiones
- [[Amazon RDS]]
- [[Amazon Redshift]]
- [[Amazon DynamoDB]]
- [[Cheatsheet y Hoja de Ruta CLF-C02]]
