# Práctica guiada: API REST de una Liga Pokémon con JPA

Vamos a construir desde cero la API REST de una Liga Pokémon: entrenadores, sus Pokémon, gimnasios, combates e intercambios. El proyecto **irá creciendo**: en cada paso añadimos pocos conceptos nuevos de JPA o de API REST, siempre sobre lo que ya funciona.

Además, nuestra API será **cliente de otra API**: importaremos los datos de las especies (tipos, estadísticas, imagen) desde la API pública [PokeAPI](https://pokeapi.co/).

Antes de empezar, lee [De MVC a API REST](../conceptos/de-mvc-a-api-rest.md).

## Organización: dos fases

| Fase | Qué contiene | Objetivo |
|---|---|---|
| **FASE I. Fundamentos** (pasos 0–10) | Entidades y relaciones básicas, CRUD completo, errores, sesión y `@Transactional`, tests, consultas, seguridad con JWT y documentación | Una API REST completa y segura. Es lo imprescindible. |
| **FASE II. Avanzado** (pasos 11–16) | Rendimiento con JPA, consumir otra API, N:M con atributos, transacciones, informes y MySQL con Docker | Profundizar en JPA y en situaciones reales. |

Dentro de la Fase I, cuando aparece algo que se explica a fondo en la Fase II, lo verás marcado así:

> **AVANZADO.** Una explicación breve y el paso de la Fase II donde se resuelve. No hace falta dominarlo para seguir.

## Guion de la práctica

### FASE I. Fundamentos

| Paso | JPA | API REST |
|---|---|---|
| 0 | Proyecto con Spring Data JPA y H2 | — |
| 1 | Entidades y relación **1:N**: Entrenador → Pokémon | — |
| 2 | Relación **N:M**: Usuario ↔ Rol | — |
| 3 | `JpaRepository` | Primeros `GET`, DTO `record`, `ResponseEntity` y la sorpresa de devolver una entidad |
| 4 | Guardar, actualizar y borrar | Capturar, entrenar y liberar Pokémon: `POST`, `PUT`, `DELETE`, `@RequestBody`, `@Valid` |
| 5 | — | Errores con `@RestControllerAdvice` y `ProblemDetail` |
| 6 | `open-in-view=false`, `LazyInitializationException` y `@Transactional` | Refactorización: el mapper pasa al servicio, que recibe y devuelve DTO |
| 7 | Tests de repositorio | Tests del controlador con MockMvc |
| 8 | Consultas derivadas y `@Query` | Filtros con `@RequestParam`, paginación y ordenación |
| 9 | Usuario ↔ Entrenador (**1:1**) | Seguridad con **JWT**: login, roles y "mis Pokémon" |
| 10 | — | Documentación con Swagger/OpenAPI |

### FASE II. Avanzado

| Paso | JPA | API REST |
|---|---|---|
| 11 | Rendimiento: problema N+1, `JOIN FETCH`, `@EntityGraph` y *dirty checking* | — |
| 12 | La Pokédex: Especie ↔ Tipo (**N:M**) y Pokémon → Especie | **Consumir PokeAPI con `RestClient`** y guardar los datos en nuestra BD |
| 13 | Gimnasios y combates: **N:M con atributos** (entidad intermedia) | Reglas de negocio con 409 Conflict |
| 14 | **Transacciones**: intercambio de Pokémon entre entrenadores | `POST /api/v1/intercambios` |
| 15 | Informes con JPQL: `GROUP BY` y resultados en `record` | Ranking de la liga |
| 16 | De H2 a **MySQL con Docker Compose** sin tocar el código | — |

El modelo completo al final de la práctica:

```mermaid
erDiagram
    USUARIO }o--o{ ROL : tiene
    USUARIO ||--o| ENTRENADOR : es
    ENTRENADOR ||--o{ POKEMON : captura
    ESPECIE ||--o{ POKEMON : "es de"
    ESPECIE }o--o{ TIPO : tiene
    ENTRENADOR ||--o{ COMBATE : disputa
    GIMNASIO ||--o{ COMBATE : acoge
    INTERCAMBIO }o--|| POKEMON : entrega
    INTERCAMBIO }o--|| POKEMON : recibe
```

En la Fase I trabajamos solo con `ENTRENADOR`, `POKEMON`, `USUARIO` y `ROL`. El resto llega en la Fase II.

> **Sin internet también funciona.** PokeAPI solo se usa en el paso 12 para **importar** especies. Los datos base van siempre en `data.sql`, así que el proyecto arranca y se prueba sin conexión.

---

# FASE I. Fundamentos

## Paso 0. Crear el proyecto

Crea el proyecto con Spring Initializr desde IntelliJ:

| Campo | Valor |
|---|---|
| Name / Artifact | `liga-pokemon-api` |
| Group | `es.daw` |
| Package name | `es.daw.ligapokemon` |
| Java | 25 |
| Spring Boot | 4.2.x |

Dependencias: **Spring Web**, **Spring Data JPA**, **H2 Database**, **Validation** y **Lombok**.

> En Spring Boot 4, **Spring Web** añade al `pom.xml` el starter `spring-boot-starter-webmvc`. En tutoriales antiguos verás `spring-boot-starter-web`: es el nombre que tenía hasta Spring Boot 3.

Comprueba que en el `pom.xml` está la consola de H2. Desde Spring Boot 4 es un módulo aparte y, si Initializr no la ha añadido, hay que ponerla a mano:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-h2console</artifactId>
</dependency>
```

`application.properties`:

```properties
spring.application.name=liga-pokemon-api

# H2 en memoria
spring.datasource.url=jdbc:h2:mem:ligapokemon
spring.h2.console.enabled=true

# JPA
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Ejecutar data.sql después de que Hibernate cree las tablas
spring.jpa.defer-datasource-initialization=true
```

| Propiedad | Qué hace |
|---|---|
| `ddl-auto=create-drop` | Hibernate **crea las tablas a partir de las entidades** al arrancar y las borra al parar. Ya no escribimos `schema.sql`. |
| `show-sql` y `format_sql` | Muestran en consola el SQL que genera Hibernate. Lo vamos a mirar mucho. |
| `defer-datasource-initialization` | Sin ella, Spring ejecuta `data.sql` **antes** de que existan las tablas y falla. |

> **JDBC frente a JPA.** Con JDBC escribíamos nosotros las tablas (`schema.sql`) y cada consulta SQL. Con JPA describimos las clases y Hibernate genera las tablas y el SQL. Nosotros pensamos en **objetos**; Hibernate traduce a **tablas**.

Estructura de paquetes:

```
es.daw.ligapokemon
├── controller
├── service
├── repository
├── entity   ← antes model
├── dto
├── mapper
└── exception
```

> Con JDBC, nuestras clases de datos eran POJOs en `model`. Con JPA son **entidades** (`@Entity`): Hibernate las vincula a una tabla y gestiona su ciclo de vida. Por eso el paquete pasa a llamarse `entity`.

> Al arrancar verás en la consola un aviso (`WARN`) que menciona `spring.jpa.open-in-view`. No es un error: de momento lo dejamos como está. Lo explicamos en el paso 6.

---

## Paso 1. Relación 1:N: Entrenador → Pokémon

Un entrenador captura muchos Pokémon; cada Pokémon pertenece a un entrenador.

```mermaid
erDiagram
    ENTRENADOR ||--o{ POKEMON : captura
    ENTRENADOR {
        bigint id PK
        varchar nombre
        varchar ciudad
    }
    POKEMON {
        bigint id PK
        varchar especie
        varchar apodo
        int nivel
        date fecha_captura
        bigint entrenador_id FK
    }
```

> De momento, la especie es un simple texto (`'pikachu'`). En el paso 12 la convertiremos en una entidad con los datos de PokeAPI.

### 1.1. La entidad `Pokemon`: el lado "muchos"

```java
@Entity
@Table(name = "pokemon")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Pokemon {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String especie;

    @Column(length = 50)
    private String apodo;

    @Column(nullable = false)
    private Integer nivel;

    @Column(nullable = false)
    private LocalDate fechaCaptura;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "entrenador_id")
    private Entrenador entrenador;
}
```

| Anotación | Qué hace |
|---|---|
| `@Entity` | Esta clase se guarda en una tabla. |
| `@Id` + `@GeneratedValue(IDENTITY)` | Clave primaria autoincremental: la genera la base de datos. |
| `@Column` | Restricciones de la columna (`NOT NULL`, longitud...). Es opcional: sin ella, el campo se guarda igualmente. |
| `@ManyToOne` | Muchos Pokémon → un entrenador. En la tabla se convierte en la **clave ajena**. |
| `@JoinColumn(name = "entrenador_id")` | Nombre de la columna de la clave ajena. |

> Spring Boot convierte automáticamente los nombres de Java a SQL: el campo `fechaCaptura` se convierte en la columna `fecha_captura`.

### 1.2. La entidad `Entrenador`: el lado "uno"

```java
@Entity
@Table(name = "entrenador")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Entrenador {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String nombre;

    @Column(nullable = false, length = 50)
    private String ciudad;

    @OneToMany(mappedBy = "entrenador")
    @Builder.Default
    private List<Pokemon> pokemon = new ArrayList<>();
}
```

- `@OneToMany(mappedBy = "entrenador")`: un entrenador → muchos Pokémon. `mappedBy` dice: *"la clave ajena no está en mi tabla; búscala en el atributo `entrenador` de `Pokemon`"*.
- `@Builder.Default`: sin él, `Entrenador.builder().build()` deja la lista a `null` en vez de vacía.

**¿Quién manda en la relación?** En una 1:N, la clave ajena está en la tabla de los "muchos". Por eso `Pokemon` es el **lado propietario** (el que tiene `@JoinColumn`) y `Entrenador` es el **lado inverso** (el que tiene `mappedBy`).

| | `Pokemon` (propietario) | `Entrenador` (inverso) |
|---|---|---|
| Anotación | `@ManyToOne` + `@JoinColumn` | `@OneToMany(mappedBy = ...)` |
| En la tabla | Tiene la columna `entrenador_id` | No tiene ninguna columna para la relación |
| ¿Es obligatorio? | Sí | No: solo si queremos navegar del entrenador a sus Pokémon |

> **¿Por qué no `@Data`?** `@Data` genera `toString()`, `equals()` y `hashCode()` con **todos** los atributos. `Entrenador.toString()` llamaría al `toString()` de sus Pokémon, que llamarían al de su entrenador, que llamaría... hasta un `StackOverflowError`. En las entidades usamos `@Getter` y `@Setter`.

### 1.3. Arranca y mira la consola

Arranca la aplicación y busca en la consola el SQL que ha generado Hibernate. Verás algo así:

```sql
create table pokemon (
    id bigint generated by default as identity,
    especie varchar(50) not null,
    apodo varchar(50),
    nivel integer not null,
    fecha_captura date not null,
    entrenador_id bigint not null,
    primary key (id)
)
...
alter table if exists pokemon
   add constraint FK...
   foreign key (entrenador_id)
   references entrenador
```

**Pregunta:** ¿en qué tabla está la clave ajena? ¿Coincide con lo que dice la tabla del lado propietario?

### 1.4. Datos de prueba: `data.sql`

Crea `src/main/resources/data.sql`:

```sql
INSERT INTO entrenador (nombre, ciudad) VALUES ('Lucía', 'Pueblo Paleta');
INSERT INTO entrenador (nombre, ciudad) VALUES ('Mateo', 'Ciudad Celeste');
INSERT INTO entrenador (nombre, ciudad) VALUES ('Sara', 'Ciudad Plateada');
INSERT INTO entrenador (nombre, ciudad) VALUES ('Hugo', 'Ciudad Azulona');

INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('pikachu', 'Chispa', 25, '2026-09-15', 1);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('bulbasaur', NULL, 12, '2026-09-20', 1);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('charmander', 'Brasa', 18, '2026-10-02', 1);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('squirtle', 'Burbuja', 22, '2026-09-18', 2);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('psyduck', NULL, 15, '2026-10-10', 2);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('geodude', 'Roca', 20, '2026-09-25', 3);
INSERT INTO pokemon (especie, apodo, nivel, fecha_captura, entrenador_id) VALUES ('onix', NULL, 30, '2026-11-03', 3);
```

> **No escribimos los `id`.** Los genera la base de datos (1, 2, 3...) en el orden de los `INSERT`. Si los pusiéramos a mano, H2 no actualizaría su contador y el primer `POST` de la API fallaría con una clave duplicada.

- La especie va **en minúsculas**, tal y como la nombra PokeAPI. Lo aprovecharemos en el paso 12.
- Hugo no tiene Pokémon a propósito: lo usaremos cuando hagamos consultas.

### 1.5. Comprueba en la consola de H2

Abre http://localhost:8080/h2-console con la URL `jdbc:h2:mem:ligapokemon`, usuario `sa` y contraseña vacía.

```sql
SELECT e.nombre, p.especie, p.apodo, p.nivel
FROM entrenador e LEFT JOIN pokemon p ON p.entrenador_id = e.id;
```

---

## Paso 2. Relación N:M: Usuario ↔ Rol

Un usuario puede tener varios roles (el administrador también es usuario normal) y un rol lo tienen muchos usuarios. En la base de datos, una N:M necesita una **tabla intermedia**.

```mermaid
erDiagram
    USUARIO ||--o{ USUARIO_ROL : ""
    ROL ||--o{ USUARIO_ROL : ""
    USUARIO {
        bigint id PK
        varchar username
        varchar password
        boolean activo
    }
    USUARIO_ROL {
        bigint usuario_id FK
        bigint rol_id FK
    }
    ROL {
        bigint id PK
        varchar nombre
    }
```

En Java **no creamos una clase para `usuario_rol`**: es una tabla técnica sin datos propios. JPA la gestiona sola.

> De momento, `Usuario` y `Entrenador` no están relacionados. En el paso 9, con JWT, uniremos cada usuario con su entrenador para que cada uno vea solo **sus** Pokémon.

### 2.1. La entidad `Rol`

```java
@Entity
@Table(name = "rol")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@EqualsAndHashCode(onlyExplicitlyIncluded = true) // con la clave natural, nombre, que es única
public class Rol {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @EqualsAndHashCode.Include
    @Column(nullable = false, unique = true, length = 20)
    private String nombre;
}
```

`Rol` no sabe qué usuarios lo tienen: la relación es **unidireccional**. Nunca vamos a necesitar "dame los usuarios del rol ADMIN" desde Java, así que no añadimos esa lista.

### 2.2. La entidad `Usuario`

```java
@Entity
@Table(name = "usuario")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(nullable = false, length = 60)
    private String password;

    @Column(nullable = false)
    private boolean activo;

    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
            name = "usuario_rol",
            joinColumns = @JoinColumn(name = "usuario_id"),
            inverseJoinColumns = @JoinColumn(name = "rol_id"))
    @Builder.Default
    private Set<Rol> roles = new HashSet<>();
}
```

| Elemento | Qué hace |
|---|---|
| `@ManyToMany` | Muchos usuarios ↔ muchos roles. |
| `@JoinTable(name = "usuario_rol")` | Nombre de la tabla intermedia. |
| `joinColumns` | Columna que apunta a **esta** entidad (`usuario_id`). |
| `inverseJoinColumns` | Columna que apunta a **la otra** entidad (`rol_id`). |
| `Set` en vez de `List` | Un usuario no puede tener el mismo rol dos veces. |
| `fetch = FetchType.EAGER` | Al cargar un usuario se cargan **siempre** sus roles. Lo explicamos ahora. |

> Como `Usuario` tiene `@JoinTable`, es el **lado propietario** de la relación.

> `password` mide 60 porque guardaremos la contraseña cifrada con **BCrypt**, como en la práctica de Spring Security.

### 2.3. `LAZY` frente a `EAGER`

Cuando JPA carga una entidad, ¿carga también las relacionadas?

| | `LAZY` (perezosa) | `EAGER` (inmediata) |
|---|---|---|
| Cuándo carga la relación | Solo cuando se usa (`getPokemon()`) | Siempre, junto con la entidad |
| Ventaja | No carga datos que no se usan | Los datos están siempre disponibles |
| Riesgo | Puede fallar si se usa cuando ya no hay conexión con la BD (ver el aviso de abajo) | Cargar de más si la relación es grande |
| Por defecto en | `@OneToMany`, `@ManyToMany` | `@ManyToOne`, `@OneToOne` |

**Regla de clase:** por defecto, `LAZY`. Ponemos `EAGER` solo cuando la relación es pequeña y se necesita siempre:

- En `Pokemon`, ponemos `LAZY` en el entrenador aunque `@ManyToOne` sea `EAGER` por defecto: no siempre lo necesitamos.
- En `Usuario`, ponemos `EAGER` en los roles: son uno o dos, y cuando hagamos el login con JWT **siempre** los necesitaremos para saber qué puede hacer el usuario.

> Si se accede a una relación `LAZY` cuando la sesión de Hibernate ya se ha cerrado, salta una `LazyInitializationException`. De momento no la vas a ver, porque Spring Boot mantiene la sesión abierta hasta que termina la petición (es el aviso de `open-in-view` del paso 0). En el paso 6 lo desactivaremos, veremos qué se rompe y lo arreglaremos.

### 2.4. Datos de prueba

Añade al final de `data.sql`:

```sql
INSERT INTO rol (nombre) VALUES ('ADMIN');
INSERT INTO rol (nombre) VALUES ('USER');

-- Contraseña de todos los usuarios: 1234 (cifrada con BCrypt)
INSERT INTO usuario (username, password, activo) VALUES ('admin', '$2a$10$yDIgCIVCfk9/PHoHmNNEDeYDSXql0VTJFjktLD2y9sfoeIf8OWDj.', TRUE);
INSERT INTO usuario (username, password, activo) VALUES ('lucia', '$2a$10$0xgT51Zd9YLkfscuYXNzzOOPCVK5sXr/jxCyAYUswWUsbm/jdnAnO', TRUE);
INSERT INTO usuario (username, password, activo) VALUES ('mateo', '$2a$10$uVbra4G9YqE3ps2olcsqNeqnE7UsVDONcKVFuJg.z7RXD6butbt6i', TRUE);
INSERT INTO usuario (username, password, activo) VALUES ('hugo', '$2a$10$pvV5FaKUBTFlq7LAJDr4d.E/Glf5hriGEJfgoBQf1LxcmBkr1dgLS', FALSE);

-- admin tiene los dos roles; el resto, solo USER
INSERT INTO usuario_rol (usuario_id, rol_id) VALUES (1, 1);
INSERT INTO usuario_rol (usuario_id, rol_id) VALUES (1, 2);
INSERT INTO usuario_rol (usuario_id, rol_id) VALUES (2, 2);
INSERT INTO usuario_rol (usuario_id, rol_id) VALUES (3, 2);
INSERT INTO usuario_rol (usuario_id, rol_id) VALUES (4, 2);
```

Comprueba en la consola de H2 que Hibernate ha creado la tabla `usuario_rol` con su clave primaria compuesta y sus dos claves ajenas:

```sql
SELECT u.username, r.nombre
FROM usuario u
JOIN usuario_rol ur ON ur.usuario_id = u.id
JOIN rol r ON r.id = ur.rol_id;
```

**Pregunta:** cuando un entrenador se enfrente a un gimnasio, querremos guardar **la fecha y el resultado** del combate. ¿Podríamos hacerlo con una tabla intermedia como `usuario_rol`, sin una clase en Java? (Lo resolveremos en el paso 13.)

<details>
<summary>Ver respuesta</summary>

**No.** `usuario_rol` solo tiene las dos claves ajenas, y eso es lo único que sabe gestionar `@ManyToMany`. En cuanto la tabla intermedia necesita **columnas propias** (fecha, resultado...), deja de ser una tabla técnica y pasa a ser una **entidad**.

| | Sin datos propios | Con datos propios |
|---|---|---|
| Ejemplo | `usuario_rol` | `combate` (fecha, resultado) |
| Columnas | Solo las dos claves ajenas | Claves ajenas + campos propios |
| En Java | No hay clase: `@ManyToMany` + `@JoinTable` | Una `@Entity` con **dos `@ManyToOne`** |

```mermaid
erDiagram
    ENTRENADOR ||--o{ COMBATE : disputa
    GIMNASIO ||--o{ COMBATE : acoge
    COMBATE {
        bigint id PK
        date fecha
        varchar resultado
        bigint entrenador_id FK
        bigint gimnasio_id FK
    }
```

```java
@Entity
@Table(name = "combate")
public class Combate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private LocalDate fecha;
    private String resultado;

    @ManyToOne
    @JoinColumn(name = "entrenador_id")
    private Entrenador entrenador;

    @ManyToOne
    @JoinColumn(name = "gimnasio_id")
    private Gimnasio gimnasio;
}
```

Una N:M **con atributos** se convierte en **dos relaciones 1:N** que apuntan a la nueva entidad. Lo haremos en el paso 13.

</details>

### 2.5. Métodos *helper*: las relaciones se cambian desde la entidad

**El problema.** Imagina que queremos asignar un Pokémon a Lucía:

```java
lucia.getPokemon().add(pokemon);   // ✗ la clave ajena no se guarda
```

En Java, la lista de Lucía tiene el Pokémon. Pero `Entrenador` es el **lado inverso** (`mappedBy`): Hibernate lo ignora al guardar. Solo mira el **lado propietario**, `pokemon.getEntrenador()`, que sigue a `null`. Resultado: la columna `entrenador_id` no se rellena (y, como es `NOT NULL`, falla al guardar).

**La solución.** Un método en la entidad que actualiza **los dos lados** a la vez:

```java
// En Entrenador
public void addPokemon(Pokemon pokemon) {
    pokemon.setEntrenador(this);    // lado propietario: esto es lo que se guarda
    this.pokemon.add(pokemon);      // lado inverso: para que Java esté sincronizado
}

public void removePokemon(Pokemon pokemon) {
    this.pokemon.remove(pokemon);
    pokemon.setEntrenador(null);
}
```

> Como el entrenador es obligatorio, un Pokémon que se quita de un entrenador tiene que pasar a otro (intercambio) o borrarse (liberar).

En `Usuario` la relación es unidireccional, así que no hay dos lados que sincronizar, pero hacemos lo mismo para no manipular el `Set` desde fuera:

```java
// En Usuario
public void addRol(Rol rol) {
    this.roles.add(rol);
}

public void removeRol(Rol rol) {
    this.roles.remove(rol);
}
```

**Regla de clase:** las relaciones se modifican **siempre con los *helpers***, nunca con `getPokemon().add(...)` ni `getRoles().add(...)`.

> Usamos `removeRol` y no `deleteRol`: no borra el rol de la BD, solo lo desvincula del usuario.

---

## Paso 3. Los primeros `GET` de la API

### 3.1. Repositorios: adiós a la implementación JDBC

Con JDBC teníamos una **interfaz** y una **implementación** con todo el SQL. Con Spring Data JPA solo escribimos la interfaz: **Spring genera la implementación al arrancar**.

```java
public interface EntrenadorRepository extends JpaRepository<Entrenador, Long> {
}

public interface PokemonRepository extends JpaRepository<Pokemon, Long> {
}

public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

    Optional<Usuario> findByUsername(String username);
}
```

`JpaRepository<Entrenador, Long>` (entidad y tipo del id) ya trae `findAll()`, `findById()`, `save()`, `deleteById()`, `existsById()`, `count()`...

`findByUsername` no tiene implementación: Spring **lee el nombre del método** y genera la consulta (`... WHERE username = ?`). Son las **consultas derivadas**, y las veremos a fondo en el paso 8.

| | JDBC (UT02) | Spring Data JPA |
|---|---|---|
| Qué escribimos | Interfaz + implementación con SQL | Solo la interfaz |
| CRUD básico | Lo programamos nosotros | Heredado de `JpaRepository` |
| Consultas sencillas | SQL a mano | Por el nombre del método |
| `GenericRepository<T, ID>` | Lo creamos nosotros | Es `JpaRepository<T, ID>` |

### 3.2. La excepción de recurso no encontrado

```java
public class RecursoNoEncontradoException extends RuntimeException {

    public RecursoNoEncontradoException(String mensaje) {
        super(mensaje);
    }
}
```

### 3.3. Servicios

```java
@Service
@RequiredArgsConstructor
public class PokemonService {

    private final PokemonRepository pokemonRepository;

    public List<Pokemon> listar() {
        return pokemonRepository.findAll();
    }

    public Pokemon buscarPorId(Long id) {
        return pokemonRepository.findById(id)
                .orElseThrow(() -> new RecursoNoEncontradoException("No existe el Pokémon con id " + id));
    }
}

@Service
@RequiredArgsConstructor
public class EntrenadorService {

    private final EntrenadorRepository entrenadorRepository;

    public List<Entrenador> listar() {
        return entrenadorRepository.findAll();
    }
}
```

> `findById` devuelve un `Optional`: puede que el id no exista. `orElseThrow` devuelve el objeto si existe y, si no, lanza la excepción.

### 3.4. `ResponseEntity`: la respuesta HTTP completa

Un `ResponseEntity<T>` representa la **respuesta HTTP entera**: el código de estado, las cabeceras y el cuerpo (`T`).

```java
return ResponseEntity.ok(datos);                    // 200 OK con los datos en el cuerpo
return ResponseEntity.created(uri).body(datos);     // 201 Created + cabecera Location (paso 4)
return ResponseEntity.noContent().build();          // 204 No Content, sin cuerpo (paso 4)
```

> **Convención de esta práctica.** `ResponseEntity` **no es obligatorio**: si un método devuelve directamente el DTO, Spring responde 200 OK (como en los ejemplos de [De MVC a API REST](../conceptos/de-mvc-a-api-rest.md)). Aun así, en esta práctica **todos los endpoints devuelven `ResponseEntity`**, para que el código de estado se vea siempre en el propio método y todos los controladores sigan el mismo patrón.
>
> Los errores 404 (Not Found), 400 (Bad Request), 409 (Conflict)... **no** se devuelven con `ResponseEntity` desde el controlador: se lanza una excepción y la gestiona un manejador centralizado (paso 5).

### 3.5. Primera sorpresa: devolver la entidad

Vamos a hacerlo **mal a propósito**. Crea este controlador:

```java
@RestController
@RequestMapping("/api/v1/entrenadores")
@RequiredArgsConstructor
public class EntrenadorRestController {

    private final EntrenadorService entrenadorService;

    @GetMapping
    public ResponseEntity<List<Entrenador>> listar() {     // ← devolvemos la entidad
        return ResponseEntity.ok(entrenadorService.listar());
    }
}
```

Abre http://localhost:8080/api/v1/entrenadores en el navegador.

**¿Qué ha pasado?** Fíjate en el JSON (si llega a mostrarse) y en el error de la consola.

1. Jackson convierte un objeto a JSON llamando a **todos sus getters**: cada `getX()` público se convierte en un campo `"x"` del JSON.
2. `@Getter` de Lombok genera `getPokemon()` en `Entrenador` y `getEntrenador()` en `Pokemon`. Jackson los llama todos.
3. Como la relación es **bidireccional**, los getters forman un ciclo: entrenador → `getPokemon()` → cada Pokémon → `getEntrenador()` → el mismo entrenador → `getPokemon()`... sin fin. Es una **recursión infinita**.

> Es el mismo ciclo que provocaría un `toString()` generado con `@Data`, pero ahora lo recorre Jackson al generar el JSON.

> El mensaje de la consola puede no decir "recursión infinita". Jackson corta antes con un error del tipo `Document nesting depth (1001) exceeds the maximum allowed (1000)`: el JSON se ha anidado más de 1000 niveles. Es el mismo problema.

Hay soluciones con anotaciones de Jackson (`@JsonIgnore`, `@JsonManagedReference`...), pero mezclan el JSON con la entidad. Nosotros ya tenemos la solución de verdad: **la API devuelve DTO, nunca entidades**.

### 3.6. Los DTO de respuesta

```java
public record PokemonResponse(
        Long id,
        String especie,
        String apodo,
        Integer nivel,
        LocalDate fechaCaptura,
        String entrenador) {
}

public record EntrenadorResponse(
        Long id,
        String nombre,
        String ciudad,
        int numPokemon) {
}
```

El DTO corta la recursión: `PokemonResponse` lleva solo el **nombre** del entrenador, y `EntrenadorResponse` lleva solo **cuántos** Pokémon tiene.

> **Recordatorio: ¿por qué `record` para los DTO de la API?**
>
> Un `record` es una clase pensada solo para transportar datos. Java genera por nosotros los campos `private final`, el constructor con todos los campos, un método de acceso por campo (`especie()`, sin `get`) y `equals`, `hashCode` y `toString`. **No tiene setters.**
>
> - **Inmutable:** un DTO de respuesta es una "foto" de los datos; se crea, se convierte a JSON y se descarta.
> - **Corto:** sin Lombok ni getters; se ve de un vistazo qué publica la API.
> - **Jackson lo entiende en los dos sentidos:** lo convierte a JSON y lo crea desde JSON (sirve también para los `Request`).
>
> En Thymeleaf no sirve: el formulario necesita un objeto vacío que se rellena con setters. Por eso allí usamos una clase con Lombok.
>
> **Ojo con el orden:** el constructor es posicional. `especie` y `apodo` son los dos `String`: si se intercambian, compila y la API devuelve datos cruzados. Con muchos campos, añade `@Builder` al `record`: sigue siendo inmutable y cada valor va con su nombre.

### 3.7. Mappers

```java
@Component
public class PokemonMapper {

    public PokemonResponse toDto(Pokemon pokemon) {
        return new PokemonResponse(
                pokemon.getId(),
                pokemon.getEspecie(),
                pokemon.getApodo(),
                pokemon.getNivel(),
                pokemon.getFechaCaptura(),
                pokemon.getEntrenador().getNombre());
    }
}

@Component
public class EntrenadorMapper {

    public EntrenadorResponse toDto(Entrenador entrenador) {
        return new EntrenadorResponse(
                entrenador.getId(),
                entrenador.getNombre(),
                entrenador.getCiudad(),
                entrenador.getPokemon().size());
    }
}
```

### 3.8. Controladores

`EntrenadorRestController` y `PokemonRestController`:

```java
@RestController
@RequestMapping("/api/v1/entrenadores")
@RequiredArgsConstructor
public class EntrenadorRestController {

    private final EntrenadorService entrenadorService;
    private final EntrenadorMapper entrenadorMapper;

    @GetMapping
    public ResponseEntity<List<EntrenadorResponse>> listar() {
        List<EntrenadorResponse> respuesta = new ArrayList<>();
        for (Entrenador entrenador : entrenadorService.listar()) {
            respuesta.add(entrenadorMapper.toDto(entrenador));
        }
        return ResponseEntity.ok(respuesta);
    }
}

@RestController
@RequestMapping("/api/v1/pokemon")
@RequiredArgsConstructor
public class PokemonRestController {

    private final PokemonService pokemonService;
    private final PokemonMapper pokemonMapper;

    @GetMapping
    public ResponseEntity<List<PokemonResponse>> listar() {
        List<PokemonResponse> respuesta = new ArrayList<>();
        for (Pokemon pokemon : pokemonService.listar()) {
            respuesta.add(pokemonMapper.toDto(pokemon));
        }
        return ResponseEntity.ok(respuesta);
    }

    @GetMapping("/{id}")
    public ResponseEntity<PokemonResponse> buscar(@PathVariable Long id) {
        return ResponseEntity.ok(pokemonMapper.toDto(pokemonService.buscarPorId(id)));
    }
}
```

> **Versionamos la API desde el principio.** Todas las rutas empiezan por `/api/v1/`:
>
> ```java
> @RequestMapping("/api/v1/entrenadores")
> ```
>
> La versión es solo parte de la URL: no hace falta configuración. Si un día cambiamos la API de forma que rompa a los clientes que ya la usan (renombrar un campo del JSON, quitar un endpoint...), creamos `/api/v2/...` y los clientes antiguos siguen usando la v1 sin enterarse. Si solo añadimos cosas (un endpoint nuevo, un campo más en el JSON), no hace falta cambiar de versión. Lo vimos en la regla 8 de [API-REST.md](../conceptos/API-REST.md).
>
> Spring Boot 4 (con Spring Framework 7) trae además un **versionado nativo** (atributo `version` en `@GetMapping` y propiedades `spring.mvc.apiversion.*`), útil cuando conviven muchas versiones o la versión viaja en una cabecera. Con una sola versión, la escribimos en la ruta.

> `ResponseEntity` está en el paquete `org.springframework.http`.

> **¿`/api/v1/pokemon` o `/api/v1/pokemons`?** La regla 3 de [API-REST.md](../conceptos/API-REST.md) dice que las colecciones van en plural. "Pokémon" es invariable (un Pokémon, dos Pokémon), así que la URL es `/api/v1/pokemon`. PokeAPI hace lo mismo.

### 3.9. Prueba con el fichero `.http`

Crea `liga.http` en la raíz del proyecto:

```http
### Listar entrenadores
GET http://localhost:8080/api/v1/entrenadores

### Listar Pokémon
GET http://localhost:8080/api/v1/pokemon

### Consultar un Pokémon
GET http://localhost:8080/api/v1/pokemon/1

### Pokémon que no existe
GET http://localhost:8080/api/v1/pokemon/999
```

Respuesta esperada de `GET /api/v1/pokemon/1`:

```json
{
  "id": 1,
  "especie": "pikachu",
  "apodo": "Chispa",
  "nivel": 25,
  "fechaCaptura": "2026-09-15",
  "entrenador": "Lucía"
}
```

La última petición devuelve un **500**: es la sorpresa del punto 8 de [De MVC a API REST](../conceptos/de-mvc-a-api-rest.md). La resolveremos en el paso 5.

> **AVANZADO. Cuenta las `select`.** Lanza `GET /api/v1/entrenadores` y cuenta las `select` que aparecen en la consola: una para los entrenadores y... ¿cuántas más? ¿Por qué? **Apúntalo**: es el famoso **problema N+1**, y lo resolveremos en el paso 11.

### Retos del paso 3

1. Añade `GET /api/v1/entrenadores/{id}`, que devuelva 500 de momento si el entrenador no existe.
2. Añade `GET /api/v1/entrenadores/{id}/pokemon` con los Pokémon de un entrenador. Fíjate en la URL: es un **subrecurso** (regla 3 de [API-REST.md](../conceptos/API-REST.md)). Pista: puedes añadir a `PokemonRepository` un método `List<Pokemon> findByEntrenadorId(Long entrenadorId)`.
3. ¿Qué devuelve el reto anterior para Hugo? ¿Y para un entrenador que no existe? ¿Deberían ser iguales?

---

## Paso 4. Capturar, entrenar y liberar

Hasta ahora la API solo lee. En este paso la completamos con las otras tres operaciones del CRUD:

| Operación | Petición | Código | Respuesta del controlador |
|---|---|---|---|
| Capturar un Pokémon | `POST /api/v1/pokemon` | 201 Created | `ResponseEntity.created(uri).body(dto)` |
| Entrenar: subir el nivel y, si quiere, cambiarle el apodo | `PUT /api/v1/pokemon/{id}` | 200 OK | `ResponseEntity.ok(dto)` |
| Liberar un Pokémon | `DELETE /api/v1/pokemon/{id}` | 204 No Content | `ResponseEntity.noContent().build()` |

### 4.1. Los DTO de entrada

El cliente nos envía JSON en el cuerpo de la petición. Igual que para responder usamos `PokemonResponse`, para recibir usamos un **DTO de entrada**: un `record` con solo los campos que el cliente puede enviar.

```java
public record PokemonRequest(

        @NotBlank(message = "La especie es obligatoria")
        @Size(max = 50, message = "La especie no puede superar los 50 caracteres")
        String especie,

        @Size(max = 50, message = "El apodo no puede superar los 50 caracteres")
        String apodo,

        @NotNull(message = "El nivel es obligatorio")
        @Min(value = 1, message = "El nivel mínimo es 1")
        @Max(value = 100, message = "El nivel máximo es 100")
        Integer nivel,

        @NotNull(message = "El entrenador es obligatorio")
        Long entrenadorId) {
}
```

Fíjate en lo que **no** está:

| Campo de la entidad | ¿Lo envía el cliente? | ¿Quién lo pone? |
|---|---|---|
| `id` | No | La base de datos (`IDENTITY`) |
| `especie`, `apodo`, `nivel` | Sí | — |
| `entrenador` | Solo su **id** (`entrenadorId`) | El servicio busca el entrenador en la BD |
| `fechaCaptura` | No | El servicio: la fecha de hoy |

Para entrenar usamos otro DTO más pequeño, porque **solo** se pueden cambiar el apodo y el nivel:

```java
public record PokemonUpdateRequest(

        @Size(max = 50, message = "El apodo no puede superar los 50 caracteres")
        String apodo,

        @NotNull(message = "El nivel es obligatorio")
        @Min(value = 1, message = "El nivel mínimo es 1")
        @Max(value = 100, message = "El nivel máximo es 100")
        Integer nivel) {
}
```

> La especie no cambia nunca (un Pikachu no deja de ser Pikachu... salvo que evolucione) y el entrenador solo cambia con un **intercambio**, que tendrá su propio endpoint en el paso 14.

> **¿Por qué `message` en cada anotación?** Sin él, Hibernate Validator usa sus mensajes por defecto, que dependen del idioma del navegador o del cliente (`must be greater than or equal to 1`, `debe ser mayor que o igual a 1`...). Con `message` el texto es siempre el mismo y lo decidimos nosotros.

Las anotaciones de validación son las mismas que en los formularios de Thymeleaf (paquete `jakarta.validation.constraints`):

| Anotación | Comprueba |
|---|---|
| `@NotNull` | Que no sea `null` |
| `@NotBlank` | Que no sea `null`, ni vacío, ni solo espacios (solo para `String`) |
| `@Size(max = ...)` | Longitud del texto |
| `@Min`, `@Max` | Rango de un número |

> Las validaciones del DTO comprueban el **formato** de los datos. Que el entrenador **exista** no se puede comprobar con una anotación: hay que ir a la BD, y eso lo hace el servicio.

**Pregunta:** ¿por qué no recibimos directamente la entidad, `@RequestBody Pokemon pokemon`?

<details>
<summary>Ver respuesta</summary>

- **El cliente podría enviar campos que no le corresponden:** el `id`, la `fechaCaptura`... Jackson los copiaría en la entidad sin preguntar.
- **El entrenador tendría que venir como objeto completo** (`"entrenador": { "id": 2, "nombre": ... }`) en lugar de un simple `entrenadorId`.
- **La API quedaría atada a la BD:** si mañana renombramos un campo de la entidad, cambia el JSON y rompemos a los clientes.
- **Las validaciones de la API acabarían en la entidad**, mezcladas con las anotaciones de JPA.

Es la misma regla del paso 3, ahora en sentido contrario: **la API recibe y devuelve DTO, nunca entidades**.

</details>

### 4.2. Del DTO a la entidad: `toModelEntity`

Añadimos al mapper el método que convierte en sentido contrario:

```java
@Component
public class PokemonMapper {

    public PokemonResponse toDto(Pokemon pokemon) {
        // ... igual que en el paso 3
    }

    public Pokemon toModelEntity(PokemonRequest request) {
        return Pokemon.builder()
                .especie(request.especie().trim().toLowerCase())
                .apodo(request.apodo())
                .nivel(request.nivel())
                .build();
    }
}
```

- El mapper **solo copia datos**: no busca el entrenador ni pone la fecha. Eso es lógica de negocio y va en el servicio.
- Guardamos la especie en minúsculas y sin espacios (`" Eevee "` → `"eevee"`), como en `data.sql` y como la nombra PokeAPI.

### 4.3. El servicio

```java
@Service
@RequiredArgsConstructor
public class PokemonService {

    private final PokemonRepository pokemonRepository;
    private final EntrenadorRepository entrenadorRepository;

    // listar() y buscarPorId() igual que en el paso 3

    public Pokemon capturar(Pokemon pokemon, Long entrenadorId) {
        Entrenador entrenador = entrenadorRepository.findById(entrenadorId)
                .orElseThrow(() -> new RecursoNoEncontradoException("No existe el entrenador con id " + entrenadorId));

        pokemon.setFechaCaptura(LocalDate.now());
        entrenador.addPokemon(pokemon);              // helper del paso 2.5
        return pokemonRepository.save(pokemon);
    }

    public Pokemon entrenar(Long id, String apodo, Integer nivel) {
        Pokemon pokemon = buscarPorId(id);           // 404 si no existe (paso 5)
        pokemon.setApodo(apodo);
        pokemon.setNivel(nivel);
        return pokemonRepository.save(pokemon);
    }

    public void liberar(Long id) {
        Pokemon pokemon = buscarPorId(id);           // 404 si no existe (paso 5)
        pokemonRepository.delete(pokemon);
    }
}
```

**`save()` sirve para insertar y para actualizar.** Spring Data mira el `id`:

| `id` de la entidad | Qué hace `save()` | SQL en la consola |
|---|---|---|
| `null` (Pokémon nuevo) | La inserta | `insert into pokemon ...` |
| Con valor (ya existe) | La actualiza | `update pokemon set ...` |

Y devuelve la entidad guardada, **ya con el `id`** que ha generado la base de datos. Lo necesitamos para la cabecera `Location`.

> **Aquí se ve por qué usamos el *helper*.** `entrenador.addPokemon(pokemon)` hace `pokemon.setEntrenador(entrenador)`, que es lo que rellena la columna `entrenador_id`. Si hiciéramos solo `entrenador.getPokemon().add(pokemon)`, el `insert` fallaría porque `entrenador_id` es `NOT NULL`.

> **¿Por qué `buscarPorId()` antes de `delete()`?** `JpaRepository` también tiene `deleteById(id)`, pero si el id no existe **no hace nada y no avisa**. Buscando antes, un `DELETE` de un Pokémon que no existe lanza `RecursoNoEncontradoException`, y en el paso 5 eso será un 404.

> Al liberar no hace falta `removePokemon`: el Pokémon desaparece de la BD y la lista del entrenador se vuelve a cargar en la siguiente petición.

> **AVANZADO.** En `entrenar()` llamamos a `save()` después de cambiar los campos. Si el método tuviera `@Transactional`, no haría falta: Hibernate detecta los cambios en las entidades que ha cargado y lanza el `update` él solo al terminar la transacción (*dirty checking*). Lo veremos en los pasos 11 y 14.

### 4.4. El controlador: `@RequestBody` y `@Valid`

Añadimos los tres métodos a `PokemonRestController`:

```java
@PostMapping
public ResponseEntity<PokemonResponse> capturar(@Valid @RequestBody PokemonRequest request) {
    Pokemon pokemon = pokemonMapper.toModelEntity(request);
    Pokemon capturado = pokemonService.capturar(pokemon, request.entrenadorId());

    URI uri = ServletUriComponentsBuilder.fromCurrentRequest()   // http://localhost:8080/api/v1/pokemon
            .path("/{id}")                                       // .../pokemon/{id}
            .buildAndExpand(capturado.getId())                   // .../pokemon/8
            .toUri();

    return ResponseEntity.created(uri).body(pokemonMapper.toDto(capturado));
}

@PutMapping("/{id}")
public ResponseEntity<PokemonResponse> entrenar(@PathVariable Long id,
                                                @Valid @RequestBody PokemonUpdateRequest request) {
    Pokemon entrenado = pokemonService.entrenar(id, request.apodo(), request.nivel());
    return ResponseEntity.ok(pokemonMapper.toDto(entrenado));
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> liberar(@PathVariable Long id) {
    pokemonService.liberar(id);
    return ResponseEntity.noContent().build();
}
```

| Elemento | Qué hace |
|---|---|
| `@RequestBody` | Jackson convierte el JSON del cuerpo de la petición en un `PokemonRequest`. |
| `@Valid` | Antes de entrar en el método, comprueba las anotaciones del DTO. Si alguna falla, **el método no se ejecuta** y Spring responde 400. |
| `ResponseEntity.created(uri)` | Código 201 y cabecera `Location` con la URL del recurso nuevo. |
| `ServletUriComponentsBuilder` | Construye esa URL a partir de la petición actual, sin escribir `localhost:8080` a mano. |
| `ResponseEntity<Void>` | Respuesta sin cuerpo: un 204 no lleva nada. |

> **El orden importa:** `@Valid @RequestBody`. Sin `@Valid`, las anotaciones del `record` se ignoran y entran datos como `"nivel": 150`.

> `ServletUriComponentsBuilder` está en `org.springframework.web.servlet.support`, y `URI` en `java.net`.

**¿Por qué 201 y no 200?** Porque el `POST` **crea** un recurso. El cliente recibe en `Location` la dirección donde consultarlo (`GET /api/v1/pokemon/8`) y en el cuerpo, el Pokémon ya creado con su `id`.

> **¿Y la cabecera `Location`?** Es la forma estándar de indicar dónde está el recurso recién creado. Como el cuerpo ya trae el Pokémon con su `id`, un cliente como Angular normalmente usará el cuerpo e ignorará la cabecera.
>
> Si quisiera leerla estando en otro origen (Angular en el puerto 4200 y la API en el 8080), la cabecera **llega** (se ve en las DevTools), pero el navegador **no deja que el código la lea**: por CORS, solo se pueden leer unas pocas cabeceras básicas, como `Content-Type`. Para permitirlo, la API tiene que añadir `exposedHeaders = "Location"` en su configuración de CORS (paso 9).

**PUT reemplaza.** El `PUT` envía **todos** los campos modificables, no solo los que cambian. Si el JSON no trae `apodo`, el apodo pasa a `null`:

| Método | Qué envía el cliente | Si falta un campo |
|---|---|---|
| `POST` | El recurso nuevo | Error de validación o `null` |
| `PUT` | **Todos** los campos modificables | Se pone a `null` |
| `PATCH` | Solo los campos que cambian | Se deja como estaba |
| `DELETE` | Nada | — |

> En esta práctica usamos `PUT`. `PATCH` es más cómodo para el cliente, pero obliga a distinguir en el servidor entre "no me lo has enviado" y "quiero borrarlo" (`null`).

### 4.5. Prueba con el fichero `.http`

Añade a `liga.http`:

```http
### Capturar un Pokémon
POST http://localhost:8080/api/v1/pokemon
Content-Type: application/json

{
  "especie": "Eevee",
  "apodo": "Pelusa",
  "nivel": 5,
  "entrenadorId": 2
}

### Capturar con datos no válidos
POST http://localhost:8080/api/v1/pokemon
Content-Type: application/json

{
  "especie": "",
  "nivel": 150,
  "entrenadorId": 2
}

### Capturar para un entrenador que no existe
POST http://localhost:8080/api/v1/pokemon
Content-Type: application/json

{
  "especie": "eevee",
  "nivel": 5,
  "entrenadorId": 99
}

### Entrenar a Pikachu
PUT http://localhost:8080/api/v1/pokemon/1
Content-Type: application/json

{
  "apodo": "Rayo",
  "nivel": 26
}

### Liberar un Pokémon
DELETE http://localhost:8080/api/v1/pokemon/2

### Liberar un Pokémon que no existe
DELETE http://localhost:8080/api/v1/pokemon/999
```

Respuesta esperada de la primera petición:

```http
HTTP/1.1 201
Location: http://localhost:8080/api/v1/pokemon/8
Content-Type: application/json
```

```json
{
  "id": 8,
  "especie": "eevee",
  "apodo": "Pelusa",
  "nivel": 5,
  "fechaCaptura": "2026-12-01",
  "entrenador": "Mateo"
}
```

> La `fechaCaptura` es la del día en que lo pruebes, y el `id` es 8 porque `data.sql` ya ha insertado 7 Pokémon.

Fíjate en las peticiones que fallan:

| Petición | Qué devuelve ahora | Problema |
|---|---|---|
| Datos no válidos | 400 | El código es correcto, pero el JSON no dice **qué campos** fallan |
| Entrenador que no existe | 500 | Debería ser un 404 |
| Liberar un Pokémon que no existe | 500 | Debería ser un 404 |

El 400 lo genera Spring solo y se parece a esto:

```json
{
  "timestamp": "2026-12-01T17:30:12.345+00:00",
  "status": 400,
  "error": "Bad Request",
  "path": "/api/v1/pokemon"
}
```

Un cliente (una app de Angular, Postman...) no sabe qué corregir. Lo arreglamos en el paso 5.

**Pregunta:** el entrenador 99 no existe. ¿El 404 es el código adecuado? La URL `/api/v1/pokemon` sí existe...

<details>
<summary>Ver respuesta</summary>

Es un tema discutido. Hay quien devuelve **400** o **422 Unprocessable Content** cuando lo que no existe es algo que viene **dentro del cuerpo**, y reserva el 404 para cuando no existe el recurso de **la URL**.

En esta práctica usamos 404 en los dos casos para no multiplicar excepciones: `RecursoNoEncontradoException` significa "algo que has pedido no existe", y el mensaje de error dice qué. Lo importante es **ser coherentes** en toda la API.

</details>

### Retos del paso 4

1. Añade `POST /api/v1/entrenadores` con un `EntrenadorRequest` (nombre y ciudad obligatorios, máximo 50 caracteres). Debe devolver 201 con la cabecera `Location`.
2. Intenta crear dos veces un entrenador con el mismo nombre. ¿Qué código devuelve? ¿Qué excepción aparece en la consola? ¿Por qué? (Pista: mira `unique = true` en la entidad. Lo resolveremos en los retos del paso 5.)
3. Añade `PUT /api/v1/entrenadores/{id}` para cambiar el nombre y la ciudad.
4. Añade `DELETE /api/v1/entrenadores/{id}`. Prueba a borrar a Hugo y a borrar a Lucía. ¿Por qué uno funciona y el otro no? ¿Qué debería pasar con los Pokémon de un entrenador que se borra? Piensa al menos dos opciones.

---

## Paso 5. Errores con `ProblemDetail`

### 5.1. El problema

Repasemos qué devuelve hoy la API cuando algo va mal:

| Situación | Ahora | Debería |
|---|---|---|
| `GET /api/v1/pokemon/999` | 500 | 404 |
| `POST` con un entrenador que no existe | 500 | 404 |
| `POST` con datos no válidos | 400 sin decir qué falla | 400 con los errores de cada campo |
| `POST` con un JSON mal escrito | 400 sin explicación | 400 con un mensaje claro |

`RecursoNoEncontradoException` es una excepción nuestra: Spring no sabe qué código le corresponde y, ante la duda, responde 500.

Podríamos poner un `try/catch` en cada método del controlador, pero repetiríamos lo mismo en todos. La solución de Spring es un **manejador centralizado**: una clase que captura las excepciones de **todos** los controladores y las convierte en respuestas HTTP.

```mermaid
flowchart LR
    A[Cliente] -->|GET /api/v1/pokemon/999| B[PokemonRestController]
    B --> C[PokemonService]
    C -->|lanza RecursoNoEncontradoException| D[GlobalExceptionHandler]
    D -->|404 + ProblemDetail| A
```

El controlador y el servicio **no cambian**: el servicio lanza la excepción, y el manejador decide qué responder.

> En una aplicación MVC se usa `@ControllerAdvice`, que devuelve una vista de error. En una API REST se usa `@RestControllerAdvice`, que devuelve JSON.

### 5.2. `ProblemDetail`: un formato estándar para los errores

Cada API podría inventarse su propio JSON de error, pero existe un estándar: el **RFC 9457** (*Problem Details for HTTP APIs*). Spring lo trae implementado en la clase `ProblemDetail`.

```json
{
  "type": "about:blank",
  "title": "Recurso no encontrado",
  "status": 404,
  "detail": "No existe el Pokémon con id 999",
  "instance": "/api/v1/pokemon/999"
}
```

| Campo | Qué es | Quién lo pone |
|---|---|---|
| `type` | URI que identifica el tipo de error. Si no hay documentación, `about:blank` | Spring, por defecto |
| `title` | Resumen corto del tipo de error | Nosotros (si no, Spring pone el nombre del código: `Not Found`) |
| `status` | El código HTTP, repetido en el cuerpo | Nosotros |
| `detail` | Explicación de **este** error concreto | Nosotros |
| `instance` | La URL de la petición que ha fallado | Spring, automáticamente |

Además, podemos añadir **campos propios** con `setProperty`. Lo usaremos para la lista de errores de validación.

> La respuesta lleva la cabecera `Content-Type: application/problem+json`, así el cliente sabe que el cuerpo es un error con este formato.

### 5.3. El manejador global

Crea en el paquete `exception`:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ProblemDetail manejarNoEncontrado(RecursoNoEncontradoException ex) {
        ProblemDetail problema = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problema.setTitle("Recurso no encontrado");
        return problema;
    }
}
```

| Elemento | Qué hace |
|---|---|
| `@RestControllerAdvice` | La clase escucha las excepciones de todos los `@RestController` y lo que devuelve se convierte en JSON. |
| `@ExceptionHandler(X.class)` | Este método se ejecuta cuando se lanza una excepción `X` (o una subclase). |
| `ProblemDetail.forStatusAndDetail(...)` | Crea el `ProblemDetail` con el código y el `detail`. |
| `ex.getMessage()` | El texto que pusimos al lanzar la excepción en el servicio. |

> **¿Y la convención de `ResponseEntity`?** Es para los **endpoints**. Los manejadores de error devuelven directamente `ProblemDetail`: el código de estado ya va dentro (`HttpStatus.NOT_FOUND`) y Spring lo usa para la respuesta.

Reinicia y repite `GET /api/v1/pokemon/999`: ahora es un 404 con el JSON del apartado anterior. Prueba también el `POST` con el entrenador 99 y el `DELETE` del Pokémon 999: **sin tocar ni el controlador ni el servicio**, los tres errores son 404.

> Hemos tenido que escribir el mensaje del `detail` una sola vez: en el servicio, al lanzar la excepción. Por eso merece la pena que los mensajes sean claros y digan qué id no existe.

### 5.4. Errores de validación

Cuando falla `@Valid`, Spring lanza una `MethodArgumentNotValidException`. Dentro trae la lista de campos que han fallado, cada uno con el `message` que pusimos en el `record`. Añade otro método al manejador:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ProblemDetail manejarValidacion(MethodArgumentNotValidException ex) {
    Map<String, String> errores = new LinkedHashMap<>();
    for (FieldError error : ex.getBindingResult().getFieldErrors()) {
        errores.put(error.getField(), error.getDefaultMessage());
    }

    ProblemDetail problema = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST,
            "La petición tiene " + errores.size() + " campo(s) no válido(s)");
    problema.setTitle("Datos no válidos");
    problema.setProperty("errores", errores);
    return problema;
}
```

| Elemento | Qué es |
|---|---|
| `getBindingResult()` | El mismo `BindingResult` que usábamos en los formularios de Thymeleaf |
| `getFieldErrors()` | Un `FieldError` por cada campo que ha fallado |
| `getField()` | El nombre del campo: `nivel` |
| `getDefaultMessage()` | El `message` de la anotación: `El nivel máximo es 100` |
| `setProperty("errores", ...)` | Añade el campo propio `errores` al JSON |

Respuesta del `POST` con datos no válidos:

```json
{
  "type": "about:blank",
  "title": "Datos no válidos",
  "status": 400,
  "detail": "La petición tiene 2 campo(s) no válido(s)",
  "instance": "/api/v1/pokemon",
  "errores": {
    "especie": "La especie es obligatoria",
    "nivel": "El nivel máximo es 100"
  }
}
```

Ahora el cliente sabe exactamente qué corregir: una app de Angular podría pintar cada mensaje debajo de su campo, igual que hacía Thymeleaf con `th:errors`.

> Si un campo falla dos validaciones a la vez, el `Map` guarda solo la última. Para lo que necesitamos, es suficiente.

> `MethodArgumentNotValidException` está en `org.springframework.web.bind` y `FieldError` en `org.springframework.validation`.

### 5.5. JSON mal escrito

Prueba esta petición, con una coma de más y el nivel como texto:

```http
### JSON mal escrito
POST http://localhost:8080/api/v1/pokemon
Content-Type: application/json

{
  "especie": "eevee",
  "nivel": "cinco",
  "entrenadorId": 2,
}
```

Jackson no puede convertir el cuerpo en un `PokemonRequest` y Spring lanza una `HttpMessageNotReadableException`. Ni siquiera se llega a validar. Añade un tercer método:

```java
@ExceptionHandler(HttpMessageNotReadableException.class)
public ProblemDetail manejarJsonNoValido(HttpMessageNotReadableException ex) {
    ProblemDetail problema = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST,
            "El cuerpo de la petición no es un JSON válido o tiene tipos incorrectos");
    problema.setTitle("JSON no válido");
    return problema;
}
```

> No ponemos `ex.getMessage()` en el `detail`: ese mensaje lo escribe Jackson, es largo y muestra detalles internos (nombres de clases Java). Al cliente le damos un mensaje claro; el detalle técnico queda en la consola del servidor.

> `HttpMessageNotReadableException` está en `org.springframework.http.converter`.

**Pregunta:** ¿por qué no añadimos un `@ExceptionHandler(Exception.class)` que lo capture todo y nos ahorre ir excepción por excepción?

<details>
<summary>Ver respuesta</summary>

Porque capturaría **también las excepciones que Spring ya gestiona bien**. Por ejemplo:

| Petición | Spring responde | Con `Exception.class` en nuestro manejador |
|---|---|---|
| `GET /api/v1/rutaquenoexiste` | 404 | 500 |
| `PATCH /api/v1/pokemon/1` (no existe ese método) | 405 Method Not Allowed | 500 |
| `GET /api/v1/pokemon/abc` (el id no es un número) | 400 | 500 |

Si en algún momento queremos un manejador "para todo lo demás" (por ejemplo, para no enseñar nunca un error interno), la forma correcta es que `GlobalExceptionHandler` herede de `ResponseEntityExceptionHandler`: esa clase de Spring ya convierte en `ProblemDetail` todas las excepciones del propio Spring con su código correcto. Lo dejamos como ampliación.

</details>

### 5.6. Prueba con el fichero `.http`

Vuelve a lanzar todas las peticiones de `liga.http`. Resultado esperado:

| Petición | Código | `title` |
|---|---|---|
| `GET /api/v1/pokemon/999` | 404 | Recurso no encontrado |
| `POST` con datos no válidos | 400 | Datos no válidos (con `errores`) |
| `POST` con el entrenador 99 | 404 | Recurso no encontrado |
| `POST` con JSON mal escrito | 400 | JSON no válido |
| `DELETE /api/v1/pokemon/999` | 404 | Recurso no encontrado |

Se acabaron los 500. A partir de ahora, **cada error nuevo es una excepción + un método en el manejador**. En el paso 13 usaremos el mismo patrón para el 409 Conflict de las reglas de negocio.

> **Compruébalo en tu proyecto.** Spring rellena `instance` automáticamente con la ruta de la petición. Si en tu versión no aparece, añade en cada manejador un parámetro `HttpServletRequest request` y `problema.setInstance(URI.create(request.getRequestURI()))`.

### Retos del paso 5

1. Termina el reto 2 del paso 4: crear un entrenador con un nombre repetido lanza `DataIntegrityViolationException`. Captúrala y devuelve un **409 Conflict** con el `detail` "Ya existe un entrenador con ese nombre". ¿Es mejor comprobarlo antes en el servicio (`existsByNombre`) y lanzar una excepción propia? ¿Por qué?
2. `GET /api/v1/pokemon/abc` devuelve un 400 con el JSON de error por defecto de Spring. Averigua qué excepción se lanza (está en la consola) y añade un manejador que devuelva un `ProblemDetail` con el `detail` "El id debe ser un número".
3. En el reto 4 del paso 4, borrar a Lucía fallaba. Haz que devuelva un 409 con un mensaje que explique que el entrenador todavía tiene Pokémon.
4. Cambia el `type` del error 404 por una URI propia, por ejemplo `https://liga-pokemon.daw.es/errores/no-encontrado` (con `problema.setType(URI.create(...))`). ¿Para qué podría servirle al cliente?

