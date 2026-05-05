# HS Cáceres · Asistente de Recogida de Datos  
### Evaluación asistencial y económica del circuito de hidradenitis supurativa

![Estado](https://img.shields.io/badge/estado-piloto%20local-8CA888)
![Tecnología](https://img.shields.io/badge/tecnología-HTML%20%7C%20CSS%20%7C%20JavaScript-2C3E4A)
![Datos](https://img.shields.io/badge/datos-anonimizados-C07A64)
![Servidor](https://img.shields.io/badge/backend-no%20requerido-6B7280)

---

## 1. Qué es esta herramienta

**HS Cáceres · Asistente de Recogida de Datos** es una aplicación local diseñada para facilitar la extracción retrospectiva de datos clínico-asistenciales en pacientes con hidradenitis supurativa del Área de Salud de Cáceres.

Su objetivo es ayudar al equipo de Calidad Asistencial a recoger, de forma guiada y homogénea, la información necesaria para evaluar el impacto del rediseño del circuito asistencial de HS.

La herramienta está pensada para abrirse directamente en el navegador, sin instalación, sin servidor y sin envío de datos a ningún entorno externo.

---

## 2. Por qué se ha desarrollado

El proyecto de HS en Cáceres no ha consistido únicamente en abrir una consulta multidisciplinar. Ha sido un rediseño progresivo del circuito asistencial que ha incluido:

- criterios de derivación;
- mejora de la coordinación con Atención Primaria;
- canales de derivación desde Urgencias y Cirugía;
- consulta multidisciplinar Dermatología-Cirugía;
- incorporación de enfermería al circuito;
- ecografía clínica y prequirúrgica;
- quirófano específico para pacientes con HS;
- coordinación progresiva con Cirugía Plástica;
- mejora de la preparación inflamatoria y quirúrgica del paciente.

Por eso, la evaluación no puede limitarse a contar actividad. El objetivo es reconstruir la trayectoria del paciente antes y después de la entrada al circuito adecuado.

La pregunta de fondo es:

> ¿El nuevo circuito permite que el paciente llegue antes, llegue menos grave, consuma menos recursos ineficientes y se controle mejor?

---

## 3. Objetivos de la evaluación

La recogida de datos busca analizar tres dimensiones complementarias:

### 3.1 Impacto asistencial

Evaluar si el paciente:

- llega antes al diagnóstico dermatológico correcto;
- llega con menor carga previa de cirugía, urgencias o Atención Primaria;
- entra antes en el circuito adecuado;
- recibe un abordaje multidisciplinar más ordenado;
- alcanza antes el control clínico;
- mejora en calidad de vida cuando hay DLQI disponible.

### 3.2 Impacto organizativo

Valorar si el circuito:

- reduce el peregrinaje asistencial;
- mejora la coordinación entre Dermatología, Cirugía General, Cirugía Plástica, Enfermería y Calidad;
- cambia el patrón quirúrgico;
- reduce intervenciones fragmentadas o repetidas;
- mejora la planificación quirúrgica;
- reduce ingresos o duración de hospitalización.

### 3.3 Impacto económico

Traducir la mejora asistencial a consumo de recursos para poder estimar:

- coste previo al circuito adecuado;
- coste durante los primeros 12 meses tras la fecha índice;
- coste asociado a urgencias, hospitalización, cirugía, reintervención y visitas;
- coste hasta control clínico, cuando sea posible.

La monetización no pretende convertir el proyecto en un estudio económico perfecto, sino aportar una lectura comprensible para equipos directivos: eficiencia, capacidad, sostenibilidad y valor asistencial.

---

## 4. Qué NO es esta herramienta

Esta herramienta no es:

- una historia clínica;
- una base de datos oficial del hospital;
- una herramienta diagnóstica;
- una calculadora económica final;
- una auditoría individual de servicios;
- un estudio estadístico formal con potencia inferencial;
- un repositorio de datos identificativos.

Es una herramienta de apoyo para una **recogida retrospectiva exploratoria, estructurada y orientada a mejora continua**.

---

## 5. Principio de privacidad

La herramienta debe utilizarse únicamente con **códigos anonimizados**.

No deben introducirse:

- nombre y apellidos;
- CIP;
- número de historia clínica;
- DNI;
- fecha de nacimiento;
- información identificativa directa.

La correspondencia entre el código anonimizado y el paciente real debe quedar custodiada exclusivamente por el hospital o el equipo de Calidad Asistencial.

Aunque se trabaje con datos anonimizados, la herramienta se ha diseñado para uso local y sin backend para reducir cualquier riesgo innecesario.

---

## 6. Cómo funciona

La aplicación se abre como un archivo `.html` local en el navegador.

No requiere:

- instalación;
- permisos de sistemas;
- conexión a internet;
- servidor;
- base de datos externa;
- usuario o contraseña.

Los datos se guardan temporalmente en el navegador mediante `localStorage`.

Además, la herramienta permite:

- guardar pacientes;
- editar registros guardados;
- continuar una sesión en el mismo navegador;
- exportar un JSON de seguridad;
- importar un JSON anterior para continuar otro día;
- exportar CSVs separados para análisis posterior.

---

## 7. Flujo general de uso

1. Abrir el archivo HTML en el navegador.
2. Seleccionar la subcohorte del paciente.
3. Introducir un código anonimizado.
4. Registrar fechas clave.
5. Completar la situación clínica en fecha índice si consta.
6. Registrar consumo de recursos antes y después de la fecha índice.
7. Añadir intervenciones quirúrgicas e ingresos asociados.
8. Registrar tratamiento biológico y control clínico si consta.
9. Guardar el paciente.
10. Exportar CSVs y JSON de seguridad.

---

## 8. Subcohortes del análisis

El proyecto no se evalúa con una única comparación pre/post, porque el circuito ha cambiado en varias dimensiones. Por eso se utilizan cuatro subcohortes.

| Código | Subcohorte | Qué representa | Fecha índice |
|---|---|---|---|
| **A1** | Diagnóstico dermatológico pre-proyecto | Pacientes diagnosticados por Dermatología antes del proyecto, habitualmente tras recorrido previo por AP, Urgencias y/o Cirugía | Primer diagnóstico dermatológico correcto |
| **A2** | Diagnóstico dermatológico post-proyecto | Pacientes diagnosticados actualmente por Dermatología, telederma o circuito mejorado | Primer diagnóstico dermatológico correcto |
| **B1** | Multidisciplinar inicial | Primeros pacientes que entraron en la consulta multidisciplinar, generalmente con mayor carga previa | Primera entrada en consulta multidisciplinar |
| **B2** | Multidisciplinar actual | Pacientes actuales redirigidos de forma más precoz y ordenada al circuito multidisciplinar | Primera entrada en consulta multidisciplinar |

---

## 9. Concepto de fecha índice

La **fecha índice** es el punto de corte metodológico del análisis.

A partir de esa fecha se revisan los primeros 12 meses posteriores.

Según la subcohorte:

- En **A1/A2**, la fecha índice es el primer diagnóstico dermatológico correcto.
- En **B1/B2**, la fecha índice es la primera entrada en consulta multidisciplinar.

Esta distinción es clave para no mezclar fenómenos distintos:

- diagnóstico dermatológico precoz;
- maduración del circuito multidisciplinar quirúrgico.

---

## 10. Periodos de medición

La herramienta separa dos periodos.

### Periodo 1 · Antes de la fecha índice

Desde cualquier contacto sanitario relacionado con HS hasta la fecha índice.

Permite medir el peregrinaje previo:

- Atención Primaria;
- Urgencias;
- Cirugía;
- Dermatología;
- Enfermería/curas;
- hospitalizaciones;
- intervenciones previas.

### Periodo 2 · Primeros 12 meses tras la fecha índice

Desde la fecha índice hasta los 12 meses posteriores.

Permite medir el impacto del circuito adecuado:

- reducción de urgencias;
- reducción de actividad quirúrgica fragmentada;
- menor hospitalización;
- mejor control inflamatorio;
- inicio de biológico;
- control clínico;
- evolución de DLQI si consta.

---

## 11. Qué datos recoge la herramienta

### 11.1 Identificación metodológica

- código anonimizado;
- subcohorte;
- cohorte del proyecto;
- origen de derivación si se conoce;
- servicio que activa la multidisciplinar si aplica.

### 11.2 Fechas clave

- primer contacto sanitario relacionado con HS;
- diagnóstico dermatológico correcto;
- entrada en consulta multidisciplinar;
- fecha índice;
- seguimiento completo de 12 meses: sí/no.

### 11.3 Situación clínica en fecha índice

Solo si consta en historia:

- Hurley;
- IHS4;
- DLQI inicial.

### 11.4 Recursos no quirúrgicos

En periodo 1 y periodo 2:

- visitas Atención Primaria relacionadas con HS;
- visitas a Urgencias;
- visitas a Cirugía;
- visitas a Dermatología;
- visitas de Enfermería/curas;
- ciclos antibióticos en AP si están fácilmente disponibles.

### 11.5 Intervenciones quirúrgicas

Cada intervención se registra como evento dinámico:

- periodo;
- fecha;
- servicio que interviene;
- tipo de cirugía;
- reintervención: sí/no;
- localización o procedimiento si consta;
- ingreso asociado;
- días de ingreso;
- tipo de ingreso;
- servicio responsable del ingreso.

### 11.6 Ingresos no quirúrgicos

Solo si existen ingresos relacionados con HS no asociados directamente a una intervención.

### 11.7 Tratamiento y resultado

- biológico: sí/no;
- fármaco o marca;
- fecha de inicio;
- control clínico: sí/no;
- fecha de control;
- DLQI a 6-12 meses si consta.

---

## 12. Deep dive de Cirugía Plástica

La herramienta incluye un módulo específico para Cirugía Plástica.

No es una quinta cohorte general. Es un subanálisis quirúrgico.

Permite comparar:

- pacientes intervenidos por Cirugía Plástica antes del circuito;
- pacientes derivados a Cirugía Plástica desde la consulta multidisciplinar.

En este módulo se pueden registrar varias intervenciones por paciente.

Variables:

- fecha de inclusión en lista quirúrgica;
- fecha de intervención;
- días de espera;
- días de ingreso;
- tipo de ingreso;
- localización;
- procedimiento;
- recidiva;
- reintervención;
- observaciones.

Este subanálisis ayuda a valorar si el nuevo circuito mejora la selección y preparación del paciente que llega a Cirugía Plástica.

---

## 13. Qué datos debe aportar cada servicio

La extracción clínica completa la realizará el equipo de Calidad Asistencial.  
Los servicios clínicos solo deben ayudar a identificar pacientes adecuados para cada perfil.

### Dermatología

Mario Medina deberá identificar pacientes para:

- **A1:** 5-10 pacientes diagnosticados por Dermatología antes del proyecto.
- **A2:** 5-10 pacientes diagnosticados actualmente por Dermatología/telederma/circuito mejorado.

No se pide extracción completa de datos, solo identificación de pacientes/códigos para que Calidad Asistencial revise la historia.

### Consulta multidisciplinar Dermatología-Cirugía

Mario Medina y Ángela Aparicio deberán identificar pacientes para:

- **B1:** 5-10 primeros pacientes de la consulta multidisciplinar.
- **B2:** 5-10 pacientes actuales de la consulta multidisciplinar.
- pacientes derivados desde la multidisciplinar a Cirugía Plástica.

### Cirugía Plástica

Cirugía Plástica deberá identificar:

- 5-10 pacientes intervenidos por Cirugía Plástica por HS antes del circuito, idealmente previos a 2024.

Los pacientes post-circuito derivados a Plástica pueden identificarse desde la consulta multidisciplinar.

### Calidad Asistencial

Calidad Asistencial será responsable de:

- recibir los códigos/pacientes identificados;
- revisar la historia clínica;
- rellenar la herramienta;
- exportar los datos;
- custodiar cualquier correspondencia entre código anonimizado e identidad real.

### Administración / extracción hospitalaria

La actividad quirúrgica anual por servicio no se recoge en esta app.  
Debe extraerse por vía administrativa cuando sea posible:

- número de intervenciones HS por año;
- servicio responsable;
- procedimiento;
- localización;
- criterio o fuente de extracción.

---

## 14. Datos que no se recogen como variable estructurada

Algunos elementos forman parte del cambio estructural del circuito y no discriminan paciente a paciente.

No se recogen como variables individuales:

### Ecografía prequirúrgica

En el circuito actual forma parte del abordaje multidisciplinar. Antes no estaba incorporada de forma protocolizada.

### Enfriamiento inflamatorio / inducción prequirúrgica

Antes no existía como práctica estructurada. En el modelo post multidisciplinar forma parte de la preparación del paciente.

### Tipo exacto de abordaje quirúrgico

No suele estar registrado de forma homogénea y obligaría a interpretación retrospectiva subjetiva.

---

## 15. Reglas de cumplimentación

### 0

Usar `0` cuando se ha revisado la historia y no hubo eventos.

Ejemplo:

> Se revisan urgencias en periodo 1 y no hay visitas → registrar 0.

### No disponible

Usar `No disponible` cuando el dato no puede comprobarse o no está registrado.

Ejemplo:

> No se puede saber cuántos ciclos antibióticos recibió en AP → No disponible.

### No aplica

Usar `No aplica` cuando el campo no corresponde al tipo de paciente o subcohorte.

Ejemplo:

> Fecha de entrada en multidisciplinar en un paciente A1 que nunca entró en multidisciplinar → No aplica.

---

## 16. Exportaciones

La aplicación exporta varios archivos CSV:

- `Pacientes`
- `Intervenciones_Qx`
- `Ingresos_No_Qx`
- `Plastica_Casos`
- `Plastica_Intervenciones`

También exporta un archivo JSON completo de seguridad:

- permite guardar toda la sesión;
- permite continuar otro día;
- permite importar datos en otro navegador u ordenador.

---

## 17. Estructura técnica

La app está construida como archivo único:

```text
HS_Caceres_Asistente_Recogida_Datos_v2.html
```

Tecnologías:

```text
HTML5
CSS3
JavaScript Vanilla
localStorage
CSV export
JSON import/export
```

No utiliza:

```text
backend
Supabase
servidor externo
APIs
login
base de datos cloud
dependencias externas
```

---

## 18. Persistencia de datos

Los datos se guardan automáticamente en el navegador mediante `localStorage`.

Esto permite continuar si se cierra y se vuelve a abrir la app en el mismo navegador.

Recomendación:

> Al terminar cada sesión de trabajo, descargar siempre el JSON de seguridad.

Esto evita pérdidas si se borra la caché del navegador o se cambia de ordenador.

---

## 19. Limitaciones

Esta herramienta está pensada para una evaluación exploratoria y de puesta en valor interna.

Limitaciones esperables:

- tamaño muestral pequeño;
- selección intencional de pacientes;
- datos retrospectivos incompletos;
- heterogeneidad en la calidad del registro clínico;
- falta de IHS4 en registros antiguos;
- posible ausencia de DLQI en algunos pacientes;
- variabilidad en cómo se documentan cirugías, recidivas o ingresos.

Por tanto, los resultados deben interpretarse como:

> indicadores de tendencia y magnitud del impacto asistencial, no como prueba estadística robusta.

---

## 20. Valor esperado del análisis

Si los datos acompañan, este análisis permitirá demostrar que el proyecto ha contribuido a:

- identificar antes a los pacientes con HS;
- redirigir antes al especialista adecuado;
- reducir peregrinaje entre AP, Urgencias y Cirugía;
- mejorar el manejo multidisciplinar;
- cambiar el patrón quirúrgico;
- reducir ingresos o días de hospitalización;
- disminuir reintervenciones;
- controlar antes la enfermedad;
- poner en valor económico la mejora asistencial.

El mensaje final no es solo:

> “se hacen menos cosas”.

El mensaje relevante es:

> “se hacen mejor, antes, con más coordinación y con mayor valor para el paciente y para el sistema”.

---

## 21. Recomendación de uso piloto

Antes de hacer la extracción completa, se recomienda probar la herramienta con:

- 2 pacientes A1;
- 2 pacientes A2;
- 2 pacientes B1;
- 2 pacientes B2;
- 1-2 casos de Cirugía Plástica.

Con esta prueba se podrá comprobar:

- si los campos son recuperables;
- cuánto tiempo requiere cada historia;
- qué datos faltan habitualmente;
- qué dudas aparecen;
- si hay que simplificar algún bloque.

---

## 22. Frase guía del proyecto

> No buscamos una revisión perfecta de toda la historia clínica.  
> Buscamos capturar los eventos asistenciales clave que permitan objetivar cómo ha cambiado el circuito de HS: diagnóstico, recursos, cirugía, ingresos, control clínico y valor económico.

---

## 23. Estado actual

Versión actual:

```text
v2 · App local autoexplicativa
```

Estado:

```text
Lista para prueba piloto con equipo de Calidad Asistencial.
```

---

## 24. Autoría y contexto

Herramienta desarrollada como material de apoyo dentro del proyecto de mejora asistencial del circuito de hidradenitis supurativa en el Hospital Universitario de Cáceres.

Uso previsto:

- recogida retrospectiva anonimizada;
- análisis interno de impacto;
- soporte para discusión con equipo clínico, Calidad Asistencial y perfiles directivos;
- potencial reutilización metodológica en otros proyectos de HS.

