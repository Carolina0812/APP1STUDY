# **Study Planner — Product & Technical Specification**

| Propiedad | Valor |
| ----- | ----- |
| Proyecto | Study Planner |
| Versión | 1.0.0 |
| Estado | Approved for MVP planning |
| Tipo | Product & Technical Specification |
| Metodología | Spec-Driven Development (SDD) |
| Plataforma | Web responsive |
| Arquitectura | Modular Monolith |
| Idioma inicial | Español |
| Alcance | MVP |

---

# **1\. Product Overview**

## **1.1. Descripción del producto**

Study Planner es una aplicación web de planificación académica que permite a estudiantes organizar sus estudios desde una única plataforma.

El sistema proporciona herramientas para gestionar asignaturas, organizar tareas, registrar exámenes y visualizar las actividades académicas mediante un calendario.

La aplicación tiene como objetivo simplificar la organización académica y ayudar al estudiante a mantener una visión clara de sus responsabilidades.

## **1.2. Problema**

Los estudiantes suelen utilizar distintas herramientas para gestionar sus responsabilidades académicas.

Esto genera:

* Información dispersa.  
* Dificultad para controlar fechas importantes.  
* Falta de visibilidad sobre tareas pendientes.  
* Problemas para priorizar actividades.  
* Dificultad para organizar el tiempo.

Study Planner centraliza esta información en una aplicación sencilla y accesible.

## **1.3. Objetivos**

* Centralizar la planificación académica.  
* Facilitar la organización de asignaturas.  
* Gestionar tareas y exámenes.  
* Visualizar las actividades en un calendario.  
* Controlar las fechas de entrega.  
* Facilitar la priorización de actividades.  
* Proporcionar una experiencia de usuario sencilla.

## **1.4. Público objetivo**

Estudiantes de secundaria, bachillerato, formación profesional y universidad.

El MVP estará orientado a estudiantes individuales.

Cada cuenta representa a un estudiante y sus datos son independientes de los demás usuarios.

---

# **2\. Product Scope**

## **2.1. Funcionalidades incluidas en el MVP**

| Módulo | Funcionalidades |
| ----- | ----- |
| Autenticación | Registro, inicio y cierre de sesión |
| Dashboard | Resumen de actividad académica |
| Asignaturas | Crear, consultar, editar y eliminar |
| Calendario | Vistas mensual, semanal y diaria |
| Exámenes | Crear, consultar, editar y eliminar |
| Tareas | Crear, consultar, editar, completar y eliminar |
| Perfil | Consultar y modificar preferencias básicas |

## **2.2. Funcionalidades excluidas**

No se implementarán en esta versión:

* Gestión de calificaciones.  
* Gestión avanzada de trabajos académicos.  
* Planificación automática mediante IA.  
* Estadísticas avanzadas.  
* Gamificación.  
* Compartir información entre estudiantes.  
* Integración con Google Calendar.  
* Notificaciones push.  
* Aplicaciones móviles nativas.  
* Gestión de centros educativos.  
* Sistemas de colaboración.

Estas funcionalidades podrán incorporarse en versiones posteriores.

---

# **3\. Technology Stack**

## **3.1. Frontend**

* Next.js.  
* React.  
* TypeScript.  
* Tailwind CSS.  
* shadcn/ui.  
* Lucide Icons.

## **3.2. Backend**

* Next.js Server Actions y Route Handlers cuando corresponda.  
* Supabase.  
* PostgreSQL.  
* Supabase Auth.

## **3.3. Validación**

* Zod.  
* Validación en servidor como fuente de autoridad.  
* Validaciones de interfaz para mejorar la experiencia de usuario.

## **3.4. Testing**

* Vitest para pruebas unitarias.  
* Testing Library para componentes.  
* Playwright para pruebas end-to-end.

## **3.5. Herramientas de desarrollo**

* Git.  
* GitHub.  
* ESLint.  
* Prettier.  
* TypeScript strict mode.

## **3.6. Principios tecnológicos**

* Utilizar versiones estables y compatibles de las dependencias.  
* Mantener TypeScript en modo estricto.  
* Evitar dependencias innecesarias.  
* Priorizar librerías mantenidas activamente.  
* No duplicar lógica de negocio entre cliente y servidor.  
* Mantener las operaciones sensibles en el servidor.  
* Mantener las migraciones de base de datos versionadas.

