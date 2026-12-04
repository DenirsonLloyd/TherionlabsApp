# TherionLabs – Tu Admisión

Aplicación móvil Android desarrollada para apoyar el proceso de captación, registro y seguimiento de potenciales postulantes a una institución de educación superior. El sistema permite que los usuarios registren sus datos y solicitudes académicas, mientras que el personal administrativo puede consultar y gestionar la información centralizada.

El proyecto integra una aplicación Android, almacenamiento local, dos microservicios REST desarrollados con Spring Boot y una API externa para consultar los feriados de Chile.

---

## 1. Información del proyecto

| Elemento | Descripción |
|---|---|
| Nombre | TherionLabs – Tu Admisión |
| Tipo | Aplicación móvil Android |
| Asignatura | DSY1105 – Desarrollo de Aplicaciones Móviles |
| Integrantes | Juan Roldan y Denirson Moya |
| Lenguaje Android | Kotlin |
| Interfaz | Jetpack Compose y Material 3 |
| Backend | Java y Spring Boot |
| Persistencia Android | Room |
| Persistencia backend | H2 |
| Comunicación | API REST mediante Retrofit |
| Servicios externos | Nager.Date |

## 2. Problema y solución propuesta

### Problema identificado

Los procesos de captación y seguimiento de potenciales estudiantes pueden presentar dificultades cuando la información se registra de forma manual o queda distribuida en distintos medios. Esto puede provocar duplicidad de datos, pérdida de antecedentes, demoras en la consulta de postulaciones y poca visibilidad del estado de cada solicitud.

Además, los equipos de captación necesitan una forma práctica de registrar prospectos durante sus actividades, incluso cuando la conectividad no está disponible de manera estable.

### Solución que entrega TherionLabs

TherionLabs propone una solución móvil que centraliza el registro y seguimiento de prospectos y postulaciones académicas. La aplicación permite:

- Registrar usuarios y acceder a la aplicación.
- Completar formularios con datos personales y académicos.
- Registrar una postulación a una carrera y modalidad.
- Adjuntar una fotografía del postulante.
- Consultar el estado de las postulaciones.
- Mantener información en el dispositivo mediante Room.
- Comunicarse con microservicios para crear, consultar, actualizar y administrar usuarios y postulaciones.
- Consultar feriados públicos de Chile mediante un servicio externo.
- Entregar al administrador herramientas para revisar registros y consultar información del servidor.
- Exportar información de registros a formato CSV.

De esta manera, se busca mejorar la organización de los datos, facilitar el trabajo de captación y permitir un seguimiento más ordenado de las solicitudes académicas.

## 3. Funcionalidades principales

### Módulo de usuario y postulante

- Registro e inicio de sesión.
- Validación de los datos ingresados.
- Visualización y administración de información de la cuenta.
- Completar y enviar postulaciones académicas.
- Selección de carrera y modalidad.
- Captura o adjunto de fotografía.
- Consulta y seguimiento del estado de las postulaciones.

### Módulo de administración

- Acceso al panel administrativo.
- Consulta de usuarios y postulaciones.
- Revisión de registros almacenados en los servicios.
- Gestión de postulaciones y actualización de su estado.
- Exportación de información a CSV.

### Almacenamiento y servicios

- Base de datos local Room para persistencia en el dispositivo.
- Microservicio de usuarios para gestionar información de usuarios.
- Microservicio de postulaciones para gestionar solicitudes y fotografías.
- Consulta de feriados de Chile mediante Nager.Date.

## 4. Arquitectura y funcionamiento general

El proyecto está organizado en tres partes principales:

1. **Aplicación Android:** contiene las pantallas, validaciones, ViewModels, repositorios y acceso a la base de datos local.
2. **Backend:** contiene dos microservicios independientes desarrollados con Spring Boot: usuarios y postulaciones.
3. **Servicios externos:** Nager.Date entrega información de feriados públicos de Chile.

La aplicación utiliza Retrofit para realizar solicitudes HTTP a los microservicios y a la API externa. Room permite conservar información localmente en el dispositivo. Los microservicios utilizan bases de datos H2 para persistir la información del servidor.

### Diagrama de funcionamiento

El siguiente diagrama representa el flujo general entre los tipos de usuario, la aplicación Android, el almacenamiento local y los servicios backend/externos.

