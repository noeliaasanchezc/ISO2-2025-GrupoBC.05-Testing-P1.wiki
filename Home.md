# **Bienvenidos a la wiki de ISO25-ISO2-BC5-Testing-P1!**
   <img width="708" height="152" alt="image" src="https://github.com/user-attachments/assets/fd813529-b066-49db-8b4e-89f41cd87e25" />

## 📖Historia
2025/26
Ingeniería del Software II
UCLM – Escuela Superior de Informática - Grupo BC5

## Enlaces a Documentos (rama develop)
A continuación se incluyen los enlaces directos a los elementos más relevantes del proceso de testing.  
Todos los documentos y resultados se encuentran en la **rama `develop`** del repositorio.
### 📊 Informe de Cobertura (JaCoCo)

- 📁 **[Informe HTML de cobertura (pricipal)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/target/site/jacoco/index.html)**     
  Informe visual generado por JaCoCo donde se puede comprobar la cobertura de líneas, métodos y ramas del código.
<img width="1291" height="152" alt="image" src="https://github.com/user-attachments/assets/c895a853-f6f6-4f5f-b400-420924602e98" />

- 📄 **[Informe XML de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/target/site/jacoco/jacoco.xml)**    
  Archivo utilizado para análisis automático de la cobertura.

- 📄 **[Informe CSV de JaCoCo](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/target/site/jacoco/jacoco.csv)**    
  Resumen numérico de los resultados de cobertura obtenidos.

### 🧪 Resultados de las Pruebas Unitarias

- 📁 **[Informes de ejecución (Maven Surefire)]( https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/tree/hotfix/target/surefire-reports)**     
  Contiene los informes generados tras la ejecución de las pruebas unitarias, mostrando los tests ejecutados y su resultado.

<img width="1178" height="116" alt="image" src="https://github.com/user-attachments/assets/41c24696-0797-4b9b-9478-eb62222bccdb" />

<img width="1896" height="859" alt="image" src="https://github.com/user-attachments/assets/2c318ffc-5848-465b-9196-9c4475faf505" />

<img width="1681" height="454" alt="image" src="https://github.com/user-attachments/assets/f114b5f0-faca-4f14-895e-ec3b169d83b9" />


### 📂 Código Analizado y Probado

- 📄 **[Clase principal del sistema](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/src/main/java/MetodoFechas.java)**  
  Clase principal sobre la que se han diseñado y aplicado las pruebas unitarias.

- 📄 **[Clase de pruebas unitarias (JUnit)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/src/test/java/com/grupoBC05/testing/MetodoFechasTest.java)**     
  Implementación de las pruebas unitarias que validan el comportamiento de la clase principal.

- 📁 **[Directorio completo de tests](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/tree/hotfix/src/test/java/com/grupoBC05/testing)**  
Contiene todas las pruebas unitarias desarrolladas para el proyecto.

### ⚙️ Configuración del Testing

- 📄 **[Archivo de configuración Maven (pom.xml)](https://github.com/noeliaasanchezc/ISO2-2025-GrupoBC.05-Testing-P1/blob/hotfix/pom.xml)**     
  Incluye la configuración de las herramientas de testing utilizadas:
  - Maven Surefire Plugin
  - JaCoCo Maven Plugin
                                 |
## 📈 Analisis de resultados
El análisis que ha proporcionado JaCoCo da un nivel de cobertura muy adecuado sobre la clase principal verficando que los métodos más relevantes han sido correctamente probados.  

En las pruebas unitarias no ha habido ningún error, dando a entender un comportamiento correcto del sistema según los casos de prueba definidos.  

## 🧪 Parte Testing
En esta sección se recoge todo el trabajo relacionado con la verificación y validación del software desarrollado en la Práctica 3 de Ingeniería del Software II.

Se han aplicado pruebas unitarias automáticas utilizando JUnit 5, junto con herramientas de análisis de cobertura (**JaCoCo**) y ejecución de pruebas (**Maven Surefire**), con el objetivo de garantizar la corrección del código y medir el grado de cobertura alcanzado.
La planificación de tareas será:  

| 📌 Problema | 👥 Pareja 1: Lucia y Carlos            | 👥 Pareja 2: Mariam y Manuel            | 👥 Pareja 3: Noelia y Roberto            |
|-------------|------------------------|------------------------|------------------------|
| **Problema 1** | Implementar programa   | Ejercicio teórico      | Prácticas de laboratorio |
| **Problema 2** | Prácticas de laboratorio | Implementar programa   | Ejercicio teórico      |
| **Problema 3** | Ejercicio teórico      | Prácticas de laboratorio | Implementar programa   |