---

# **4\. System Architecture**

## **4.1. Arquitectura general**

El sistema utilizará una arquitectura de monolito modular.

Los módulos estarán separados por responsabilidad, pero compartirán una única aplicación y una base de datos PostgreSQL.

text  
               STUDY PLANNER  
                      \|  
                Next.js App  
                      \|  
          \+-----------+-----------+  
          \|                       \|  
       Frontend                Backend  
          \|                       \|  
     React / UI            Server Actions  
          \|                Route Handlers  
          \|                       \|  
          \+-----------+-----------+  
                      \|  
               Service Layer  
                      \|  
          \+-----------+-----------+  
          \|                       \|  
      Validation              Business Logic  
          \|                       \|  
          \+-----------+-----------+  
                      \|  
                  Supabase  
                      \|  
             PostgreSQL \+ Auth

## **4.2. Capas de responsabilidad**

### **Presentation Layer**

Responsable de:

* Renderizar interfaces.  
* Gestionar formularios.  
* Mostrar estados de carga.  
* Mostrar errores.  
* Gestionar navegación.

No contendrá reglas de negocio críticas.

### **Application Layer**

Responsable de:

* Ejecutar operaciones.  
* Coordinar servicios.  
* Aplicar validaciones.  
* Gestionar casos de uso.

### **Domain Layer**

Responsable de:

* Reglas de negocio.  
* Estados de entidades.  
* Restricciones.  
* Validaciones del dominio.

### **Infrastructure Layer**

Responsable de:

* Acceso a PostgreSQL.  
* Autenticación.  
* Consultas.  
* Persistencia.  
* Integración con Supabase.

## **4.3. Principios arquitectónicos**

* Separación de responsabilidades.  
* Bajo acoplamiento entre módulos.  
* Alta cohesión.  
* Reutilización de componentes.  
* Lógica de negocio independiente de la interfaz.  
* Seguridad aplicada en servidor y base de datos.  
* Arquitectura preparada para nuevas funcionalidades.

---

# **5\. Functional Requirements**

Los requisitos funcionales tendrán identificadores únicos y estables.

Prioridades:

* MUST: obligatorio para el MVP.  
* SHOULD: importante, pero no bloqueante.  
* COULD: opcional.

## **5.1. Authentication**

### **FR-AUTH-001 — Registro**

El sistema permitirá crear una cuenta mediante correo electrónico y contraseña.

### **FR-AUTH-002 — Inicio de sesión**

El usuario podrá iniciar sesión utilizando sus credenciales.

### **FR-AUTH-003 — Cierre de sesión**

El usuario podrá cerrar su sesión.

### **FR-AUTH-004 — Protección de rutas**

Las páginas privadas requerirán autenticación.

### **FR-AUTH-005 — Aislamiento**

Cada usuario tendrá acceso exclusivamente a sus propios datos.

### **FR-AUTH-006 — Recuperación de contraseña**

El sistema permitirá iniciar un proceso de recuperación de contraseña mediante correo electrónico.

Prioridad: MUST.

## **5.2. Dashboard**

### **FR-DASH-001 — Resumen académico**

El dashboard mostrará:

* Número de asignaturas.  
* Tareas pendientes.  
* Próximos exámenes.  
* Próximas tareas.  
* Actividades del día.

### **FR-DASH-002 — Próximos eventos**

Se mostrarán los próximos eventos ordenados cronológicamente.

### **FR-DASH-003 — Acceso rápido**

El usuario podrá acceder rápidamente a la creación de tareas, exámenes y asignaturas.

Prioridad: MUST.

## **5.3. Subjects**

### **FR-SUB-001 — Crear asignatura**

El usuario podrá crear una asignatura.

Datos obligatorios:

* Nombre.

Datos opcionales:

* Descripción.  
* Color identificativo.

### **FR-SUB-002 — Consultar asignaturas**

El usuario podrá visualizar todas sus asignaturas.

### **FR-SUB-003 — Editar asignatura**

El usuario podrá modificar sus datos.

### **FR-SUB-004 — Eliminar asignatura**

El usuario podrá eliminar una asignatura siempre que no tenga actividades asociadas.

Si existen actividades relacionadas, el sistema solicitará resolver esas relaciones antes de eliminarla.

### **FR-SUB-005 — Identificación visual**

