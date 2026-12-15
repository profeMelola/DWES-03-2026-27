# Inyección de dependencias e hilos en Spring

Dos ideas que conviene no mezclar:

| Momento | Qué pasa | Cuántas veces |
|---|---|---|
| **Al arrancar la aplicación** | Spring crea los componentes y los conecta entre sí (inyección) | **Una** vez |
| **Al llegar cada petición** | Un hilo del servidor ejecuta el método del controlador | **Una vez por petición** |

---

## 1. Al arrancar: Spring crea y conecta los componentes

Al arrancar, Spring busca las clases anotadas como componentes (`@RestController`, `@Service`, `@Component`, los repositorios...) y crea **un objeto de cada una**.

Para crear un componente, Spring mira su constructor. Si necesita otros componentes, primero crea esos y después se los pasa:

```java
@RestController
@RequiredArgsConstructor                     // Lombok genera el constructor con los atributos final
public class PokemonRestController {

    private final PokemonService pokemonService;   // ← Spring lo pasa por el constructor
}

@Service
@RequiredArgsConstructor
public class PokemonService {

    private final PokemonRepository pokemonRepository;
    private final PokemonMapper pokemonMapper;
}
```

```mermaid
flowchart LR
    R[PokemonRepository] --> S[PokemonService]
    M[PokemonMapper] --> S
    S --> C[PokemonRestController]
```

Spring crea primero el repositorio y el mapper, después el servicio (con ellos dentro) y por último el controlador (con el servicio dentro). A esto se le llama **inyección de dependencias**: la clase no hace `new`, se lo dan hecho.

> Todo esto ocurre **antes** de que llegue la primera petición. Cuando la aplicación dice `Started ... in 2.3 seconds`, ya están todos los componentes creados y conectados.

### Un solo objeto de cada componente (*singleton*)

Por defecto, Spring crea **un único objeto** de cada componente y lo reutiliza siempre. Hay un solo `PokemonService` en toda la aplicación, lo usen 1 o 1000 peticiones.

---

## 2. Al llegar una petición: los hilos

Spring Boot lleva dentro un servidor web, **Tomcat**. Tomcat tiene un grupo de **hilos** preparados (hasta 200 por defecto). Cada petición HTTP que llega la atiende un hilo libre; al terminar, el hilo vuelve al grupo y espera la siguiente.

Los hilos no los crea Spring ni nosotros: los gestiona Tomcat.

```mermaid
flowchart LR
    A[Petición A] --> H1[Hilo 1]
    B[Petición B] --> H2[Hilo 2]
    C[Petición C] --> H3[Hilo 3]
    H1 --> CT[El MISMO PokemonRestController]
    H2 --> CT
    H3 --> CT
    CT --> SV[El MISMO PokemonService]
```

Tres peticiones a la vez, tres hilos... y **un solo** controlador y **un solo** servicio. Los tres hilos ejecutan los mismos métodos, sobre los mismos objetos, al mismo tiempo.

---

## 3. ¿Por qué no se pisan?

Porque los componentes **no guardan datos de ninguna petición**:

| Dónde | Qué guarda | ¿Lo comparten los hilos? |
|---|---|---|
| Atributos del componente (`private final ...`) | Otros componentes: el repositorio, el mapper... Nunca cambian. | Sí, pero no pasa nada: solo se leen |
| Parámetros y variables locales del método | Los datos de **esta** petición: el `id`, el `request`, el Pokémon buscado... | **No**: cada hilo tiene los suyos |

```java
public PokemonResponse buscarPorId(Long id) {          // id: de este hilo
    Pokemon pokemon = obtenerEntidad(id);              // pokemon: de este hilo
    return pokemonMapper.toDto(pokemon);
}
```

> **Una comparación.** El servicio es una **receta pegada en la pared de la cocina**. Solo hay una, y muchos cocineros la siguen a la vez, cada uno con **sus propios ingredientes**. La receta no cambia; los ingredientes no se mezclan.

---

## 4. La regla: nada de datos de la petición en los atributos

```java
@Service
@RequiredArgsConstructor
public class PokemonService {

    private final PokemonRepository pokemonRepository;   // ✓ un componente: no cambia

    private Pokemon ultimoBuscado;                       // ✗ dato de una petición
}
```

`ultimoBuscado` es **uno solo** para todos los hilos:

| Momento | Hilo 1 (petición de Lucía) | Hilo 2 (petición de Mateo) | `ultimoBuscado` |
|---|---|---|---|
| 1 | Guarda Pikachu | | Pikachu |
| 2 | | Guarda Squirtle | Squirtle |
| 3 | Lee `ultimoBuscado`... | | **Squirtle** ✗ |

Lucía recibe el Pokémon de Mateo. Y no siempre: solo cuando dos peticiones coinciden en el tiempo, por eso es un error muy difícil de encontrar.

**Regla:** en un componente, los atributos son solo otros componentes (`private final`). Los datos de cada petición van en parámetros y variables locales.

---

## 5. ¿Y la base de datos?

Con `@Transactional`, Spring abre una **sesión de Hibernate para cada hilo**. Aunque dos peticiones usen el mismo `PokemonService` a la vez, cada una trabaja con su propia sesión y sus propias entidades.

---

