# Tarea Fortalecimiento Académico
UNIVERSIDAD DE SAN CARLOS DE GUATEMALA  
FACULTAD DE INGENIERÍA

LABORATORIO ANALISIS Y DISEÑO DE SISTEMAS 1 Sección A

TUTOR ACADÉMICO: Byron Estuardo Solís González

![](Aspose.Words.962ca6f9-2f25-42cf-9af8-00b8e68fd0ce.001.png)


**ALVARO GABRIEL CEBALLOS GIL 202300673** **SECCIÓN:** A  
**GUATEMALA, 20 DE JULIO DEL 2026** ---

### 1. ¿Qué es Git y para qué se utiliza?
Git es un sistema de control de versiones distribuido diseñado para llevar un registro preciso de las modificaciones realizadas en los archivos de un proyecto de software a lo largo del tiempo. Su propósito principal radica en resolver los desafíos del desarrollo en equipo, permitiendo la trazabilidad completa del código y facilitando una colaboración ordenada sin pérdida de datos.

#### Importancia de los Sistemas de Control de Versiones
* Colaboración: Otorga la capacidad a múltiples desarrolladores de trabajar de manera simultánea e independiente en un mismo proyecto sin interferir con las modificaciones de los demás compañeros.
* Seguimiento de Cambios: Registra minuciosamente la evolución del proyecto, permitiendo inspeccionar qué líneas fueron modificadas, cuándo se realizaron y la intención detrás de cada ajuste.
* Restauración de Versiones: Ante un fallo inesperado, regresión o necesidad de consultar el comportamiento previo del sistema, facilita la restauración de versiones anteriores del código de forma rápida, segura y controlada.

#### Comandos Esenciales de Git
* git init: Inicializa un nuevo repositorio Git dentro del directorio local actual.
* git clone: Crea una copia local idéntica de un repositorio remoto accesible en la red.
* git status: Muestra el estado del árbol de trabajo, evidenciando archivos modificados, en preparación o no rastreados.
* git add: Agrega las modificaciones seleccionadas al área de preparación antes de ser confirmadas.
* git commit -m: Genera una confirmación permanente que guarda el estado del área de preparación con una descripción explicativa.
* git pull: Obtiene e integra automáticamente las últimas modificaciones del repositorio remoto hacia la rama local activa.
* git push: Transfiere las confirmaciones registradas localmente al servidor remoto para hacerlos visibles a otros colaboradores.
* git checkout: Conmuta el directorio de trabajo hacia una rama o estado de confirmación específico.
* git merge: Combina e integra el historial de cambios de una rama secundaria dentro de la rama activa.
* git log: Despliega la cronología e historial de confirmaciones registradas en el repositorio.
* git branch: Lista las ramas existentes y permite crear, renombrar o eliminar líneas de desarrollo paralelas.
* git tag: Asigna una etiqueta permanente a una confirmación específica, ideal para marcar hitos o lanzamientos de versiones.

---

### 2. Diferencia entre sistemas de control de versiones centralizados y distribuidos
La distinción esencial entre ambas arquitecturas reside en cómo y dónde se almacena la base de datos con el historial de versiones del proyecto. Mientras que los sistemas centralizados como Subversion o CVS dependen de un único servidor principal para consultar o guardar cambios, los sistemas distribuidos como Git descentralizan esta responsabilidad.

#### Características del Sistema Distribuido
* Autonomía de Trabajo: Los desarrolladores trabajan de forma independiente en sus copias locales, efectuando cambios, creando ramas y realizando confirmaciones sin requerir conexión constante a la red.
* Historial Completo Local: Cada copia local es una entidad completamente autónoma que contiene una réplica exacta de la base de datos y todo el historial de versiones del proyecto.
* Sincronización Flexible: La interacción con otros usuarios o con el servidor central se realiza exclusivamente cuando el desarrollador decide compartir sus cambios o sincronizar las novedades a través de la red.

---

### 3. Work Directory, Staging Area y Git Repository
Para gestionar el ciclo de vida de los archivos, Git subdivide el entorno local en tres secciones lógicas interconectadas por las que transitan las modificaciones antes de guardarse de manera definitiva:

#### Las Tres Áreas de Git
* Work Directory o Directorio de Trabajo: Corresponde a la carpeta física del sistema de archivos donde el programador edita y crea documentos. Refleja el estado actual antes de ser procesado por el control de versiones.
* Staging Area o Área de Preparación: Espacio intermedio donde se organizan y seleccionan minuciosamente los cambios que conformarán la siguiente confirmación. Permite preparar revisiones atómicas mediante el comando git add.
* Git Repository o Repositorio de Git: Es la base de datos del directorio oculto de Git donde las confirmaciones quedan registradas permanentemente con sus metadatos e historial de cambios a través del comando git commit.

---

### 4. Conventional Commits
Conventional Commits es una convención sobre los mensajes de confirmación que proporciona un conjunto de reglas para crear un historial de cambios explícito y legible. Esta especificación estandariza el título y cuerpo de los mensajes para facilitar el seguimiento del proyecto y automatizar procesos como la liberación de versiones.

#### Tipos de Commit
Define la intención e impacto del cambio realizado dentro del título del mensaje:
* feat: Añade una nueva funcionalidad para el usuario final.
* fix: Aplica una corrección de errores en el código.
* docs: Incluye modificaciones únicamente en la documentación del proyecto.
* style: Cambios sobre formato, puntuación o estética que no alteran la lógica del código.
* refactor: Reestructuración del código existente que no añade funciones ni corrige errores.
* test: Adición o modificación de pruebas unitarias e de integración.

#### Componentes Estructurales
* Scope u Ámbito opcional: Identifica la sección o módulo específico del proyecto sobre el cual se aplica el cambio.
* Subject o Asunto: Descripción clara, concisa y en modo imperativo sobre lo que realiza la confirmación.
* Body o Cuerpo opcional: Explicación detallada de las motivaciones del cambio, el contexto de la modificación y las implicaciones técnicas.
* Footer o Pie opcional: Información complementaria para referenciar tareas de seguimiento, cierre de peticiones o notas sobre cambios que rompen la compatibilidad.