Cada asignatura podrá tener un color identificativo.

Prioridad: MUST.

## **5.4. Tasks**

### **FR-TASK-001 — Crear tarea**

El usuario podrá crear una tarea.

Campos:

* Título.  
* Descripción opcional.  
* Asignatura opcional.  
* Fecha límite opcional.  
* Prioridad.  
* Estado.

### **FR-TASK-002 — Consultar tareas**

El usuario podrá consultar sus tareas.

### **FR-TASK-003 — Editar tarea**

El usuario podrá modificar cualquier dato permitido.

### **FR-TASK-004 — Eliminar tarea**

El usuario podrá eliminar una tarea.

### **FR-TASK-005 — Completar tarea**

El usuario podrá marcar una tarea como completada.

### **FR-TASK-006 — Filtrar tareas**

El sistema permitirá filtrar tareas por:

* Asignatura.  
* Estado.  
* Prioridad.  
* Fecha.

### **FR-TASK-007 — Ordenar tareas**

El usuario podrá ordenar las tareas por fecha límite y prioridad.

### **FR-TASK-008 — Identificación de tareas vencidas**

Las tareas pendientes cuya fecha límite haya pasado se identificarán visualmente como vencidas.

Prioridad: MUST.

## **5.5. Exams**

### **FR-EXAM-001 — Crear examen**

El usuario podrá registrar un examen.

Campos:

* Título.  
* Asignatura.  
* Fecha y hora.  
* Descripción opcional.  
* Temario opcional.  
* Ubicación opcional.

### **FR-EXAM-002 — Consultar exámenes**

El usuario podrá consultar sus exámenes.

### **FR-EXAM-003 — Editar examen**

El usuario podrá modificar los datos del examen.

### **FR-EXAM-004 — Eliminar examen**

El usuario podrá eliminar un examen.

### **FR-EXAM-005 — Estado del examen**

Cada examen tendrá uno de estos estados:

* Programado.  
* Realizado.

### **FR-EXAM-006 — Orden cronológico**

Los exámenes se mostrarán ordenados por fecha.

Prioridad: MUST.

## **5.6. Calendar**

### **FR-CAL-001 — Vista mensual**

El usuario podrá visualizar sus eventos en una vista mensual.

### **FR-CAL-002 — Vista semanal**

El usuario podrá visualizar sus eventos en una vista semanal.

### **FR-CAL-003 — Vista diaria**

El usuario podrá visualizar los eventos de un día.

### **FR-CAL-004 — Eventos**

El calendario mostrará:

* Exámenes.  
* Tareas con fecha límite.

### **FR-CAL-005 — Identificación por categoría**

Los eventos tendrán una identificación visual diferenciada según su categoría.

### **FR-CAL-006 — Navegación temporal**

El usuario podrá avanzar y retroceder entre periodos.

### **FR-CAL-007 — Detalle de evento**

El usuario podrá consultar el detalle de cada evento.

### **FR-CAL-008 — Acceso a edición**

El usuario podrá acceder a la edición del evento desde el calendario.

### **FR-CAL-009 — Sincronización**

Los cambios realizados en tareas y exámenes deberán reflejarse en el calendario sin necesidad de crear registros de calendario independientes.

Prioridad: MUST.

## **5.7. Profile**

### **FR-PRO-001 — Perfil**

El usuario podrá consultar sus datos básicos.

### **FR-PRO-002 — Preferencias**

El usuario podrá seleccionar preferencias básicas de visualización.

Prioridad: SHOULD.

---

# **6\. Data Model**

## **6.1. General principles**

* Identificadores UUID.  
* Fechas almacenadas en formato consistente.  
* Timestamps almacenados en UTC.  
* Relaciones mediante claves foráneas.  
* Integridad referencial.  
* Todos los registros académicos pertenecerán a un usuario.  
* Los datos estarán protegidos mediante Row Level Security.

## **6.2. User**

La identidad del usuario será gestionada por Supabase Auth.

La tabla de perfil complementará esa identidad.

text  
profiles  
\--------  
id              UUID PRIMARY KEY  
display\_name    TEXT  
created\_at      TIMESTAMPTZ  
updated\_at      TIMESTAMPTZ

`profiles.id` tendrá una relación con `auth.users.id`.

## **6.3. Subject**

