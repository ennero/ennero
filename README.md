<a href="https://ennero.dev"><img src="assets/cover.svg" width="100%" alt="Enner Mendizabal · Desarrollador full stack en Guatemala" /></a>

<div align="center">

**Español** · [English](https://github.com/ennero/ennero/blob/main/README.en.md) · [Português](https://github.com/ennero/ennero/blob/main/README.pt.md)

</div>

<div align="center">

[![Portafolio](https://img.shields.io/badge/ennero.dev-17324D?style=for-the-badge&logo=astro&logoColor=white)](https://ennero.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ennero/)
[![Correo](https://img.shields.io/badge/Correo-964128?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@ennero.dev)

</div>

Estudio **Ingeniería en Ciencias y Sistemas en la Universidad de San Carlos de Guatemala**. Desarrollo aplicaciones web y herramientas para estudiantes y docentes. Me gusta trabajar en problemas que empiezan con una pregunta concreta, como encontrar un artículo en un documento escaneado o entender dónde falló una expresión lógica.

En el Departamento de Matemática de la USAC combino dos trabajos. Soy auxiliar de cátedra y participo en la renovación del portal con **Next.js, React y TypeScript**. Allí integré una [calculadora de tablas de verdad](https://mate.ingenieria.usac.edu.gt/herramientas/tabla-verdad) que muestra los resultados intermedios de cada expresión.

<div align="center">

**[Proyectos](#proyectos) · [Inteligencia artificial](#inteligencia-artificial-en-equipo) · [Sistemas](#sistemas-y-compiladores) · [Tecnologías](#tecnologías) · [Actividad](#actividad-en-github)**

</div>

<h2 align="center">LeyesGuatemala · Código abierto</h2>

<div align="center">

[**Consultar la biblioteca ↗**](https://leyesguatemala.com/) &nbsp; · &nbsp; [Código fuente](https://github.com/ennero/leyesguatemala-open) &nbsp; · &nbsp; [Cómo contribuir](https://github.com/ennero/leyesguatemala-open/blob/main/CONTRIBUTING.md)

</div>

Creé esta biblioteca gratuita para consultar leyes de Guatemala. Uno de los retos fue enlazar artículos dentro de documentos escaneados. Cuando cambia la edición, la misma página puede contener otro artículo.

- **Búsqueda.** El catálogo en PostgreSQL permite localizar normas por título, decreto o artículo.
- **Lectura.** Cada página verificada queda asociada a la huella del PDF. Si falta verificarla, el lector avisa.
- **Actualización.** Una herramienta en Rust detecta cambios en las fuentes para su revisión.

<div align="center">

`Next.js` · `TypeScript` · `PostgreSQL` · `Rust` · `Cloudflare` · [Apache 2.0](https://github.com/ennero/leyesguatemala-open/blob/main/LICENSE)

</div>

<h2 align="center">Proyectos</h2>

| Proyecto | Qué desarrollé | Tecnologías |
| --- | --- | --- |
| [Métricas de Moodle](https://github.com/ennero/moodle-local_metrics) | Adapté un plugin para exponer 38 métricas académicas sin modificar el núcleo de Moodle. | PHP, Prometheus |
| [Control Académico](https://ennero.dev/#project-control-academico) | Durante mis prácticas desarrollé el tema y un buscador que reconoce sinónimos y variantes de acentuación. | WordPress, PHP, JavaScript |
| [Simulador de API REST](https://github.com/ennero/challengestart_EnnerMendizabal) | Creé una herramienta para probar clientes HTTP con respuestas configurables. | Go, Vue |
| [Datos de mundiales](https://github.com/ennero/bases2_proyecto1) | Automaticé la extracción y normalización de resultados para generar reportes. | Python, SQL Server, Docker |
| [LogiTrans](https://github.com/ennero/AYD2_B_1S2026_PROYECTO_G2) | Colaboré en una plataforma para gestionar fletes, despachos y facturación electrónica. | Next.js, NestJS, PostgreSQL, RabbitMQ |

<div align="center">

![1 XOR 1 = ?](assets/xor.svg)

</div>

<details>
<summary><b>¿Qué devuelve XOR si ambas entradas valen 1? Abrí para comprobarlo.</b></summary>

**0.** XOR solo se enciende cuando las entradas son diferentes. Probá cambiar B a 0 y luego cambiá el operador a AND.

</details>

<div align="center">

[Probar el circuito ↗](https://ennero.dev/#logic-demo)

</div>

<h2 align="center">Inteligencia artificial en equipo</h2>

Estos proyectos universitarios me permitieron trabajar con distintos enfoques de IA, desde las reglas explícitas de Prolog hasta agentes que ejecutan acciones mediante herramientas.

| Proyecto | Mi aporte | Código |
| --- | --- | --- |
| [Robotín](https://github.com/DavidBarrios45/IA1-Proyecto2_GRUPO7_VACDIC2026) · Python y MCP | Ajusté la lógica del agente y añadí pruebas para detectar confirmaciones falsas y evitar que se cancelara una cita distinta de la solicitada. | [Cambios y pruebas](https://github.com/DavidBarrios45/IA1-Proyecto2_GRUPO7_VACDIC2026/commit/e1eae0eca1c99f28cbf3efcb1c525774bc44dfa321567f0e6cdd12dbc6dfd6c6) |
| [Logic Detective](https://github.com/ennero/IA1-Proyecto1_GRUPO7_VACDIC2026) · SWI-Prolog y Python | Trabajé en la exportación de expedientes y en las reglas que exigen evidencia suficiente antes de cerrar un caso simulado. | [Cambios en el proyecto](https://github.com/ennero/IA1-Proyecto1_GRUPO7_VACDIC2026/commit/84cc604665f7079e7d37c75375c54d5f6dd7d3af) |
| [Agente de ventas](https://github.com/DavidVelasquez77/AgentePractica1_G1) · Python y Google ADK | Trabajé en la extracción y transformación de datos, las herramientas de análisis mediante MCP y el chat web. | [Mis contribuciones](https://github.com/DavidVelasquez77/AgentePractica1_G1/commits?author=ennero) |

<h2 align="center">Sistemas y compiladores</h2>

**[JavaLang · De Java a ARM64](https://github.com/ennero/OLC2_Proyecto2_202302220)**

Implementé en C un compilador para un subconjunto de Java. Permite inspeccionar el árbol de sintaxis con Graphviz y ejecutar funciones recursivas en ARM64 con QEMU.

**[Monitor de Linux](https://github.com/ennero/SO2_202302220)**

Un módulo del kernel registra actividad de procesos y archivos. Un servicio en C lleva los eventos a un panel en Preact para consultar alertas en tiempo real.

**[Simulador de sistemas de archivos](https://github.com/ennero/MIA_1S2025_P1_202302220)**

Construí discos virtuales en Go y una consola en Vue para crear particiones. Los diagramas permiten seguir el recorrido desde un directorio hasta los bloques que guardan sus datos.

<h2 align="center">Tecnologías</h2>

<div align="center">

### Desarrollo web

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vue,nodejs,nestjs,php,wordpress&perline=9" alt="TypeScript, JavaScript, React, Next.js, Vue, Node.js, NestJS, PHP y WordPress" />

### Sistemas y datos

<img src="https://skillicons.dev/icons?i=go,python,c,java,rust,postgres,mysql,redis,supabase&perline=9" alt="Go, Python, C, Java, Rust, PostgreSQL, MySQL, Redis y Supabase" />

También trabajo con **SQL Server** para reportes, **Pandas** para preparar datos y **SWI-Prolog** para representar reglas.

### Pruebas e infraestructura

<img src="https://skillicons.dev/icons?i=git,githubactions,docker,linux,bash,cloudflare,prometheus,grafana,postman&perline=9" alt="Git, GitHub Actions, Docker, Linux, Bash, Cloudflare, Prometheus, Grafana y Postman" />

En [ennero.dev](https://ennero.dev) uso Playwright para comprobar la navegación, el cambio de idioma y los enlaces antes del despliegue.

</div>

<h2 align="center">Formación e idiomas</h2>

- **USAC · Facultad de Ingeniería.** Segundo lugar en el Premio a la Excelencia Académica en mi categoría de créditos en 2024 y 2025.
- **Automatización.** Formación de 80 horas en UiPath y automatización con agentes, con Dream to Succeed.
- **Idiomas.** Español nativo, inglés profesional con experiencia como intérprete en Global Brigades y portugués B1 por CALUSAC.

<h2 align="center">Actividad en GitHub</h2>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ennero/ennero/output/github-stats-dark.svg" />
  <img width="55%" src="https://raw.githubusercontent.com/ennero/ennero/output/github-stats-light.svg" alt="Estadísticas de GitHub" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ennero/ennero/output/github-top-langs-dark.svg" />
  <img width="41%" src="https://raw.githubusercontent.com/ennero/ennero/output/github-top-langs-light.svg" alt="Lenguajes en repositorios públicos" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ennero/ennero/output/github-snake-dark.svg">
  <img alt="Actividad de contribuciones en GitHub" src="https://raw.githubusercontent.com/ennero/ennero/output/github-snake-light.svg">
</picture>

**[Portafolio](https://ennero.dev) · [LinkedIn](https://www.linkedin.com/in/ennero/) · [contact@ennero.dev](mailto:contact@ennero.dev)**

Me interesan oportunidades remotas de desarrollo full stack.

</div>