---

## Paso 6. Refactorizar: sesión cerrada, `@Transactional` y el mapper en el servicio

Hasta ahora todo funciona gracias a una configuración que Spring Boot activa por defecto: `open-in-view`. En este paso la desactivamos, vemos qué se rompe, entendemos por qué y **refactorizamos** la API para que funcione sin ella.

> Es el aviso (`WARN`) que aparece en la consola desde el paso 0.

### 6.1. Rompemos la API

Añade al final de `application.properties`:

```properties
# Recomendado en una API REST: la sesión de Hibernate no sigue abierta durante toda la petición
spring.jpa.open-in-view=false
```

Reinicia (el `WARN` ha desaparecido) y lanza `GET /api/v1/pokemon`: **500**. En la consola verás una `LazyInitializationException`, con un mensaje parecido a `Could not initialize proxy [...Entrenador#1] - no session`.

Lanza todas las peticiones de `liga.http` y **apunta cuáles fallan**. No fallan todas. ¿Qué tienen en común las que fallan?

### 6.2. ¿Por qué falla?

Hibernate solo puede cargar una relación `LAZY` mientras la **sesión** (la conexión con la BD) está abierta. Mira el mapper:

```java
pokemon.getEntrenador().getNombre()   // el entrenador es LAZY: hay que ir a la BD a por el nombre
```