text  
subjects  
\--------  
id              UUID PRIMARY KEY  
user\_id         UUID NOT NULL  
name            TEXT NOT NULL  
description     TEXT NULL  
color           TEXT NOT NULL  
created\_at      TIMESTAMPTZ  
updated\_at      TIMESTAMPTZ

Restricciones:

* El nombre no podrá estar vacío.  
* El color deberá tener un formato hexadecimal válido.  
* Cada asignatura pertenecerá a un único usuario.

## **6.4. Task**

text  
tasks  
\-----  
id              UUID PRIMARY KEY  
user\_id         UUID NOT NULL  
subject\_id      UUID NULL  
title           TEXT NOT NULL  
description     TEXT NULL  
due\_at          TIMESTAMPTZ NULL  
priority        TEXT NOT NULL  
status          TEXT NOT NULL  
created\_at      TIMESTAMPTZ  
updated\_at      TIMESTAMPTZ  
completed\_at    TIMESTAMPTZ NULL

Enums:

text  
priority:  
\- LOW  
\- MEDIUM  
\- HIGH

status:  
\- PENDING  
\- IN\_PROGRESS  
\- COMPLETED

Restricciones:

* El título no podrá estar vacío.  
* La prioridad deberá pertenecer al enum.  
* El estado deberá pertenecer al enum.  
* `completed_at` solo tendrá valor cuando el estado sea COMPLETED.  
* La asignatura podrá ser nula.  
* La asignatura asociada deberá pertenecer al mismo usuario.

## **6.5. Exam**

text  
exams  
\-----  
id              UUID PRIMARY KEY  
user\_id         UUID NOT NULL  
subject\_id      UUID NOT NULL  
title           TEXT NOT NULL  
description     TEXT NULL  
syllabus        TEXT NULL  
location        TEXT NULL  
exam\_at         TIMESTAMPTZ NOT NULL  
status          TEXT NOT NULL  
created\_at      TIMESTAMPTZ  
updated\_at      TIMESTAMPTZ

Enums:

text  
status:  
\- SCHEDULED  
\- COMPLETED

Restricciones:

* El título no podrá estar vacío.  
* La fecha del examen será obligatoria.  
* La asignatura será obligatoria.  
* La asignatura deberá pertenecer al mismo usuario.

## **6.6. Relationships**

text  
auth.users  
    \|  
    \| 1:1  
    \|  
profiles

profiles  
    \|  
    \| 1:N  
    \|  
subjects  
    \|  
    \+------ 1:N \------ tasks  
    \|  
    \+------ 1:N \------ exams

Las tareas podrán existir sin asignatura.

Los exámenes deberán estar asociados obligatoriamente a una asignatura.

## **6.7. Database constraints**

* Todas las entidades tendrán una clave primaria UUID.  
* Las relaciones tendrán claves foráneas.  
* Los registros no podrán accederse desde otro usuario.  
* Las eliminaciones de asignaturas con actividades asociadas estarán restringidas.  
* Los datos obligatorios tendrán restricciones NOT NULL.  
* Las fechas y estados deberán validarse.  
* Se utilizarán índices para `user_id`, `subject_id`, `due_at` y `exam_at` cuando corresponda.

---

# **7\. Business Rules**

| ID | Regla |
| ----- | ----- |
| BR-001 | Cada usuario solo podrá acceder a sus propios datos. |
| BR-002 | Cada asignatura pertenecerá a un único usuario. |
| BR-003 | Una tarea podrá existir sin asignatura. |
| BR-004 | Un examen deberá pertenecer a una asignatura. |
| BR-005 | Una asignatura no podrá eliminarse si tiene actividades relacionadas. |
| BR-006 | El título de una tarea será obligatorio. |
| BR-007 | El título de un examen será obligatorio. |
| BR-008 | Una tarea completada tendrá fecha de finalización. |
| BR-009 | Los eventos del calendario se generarán a partir de tareas y exámenes. |
| BR-010 | No se permitirán relaciones entre entidades de usuarios diferentes. |
| BR-011 | Una tarea sin fecha límite no aparecerá en el calendario. |
| BR-012 | Las tareas completadas se distinguirán visualmente de las pendientes. |
| BR-013 | Los cambios en las entidades originales se reflejarán en el calendario. |

---

# **8\. User Interface & UX**

## **8.1. Design principles**

La interfaz deberá cumplir estos principios:

* Minimalismo.  
* Claridad.  
* Consistencia.  
* Facilidad de navegación.  
* Diseño responsive.  
* Accesibilidad.  
* Jerarquía visual.  
* Reducción de elementos innecesarios.

## **8.2. Visual design**

La identidad visual deberá transmitir organización, concentración y productividad.

Características:

* Fondo claro.  
* Paleta de colores neutra.  
* Color de acento configurable.  
* Tarjetas con bordes sutiles.  
* Bordes redondeados moderados.  
* Tipografía legible.  
* Iconografía consistente.  
* Espaciado uniforme.

## **8.3. Main navigation**

La navegación principal tendrá:

1. Dashboard.  
2. Calendario.  
3. Asignaturas.  
4. Tareas.  
5. Exámenes.  
6. Perfil y configuración.

En escritorio se utilizará una barra lateral.

En dispositivos móviles se utilizará una navegación compacta adaptada al espacio disponible.

## **8.4. Responsive design**

Se deberán contemplar tres tamaños principales:

* Mobile: 320px–767px.  
* Tablet: 768px–1023px.  
* Desktop: 1024px en adelante.

La interfaz deberá permitir utilizar todas las funcionalidades principales en móvil.

El calendario podrá adaptar su presentación a una vista de agenda cuando el espacio sea insuficiente.

## **8.5. UI states**

Todos los módulos deberán contemplar:

* Loading state.  
* Empty state.  
* Error state.  
* Success state.  
* Validation state.

Los formularios deberán proporcionar mensajes de error claros.

---

# **9\. Security Requirements**

## **9.1. Authentication**

* Utilizar Supabase Auth.  
* No almacenar contraseñas manualmente.  
* Proteger las rutas privadas.  
* Validar la sesión en servidor.

## **9.2. Authorization**

Supabase Row Level Security será obligatorio para todas las tablas que contengan datos privados.

Las políticas deberán impedir:

* Consultar datos de otro usuario.  
* Modificar datos de otro usuario.  
* Eliminar datos de otro usuario.  
* Crear relaciones con entidades pertenecientes a otro usuario.

## **9.3. Data validation**

* Validar entradas mediante Zod.  
* Validar datos en servidor.  
* Aplicar restricciones en PostgreSQL.  
* No confiar en datos enviados desde el navegador.

## **9.4. Secrets**

* No exponer claves privadas.  
* No incluir secretos en el repositorio.  
* Utilizar variables de entorno.  
* La clave `service_role` nunca estará disponible en el cliente.

---

# **10\. Non-Functional Requirements**

## **10.1. Performance**

Objetivos de rendimiento:

* LCP inferior a 2,5 segundos en condiciones de referencia.  
* INP inferior a 200 ms.  
* CLS inferior a 0,1.  
* Operaciones habituales de servidor con objetivo de respuesta p95 inferior a 500 ms, excluyendo latencia externa y carga de red.

## **10.2. Reliability**

* Las operaciones fallidas deberán informar del error.  
* No se mostrará una operación como guardada antes de confirmar su persistencia.  
* Se evitarán registros duplicados por reintentos.  
* Los datos deberán mantener su integridad referencial.

## **10.3. Accessibility**

Objetivo: WCAG 2.2 AA.

* Navegación mediante teclado.  
* Etiquetas accesibles.  
* Contraste adecuado.  
* Estados comprensibles.  
* Formularios accesibles.  
* No depender exclusivamente del color para comunicar información.

## **10.4. Maintainability**

* Código tipado.  
* Componentes reutilizables.  
* Separación de responsabilidades.  
* Funciones pequeñas.  
* Documentación actualizada.  
* Pruebas automatizadas.

---

# **11\. Acceptance Criteria**

Cada requisito deberá poder verificarse mediante pruebas o comprobaciones reproducibles.

## **AC-AUTH-001 — Registro**

Given: El usuario no tiene una sesión activa.

When: Introduce un correo y una contraseña válidos y completa el registro.

Then:

* Se crea la cuenta.  
* Se gestiona correctamente la verificación del correo si está habilitada.  
* El usuario puede iniciar sesión.  
* Se crea o inicializa su perfil.

## **AC-AUTH-002 — Protección de datos**

Given: Existen dos usuarios con cuentas independientes.

When: El usuario A intenta consultar o modificar datos del usuario B.