```mermaid
flowchart TD
    A[Usuario / Postulante] --> B[Aplicación Android]
    C[Administrador] --> B

    B --> D[Interfaz Jetpack Compose]
    D --> E[Validaciones y ViewModels]
    E --> F[Repositorios]

    F <--> G[(Room - Base de datos local)]
    F --> H[Retrofit - API REST]

    H <--> I[Microservicio de usuarios<br/>Spring Boot :8081]
    H <--> J[Microservicio de postulaciones<br/>Spring Boot :8082]
    H --> K[API Nager.Date]

    I <--> L[(Base de datos H2<br/>Usuarios)]
    J <--> M[(Base de datos H2<br/>Postulaciones)]
    J --> N[Almacenamiento de fotografías]

    K --> O[Feriados públicos de Chile]

    I --> P[Respuesta al dispositivo]
    J --> P
    K --> P
    P --> B
```

### Flujo básico de una postulación

```mermaid
sequenceDiagram
    actor Postulante
    participant App as Aplicación Android
    participant Room as Room local
    participant API as Microservicio de postulaciones
    participant DB as Base de datos H2

    Postulante->>App: Completa el formulario
    App->>App: Valida los datos
    App->>Room: Conserva la información local
    App->>API: Envía la solicitud mediante REST
    API->>DB: Registra la postulación
    DB-->>API: Confirma el registro
    API-->>App: Devuelve los datos de la postulación
    App-->>Postulante: Muestra el resultado y estado
```



## 5. Flujos de navegación

Esta sección describe los recorridos principales que realizan los distintos perfiles dentro de **Tu Admisión**. Los diagramas resumen la navegación funcional entre las pantallas y las acciones documentadas en el proyecto.

### 5.1 Flujo de acceso

El usuario ingresa a la aplicación y puede acceder mediante su cuenta o dirigirse al registro para crear una nueva.

```mermaid
flowchart TD
    A[Inicio de la aplicación] --> B[Acceso / Login]
    B --> C{¿Tiene una cuenta?}
    C -->|Sí| D[Ingresar credenciales]
    C -->|No| E[Registro de usuario]
    E --> D
    D --> F[Acceso al módulo correspondiente]
```

### 5.2 Flujo del postulante

El postulante accede a su panel para completar una solicitud académica, seleccionar una carrera y modalidad, adjuntar una fotografía y consultar el estado de su postulación.

```mermaid
flowchart TD
    A[Login] --> B[Panel del estudiante]
    B --> C[Formulario de postulación]
    C --> D[Ingresar datos personales y académicos]
    D --> E[Seleccionar carrera y modalidad]
    E --> F[Adjuntar fotografía]
    F --> G[Validar y enviar postulación]
    G --> H[Consultar estado de la solicitud]
    H --> B
```

### 5.3 Flujo de cuenta y consulta de feriados

Desde el módulo del estudiante también se puede acceder a la información de la cuenta y a la consulta de feriados públicos de Chile.

```mermaid
flowchart TD
    A[Panel del estudiante] --> B[Mi cuenta]
    B --> C[Consultar información de la cuenta]
    C --> A
    A --> D[Feriados]
    D --> E[Consultar feriados de Chile]
    E --> A
```

### 5.4 Flujo de captación de prospectos

El personal de captación utiliza el formulario correspondiente para registrar los antecedentes de un potencial postulante.

```mermaid
flowchart TD
    A[Acceso al módulo de captación] --> B[Registro de captador]
    B --> C[Formulario de prospecto]
    C --> D[Ingresar datos del potencial postulante]
    D --> E[Validar y guardar información]
    E --> F[Registro disponible para consulta administrativa]
```

### 5.5 Flujo administrativo

El administrador accede al panel para consultar usuarios y postulaciones, revisar los registros disponibles, actualizar estados y exportar información.

```mermaid
flowchart TD
    A[Acceso administrador] --> B[Panel administrativo]
    B --> C[Consultar usuarios y prospectos]
    B --> D[Consultar postulaciones]
    D --> E[Revisar solicitud]
    E --> F[Actualizar estado]
    B --> G[Exportar registros a CSV]
```

## 6. Estructura del proyecto

La siguiente estructura resume los directorios y archivos principales del repositorio. Se omiten carpetas generadas automáticamente por Gradle y Android Studio, como `.gradle/` y `build/`.