La pregunta es: **¿está abierta la sesión cuando el controlador llama al mapper?**

| | `open-in-view=true` (pasos 0–5) | `open-in-view=false` |
|---|---|---|
| Cuándo se abre la sesión | Al llegar la petición | Al entrar en el repositorio (o en un método `@Transactional`) |
| Cuándo se cierra | Al enviar la respuesta | Al salir de ese método |
| El mapper, llamado desde el controlador | Funciona: la sesión sigue abierta | `LazyInitializationException`: la sesión ya se ha cerrado |

**¿Por qué desactivarlo, si con `true` funciona?**

- **Con `true`, la conexión a la BD queda retenida hasta el final de la petición.** Con mucho tráfico se agotan las conexiones disponibles.
- **Esconde consultas fuera del servicio.** El mapper del controlador lanzaba `select` sin que nos diéramos cuenta.
- **Mejor desde el principio del desarrollo.** Si solo se cambia en producción, los errores aparecen allí.

### 6.3. La solución: `@Transactional` y el mapper en el servicio

Necesitamos que la conversión a DTO ocurra **mientras la sesión está abierta**. Para eso:

1. **El servicio abre la sesión con `@Transactional`.** La sesión dura todo el método del servicio, no solo la llamada al repositorio.
2. **El mapper pasa al servicio.** El servicio convierte a DTO dentro de ese método y el controlador recibe datos ya listos.

