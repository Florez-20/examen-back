# Examen Backend II – Correcciones, Configuración y Documentación

Este documento resume todo el proceso realizado para corregir el proyecto, convertir el build system a Maven, configurar la base de datos develop_db y dejar el sistema listo para compilar y ejecutarse.

## 1) Descripción del proyecto
Aplicación básica de Spring Boot (Java 17) con capa de modelos (JPA) que gestiona Usuarios, Docentes y Cursos. Incluye relaciones:
- Usuario 1—1 Docente
- Docente 1—N Curso(s)

El objetivo fue corregir errores en las entidades JPA, configurar la conexión a la base de datos relacional y dejar documentado el proceso.

## 2) Conversión del proyecto: de Gradle a Maven
El proyecto original estaba en Gradle y se migró a Maven.

Archivos eliminados (Gradle):
- build.gradle
- settings.gradle
- gradlew, gradlew.bat
- directorios gradle/ y .gradle/

Archivo creado (Maven):
- pom.xml

Dependencias principales en pom.xml:
- spring-boot-starter-data-jpa
- spring-boot-starter-web
- spring-boot-devtools (opcional, runtime)
- h2 (runtime)
- mysql-connector-j (runtime)
- spring-boot-starter-test (test)
- junit-platform-launcher (test)

Java: 17
Spring Boot: 3.5.4

## 3) Correcciones realizadas en la capa de modelos
Paquetes:
- com.example.Examen1Back2.modelos
- com.example.Examen1Back2.ayudas (enums)

### 3.1) Nuevo paquete y enums
Se creó el paquete ayudas con:
- TipoUsuario.java (Docente, Empleado, Junta_Directiva, Estudiante, Otros)
- Especialidad.java (Derecho, Ingenieria, Desarrollo, Electrónica, Idiomas_Inglés, Idiomas_Frances)

### 3.2) Usuario.java
Archivo: src/main/java/com/example/Examen1Back2/modelos/Usuario.java

Problemas detectados originalmente y soluciones:
- @Entity mal escrita (@Entit) → Corregido a @Entity
- @GeneratedValue incompleto → Corregido a strategy = GenerationType.IDENTITY
- @Column mal escrito (@Colun) → Corregido a @Column
- Falta de enum TipoUsuario → Se agregó y se anotó con @Enumerated(EnumType.STRING)
- Falta de getters/setters → Se implementaron todos
- Relación 1—1 con Docente:
  - Se corrigió la referencia JSON: @JsonBackReference(value = "docente-usuario")
  - Estructura final: Usuario es el lado inverso con mappedBy = "usuario" definido en Docente

Estado final (campos principales):
- id (Integer, @Id, @GeneratedValue)
- nombre (String, @Column)
- correoElectronico (String, @Column unique)
- contraseña (String, @Column)
- telefono (String, @Column)
- tipoUsuario (TipoUsuario, @Enumerated STRING)
- docente (Docente, @OneToOne(mappedBy = "usuario"), @JsonBackReference("docente-usuario"))

### 3.3) Docente.java
Archivo: src/main/java/com/example/Examen1Back2/modelos/Docente.java

Problemas detectados y soluciones:
- @Entity mal escrita originalmente → Corregida
- Faltaba @Id en su momento → Añadido junto a @GeneratedValue(strategy = IDENTITY)
- Especialidad como enum → Definida con @Enumerated(EnumType.STRING)
- Relación 1—N con Curso:
  - Error: uso simultáneo de @OneToMany(mappedBy = "docente") con @JoinColumn (contradictorio) y tipo singular Curso
  - Solución: eliminar @JoinColumn en el lado @OneToMany y usar tipo List<Curso>
  - Anotación JSON: @JsonManagedReference("docente-curso")
- Relación 1—1 con Usuario:
  - Error: @OneToOne(mappedBy = "docente") y @JoinColumn juntos (inconsistente con Usuario)
  - Solución: Docente es el dueño de la relación 1—1
    - @OneToOne
    - @JoinColumn(name = "fk_usuario", referencedColumnName = "id")
    - @JsonManagedReference("docente-usuario")