```text
TherionlabsApp-master/
│
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/dsy1105/therionlabsapp/
│       │   │   ├── MainActivity.kt
│       │   │   ├── AplicacionUniversidad.kt
│       │   │   │
│       │   │   ├── api/
│       │   │   │   └── ApiCliente.kt
│       │   │   │
│       │   │   ├── datos/
│       │   │   │   ├── AccesoAdmin.kt
│       │   │   │   ├── BaseDatosApp.kt
│       │   │   │   ├── FuncionesDocumento.kt
│       │   │   │   ├── ProspectoDao.kt
│       │   │   │   ├── ProspectoEntidad.kt
│       │   │   │   ├── ProspectoRepositorio.kt
│       │   │   │   ├── SeguridadClave.kt
│       │   │   │   ├── UsuarioDao.kt
│       │   │   │   ├── UsuarioEntidad.kt
│       │   │   │   └── UsuarioRepositorio.kt
│       │   │   │
│       │   │   ├── interfaz/
│       │   │   │   ├── ComponentesComunes.kt
│       │   │   │   ├── CrearUsuario.kt
│       │   │   │   ├── FotoPostulante.kt
│       │   │   │   ├── PantallaAccesoUsuario.kt
│       │   │   │   ├── PantallaFeriados.kt
│       │   │   │   ├── PantallaFormulario.kt
│       │   │   │   ├── PantallaInicio.kt
│       │   │   │   ├── PantallaLogin.kt
│       │   │   │   ├── PantallaMiCuenta.kt
│       │   │   │   ├── PantallaPanelEstudiante.kt
│       │   │   │   ├── PantallaRegistro.kt
│       │   │   │   ├── PantallaRegistroCaptador.kt
│       │   │   │   ├── ProspecctoViewModel.kt
│       │   │   │   ├── ReglasPostulacion.kt
│       │   │   │   ├── UsuarioViewModel.kt
│       │   │   │   └── Validaciones.kt
│       │   │   │
│       │   │   ├── interfazAdmin/
│       │   │   │   ├── InterfazAdmin.kt
│       │   │   │   ├── ListadoMaestroProspectos.kt
│       │   │   │   ├── PanelAdministrativo.kt
│       │   │   │   ├── PantallaAdmin.kt
│       │   │   │   └── PantallaServidor.kt
│       │   │   │
│       │   │   └── ui/theme/
│       │   │       ├── Color.kt
│       │   │       ├── Theme.kt
│       │   │       └── Type.kt
│       │   │
│       │   └── res/
│       │       ├── drawable/
│       │       ├── mipmap-*/
│       │       ├── values/
│       │       └── xml/
│       │
│       ├── test/
│       │   └── java/com/dsy1105/therionlabsapp/
│       │       ├── datos/
│       │       └── interfaz/
│       │
│       └── androidTest/
│           └── java/com/dsy1105/therionlabsapp/
│
├── backend/
│   ├── usuarios-service/
│   │   ├── pom.xml
│   │   └── src/
│   │       ├── main/java/cl/therionlabs/usuarios/
│   │       │   ├── UsuariosApplication.java
│   │       │   ├── controller/UsuarioController.java
│   │       │   ├── model/Usuario.java
│   │       │   └── repository/UsuarioRepository.java
│   │       ├── main/resources/application.properties
│   │       └── test/
│   │
│   └── postulaciones-service/
│       ├── pom.xml
│       └── src/
│           ├── main/java/cl/therionlabs/postulaciones/
│           │   ├── PostulacionesApplication.java
│           │   ├── controller/PostulacionController.java
│           │   ├── model/Postulacion.java
│           │   └── repository/PostulacionRepository.java
│           ├── main/resources/application.properties
│           └── test/
│
├── gradle/
├── gradlew
├── gradlew.bat
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── PRUEBAS_Y_DIAGNOSTICO.md
└── README.md
```

### Responsabilidad de los módulos Android

| Carpeta | Responsabilidad |
|---|---|
| `api/` | Configuración de Retrofit y definición de las interfaces para consumir los servicios REST. |
| `datos/` | Base de datos Room, entidades, DAO, repositorios y utilidades de persistencia/documentos. |
| `interfaz/` | Pantallas del usuario, formularios, validaciones y ViewModels. |
| `interfazAdmin/` | Pantallas y herramientas del panel administrativo. |
| `ui/theme/` | Colores, tipografía y tema visual de Jetpack Compose. |