**Esto cambia nuestra convención:**

| | Hasta el paso 5 | Desde el paso 6 |
|---|---|---|
| El controlador | Recibe entidades del servicio y usa el mapper | Recibe y envía DTO; ya no conoce las entidades ni el mapper |
| El servicio | Recibe y devuelve entidades | Recibe y devuelve DTO; usa el mapper y el repositorio |
| Las entidades | Llegan hasta el controlador | No salen del servicio |

Es la forma más habitual en empresa: **las entidades no salen de la capa de servicio**. El controlador solo habla HTTP y DTO.

**`@Transactional` en el servicio:**

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)   // todos los métodos: sesión abierta, solo lectura
public class PokemonService {

    @Transactional                // los que escriben: sesión abierta y con permiso de escritura
    public PokemonResponse capturar(PokemonRequest request) { ... }
}
```

| Anotación | Dónde | Para qué |
|---|---|---|
| `@Transactional(readOnly = true)` | En la clase | Todos los métodos abren la sesión. Al ser de solo lectura, Hibernate no busca cambios que guardar. |
| `@Transactional` | En los métodos que escriben (`capturar`, `entrenar`, `liberar`) | Sustituye a la de la clase: permite `insert`, `update` y `delete`. |

> `@Transactional` está en `org.springframework.transaction.annotation` (no uses la de `jakarta.transaction`).

### 6.4. Ejemplo resuelto: `GET /api/v1/pokemon`

**`PokemonService`**: inyecta el mapper y devuelve DTO.

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class PokemonService {

    private final PokemonRepository pokemonRepository;
    private final EntrenadorRepository entrenadorRepository;
    private final PokemonMapper pokemonMapper;

    // Devolvemos DTO: el mapper usa getEntrenador().getNombre() (LAZY) y necesita la sesión abierta
    public List<PokemonResponse> listar() {
        return pokemonRepository.findAll().stream()
                .map(pokemonMapper::toDto)
                .toList();
    }
}
```

