# Práctica guiada: API REST de una Liga Pokémon con JPA

Vamos a construir desde cero la API REST de una Liga Pokémon: entrenadores, sus Pokémon, gimnasios, combates e intercambios. El proyecto **irá creciendo**: en cada paso añadimos un concepto nuevo de JPA o de API REST, y solo uno cada vez.

Además, nuestra API será **cliente de otra API**: importaremos los datos de las especies (tipos, estadísticas, imagen) desde la API pública [PokeAPI](https://pokeapi.co/).

Antes de empezar, lee [De MVC a API REST](../conceptos/de-mvc-a-api-rest.md).

## Organización: dos fases

| Fase | Qué contiene | Objetivo |
|---|---|---|
| **FASE I. Fundamentos** (pasos 0–9) | Entidades y relaciones básicas, CRUD completo, errores, tests, consultas, seguridad con JWT y documentación | Una API REST completa y segura. Es lo imprescindible. |
| **FASE II. Avanzado** (pasos 10–15) | Carga perezosa a fondo, consumir otra API, N:M con atributos, transacciones, informes y MySQL con Docker | Profundizar en JPA y en situaciones reales. |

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
| 6 | Tests de repositorio | Tests del controlador con MockMvc |
| 7 | Consultas derivadas y `@Query` | Filtros con `@RequestParam`, paginación y ordenación |
| 8 | Usuario ↔ Entrenador (**1:1**) | Seguridad con **JWT**: login, roles y "mis Pokémon" |
| 9 | — | Documentación con Swagger/OpenAPI |

### FASE II. Avanzado

| Paso | JPA | API REST |
|---|---|---|
| 10 | Carga perezosa a fondo: `open-in-view`, `LazyInitializationException`, `@Transactional`, `JOIN FETCH`, problema N+1 | — |
| 11 | La Pokédex: Especie ↔ Tipo (**N:M**) y Pokémon → Especie | **Consumir PokeAPI con `RestClient`** y guardar los datos en nuestra BD |
| 12 | Gimnasios y combates: **N:M con atributos** (entidad intermedia) | Reglas de negocio con 409 Conflict |
| 13 | **Transacciones**: intercambio de Pokémon entre entrenadores | `POST /api/intercambios` |
| 14 | Informes con JPQL: `GROUP BY` y resultados en `record` | Ranking de la liga |
| 15 | De H2 a **MySQL con Docker Compose** sin tocar el código | — |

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

> **Sin internet también funciona.** PokeAPI solo se usa en el paso 11 para **importar** especies. Los datos base van siempre en `data.sql`, así que el proyecto arranca y se prueba sin conexión.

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
| Spring Boot | 4.1.x |

Dependencias: **Spring Web**, **Spring Data JPA**, **H2 Database**, **Validation** y **Lombok**.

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

> **AVANZADO.** Al arrancar verás en la consola un aviso (`WARN`) que menciona `spring.jpa.open-in-view`. No es un error: de momento lo dejamos como está. Lo explicamos en el paso 10.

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

> De momento, la especie es un simple texto (`'pikachu'`). En el paso 11 la convertiremos en una entidad con los datos de PokeAPI.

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

- La especie va **en minúsculas**, tal y como la nombra PokeAPI. Lo aprovecharemos en el paso 11.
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

> De momento, `Usuario` y `Entrenador` no están relacionados. En el paso 8, con JWT, uniremos cada usuario con su entrenador para que cada uno vea solo **sus** Pokémon.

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
    @Getter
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

> Como `Usuario` tiene `@JoinTable`, es el **lado propietario** de la relación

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

> **AVANZADO.** Si se accede a una relación `LAZY` cuando la sesión de Hibernate ya se ha cerrado, salta una `LazyInitializationException`. En la Fase I no la vas a ver, porque Spring Boot mantiene la sesión abierta hasta que termina la petición (es el aviso de `open-in-view` del paso 0). En el paso 10 la desactivaremos y veremos qué se rompe.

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

**Pregunta:** cuando un entrenador se enfrente a un gimnasio, querremos guardar **la fecha y el resultado** del combate. ¿Podríamos hacerlo con una tabla intermedia como `usuario_rol`, sin una clase en Java? (Lo resolveremos en el paso 12.)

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

Una N:M **con atributos** se convierte en **dos relaciones 1:N** que apuntan a la nueva entidad. Lo haremos en el paso 12.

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

`findByUsername` no tiene implementación: Spring **lee el nombre del método** y genera la consulta (`... WHERE username = ?`). Son las **consultas derivadas**, y las veremos a fondo en el paso 7.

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
@RequestMapping("/api/entrenadores")
@RequiredArgsConstructor
public class EntrenadorRestController {

    private final EntrenadorService entrenadorService;

    @GetMapping
    public ResponseEntity<List<Entrenador>> listar() {     // ← devolvemos la entidad
        return ResponseEntity.ok(entrenadorService.listar());
    }
}
```

Abre http://localhost:8080/api/entrenadores en el navegador.

**¿Qué ha pasado?** Fíjate en el JSON (si llega a mostrarse) y en el error de la consola: Jackson convierte el entrenador, entra en `pokemon`, convierte cada Pokémon, entra en su `entrenador`, vuelve a entrar en `pokemon`... Es una **recursión infinita**, el mismo problema que con `@Data` y `toString()`, pero ahora al generar el JSON.

Jackson convierte un objeto a JSON llamando a sus getters. Cada getX() público se convierte en un campo "x" del JSON.
@Getter de Lombok genera getPokemon() en Entrenador y getEntrenador() en Pokemon. Jackson los llama todos.
Como la relación es bidireccional, los getters forman un ciclo: entrenador → getPokemon() → cada Pokémon → getEntrenador() → el mismo entrenador → getPokemon()... sin fin.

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
> Spring Boot 4 trae además un **versionado nativo** (atributo `version` en `@GetMapping` y propiedades `spring.mvc.apiversion.*`), útil cuando conviven muchas versiones o la versión viaja en una cabecera. Con una sola versión, la escribimos en la ruta.

> `ResponseEntity` está en el paquete `org.springframework.http`.

> **¿`/api/pokemon` o `/api/pokemons`?** La regla 3 de [API-REST.md](../conceptos/API-REST.md) dice que las colecciones van en plural. "Pokémon" es invariable (un Pokémon, dos Pokémon), así que la URL es `/api/pokemon`. PokeAPI hace lo mismo.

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

> **AVANZADO. Cuenta las `select`.** Lanza `GET /api/v1/entrenadores` y cuenta las `select` que aparecen en la consola: una para los entrenadores y... ¿cuántas más? ¿Por qué? **Apúntalo**: es el famoso **problema N+1**, y lo resolveremos en el paso 10.

### Retos del paso 3

1. Añade `GET /api/v1/entrenadores/{id}`, que devuelva 500 de momento si el entrenador no existe.
2. Añade `GET /api/v1/entrenadores/{id}/pokemon` con los Pokémon de un entrenador. Fíjate en la URL: es un **subrecurso** (regla 3 de [API-REST.md](../conceptos/API-REST.md)). Pista: puedes añadir a `PokemonRepository` un método `List<Pokemon> findByEntrenadorId(Long entrenadorId)`.
3. ¿Qué devuelve el reto anterior para Hugo? ¿Y para un entrenador que no existe? ¿Deberían ser iguales?

---

## Lo que viene en la Fase I

Esto es lo que se construye en cada paso. Se irá redactando a medida que avancemos.

### Paso 4. Capturar, entrenar y liberar

| Operación | Petición | Código | Respuesta del controlador |
|---|---|---|---|
| Capturar un Pokémon | `POST /api/v1/pokemon` | 201 Created | `ResponseEntity.created(uri).body(dto)` |
| Cambiar apodo o nivel | `PUT /api/v1/pokemon/{id}` | 200 OK | `ResponseEntity.ok(dto)` |
| Liberar un Pokémon | `DELETE /api/v1/pokemon/{id}` | 204 No Content | `ResponseEntity.noContent().build()` |

`PokemonRequest` con validaciones: nivel entre 1 y 100 (`@Min`, `@Max`), especie obligatoria, entrenador existente. Aparece `toModelEntity` en el mapper. La URI del recurso creado (cabecera `Location`) se construye con `ServletUriComponentsBuilder`.

### Paso 5. Errores con `ProblemDetail`

`@RestControllerAdvice` que convierte las excepciones en respuestas `ProblemDetail`: 404 para `RecursoNoEncontradoException`, 400 para los errores de `@Valid`. Se acaba el 500 del paso 3.

### Paso 6. Tests

- Tests de repositorio con `@DataJpaTest`.
- Tests del controlador con MockMvc: códigos de estado y JSON de respuesta.

Los starters de test los añade Initializr al elegir las dependencias.

### Paso 7. Consultas y paginación

- Consultas derivadas: `findByEntrenadorNombre`, `findByNivelGreaterThanEqual`, `findByEspecieContainingIgnoreCase`.
- `@Query` con JPQL: los Pokémon de una ciudad.
- `GET /api/pokemon?especie=pika&nivelMin=20&page=0&size=5&sort=nivel,desc` con `Pageable` y `Page`.

### Paso 8. Seguridad con JWT

- Relación **1:1** Usuario ↔ Entrenador.
- `UserDetailsService` propio (adaptador, como en la UT02).
- Login con `POST /api/auth/login`, que devuelve el token.
- La API valida el token con el soporte de JWT de Spring Security (`oauth2ResourceServer().jwt()`), sin filtro propio. Los roles van dentro del token.
- API sin estado: sin sesión y sin CSRF. 401 y 403 en JSON.
- Roles ADMIN y USER y autorización por propietario: `GET /api/mis-pokemon`, y solo tú puedes liberar tus Pokémon.
- Tests con `jwt()` de `spring-security-test`.
- Anexo opcional: destripar un filtro JWT escrito a mano para ver qué hace Spring por nosotros.

### Paso 9. Documentación con Swagger/OpenAPI

Documentación automática de la API y prueba de los endpoints desde el navegador, incluido el envío del token.

---

# FASE II. Avanzado

Esto es lo que se construye en cada paso. Se irá redactando a medida que avancemos.

### Paso 10. Carga perezosa a fondo

- Qué es `open-in-view` y por qué en la Fase I nunca ha saltado una `LazyInitializationException`.
- Ponemos `spring.jpa.open-in-view=false` y vemos cómo fallan los mappers del paso 3.
- Soluciones: `@Transactional` en el servicio y `JOIN FETCH`.
- El problema N+1 que contamos en el paso 3 y cómo resolverlo.

### Paso 11. La Pokédex con PokeAPI

Nuevas entidades `Especie` (número de Pokédex, nombre, imagen, estadísticas base) y `Tipo` (fuego, agua, planta...), con relación **N:M**. `Pokemon.especie` deja de ser un texto y pasa a ser un `@ManyToOne` a `Especie`.

`POST /api/especies/importar?desde=1&hasta=151` usa **`RestClient`** para llamar a `https://pokeapi.co/api/v2/pokemon/{id}` y guarda en nuestra BD las especies que aún no tenemos.

Conceptos:

- Nuestra API es **servidor** para Postman y, a la vez, **cliente** de PokeAPI.
- `record` para leer el JSON externo sin mapear todos sus campos.
- **Caché en nuestra BD**: PokeAPI pide no repetir llamadas, porque sus datos no cambian. Importamos una vez y después consultamos nuestra BD.
- Qué devolver si PokeAPI falla o la especie no existe (404 frente a 502).

### Paso 12. Gimnasios y combates

Nueva entidad `Gimnasio` (nombre, ciudad, tipo, líder, medalla). Un entrenador se enfrenta a un gimnasio: la entidad intermedia `Combate` guarda la **fecha** y el **resultado**. Ya no vale `@ManyToMany`: la tabla intermedia tiene datos propios, así que se convierte en una entidad con dos `@ManyToOne`.

Reglas de negocio con **409 Conflict**: no puedes retar a un gimnasio cuya medalla ya tienes, ni combatir sin Pokémon.

### Paso 13. Transacciones: el intercambio

`POST /api/intercambios` con dos Pokémon de entrenadores distintos: cada uno pasa al otro entrenador y se guarda el `Intercambio` con su fecha. **O se hace todo o no se hace nada**: provocaremos un error a mitad del intercambio para ver cómo `@Transactional` deshace los cambios (*rollback*).

### Paso 14. Informes

JPQL con `GROUP BY`, `COUNT` y resultados directamente en un `record`:

- Ranking de la liga: entrenadores ordenados por medallas.
- Tipos más capturados.
- Pokémon más usados en combates ganados.

### Paso 15. MySQL con Docker Compose

Cambiamos H2 por MySQL en un contenedor: una dependencia y `application.properties`, **sin tocar ni una línea de Java**. Es la mejor demostración de para qué sirve JPA.