Then:

* El acceso es rechazado.  
* No se devuelven datos privados.  
* No se modifican registros ajenos.

## **AC-SUB-001 — Crear asignatura**

Given: El usuario tiene una sesión activa.

When: Crea una asignatura con un nombre válido.

Then:

* Se almacena correctamente.  
* Aparece en el listado.  
* Tiene asociado el usuario autenticado.  
* Puede editarse.

## **AC-SUB-002 — Validar asignatura**

Given: El usuario está creando una asignatura.

When: Envía el formulario sin nombre.

Then:

* Se rechaza la operación.  
* Se muestra un mensaje de validación.  
* No se crea ningún registro.

## **AC-TASK-001 — Crear tarea**

Given: El usuario tiene una sesión activa.

When: Crea una tarea con título válido.

Then:

* La tarea se almacena.  
* Aparece en el listado.  
* Se asocia al usuario autenticado.  
* Puede consultarse y editarse.

## **AC-TASK-002 — Completar tarea**

Given: Existe una tarea pendiente.

When: El usuario la marca como completada.

Then:

* El estado cambia a COMPLETED.  
* Se registra `completed_at`.  
* La interfaz muestra la tarea como completada.  
* El dashboard refleja el cambio.

## **AC-TASK-003 — Tarea vencida**

Given: Existe una tarea pendiente cuya fecha límite ha pasado.

When: El usuario consulta sus tareas.

Then:

* La tarea se identifica como vencida.  
* Se diferencia visualmente de las tareas futuras.  
* Sigue pudiendo editarse y completarse.

## **AC-EXAM-001 — Crear examen**

Given: Existe al menos una asignatura.

When: El usuario registra un examen con título, asignatura y fecha válidos.

Then:

* El examen se almacena.  
* Se relaciona con la asignatura.  
* Aparece en el listado de exámenes.  
* Aparece en el calendario.

## **AC-CAL-001 — Visualización del calendario**

Given: El usuario tiene tareas con fecha y exámenes registrados.

When: Accede al calendario.

Then:

* Se muestran los eventos correspondientes al periodo seleccionado.  
* Los exámenes y las tareas se distinguen visualmente.  
* Los eventos están ordenados correctamente.  
* Se puede consultar el detalle de cada evento.

## **AC-CAL-002 — Sincronización**

Given: Existe una tarea con fecha límite.

When: El usuario modifica su fecha.

Then:

* El calendario refleja la nueva fecha.  
* No se crea un evento duplicado.  
* La información permanece sincronizada con la tarea original.

## **AC-CAL-003 — Navegación**

Given: El usuario se encuentra en una vista mensual.

When: Avanza o retrocede un periodo.

Then:

* Se actualiza el periodo mostrado.  
* Los eventos corresponden al periodo seleccionado.

## **AC-SUB-003 — Protección de relaciones**

Given: Existe una asignatura con tareas o exámenes asociados.

When: El usuario intenta eliminarla.

Then:

* La eliminación es rechazada.  
* Se informa de las actividades relacionadas.  
* Los datos existentes permanecen intactos.

---

# **12\. Testing Strategy**

## **12.1. Unit tests**

Se probarán:

* Validaciones.  
* Reglas de negocio.  
* Estados de tareas.  
* Gestión de prioridades.  
* Conversión y tratamiento de fechas.  
* Funciones de dominio.

## **12.2. Integration tests**

Se probarán:

* Creación de asignaturas.  
* Creación de tareas.  
* Creación de exámenes.  
* Relaciones entre entidades.  
* Operaciones de actualización.  
* Restricciones de PostgreSQL.  
* Políticas de seguridad RLS.

## **12.3. End-to-end tests**

Se probarán los siguientes flujos:

1. Registro e inicio de sesión.  
2. Creación de una asignatura.  
3. Creación de una tarea.  
4. Creación de un examen.  
5. Visualización de ambos eventos en el calendario.  
6. Edición de una tarea.  
7. Completar una tarea.  
8. Cierre de sesión.  
9. Protección de rutas privadas.

## **12.4. Quality gates**

Una implementación no podrá considerarse terminada si:

* Existen errores de TypeScript.  
* Fallan los tests.  
* Fallan las reglas de lint.  
* Se incumplen criterios de aceptación.  
* Existen vulnerabilidades conocidas críticas o altas sin resolver.  
* Se incumplen las políticas de aislamiento de datos.