**`PokemonRestController`**: ya no necesita el mapper.

```java
@RestController
@RequestMapping("/api/v1/pokemon")
@RequiredArgsConstructor
public class PokemonRestController {

    private final PokemonService pokemonService;

    @GetMapping
    public ResponseEntity<List<PokemonResponse>> listar() {
        return ResponseEntity.ok(pokemonService.listar());
    }
}
```

> **`.stream().map(pokemonMapper::toDto).toList()`** recorre la lista de entidades, convierte cada una con el mapper y devuelve la lista de DTO. Es lo mismo que el bucle que teníamos en el controlador:
>
> ```java
> List<PokemonResponse> respuesta = new ArrayList<>();
> for (Pokemon pokemon : pokemonRepository.findAll()) {
>     respuesta.add(pokemonMapper.toDto(pokemon));
> }
> return respuesta;
> ```
>
> `pokemonMapper::toDto` es una *referencia a método*: equivale a `pokemon -> pokemonMapper.toDto(pokemon)`.

Reinicia y lanza `GET /api/v1/pokemon`: vuelve a funcionar.

### 6.5. Refactoriza el resto de endpoints

Sigue el mismo patrón con el resto. El controlador queda con una línea por método y el servicio pasa a tener estas firmas:

| Endpoint | Método del servicio | `@Transactional` |
|---|---|---|
| `GET /api/v1/pokemon/{id}` | `PokemonResponse buscarPorId(Long id)` | El de la clase |
| `POST /api/v1/pokemon` | `PokemonResponse capturar(PokemonRequest request)` | En el método |
| `PUT /api/v1/pokemon/{id}` | `PokemonResponse entrenar(Long id, PokemonUpdateRequest request)` | En el método |
| `DELETE /api/v1/pokemon/{id}` | `void liberar(Long id)` | En el método |
| `GET /api/v1/entrenadores` | `List<EntrenadorResponse> listar()` (en `EntrenadorService`) | El de la clase |
| Los endpoints de los retos de los pasos 3, 4 y 5 | Los que tengas, con el mismo cambio | Según lean o escriban |