### Responsabilidad del backend

| Microservicio | Responsabilidad |
|---|---|
| `usuarios-service` | Exponer operaciones REST para registrar, listar, consultar, actualizar y eliminar usuarios. |
| `postulaciones-service` | Exponer operaciones REST para crear, listar, consultar, actualizar, cambiar el estado y gestionar fotografías de postulaciones. |

Cada microservicio separa sus responsabilidades en `controller`, `model` y `repository`.

## 7. Tecnologías y herramientas

| Tecnología | Uso en el proyecto |
|---|---|
| Kotlin | Desarrollo de la aplicación Android. |
| Jetpack Compose | Construcción de las interfaces de usuario. |
| Material 3 | Componentes y lineamientos visuales. |
| Room | Persistencia local en Android. |
| ViewModel | Administración del estado y lógica asociada a las pantallas. |
| Retrofit | Consumo de servicios REST desde Android. |
| OkHttp | Cliente HTTP utilizado por Retrofit. |
| Java 17 | Desarrollo de los microservicios. |
| Spring Boot | Construcción de los servicios backend. |
| Spring Data JPA | Acceso a datos desde los microservicios. |
| H2 | Base de datos utilizada por los microservicios. |
| Maven | Gestión y construcción de los microservicios. |
| JUnit y MockK | Pruebas automatizadas del proyecto. |
| JaCoCo | Generación y verificación de cobertura de pruebas. |
| AWS EC2 | Entorno de despliegue de los microservicios. |

## 8. Endpoints de los microservicios

Las siguientes direcciones corresponden a las configuradas actualmente en `ApiCliente.kt`.

### 7.1 Microservicio de usuarios

**Base URL:** `http://107.21.117.137:8081/`

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/usuarios` | Lista los usuarios. |
| GET | `/api/usuarios/{id}` | Consulta un usuario por su identificador. |
| GET | `/api/usuarios/correo/{correo}` | Busca un usuario por correo. |
| POST | `/api/usuarios` | Registra un usuario. |
| PUT | `/api/usuarios/{id}` | Actualiza un usuario. |
| DELETE | `/api/usuarios/{id}` | Elimina un usuario. |

### 7.2 Microservicio de postulaciones

**Base URL:** `http://107.21.117.137:8082/`

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/postulaciones` | Lista las postulaciones. |
| GET | `/api/postulaciones/usuario/{id}` | Lista las postulaciones asociadas a un usuario. |
| POST | `/api/postulaciones` | Crea una postulación. |
| PUT | `/api/postulaciones/{id}` | Actualiza una postulación. |
| PUT | `/api/postulaciones/{id}/estado` | Actualiza el estado de una postulación. |
| POST | `/api/postulaciones/{id}/foto` | Sube la fotografía (multipart, campo `foto`). |
| GET | `/api/postulaciones/{id}/foto` | Recupera la fotografía. |
| DELETE | `/api/postulaciones/{id}` | Elimina una postulación. |

### 7.3 API externa: Nager.Date

Se utiliza para consultar los feriados públicos de Chile según el año solicitado.

```http
GET https://date.nager.at/api/v3/PublicHolidays/{anio}/CL
```

## 9. Almacenamiento de datos

El proyecto utiliza dos niveles de persistencia:

- **Room en Android:** almacena información local en el dispositivo mediante entidades, DAO y repositorios.
- **H2 en el backend:** cada microservicio utiliza su propia base de datos H2 en modo archivo.

Configuración de los servicios:

| Servicio | Puerto | Base de datos |
|---|---:|---|
| Usuarios | 8081 | `./datos/usuarios` |
| Postulaciones | 8082 | `./datos/postulaciones` |

El microservicio de postulaciones guarda las fotografías en el directorio `./datos/fotos`.

## 10. Requisitos previos

Para trabajar con el proyecto se requiere:

- Android Studio y Android SDK.
- JDK 17.
- Gradle Wrapper incluido en el repositorio.
- Maven para compilar y ejecutar los microservicios.
- Un emulador Android o dispositivo físico.
- Conectividad de red para consumir los microservicios y Nager.Date.

La configuración Android del proyecto declara `minSdk 24`, `targetSdk 37` y `compileSdk 37` (minor API level 1).

## 11. Pasos para ejecutar el proyecto

### 10.1 Aplicación Android

1. Clonar o descargar el repositorio.
2. Abrir la carpeta raíz `TherionlabsApp-master` desde Android Studio.
3. Esperar a que finalice la sincronización de Gradle.
4. Revisar las direcciones de los servicios en:

   `app/src/main/java/com/dsy1105/therionlabsapp/api/ApiCliente.kt`

5. Iniciar un emulador o conectar un dispositivo Android.
6. Seleccionar la configuración `app` y presionar **Run**.

### 10.2 Microservicio de usuarios

Desde la raíz del repositorio:

```bash
cd backend/usuarios-service
mvn clean package
mvn spring-boot:run
```

El servicio queda configurado para utilizar el puerto `8081`.

### 10.3 Microservicio de postulaciones

En otra terminal, desde la raíz del repositorio:

```bash
cd backend/postulaciones-service
mvn clean package
mvn spring-boot:run
```

El servicio queda configurado para utilizar el puerto `8082`.

### 10.4 Ejecución en AWS EC2

Los microservicios pueden desplegarse en una instancia EC2. Para el despliegue se debe:

1. Instalar Java 17 y Maven en la instancia.
2. Copiar el código o los archivos JAR de ambos microservicios.
3. Configurar el acceso de red para los puertos `8081` y `8082`, limitando el origen según las necesidades del entorno.
4. Compilar cada servicio con Maven y ejecutarlo con Java.
5. Confirmar que las direcciones configuradas en `ApiCliente.kt` apunten al servidor correspondiente.

Ejemplo de ejecución mediante JAR:

```bash
# Dentro de backend/usuarios-service
mvn clean package
java -jar target/usuarios-service-1.0.0.jar
```

```bash
# Dentro de backend/postulaciones-service
mvn clean package
java -jar target/postulaciones-service-1.0.0.jar
```


## 12. Pruebas y cobertura

El repositorio incluye pruebas unitarias para componentes de la aplicación Android y pruebas para los controladores de ambos microservicios.

Para ejecutar las pruebas unitarias Android desde la raíz del proyecto:

```bash
# Windows
.\gradlew.bat testDebugUnitTest

