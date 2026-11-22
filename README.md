# Angular Architecture & Reactive Programming Guide 🅰️

> **Guía de Arquitectura de Aplicaciones Web en Angular:** Inyección de Dependencias, Programación Reactiva con RxJS, Enrutamiento Declarativo y Componentes de Presentación vs Contenedores.

[![Angular](https://img.shields.io/badge/Angular-CLI_1.7+-DD0031?logo=angular&logoColor=white)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-2.4+-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![RxJS](https://img.shields.io/badge/RxJS-5.x+-B7178C?logo=reactivex&logoColor=white)](https://rxjs.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 Tabla de Contenidos
1. [Introducción y Propósito Arquitectónico](#-introducción-y-propósito-arquitectónico)
2. [Diagrama de Arquitectura y Flujo de Dependencias](#-diagrama-de-arquitectura-y-flujo-de-dependencias)
3. [Pilares Fundamentales del Framework](#-pilares-fundamentales-del-framework)
   - [1. Inyección de Dependencias (DI) y Capa de Servicios](#1-inyección-de-dependencias-di-y-capa-de-servicios)
   - [2. Programación Reactiva con RxJS: Pipeline de Búsqueda](#2-programación-reactiva-con-rxjs-pipeline-de-búsqueda)
   - [3. Enrutamiento Declarativo y Parámetros de Ruta](#3-enrutamiento-declarativo-y-parámetros-de-ruta)
   - [4. Simulación de Backend con In-Memory Web API](#4-simulación-de-backend-con-in-memory-web-api)
4. [Evolución: De NgModules a Standalone Components y Signals](#-evolución-de-ngmodules-a-standalone-components-y-signals)
5. [Instalación y Ejecución](#-instalación-y-ejecución)
6. [Autor](#-autor)

---

## 📖 Introducción y Propósito Arquitectónico

La arquitectura de Angular se diferencia de otras soluciones frontend por ser un **framework integral y fuertemente tipado**, diseñado con principios de inversión de control (*IoC*), inyección de dependencias (*DI*) y flujos reactivos basados en streams de eventos (*RxJS*).

Este repositorio implementa la aplicación de referencia (*Tour of Heroes*), sirviendo como caso de estudio práctico de:
* **Separación de Responsabilidades:** Los componentes se centran estrictamente en la experiencia de usuario y la presentación, delegando la obtención y persistencia de datos a servicios inyectables.
* **Manejo Asíncrono Avanzado:** Tratamiento de eventos de entrada y peticiones HTTP como flujos continuos (*Observable Streams*), evitando llamadas redundantes al servidor.
* **Navegación SPA:** Transición fluida entre vistas sin recarga del navegador mediante `RouterModule`.

---

## 📐 Diagrama de Arquitectura y Flujo de Dependencias

```mermaid
flowchart TD
    subgraph Routing["Enrutamiento (AppRoutingModule)"]
        Routes["Rutas: /dashboard, /heroes, /detail/:id"]
    end

    subgraph UIComponents["Capa de Componentes"]
        App["AppComponent (Shell)"]
        Dashboard["DashboardComponent<br/>(Top Heroes)"]
        Heroes["HeroesComponent<br/>(Listado Completo)"]
        Detail["HeroDetailComponent<br/>(Detalle / Edición)"]
        Search["HeroSearchComponent<br/>(Búsqueda Reactiva)"]
    end

    subgraph ServiceLayer["Capa de Servicios & Dominio"]
        HeroService["HeroService (@Injectable)<br/>CRUD Operations"]
        HeroSearchService["HeroSearchService<br/>Filter Queries"]
        InMemoryAPI["InMemoryDataService<br/>Mock Backend API"]
    end

    Routes --> App
    App --> Dashboard
    App --> Heroes
    App --> Detail
    Dashboard --> Search

    Dashboard -->|"DI"| HeroService
    Heroes -->|"DI"| HeroService
    Detail -->|"DI"| HeroService
    Search -->|"DI"| HeroSearchService

    HeroService -->|"HTTP"| InMemoryAPI
    HeroSearchService -->|"HTTP"| InMemoryAPI
```

---

## 🧠 Pilares Fundamentales del Framework

### 1. Inyección de Dependencias (DI) y Capa de Servicios

En Angular, los servicios son clases singleton o de ciclo de vida delimitado anotadas con `@Injectable()`. El sistema jerárquico de inyectores desacopla a los componentes de la lógica de red:

```typescript
@Injectable()
export class HeroService {
  private heroesUrl = 'app/heroes';

  constructor(private http: Http) { }

  getHeroes(): Promise<Array<Hero>> {
    return this.http
      .get(this.heroesUrl)
      .toPromise()
      .then(response => response.json().data as Hero[])
      .catch(this.handleError);
  }
}
```

* **Beneficio:** Si la implementación del backend cambia de una API REST a GraphQL o WebSockets, solo se modifica `HeroService`; ningún componente de la vista se ve alterado.

---

### 2. Programación Reactiva con RxJS: Pipeline de Búsqueda

Uno de los patrones más potentes demostrados en `HeroSearchComponent` es la gestión reactiva de entradas de texto con autocompletado en tiempo real, previniendo condiciones de carrera (*Race Conditions*) y sobrecarga de red:

```typescript
export class HeroSearchComponent implements OnInit {
  heroes: Observable<Hero[]>;
  private searchTerms = new Subject<string>();

  search(term: string): void {
    // Emite el término tipeado en el stream reactivo
    this.searchTerms.next(term);
  }

  ngOnInit(): void {
    this.heroes = this.searchTerms
      .debounceTime(300)        // 1. Espera 300ms de inactividad antes de procesar
      .distinctUntilChanged()   // 2. Descarta si el texto no cambió respecto a la última búsqueda
      .switchMap(term => term   // 3. Cancela la petición anterior en vuelo y conmuta a la nueva
        ? this.heroSearchService.search(term)
        : Observable.of<Hero[]>([]))
      .catch(error => {
        console.error(`Error en búsqueda: ${error}`);
        return Observable.of<Hero[]>([]);
      });
  }
}
```

#### Operadores Explicados:
| Operador | Propósito Arquitectónico |
| :--- | :--- |
| `debounceTime(300)` | Evita saturar la red por cada tecla pulsada, esperando a que el usuario termine de escribir. |
| `distinctUntilChanged()` | Si el usuario presiona una tecla especial o borra y reescribe lo mismo, no re-ejecuta la búsqueda. |
| `switchMap()` | Si una petición previa aún no responde y el usuario ingresa un nuevo término, la petición vieja se cancela inmediatamente en el cliente, eliminando *race conditions*. |

---

### 3. Enrutamiento Declarativo y Parámetros de Ruta

El módulo `AppRoutingModule` mapea URLs a componentes de forma declarativa:

```typescript
const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: DashboardComponent },
  { path: 'detail/:id', component: HeroDetailComponent },
  { path: 'heroes', component: HeroesComponent }
];
```

En `HeroDetailComponent`, el parámetro de la ruta se extrae asíncronamente observando los `params` de `ActivatedRoute`:

```typescript
this.route.params
  .switchMap((params: Params) => this.heroService.getHero(+params['id']))
  .subscribe(hero => this.hero = hero);
```

---

### 4. Simulación de Backend con In-Memory Web API

Para permitir desarrollo y testing autónomo sin depender de un servidor externo, el proyecto usa `angular-in-memory-web-api`. Éste intercepta las solicitudes del cliente HTTP de Angular y responde localmente con datos simulados en memoria:

```typescript
export class InMemoryDataService implements InMemoryDbService {
  createDb() {
    let heroes = [
      { id: 11, name: 'Mr. Nice' },
      { id: 12, name: 'Narco' },
      { id: 13, name: 'Bombasto' },
      { id: 14, name: 'Celeritas' }
    ];
    return { heroes };
  }
}
```

---

## 🚀 Evolución: De NgModules a Standalone Components y Signals

Este repositorio documenta el estándar clásico modular de Angular con `NgModule`. En las versiones modernas de Angular (v16–v18+):
1. **Standalone Components:** La necesidad de `app.module.ts` desaparece; los componentes declaran directamente sus dependencias (`imports: [CommonModule, RouterModule]`).
2. **Signals (`signal()`, `computed()`):** Permiten reactividad de grano fino sin necesidad de recurrir a RxJS para todo el estado interno.
3. **`inject()` Function:** La inyección de dependencias ya no requiere constructores verbosos:
   ```typescript
   private heroService = inject(HeroService);
   ```

---

## 💻 Instalación y Ejecución

1. **Clonar repositorio:**
   ```bash
   git clone https://github.com/KevinAndrey96/angular-tuto.git
   cd angular-tuto
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar servidor de desarrollo:**
   ```bash
   npm start
   # o bien: ng serve
   ```
   Navega a [http://localhost:4200/](http://localhost:4200/).

---

## 👨‍💻 Autor

**Kevin Andrey Herrera Silva**  
*Senior Backend Engineer & Software Architect*  
* GitHub: [@KevinAndrey96](https://github.com/KevinAndrey96)  
* Email: kahs_kevin@hotmail.com