Pistas:

- `entrenar` y `liberar` necesitan la **entidad**, no el DTO. Crea en el servicio un método privado `Pokemon obtenerEntidad(Long id)` que la busque o lance `RecursoNoEncontradoException`, y úsalo también en `buscarPorId`.
- `capturar` recibe ahora el `PokemonRequest` entero: el servicio llama a `toModelEntity`, pone la fecha, usa el *helper* `addPokemon` y devuelve el DTO del Pokémon guardado.
- `EntrenadorService` también lleva `@Transactional(readOnly = true)` en la clase: su mapper usa `getPokemon().size()`, que también es `LAZY`.

Cuando termines, lanza otra vez todas las peticiones de `liga.http`: los resultados tienen que ser los mismos que al final del paso 5.

**Pregunta:** la clase ya tiene `@Transactional(readOnly = true)`. ¿Qué pasaría si se te olvida poner `@Transactional` en `liberar`?

<details>
<summary>Ver respuesta</summary>

`liberar` heredaría el modo de **solo lectura** de la clase. Hibernate no enviaría los cambios a la BD: el `DELETE` no llegaría a ejecutarse y la API respondería **204 sin haber borrado nada**. No hay ningún error en la consola, por eso es tan peligroso.

Compruébalo: quita la anotación, libera un Pokémon y luego consúltalo con un `GET`.