# macOS / Linux
./gradlew testDebugUnitTest
```

Para ejecutar las pruebas de cada microservicio:

```bash
cd backend/usuarios-service
mvn test
```

```bash
cd backend/postulaciones-service
mvn test
```

Para generar el reporte de cobertura de la lógica Android:

```bash
# Windows
.\gradlew.bat :app:reporteCoberturaLogica
```

El reporte HTML se genera en:

`app/build/reports/jacoco/logica/index.html`

El proyecto también define la tarea `verificar80Logica`, que comprueba una cobertura mínima de instrucciones del 80 % para las clases de lógica configuradas. Consulta `PRUEBAS_Y_DIAGNOSTICO.md` para información complementaria.

## 13. Generación del APK firmado

Para generar una versión de distribución desde Android Studio:

1. Abrir el proyecto.
2. Seleccionar **Build > Generate Signed Bundle / APK**.
3. Elegir **APK**.
4. Crear o seleccionar el almacén de claves (`.jks`).
5. Seleccionar la variante `release`.
6. Completar el proceso y ubicar el APK generado en la carpeta de salida indicada por Android Studio.

### Evidencias del proceso

Guarda las imágenes en `docs/images/` con estos nombres para que se visualicen correctamente en GitHub:

**12.1 Creación del almacén de claves**

![Creación del almacén de claves](docs/images/firma.jpeg)

**12.2 Selección de la llave y variante Release**

![Selección de la llave y variante Release](docs/images/apkrelease.jpeg)

**12.3 APK y archivo de salida generado**

![APK generado](docs/images/apkYjson.jpeg)


## 14. Documentación complementaria

- `PRUEBAS_Y_DIAGNOSTICO.md`: contiene información adicional para ejecutar pruebas y revisar aspectos de diagnóstico del proyecto.

## 15. Estado y alcance

Este repositorio contiene el código de la aplicación Android, los dos microservicios Spring Boot y las pruebas automatizadas incluidas en el proyecto. La ejecución completa requiere configurar correctamente el entorno Android, las dependencias Java/Maven, la conectividad y las direcciones de los servicios.

---

**TherionLabs – Tu Admisión**  
Proyecto desarrollado por Juan Roldan y Denirson Moya.