---

# **13\. Project Structure**

Estructura recomendada:

text  
study-planner/  
│  
├── app/  
│   ├── (auth)/  
│   │   ├── login/  
│   │   └── register/  
│   │  
│   ├── (dashboard)/  
│   │   ├── dashboard/  
│   │   ├── calendar/  
│   │   ├── subjects/  
│   │   ├── tasks/  
│   │   ├── exams/  
│   │   └── settings/  
│   │  
│   ├── api/  
│   └── layout.tsx  
│  
├── components/  
│   ├── ui/  
│   ├── layout/  
│   ├── calendar/  
│   ├── subjects/  
│   ├── tasks/  
│   └── exams/  
│  
├── modules/  
│   ├── auth/  
│   ├── subjects/  
│   ├── tasks/  
│   ├── exams/  
│   └── calendar/  
│  
├── lib/  
│   ├── supabase/  
│   ├── validations/  
│   └── utils/  
│  
├── types/  
│  
├── supabase/  
│   └── migrations/  
│  
├── tests/  
│   ├── unit/  
│   ├── integration/  
│   └── e2e/  
│  
├── docs/  
│  
├── specs/  
│  
├── plans/  
│  
├── public/  
│  
├── .env.example  
├── .gitignore  
├── package.json  
├── tsconfig.json  
├── README.md  
└── spec.md

La estructura definitiva podrá ajustarse durante el diseño técnico, siempre que se mantengan las responsabilidades y restricciones definidas.

---

# **14\. Implementation Roadmap**

## **Phase 1 — Project Foundation**

* Inicialización del proyecto.  
* Configuración de Next.js.  
* Configuración de TypeScript.  
* Configuración de Tailwind.  
* Configuración de shadcn/ui.  
* Configuración de Supabase.  
* Configuración de testing.  
* Estructura de carpetas.

Definition of Done:

* Aplicación ejecutable.  
* Configuración reproducible.  
* Conexión con Supabase.  
* Pruebas iniciales funcionando.

## **Phase 2 — Authentication**

* Registro.  
* Inicio de sesión.  
* Cierre de sesión.  
* Recuperación de contraseña.  
* Protección de rutas.  
* Perfil.  
* Políticas RLS.

Definition of Done:

* Autenticación funcional.  
* Datos aislados por usuario.  
* Pruebas de seguridad superadas.

## **Phase 3 — Subjects**

* Modelo de datos.  
* CRUD de asignaturas.  
* Validaciones.  
* Selección de colores.  
* Relación con tareas y exámenes.

Definition of Done:

* Gestión completa de asignaturas.  
* Restricciones de integridad verificadas.

## **Phase 4 — Tasks**

* Modelo de datos.  
* CRUD de tareas.  
* Estados.  
* Prioridades.  
* Filtros.  
* Tareas vencidas.

Definition of Done:

* Gestión completa de tareas.  
* Reglas de negocio verificadas.

## **Phase 5 — Exams**

* Modelo de datos.  
* CRUD de exámenes.  
* Asociación con asignaturas.  
* Estados.  
* Ordenación cronológica.

Definition of Done:

* Gestión completa de exámenes.  
* Relaciones verificadas.

## **Phase 6 — Calendar**

* Integración de tareas.  
* Integración de exámenes.  
* Vista mensual.  
* Vista semanal.  
* Vista diaria.  
* Navegación temporal.  
* Detalle de eventos.

Definition of Done:

* Calendario sincronizado con las entidades originales.  
* Sin duplicación de eventos.

## **Phase 7 — Dashboard & Polish**

* Resumen académico.  
* Próximas actividades.  
* Accesos rápidos.  
* Diseño responsive.  
* Accesibilidad.  
* Optimización de rendimiento.

Definition of Done:

* Dashboard funcional.  
* Experiencia consistente en móvil y escritorio.

## **Phase 8 — Final Verification**

* Pruebas unitarias.  
* Pruebas de integración.  
* Pruebas E2E.  
* Revisión de seguridad.  
* Revisión de responsive.  
* Validación de criterios de aceptación.  
* Documentación final.

Definition of Done:

* Todos los requisitos MUST implementados y verificados.  
* Sin errores críticos conocidos.  
* MVP preparado para despliegue.

---