Estado final (campos principales):
- id (Integer, @Id, @GeneratedValue)
- especialidad (Especialidad, @Enumerated STRING)
- cursos (List<Curso>, @OneToMany(mappedBy = "docente"), @JsonManagedReference("docente-curso"))
- usuario (Usuario, @OneToOne + @JoinColumn, @JsonManagedReference("docente-usuario"))

### 3.4) Curso.java
Archivo: src/main/java/com/example/Examen1Back2/modelos/Curso.java

Problemas detectados y soluciones:
- @Id mal escrita originalmente (@I), @GeneratedValue mal escrita (@Ge) → Corregidas
- Falta de ; en declaración de campos → Corregido
- Relación con Docente mal anotada como @OneToMany → Corregido a @ManyToOne
- @JoinColumn con FK correcta a Docente → @JoinColumn(name = "fk_docente", referencedColumnName = "id")
- Anotación JSON: @JsonBackReference("docente-curso")
- Getters/setters completos

Estado final (campos principales):
- id (Integer, @Id, @GeneratedValue)
- nombre (String, @Column)
- docente (Docente, @ManyToOne, @JoinColumn, @JsonBackReference("docente-curso"))

## 4) Configuración de base de datos
Archivo: src/main/resources/application.properties

Configuración usada (MySQL):
```
spring.application.name=Examen1Back2
spring.datasource.url = jdbc:mysql://localhost/develop_db
spring.datasource.username = root
spring.datasource.password =
spring.jpa.hibernate.ddl-auto = create
```

Notas:
- La base de datos debe existir localmente con el nombre develop_db
- Usuario y password deben ajustarse según tu entorno local
- Para entornos de desarrollo se puede usar `ddl-auto=create` (recrea tablas). En producción usar `validate` o `update` según estrategia de migraciones (Flyway/Liquibase)

### 4.1) Creación de la base de datos
MySQL (ejemplo):
```
CREATE DATABASE develop_db CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

PostgreSQL (alternativa):
```
CREATE DATABASE develop_db;
```
Y ajustar application.properties para PostgreSQL:
```
spring.datasource.url=jdbc:postgresql://localhost:5432/develop_db
spring.datasource.username=postgres
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

## 5) Cómo compilar y ejecutar
El proyecto ahora usa Maven.

- Compilar:
```
mvn clean package
```

- Ejecutar:
```
mvn spring-boot:run
```

o con el jar generado (target/Examen1Back2-0.0.1-SNAPSHOT.jar):
```
java -jar target/Examen1Back2-0.0.1-SNAPSHOT.jar
```

Requisitos:
- Java 17 instalado y en PATH
- Maven instalado y en PATH
- Base de datos develop_db creada

## 6) Versionamiento con Git y GitHub
Ejemplo de commits significativos realizados (recomendación):
- chore: migrate build from Gradle to Maven (add pom.xml, remove gradle files)
- fix(model): repair Usuario entity annotations and add getters/setters
- feat(model): add enums TipoUsuario and Especialidad
- fix(model): correct Docente mappings (OneToMany/List<Curso>, OneToOne owner)
- fix(model): correct Curso mapping to ManyToOne Docente
- feat(config): add datasource configuration for MySQL

Comandos típicos:
```
# crear rama de trabajo
git checkout -b fix/models-and-db

# agregar y commitear
git add .
git commit -m "fix(model): correct JPA annotations and relationships"

# subir a GitHub
git push -u origin fix/models-and-db

# (opcional) abrir PR desde GitHub
```


## 8) Estado final
- Proyecto compilable con Maven (pom.xml)
- Entidades JPA corregidas y relaciones establecidas correctamente
- Configuración de BD lista para ambiente local (MySQL por defecto)
- Documentación de cambios incluida en este README

