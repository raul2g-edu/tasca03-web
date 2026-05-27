## El ciclo de vida: Fases de diseño de una base de datos

Sentarse directamente frente al ordenador, abrir un programa como LibreOffice Base o Microsoft Access y empezar a crear tablas a ciegas es, sin lugar a dudas, el error más catastrófico que se puede cometer al abordar un proyecto de bases de datos.

De la misma manera que ningún arquitecto comenzaría a poner ladrillos sin haber analizado el terreno y dibujado antes un plano exacto, la creación de una base de datos exige una rigurosa planificación. Si diseñamos mal la estructura interna porque no hemos entendido el abasto del problema inicial, el Sistema Gestor de Bases de Datos (SGBD) será incapaz de devolvernos la información correcta o tendrá que repetir el guardado de datos constantemente, volviéndose ineficiente.

Para evitar este caos estructural, el desarrollo de una base de datos se divide en un "ciclo de vida" con fases secuenciales muy marcadas, que nos permiten avanzar escalonadamente desde las necesidades humanas del cliente hasta la lógica pura de la máquina informática.

### Análisis y Toma de Requisitos

Antes de trazar ninguna línea de diseño, hay que averiguar **qué queremos construir**. En esta etapa inicial, los especialistas se reúnen con los futuros usuarios del sistema (empresas, trabajadores o clientes) para entender al máximo sus expectativas.

El usuario a menudo no sabe de informática, pero conoce a la perfección su negocio (por ejemplo, sabe qué datos médicos son vitales para diagnosticar a un paciente). De estas entrevistas nace un documento funcional claro y sin tecnicismos que especifica qué se espera que gestione la base de datos para resultar útil al usuario laboral diario.

### Diseño Conceptual

Una vez sabemos exactamente qué necesitamos, pasamos a crear "el plano del arquitecto". El objetivo del diseño conceptual es plasmar la información obtenida del cliente mediante un estándar visual e intuitivo que sea muy fácil de leer.

El plano más utilizado en esta fase es el **Modelo Entidad-Relación (E/R)** (que analizaremos en detalle a continuación). Es un diseño de alto nivel que se centra exclusivamente en identificar qué elementos (entidades) existen en nuestro mundo y cómo interactúan los unos con los otros. En este momento del plan, a ningún desarrollador le importa ni qué ordenador, ni qué sistema operativo ni qué programa de bases de datos se utilizará finalmente en el futuro.

### Diseño Lógico

Cuando nuestro plano en papel ha sido aprobado para cubrir todas las exigencias lógicas, necesitamos empezar a traducirlo a una estructura técnica que sí puedan procesar posteriormente los ordenadores. El diseño lógico toma el modelo conceptual (los dibujos) y lo transforma en un esquema metódico basado en la rigurosa organización tabular de los datos.

En el mundo corporativo actual, el estándar indiscutible para esto es el **Modelo Relacional**. En esta etapa abstracta, nuestro amigable dibujo Entidad-Relación se convierte en un entramado arquitectónico de tablas, filas, y combinaciones de claves matemáticamente precisas que aseguran la consistencia y la ausencia de duplicados.

### Diseño Físico

Es el último escalón del proceso. El diseño físico consiste en tomar toda la robusta estructura de tablas del diseño lógico y aplicarla materialmente dentro de un software o SGBD real y operativo (por ejemplo, PostgreSQL, Oracle DB o en nuestro caso pedagógico, LibreOffice Base).

Aquí es donde por fin la teoría se convierte en práctica "haciendo clic". El técnico informático se sienta frente a la configuración de la máquina e interactúa dictaminando (mediante interfaces gráficas o por lenguaje estricto como SQL) en qué carpeta del disco duro del servidor se debe almacenar esa tabla, qué límite de capacidad (megabytes o número de caracteres) aceptará un campo de texto y qué muros de seguridad protegerán al sistema de ataques y filtraciones.

---

A modo de síntesis, el trayecto desde un problema humano hasta una base de datos electrónica operativa debe evolucionar siempre en cascada a través de estos estadios de desarrollo:

![Fases del diseño de bases de datos (Conceptual, Lógico, Físico)](img/tema2-001.png)