</details>

**Pregunta:** ¿por qué en `liberar` no hace falta llamar a `removePokemon`?

<details>
<summary>Ver respuesta</summary>

- **La fila se borra desde `Pokemon`, que es el lado propietario** (tiene la clave ajena `entrenador_id`). La lista de `Entrenador` es `mappedBy`: solo un reflejo en memoria.
- **No queda ninguna lista desactualizada:** `liberar` no carga la lista del entrenador, y cada petición trabaja con entidades nuevas.

`removePokemon` sí tendría sentido si, en la misma transacción, siguiéramos usando `entrenador.getPokemon()` después de borrar.

</details>

> **AVANZADO.** La API ya no falla, pero `GET /api/v1/entrenadores` sigue lanzando una `select` por cada entrenador para contar sus Pokémon (el problema N+1 del paso 3). Y en `entrenar`, dentro de un método `@Transactional`, el `save()` ya no hace falta: Hibernate guarda solo los cambios de las entidades que ha cargado (*dirty checking*). Lo vemos en el paso 11.

---

## En construcción....

Siguientes pasos pendientes de documentar.

### Paso 7. Tests

- Tests de repositorio con `@DataJpaTest`.
- Tests del controlador con MockMvc: códigos de estado y JSON de respuesta. Gracias al paso 6, el servicio simulado devuelve DTO.