# **15\. Future Roadmap**

## **Version 1.1 — Academic Management**

* Gestión de trabajos.  
* Registro de calificaciones.  
* Media por asignatura.  
* Historial académico.

## **Version 1.2 — Productivity**

* Sesiones de estudio.  
* Recordatorios.  
* Objetivos personales.  
* Estadísticas de productividad.

## **Version 2.0 — AI Assistant**

* Generación de planes de estudio.  
* Recomendaciones de planificación.  
* Distribución automática de tareas.  
* Priorización inteligente.  
* Detección de sobrecarga.

## **Version 3.0 — Integrations**

* Google Calendar.  
* Sincronización externa.  
* Exportación de calendario.  
* Aplicación móvil.

---

# **16\. Spec-Driven Development Rules**

Esta sección establece cómo deberán trabajar los agentes de IA.

## **16.1. Source of Truth**

`spec.md` será la fuente de verdad de los requisitos del producto.

Las especificaciones particulares de cada módulo estarán dentro de `specs/`.

En caso de contradicción:

1. Se identificará la contradicción.  
2. Se detendrá la implementación afectada.  
3. Se solicitará una decisión.  
4. Se actualizará la documentación.  
5. Se continuará con la versión aprobada.

## **16.2. Agent Rules**

Los agentes deberán:

1. Leer `spec.md` antes de comenzar.  
2. Leer la especificación del módulo correspondiente.  
3. Analizar la arquitectura existente.  
4. No inventar requisitos.  
5. No modificar reglas de negocio sin autorización.  
6. No introducir dependencias innecesarias.  
7. Implementar pruebas.  
8. Respetar los contratos de datos.  
9. Documentar decisiones arquitectónicas relevantes.  
10. Actualizar las especificaciones cuando se aprueben cambios.

## **16.3. Development Workflow**

Toda funcionalidad deberá seguir este flujo:

text  
SPEC  
  \|  
  v  
DESIGN  
  \|  
  v  
PLAN  
  \|  
  v  
IMPLEMENT  
  \|  
  v  
TEST  
  \|  
  v  
VERIFY  
  \|  
  v  
MERGE

### **SPEC**

Definir el comportamiento esperado y los requisitos.

### **DESIGN**

Definir solución técnica, datos y componentes.

### **PLAN**

Descomponer la funcionalidad en tareas pequeñas.

### **IMPLEMENT**

Desarrollar únicamente el alcance aprobado.

### **TEST**

Crear y ejecutar pruebas.

### **VERIFY**

Comprobar los criterios de aceptación.

### **MERGE**

Integrar el código después de superar los controles de calidad.

## **16.4. Change Management**

Los cambios de alcance deberán:

* Identificarse explícitamente.  
* Justificarse.  
* Documentarse.  
* Evaluarse por su impacto.  
* Aprobarse antes de su implementación.

Los cambios de esquema deberán realizarse mediante migraciones versionadas.

---

# **17\. Definition of Done**

El MVP se considerará terminado cuando:

* El usuario pueda registrarse e iniciar sesión.  
* Las rutas privadas estén protegidas.  
* Los datos estén aislados por usuario.  
* Se puedan crear, editar y eliminar asignaturas.  
* Se puedan crear, editar y eliminar tareas.  
* Se puedan completar tareas.  
* Se puedan crear, editar y eliminar exámenes.  
* El calendario muestre tareas y exámenes.  
* Existan vistas mensual, semanal y diaria.  
* El dashboard muestre un resumen académico.  
* La interfaz sea responsive.  
* Se cumplan los criterios de aceptación.  
* Los tests automatizados estén superados.  
* No existan errores críticos de seguridad.  
* La documentación esté actualizada.

---

# **18\. Final Product Vision**

Study Planner debe convertirse en una herramienta sencilla, fiable y extensible para gestionar la vida académica.

El MVP priorizará la calidad de las funcionalidades fundamentales sobre la cantidad de características.

La arquitectura deberá permitir evolucionar progresivamente hacia una plataforma de productividad académica con planificación inteligente e integración de inteligencia artificial.

**Principio fundamental: construir primero un producto pequeño que funcione correctamente y evolucionarlo mediante especificaciones verificables.**

---

**END OF SPECIFICATION**

Version: 1.0.0  
Project: Study Planner  
Status: Approved for MVP planning