Los starters de test los añade Initializr al elegir las dependencias. Ojo: en Spring Boot 4 los tests van en starters separados (`spring-boot-starter-data-jpa-test`, `spring-boot-starter-webmvc-test`...) y `@DataJpaTest` y `@WebMvcTest` han cambiado de paquete, así que los `import` de los tutoriales de Spring Boot 3 no compilan.

> `@DataJpaTest` abre una transacción en cada test: una relación `LAZY` nunca falla dentro de un test de repositorio, aunque falle en la aplicación.

### Paso 8. Consultas y paginación

- Consultas derivadas: `findByEntrenadorNombre`, `findByNivelGreaterThanEqual`, `findByEspecieContainingIgnoreCase`.
- `@Query` con JPQL: los Pokémon de una ciudad.
- `GET /api/v1/pokemon?especie=pika&nivelMin=20&page=0&size=5&sort=nivel,desc` con `Pageable` y `Page`.
- No devolvemos `Page` tal cual (Spring Data avisa de que su JSON no es estable): un `record` propio para la página o `PagedModel`.

### Paso 9. Seguridad con JWT

- Relación **1:1** Usuario ↔ Entrenador.
- `UserDetailsService` propio (adaptador, como en la UT02).
- Login con `POST /api/v1/auth/login`, que devuelve el token.
- La API valida el token con el soporte de JWT de Spring Security (`oauth2ResourceServer().jwt()`), sin filtro propio. Los roles van dentro del token.
- API sin estado: sin sesión y sin CSRF. 401 y 403 en JSON.
- CORS para el cliente Angular: `http.cors()` + `CorsConfigurationSource` (origen, métodos y cabeceras `Authorization` y `Location`). En desarrollo, el *proxy* de Angular lo evita, pero en producción hay que configurarlo.
- La consola de H2 con Spring Security: permitir `/h2-console/**` y relajar `frameOptions`, o deja de funcionar.
- Roles ADMIN y USER y autorización por propietario: `GET /api/v1/mis-pokemon`, y solo tú puedes liberar tus Pokémon.
- Tests con `jwt()` de `spring-security-test`.
- Anexo opcional: destripar un filtro JWT escrito a mano para ver qué hace Spring por nosotros.

### Paso 10. Documentación con Swagger/OpenAPI

Documentación automática de la API y prueba de los endpoints desde el navegador, incluido el envío del token.

---

# FASE II. Avanzado

Esto es lo que se construye en cada paso. Se irá redactando a medida que avancemos.

### Paso 11. Rendimiento con JPA

- El problema N+1 que contamos en el paso 3: por qué sigue ahí después del paso 6.
- `JOIN FETCH` y `@EntityGraph` para traer las relaciones en una sola consulta.
- Contar sin cargar la lista: `numPokemon` con una consulta `COUNT`.
- *Dirty checking*: por qué sobra el `save()` dentro de un método `@Transactional`.

### Paso 12. La Pokédex con PokeAPI

Nuevas entidades `Especie` (número de Pokédex, nombre, imagen, estadísticas base) y `Tipo` (fuego, agua, planta...), con relación **N:M**. `Pokemon.especie` deja de ser un texto y pasa a ser un `@ManyToOne` a `Especie`.

`POST /api/v1/especies/importaciones?desde=1&hasta=151` (un sustantivo, no un verbo: creamos una importación) usa **`RestClient`** para llamar a `https://pokeapi.co/api/v2/pokemon/{id}` y guarda en nuestra BD las especies que aún no tenemos.

Conceptos:

- Nuestra API es **servidor** para Postman y, a la vez, **cliente** de PokeAPI.
- `record` para leer el JSON externo sin mapear todos sus campos.
- **Caché en nuestra BD**: PokeAPI pide no repetir llamadas, porque sus datos no cambian. Importamos una vez y después consultamos nuestra BD.
- Qué devolver si PokeAPI falla o la especie no existe (404 frente a 502).

### Paso 13. Gimnasios y combates

Nueva entidad `Gimnasio` (nombre, ciudad, tipo, líder, medalla). Un entrenador se enfrenta a un gimnasio: la entidad intermedia `Combate` guarda la **fecha** y el **resultado**. Ya no vale `@ManyToMany`: la tabla intermedia tiene datos propios, así que se convierte en una entidad con dos `@ManyToOne`.

Reglas de negocio con **409 Conflict**: no puedes retar a un gimnasio cuya medalla ya tienes, ni combatir sin Pokémon.

### Paso 14. Transacciones: el intercambio

`POST /api/v1/intercambios` con dos Pokémon de entrenadores distintos: cada uno pasa al otro entrenador y se guarda el `Intercambio` con su fecha. **O se hace todo o no se hace nada**: provocaremos un error a mitad del intercambio para ver cómo `@Transactional` deshace los cambios (*rollback*).

### Paso 15. Informes

JPQL con `GROUP BY`, `COUNT` y resultados directamente en un `record`:

- Ranking de la liga: entrenadores ordenados por medallas.
- Tipos más capturados.
- Pokémon más usados en combates ganados.

### Paso 16. MySQL con Docker Compose

Cambiamos H2 por MySQL en un contenedor: una dependencia y `application.properties`, **sin tocar ni una línea de Java**. Es la mejor demostración de para qué sirve JPA.
