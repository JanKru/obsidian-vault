#angular #hexagonale_architektur
> **Originalartikel:** Thomas Toledo, _Hexagonal Architecture with Angular_ (16.02.2026) [https://thomastoledo.github.io/formation/angular/typescript/javascript/training/2026/02/16/hexagonal-architecture-with-angular.html](https://thomastoledo.github.io/formation/angular/typescript/javascript/training/2026/02/16/hexagonal-architecture-with-angular.html) **Beispiel-Repository:** [https://github.com/thomastoledo/hexagonal-architecture-angular-template](https://github.com/thomastoledo/hexagonal-architecture-angular-template)
> 
> Die Diagramme sind in [Mermaid](https://mermaid.js.org/) geschrieben und werden z. B. in GitHub, GitLab, Azure DevOps oder VS Code (mit Mermaid-Erweiterung) direkt als Grafik angezeigt.

> 🧭 **Lesehinweis**
> 
> - **Kapitel 1–10** fassen den Artikel zusammen und erklären die Grundbegriffe – geschrieben für Junior-Entwickler:innen. Stellen, an denen der Artikel zu kurz greift, sind mit **⚠️ Kritische Einordnung**markiert – diese Muster bitte **nicht** 1:1 übernehmen.
>     
> - **Kapitel 11** ergänzt den **fachlichen Schnitt nach Manfred Steyer** (Strategic Design), den der Artikel nicht behandelt.
>     
> - **Kapitel 12** ist die **Blaupause für ein neues Projekt**: Entscheidungen, Struktur, Code-Vorlagen und Fallstricke aus der Praxis.
>     
> - **Kapitel 13** vertieft das State-Management mit **NgRx Signal Store** als Alternative zur schlanken Variante aus Kapitel 12.
>     

---

## TL;DR – Das Wichtigste in 5 Sätzen

1. In wachsenden Angular-Apps landet Geschäftslogik oft verstreut in Komponenten und Services – das macht den Code schwer änderbar und schwer testbar.
    
2. **Hexagonale Architektur** (auch **Ports & Adapters**) trennt den **Kern** (fachliche Logik) strikt von **technischen Details** (Angular, HTTP, Datenbank, Browser).
    
3. Der Kern beschreibt über **Ports** (TypeScript-Interfaces), _was_ er braucht; **Adapter** (konkrete Klassen) implementieren, _wie_ das technisch passiert.
    
4. **Abhängigkeiten zeigen immer nach innen**: Die UI und die Infrastruktur kennen den Kern – der Kern kennt aber weder Angular noch HTTP.
    
5. Ergebnis: Die Geschäftslogik ist mit reinem TypeScript (ohne `TestBed`) testbar, und Technik (z. B. REST → GraphQL) lässt sich austauschen, ohne den Kern anzufassen.
    

---

## 1. Das Problem: Wie Angular-Apps „verwildern“

Angular-Apps brechen nicht über Nacht zusammen – sie **driften** langsam auseinander. Am Anfang ist alles sauber (Komponente → Service → HTTP-Call). Mit der Zeit und mit Zeitdruck passiert Folgendes:

| Symptom                                              | Was konkret passiert                                                                                                                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Geschäftslogik „sickert“ in Komponenten/Services** | Validierungsregeln und `if`-Abfragen für Fachregeln stehen direkt in `submit()`. Ein Service macht HTTP-Calls, wandelt DTOs um, trifft Entscheidungen _und_ verwaltet UI-State. |
| **Enge Kopplung (Tight Coupling)**                   | UI, HTTP und Fachregeln verschmelzen zu einer Schicht. Ändert sich die API, muss man Fachlogik anfassen; ändert sich eine Regel, muss man eine Komponente ändern.               |
| **Schwieriges Testen**                               | Um eine simple Fachregel zu testen, braucht man `TestBed`, `HttpClientTestingModule`, DI-Setup usw. → Tests sind langsam und schwerfällig.                                      |
| **Infrastruktur schwer austauschbar**                | API-Response-Formate werden direkt in Komponenten benutzt. Ein Wechsel (z. B. Offline-Modus) zieht Änderungen durch die ganze Codebasis.                                        |

**Kernaussage des Autors:** Das Problem ist nicht Angular selbst, sondern das **Fehlen von Architekturgrenzen**.

```mermaid
flowchart LR
    subgraph Vorher["❌ Ohne Grenzen: alles in einer Komponente/einem Service"]
        C["Komponente / Service"]
        C --- R["Fachregeln<br/>(z. B. min. 20 Zeichen)"]
        C --- H["HttpClient<br/>+ DTO-Umwandlung"]
        C --- U["UI-State<br/>(Formular, Fehler)"]
    end
```

> 📚 **Begriff erklärt – Kopplung & Separation of Concerns:** „Separation of Concerns“ bedeutet, dass jeder Teil des Programms genau _ein_ Thema verantwortet. → [Wikipedia: Separation of Concerns (DE)](https://de.wikipedia.org/wiki/Separation_of_Concerns) → [Wikipedia: Kopplung (Softwareentwicklung)](https://de.wikipedia.org/wiki/Kopplung_\(Softwareentwicklung\))

---

## 2. Was ist hexagonale Architektur?

Die hexagonale Architektur wurde von **Alistair Cockburn** beschrieben. Sie ist ein Strukturmuster, das den **Kern einer Anwendung vor wechselnden äußeren Einflüssen schützt**. Sie ist weder an Angular noch an Frontend/Backend gebunden.

> **Grundidee:** Die Geschäftslogik darf **nicht** von technischen Details abhängen.

Das „Sechseck“ ist nur ein Bild: Es soll zeigen, dass eine Anwendung **viele Ein- und Ausgänge** haben kann (UI, Tests, HTTP, Datenbank, …). Die sechs Ecken haben keine besondere Bedeutung.

### 2.1 Das Gesamtbild

```mermaid
flowchart LR
    subgraph Aussen_links["Treibende Seite (Input)"]
        UI["Angular-Komponente<br/>(UI-Adapter)"]
        TEST["Unit-Test<br/>(Vitest)"]
    end

    subgraph Kern["🟡 KERN (reines TypeScript)"]
        direction TB
        UC["Application Layer<br/>Use Cases<br/>z. B. CreateTicketUseCase"]
        DOM["Domain<br/>Entities, Value Objects,<br/>Geschäftsregeln"]
        PORT{{"Port (Interface)<br/>TicketRepositoryPort"}}
        UC --> DOM
        UC --> PORT
    end

    subgraph Aussen_rechts["Getriebene Seite (Output)"]
        HTTP["HttpTicketRepositoryAdapter<br/>(Angular HttpClient)"]
        FAKE["FakeTicketRepositoryAdapter<br/>(für Tests)"]
        API[("Backend /api/tickets")]
    end

    UI -->|ruft auf| UC
    TEST -->|ruft auf| UC
    HTTP -. implementiert .-> PORT
    FAKE -. implementiert .-> PORT
    HTTP --> API
```

### 2.2 Ports & Adapter – die zwei zentralen Begriffe

|Begriff|Was es ist|Beispiel im Artikel|
|---|---|---|
|**Port**|Ein **Interface** (Vertrag). Beschreibt, _was_ der Kern braucht oder anbietet – ohne Technik.|`TicketRepositoryPort` mit `create(ticket)`|
|**Adapter**|Eine **konkrete Implementierung** eines Ports mit einer bestimmten Technologie.|`HttpTicketRepositoryAdapter` (nutzt `HttpClient`), `FakeTicketRepositoryAdapter` (In-Memory für Tests)|

Analogie: Ein **Port** ist wie eine **Steckdose** (genormte Schnittstelle). Ein **Adapter** ist das **Gerät/Netzteil**, das in diese Steckdose passt. Solange der Stecker passt, ist dem Stromnetz egal, welches Gerät dranhängt.

Der Autor zeigt, dass man Ports unterschiedlich fein schneiden kann:

```typescript
// Feingranular: ein Port pro Operation
export interface CreateTicketPort { create(ticket: Ticket): Promise<void>; }
export interface GetTicketPort    { getById(id: string): Promise<Ticket | null>; }
export interface UpdateTicketPort { update(ticket: Ticket): Promise<void>; }
export interface DeleteTicketPort { delete(id: string): Promise<void>; }
```

**Praxistipp des Autors:** Mit **einem globaleren Port** starten (z. B. `TicketRepositoryPort`) und ihn erst **aufteilen, wenn er zu groß wird**. Optional kann man Lese- und Schreiboperationen trennen (CQRS).

> 📚 **Quellen:** → [Alistair Cockburn: Hexagonal Architecture (Originalartikel)](https://alistair.cockburn.us/hexagonal-architecture/) → [Martin Fowler: CQRS](https://martinfowler.com/bliki/CQRS.html) → [Martin Fowler: Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)

### 2.3 Die Schichten im Überblick

```mermaid
flowchart TB
    subgraph L4["UI (Angular-Komponenten) – Input-Adapter"]
        subgraph L3["Infrastructure (HTTP, Storage, Uhrzeit, UUID) – Output-Adapter"]
            subgraph L2["Application (Use Cases, Commands, Ports)"]
                subgraph L1["Domain (Entities, Value Objects, Regeln)"]
                    D[" "]
                end
            end
        end
    end
    style L1 fill:#ffe08a,stroke:#b8860b
    style L2 fill:#cfe8ff,stroke:#1e6fb8
    style L3 fill:#e3f7e3,stroke:#2e8b57
    style L4 fill:#f3e3ff,stroke:#7b3fb8
```

|Schicht|Enthält|Darf **nicht** enthalten|
|---|---|---|
|**Domain**|Entities, Value Objects, Geschäftsregeln, Invarianten|Angular, `HttpClient`, RxJS, Browser-APIs, Persistenz|
|**Application**|Use Cases, Command-/Result-Modelle, Ports|HTTP-Implementierung, DB-Zugriff, Angular-State|
|**Infrastructure**|Adapter für HTTP, DB, LocalStorage, Systemuhr, UUID|Geschäftsregeln|
|**UI**|Komponenten, Formulare, Darstellungslogik|Geschäftsregeln (delegiert an Use Cases)|

### 2.4 Domain-Begriffe kurz erklärt

- **Entity** – Objekt mit **Identität** und Lebenszyklus. Zwei Tickets mit identischem Inhalt sind _verschieden_, wenn ihre `id` verschieden ist.
    
- **Value Object** – Objekt **ohne Identität**, meist **unveränderlich (immutable)**. Zwei `Email`-Objekte mit demselben Wert sind gleichwertig.
    
- **Invariante** – Bedingung, die **immer** gelten muss, damit ein Objekt gültig ist (z. B. „eine E-Mail hat ein gültiges Format“).
    

> 📚 **Quellen (Domain-Driven Design):** → [Martin Fowler: Value Object](https://martinfowler.com/bliki/ValueObject.html) → [Martin Fowler: Evans Classification (Entity, Value Object, Service)](https://martinfowler.com/bliki/EvansClassification.html) → [Wikipedia: Domain-driven Design (DE)](https://de.wikipedia.org/wiki/Domain-driven_Design)

### 2.5 Die Abhängigkeitsregel (Dependency Rule) – die wichtigste Regel!

> **Abhängigkeiten zeigen nur nach innen.**

```mermaid
flowchart LR
    UI["UI<br/>(Angular)"] --> APP
    INFRA["Infrastructure<br/>(HttpClient)"] --> APP
    APP["Application<br/>(Use Cases, Ports)"] --> DOM["Domain<br/>(kennt niemanden)"]
    INFRA --> DOM
    style DOM fill:#ffe08a,stroke:#b8860b
```

- Infrastructure → hängt ab von Application und Domain
    
- Application → hängt ab von Domain
    
- Domain → hängt von **nichts** ab
    

„Hängt ab von“ heißt praktisch: **darf** `**import**` **darauf machen**. Die Domain importiert also nie etwas aus `@angular/*`, `rxjs` oder den Adaptern.

Wie funktioniert das, obwohl der Use Case doch HTTP _benutzt_? Durch **Dependency Inversion**: Der Use Case kennt nur das Interface (Port). Die konkrete Klasse (Adapter) wird ihm **von außen übergeben** (Dependency Injection).

> 📚 **Quellen:** → [Wikipedia: Dependency-Inversion-Prinzip (DE)](https://de.wikipedia.org/wiki/Dependency-Inversion-Prinzip) → [Robert C. Martin: The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) (eng verwandtes Konzept mit derselben Abhängigkeitsregel) → [Angular: Dependency Injection Guide](https://angular.dev/guide/di)

---

## 3. Das Beispiel: „Support-Ticket erstellen“

### 3.1 Szenario

Ein Nutzer füllt ein „Contact Support“-Formular aus (**Titel/Subject**, **Beschreibung**, **E-Mail**), klickt auf **Create Ticket**und erhält das erstellte Ticket (mit ID) zurück.

### 3.2 Geschäftsregeln

1. **Titel darf nicht leer sein.**
    
2. **Beschreibung muss mindestens 20 Zeichen haben.**
    
3. **Max. 3 Tickets pro Stunde pro E-Mail** (Rate Limiting – wird laut Artikel vom **Backend** umgesetzt).
    
4. **Ein Ticket hat einen Status:** `open`, `in_progress`, `closed`.
    

### 3.3 Ablauf des Use Cases

1. Eingaben **validieren**
    
2. **Domain-Objekt** bauen
    
3. Über den **Port speichern**
    
4. Erzeugtes **Ticket zurückgeben**
    

```mermaid
sequenceDiagram
    actor User as Nutzer
    participant C as CreateTicket<br/>(Angular-Komponente)
    participant UC as CreateTicketUseCase<br/>(Application)
    participant E as Email<br/>(Value Object)
    participant P as TicketRepositoryPort<br/>(Interface)
    participant A as HttpTicketRepositoryAdapter<br/>(Infrastructure)
    participant M as Mapper
    participant B as Backend /api/tickets

    User->>C: Formular ausfüllen & absenden
    C->>UC: execute({ title, description, email })
    UC->>UC: Titel leer? Beschreibung < 20 Zeichen?
    UC->>E: Email.tryCreate(email)
    E-->>UC: { ok, value }
    UC->>P: create(newTicket)
    Note over P,A: Zur Laufzeit steckt hinter dem Port<br/>der HTTP-Adapter (per Angular DI)
    P->>A: create(newTicket)
    A->>M: toCreateTicketRequestDto(newTicket)
    M-->>A: DTO
    A->>B: POST /api/tickets (DTO)
    B-->>A: TicketResponseDto (JSON)
    A->>M: toDomainTicket(dto)
    M-->>A: Ticket (Domain)
    A-->>UC: Promise<Ticket>
    UC-->>C: Ticket
    C-->>User: Formular zurücksetzen / Fehler anzeigen
```

---

## 4. Projektstruktur

```
src/app/
├── domain/
│   ├── entities/          → Ticket.ts
│   ├── value-objects/     → Email.ts
│   └── ports/             → TicketRepositoryPort.ts
├── application/
│   └── use-cases/         → CreateTicketUseCase.ts
├── infrastructure/
│   └── adapters/
│       └── http/
│           ├── dtos/      → create-ticket-request.dto.ts, ticket-response.dto.ts
│           ├── mappers/   → http-ticket.mapper.ts
│           └── HttpTicketRepositoryAdapter.ts
├── ui/
│   ├── tickets/create-ticket/   → Angular-Komponente
│   └── validators/              → trimmed.validators.ts
├── di/
│   └── provide-tickets.ts       → Provider-Funktion provideTickets() („Verdrahtung“ für Angular DI)
└── testing/
    └── fakes/                   → FakeTicketRepositoryAdapter.ts
```

> ℹ️ **Hinweis:** Im Artikel liegt der Port zuerst unter `domain/ports`, in den späteren Imports aber unter `application/ports`. Beides ist verbreitet – entscheidend ist nur, dass der Port **im Kern** liegt und frei von Framework-Code ist.

Jeder Ordner hat eine klare Rolle – **die Ordnerstruktur kodiert die Abhängigkeitsrichtung**.

---

## 5. Die Schichten im Code

### 5.1 Domain – fachliche Konzepte

**Entity** `**Ticket**` (mit Hilfstyp `NewTicket` für noch nicht gespeicherte Tickets):

```
export interface Ticket {
  id: string;
  trackingId: string;
  title: string;
  description: string;
  status: 'open' | 'in_progress' | 'closed';
  email: Email;
  createdAt: Date;
  updatedAt?: Date;
}

// Ticket ohne die Felder, die erst beim Speichern entstehen
export type NewTicket = Omit<Ticket, 'id' | 'trackingId' | 'status' | 'createdAt' | 'updatedAt'>;
```

**Value Object** `**Email**` – prüft und normalisiert (trim + lowercase) die Adresse. Der Konstruktor ist `private`, man kann eine `Email` also **nur über die Fabrikmethoden** erzeugen und damit nie eine ungültige E-Mail haben:

```
export class Email {
  private constructor(private readonly value: string) {}

  static create(raw: string): Email { /* wirft Fehler, wenn ungültig */ }
  static tryCreate(raw: string): { ok: boolean; value?: Email; error?: 'EMPTY' | 'INVALID_FORMAT' } { /* ... */ }
  getValue(): string { return this.value; }
}
```

> 📚 TypeScript-Hilfstyp `Omit` → [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html#omittype-keys)

**Port** `**TicketRepositoryPort**`**:**

```typescript
export interface TicketRepositoryPort {
  create(ticket: NewTicket): Promise<Ticket>;
}
```

#### Warum `Promise` und nicht `Observable`?

||`Promise`|`Observable` (RxJS)|
|---|---|---|
|Herkunft|JavaScript-Standard|Externe Bibliothek (RxJS)|
|Liefert|**genau ein** Ergebnis|**beliebig viele** Werte über die Zeit (Stream)|
|Im Kern erlaubt?|✅ ja – keine Framework-Abhängigkeit|⚠️ nur, wenn der Stream **fachlich** gemeint ist|

- **Promise** für einmalige Operationen („Ticket anlegen“).
    
- **Observable** nur, wenn die Fachlichkeit selbst ein Strom ist (Live-Updates per WebSocket, Statusänderungen, Benachrichtigungs-Feeds).
    
- Der **Adapter** darf intern ruhig `HttpClient`/`Observable` nutzen und wandelt am Ende mit `firstValueFrom` in ein `Promise` um.
    

> ⚠️ **Kritische Einordnung – Promise-only-Ports**
> 
> - Die Begründung „RxJS ist an Angular gebunden“ stimmt so nicht: RxJS ist eine eigenständige Bibliothek. Das tragfähige Argument ist „Sprachstandard statt Fremdbibliothek im Kern“.
>     
> - Ein `Promise` ist **nicht abbrechbar**. Wird eine Anfrage durch eine neuere überholt (Nutzer ändert Eingaben, navigiert weg), fehlt ohne `AbortSignal` jede Möglichkeit, sie zu stoppen.
>     
> - Modernes Angular ist **signal-first** (`resource`, `httpResource`). Promise-Ports passen gut dazu – `resource()` erwartet einen Promise-Loader und liefert ein `abortSignal` mit, das man bis in den Adapter durchreichen kann.
>     
> 
> **Empfehlung:** Ports liefern `Promise` und nehmen optional ein `AbortSignal` entgegen; der Feature-State nutzt `resource()` (siehe [12.6](#126-application-use-cases-und-ports) und [12.9](#129-state-management)).

> 📚 **Quellen:** → [MDN: Promise (DE)](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise) → [RxJS: Observable](https://rxjs.dev/guide/observable) → [RxJS: firstValueFrom](https://rxjs.dev/api/index/function/firstValueFrom)

### 5.2 Application – der Use Case

```typescript
export interface CreateTicketCommand {   // reine Daten aus der UI
  title: string;
  description: string;
  email: string;
}

export class CreateTicketUseCase {
  constructor(private readonly ticketRepository: TicketRepositoryPort) {}

  async execute(command: CreateTicketCommand): Promise<Ticket> {
    // 1. Validieren
    if (!command.title || command.title.trim().length === 0) throw new Error('Title cannot be empty.');
    if (command.description.trim().length < 20) throw new Error('Description must be at least 20 characters.');
    const { ok, value: email } = Email.tryCreate(command.email);
    if (!ok) throw new Error('Invalid email address.');

    // 2. Domain-Objekt bauen
    const newTicket: NewTicket = { title: command.title.trim(), description: command.description.trim(), email: email! };

    // 3. Über den Port speichern  4. Ergebnis zurückgeben
    return this.ticketRepository.create(newTicket);
  }
}
```

**Was hier auffällt:** kein Angular-Import, kein `HttpClient`, kein `Observable`. Der Use Case weiß **nicht**, ob hinter dem Port HTTP, IndexedDB oder ein Fake steckt – er kennt nur den **Vertrag**. Er ist eine ganz normale TypeScript-Klasse (der Autor nennt das scherzhaft „POTO“ – _Plain Old TypeScript Object_).

> 📚 **Begriff „Command“:** ein einfaches Datenobjekt, das eine Absicht („erstelle ein Ticket“) mit allen nötigen Daten beschreibt. → [Wikipedia: Kommando (Entwurfsmuster) (DE)](https://de.wikipedia.org/wiki/Kommando_\(Entwurfsmuster\))

> ⚠️ **Kritische Einordnung – Geschäftsregeln im Use Case statt in der Domain** Der Artikel sagt selbst, Geschäftsregeln gehören in die Domain – `Ticket` ist aber nur ein Interface, und die Regeln „Titel nicht leer“ / „mind. 20 Zeichen“ stehen im Use Case („anämisches Domain-Modell“). Folge: Jeder weitere Use Case, der ein Ticket erzeugt, muss die Regeln kopieren. Besser: Die Domain-Klasse prüft ihre Invarianten selbst (`Ticket.create()` / `Ticket.tryCreate()` oder Value Objects wie `TicketTitle`) – genau wie es der Artikel bei `Email` bereits vormacht. Der Use Case **orchestriert** nur noch.
> 
> **Empfehlung:** Jedes Value Object bietet `tryCreate()` (prüft, ohne zu werfen) und `create()` (wirft bei Regelverletzung). Der Use Case ruft nur noch `create()` auf (siehe [12.4](#124-domain-value-objects-einheiten-und-fehlercodes)). → [Martin Fowler: Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html)

> ⚠️ **Kritische Einordnung – Fehler als freie Strings** `throw new Error('Title cannot be empty.')` und `submitError.set(e.message)` bedeuten: Der englische Text aus dem Kern landet direkt in der UI. Das ist **nicht übersetzbar (i18n)**, und fachliche Fehler lassen sich nicht von technischen (Netzwerk, 500) unterscheiden. Besser: **Fehlercodes** statt Texte – der Kern liefert einen Code (+ Parameter), die UI übersetzt ihn.
> 
> **Empfehlung:** `ErrorCode` in der Domain, `ValidationResult` (für `tryCreate`) und `CodedError` (für `create`) in einer gemeinsamen Util-Lib. Übersetzt wird erst in der UI (siehe [12.10](#1210-fehlerbehandlung-von-ende-zu-ende)).

### 5.3 Infrastructure – der HTTP-Adapter

**Erste Version (vom Autor bewusst als fehlerhaft gezeigt):** Der Adapter schickt das **Domain-Objekt direkt** per HTTP. Problem: Die Domain „leckt“ in die Transportschicht – jede Änderung an `Ticket` würde unbemerkt den API-Vertrag ändern.

**Lösung: DTO + Mapper**

```mermaid
flowchart LR
    T["Ticket / NewTicket<br/>(Domain-Sprache)"] -->|toCreateTicketRequestDto| D1["CreateTicketRequestDto<br/>(API-Sprache)"]
    D1 -->|POST /api/tickets| API[("Backend")]
    API -->|JSON| D2["TicketResponseDto<br/>(Strings, z. B. Datum als ISO-String)"]
    D2 -->|toDomainTicket| T2["Ticket<br/>(Date, Email-Objekt)"]
```

- **DTO (Data Transfer Object):** beschreibt exakt, wie die Daten **über die Leitung** gehen (z. B. heißt das Feld dort `subject` statt `title`, Datumswerte sind Strings).
    
- **Mapper:** reine Funktionen, die zwischen Domain-Objekt und DTO übersetzen.
    

```typescript
@Injectable()
export class HttpTicketRepositoryAdapter implements TicketRepositoryPort {
  private readonly httpClient = inject(HttpClient);

  async create(ticket: NewTicket): Promise<Ticket> {
    const payload = toCreateTicketRequestDto(ticket);
    const result = await firstValueFrom(this.httpClient.post<TicketResponseDto>('/api/tickets', payload));
    return toDomainTicket(result);
  }
}
```

**Vorteile von DTO + Mapper:**

- Der HTTP-Vertrag ist **explizit** und versionierbar.
    
- Man kontrolliert genau, **was die Grenze überquert**.
    
- Refactorings in der Domain brechen die API nicht unbemerkt.
    
- Transport-Details (Datumsformat, Feldnamen, optionale Felder) bleiben in der Infrastruktur.
    

Der Autor zeigt außerdem: Ein Adapter **muss kein** Angular-Service sein – er könnte auch `fetch` nutzen. In Angular ist `HttpClient` aber naheliegend.

> 📚 **Quellen:** → [Martin Fowler: Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html) → [Angular: HttpClient](https://angular.dev/guide/http)

### 5.4 UI – die Angular-Komponente als Adapter

Die Komponente:

- sammelt Eingaben (Reactive Form mit eigenen „trimmed“-Validatoren),
    
- ruft den **Use Case** auf,
    
- zeigt Ergebnis bzw. Fehler an (Signals für `isSubmitting`, `submitError`).
    

Sie enthält **keine Geschäftsregeln** (die Formular-Validierung ist nur UX-Komfort; die verbindliche Prüfung macht der Use Case).

> ⚠️ **Kritische Einordnung – dieselbe Regel an drei Stellen** Im Artikel steht „mind. 20 Zeichen“ **im Formular-Validator** (`trimmedMinLength(20)`) **und im Use Case** – und das Backend muss sie ohnehin prüfen. Regel 3 (Rate-Limit) existiert sogar nur im Backend. Doppelte Regeln laufen mit der Zeit auseinander (jemand ändert 20 → 30 nur an einer Stelle). Zwei Fragen sollte man für jede Regel klar beantworten:
> 
> 1. **Wer ist die verbindliche Instanz?** Für alles, was Daten persistiert, ist das das **Backend**. Das Frontend prüft für schnelles Feedback, nicht für Sicherheit.
>     
> 2. **Wo steht die Regel im Frontend?** **Genau einmal – in der Domain.** Formular-Validatoren **rufen die Domain-Regel auf**, statt sie nachzubauen.
>     
> 
> **Empfehlung:** Formular-Validatoren bauen keine Regeln nach, sondern rufen `tryCreate()` der Domain auf (Details in [12.5](#125-formularvalidierung-die-domain-ist-die-einzige-quelle-der-regeln)).

#### Verdrahtung über Angular Dependency Injection

Problem: `CreateTicketUseCase` ist eine normale Klasse ohne `@Injectable()`, und ein **Interface existiert zur Laufzeit nicht** in JavaScript. Angular kann es also nicht automatisch injizieren. Lösung: ein `**InjectionToken**` für den Port und eine **Factory** für den Use Case – gebündelt in einer **Provider-Funktion** `provideTickets()`.

> ℹ️ **Abweichung vom Originalartikel:** Der Artikel exportiert ein Array `TICKETS_PROVIDERS: Provider[]`und verdrahtet den Use Case über `deps`. Hier wird stattdessen eine Provider-Funktion im Stil von `provideRouter()` / `provideHttpClient()` verwendet (Begründung siehe unten).

```typescript
// di/provide-tickets.ts
import { EnvironmentProviders, inject, InjectionToken, makeEnvironmentProviders, Type } from '@angular/core';

// Nicht exportiert: Außerhalb dieser Datei kennt niemand das Token.
const TICKET_REPOSITORY = new InjectionToken<TicketRepositoryPort>('TICKET_REPOSITORY');

export const provideTickets = (
  repository: Type<TicketRepositoryPort> = HttpTicketRepositoryAdapter,
): EnvironmentProviders =>
  makeEnvironmentProviders([
    // Port → Adapter
    { provide: TICKET_REPOSITORY, useClass: repository },
    // Use Case: inject() statt deps → typsicher
    { provide: CreateTicketUseCase, useFactory: () => new CreateTicketUseCase(inject(TICKET_REPOSITORY)) },
  ]);
```

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(), provideTickets()],
};
```

```typescript
// create-ticket.spec.ts – im Test einfach den Fake übergeben
TestBed.configureTestingModule({
  imports: [CreateTicket],
  providers: [provideTickets(FakeTicketRepositoryAdapter)],
});
```

```mermaid
flowchart LR
    CFG["app.config.ts<br/>provideTickets()"] --> FN["Provider-Funktion<br/>provideTickets(repository)"]
    TST["Test<br/>provideTickets(Fake…)"] --> FN
    FN -->|"registriert"| UCP["CreateTicketUseCase<br/>(useFactory + inject)"]
    FN -->|"registriert"| TOK["InjectionToken<br/>TICKET_REPOSITORY (privat)"]
    COMP["CreateTicket<br/>Komponente"] -->|"inject(CreateTicketUseCase)"| UCP
    UCP -->|"inject(TICKET_REPOSITORY)"| TOK
    TOK -->|"useClass (Standard)"| ADP["HttpTicketRepositoryAdapter"]
    TOK -.->|"useClass (im Test)"| FAKE["FakeTicketRepositoryAdapter"]
```

**Das ist der eigentliche Trick:** Nur an **dieser einen Stelle** wird entschieden, welcher Adapter benutzt wird. Für Tests oder eine andere Technik übergibt man einfach einen anderen Adapter an `provideTickets(...)`.

#### Warum eine Provider-Funktion statt eines `Provider[]`-Arrays?

|Vorteil|Erklärung|
|---|---|
|**Schutz vor Fehlbenutzung**|Der Rückgabetyp `EnvironmentProviders` darf nur in `app.config.ts` oder `Route.providers` stehen. Trägt man ihn versehentlich in `@Component({ providers })` ein, gibt es einen Compile-Fehler – statt unbemerkt eine eigene Use-Case-Instanz pro Komponente.|
|**Kapselung**|Das `InjectionToken` bleibt privat. Nach außen gibt es nur `provideTickets()` – die interne Verdrahtung kann sich ändern, ohne dass Aufrufer angepasst werden müssen.|
|**Parametrisierbar**|Die Funktion kann Argumente bekommen (z. B. einen Fake-Adapter für Tests oder einen Mock je nach Umgebung). Ein statisches Array kann das nicht.|
|**Typsicherheit durch** `**inject()**`|Bei `deps: [...]` prüft der Compiler weder Reihenfolge noch Typen der Factory-Parameter. `inject(TICKET_REPOSITORY)` ist dagegen vollständig typisiert.|
|**Angular-Konvention**|Gleicher Stil wie `provideRouter()`, `provideHttpClient()` usw. – für das Team sofort wiedererkennbar.|

> 💡 `**useClass**` **vs.** `**useExisting**`**:** Der Artikel registriert den Adapter zusätzlich als eigene Klasse und verweist mit `useExisting` darauf. Das ist nur nötig, wenn irgendwo die **Adapter-Klasse selbst** injiziert wird (z. B. in einem Adapter-Test). Wird nur über den Port zugegriffen, reicht `useClass`.

> 📚 **Quellen:** → [Angular: InjectionToken](https://angular.dev/api/core/InjectionToken) → [Angular: Dependency Providers (useClass, useFactory, useExisting …)](https://angular.dev/guide/di/defining-dependency-providers) → [Angular: makeEnvironmentProviders](https://angular.dev/api/core/makeEnvironmentProviders) → [Angular: inject()](https://angular.dev/api/core/inject) → [Angular: Reactive Forms](https://angular.dev/guide/forms/reactive-forms) → [Angular: Signals](https://angular.dev/guide/signals)

---

## 6. Testen der Architektur

Die Schichtentrennung zahlt sich vor allem beim Testen aus. Der Artikel nutzt **Vitest**.

```mermaid
flowchart TB
    subgraph T1["1️⃣ Kern-Tests – reines TypeScript, KEIN TestBed"]
        UCT["CreateTicketUseCase.test.ts<br/>+ FakeTicketRepositoryAdapter"]
        MT["http-ticket-mapper.test.ts"]
    end
    subgraph T2["2️⃣ Infrastruktur-Tests – mit Angular TestBed"]
        AT["HttpTicketRepositoryAdapter.spec.ts<br/>+ HttpTestingController"]
    end
    subgraph T3["3️⃣ UI-Tests – Komponente + Template"]
        CT["create-ticket.spec.ts<br/>+ Fake-Adapter über DI"]
    end
    T1 -->|schnell, viele| T2 -->|"mittel"| T3
```

|Ebene|Was wird getestet|Werkzeuge|
|---|---|---|
|**Kern** (Use Case, Mapper)|Geschäftsregeln: wird bei leerem Titel / kurzer Beschreibung / ungültiger E-Mail **nichts**gespeichert? Werden Werte getrimmt/normalisiert?|Vitest + **Fake-Adapter** (In-Memory-Liste statt HTTP)|
|**Infrastruktur**(HTTP-Adapter)|Wird das richtige DTO per `POST` gesendet? Wird die Antwort korrekt in ein Domain-`Ticket` gemappt? Werden HTTP-Fehler als Rejection weitergereicht?|`TestBed`, `provideHttpClientTesting`, `HttpTestingController`|
|**UI**(Komponente)|Rendert das Formular? Ist der Button bei ungültigem Formular deaktiviert? Ruft `submit()` den Use Case mit getrimmten Werten auf? Wird ein Fehler angezeigt?|`TestBed`, `vi.spyOn`, `provideTickets(FakeTicketRepositoryAdapter)`|

**Fake-Adapter:** Eine einfache Klasse, die den Port implementiert und Tickets in einem Array speichert. Damit prüft man die Fachlogik **unabhängig von der Technik**.

> **Merksatz des Autors:** _Wenn du Angular brauchst, um Geschäftsregeln zu testen, ist die Architektur bereits kaputt._

> 📚 **Quellen:** → [Martin Fowler: Test Double (Fake, Stub, Mock …)](https://martinfowler.com/bliki/TestDouble.html) → [Vitest: Getting Started](https://vitest.dev/guide/) → [Angular: HTTP-Requests testen](https://angular.dev/guide/http/testing) → [Martin Fowler: Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)

---

## 7. Was man gewinnt

|Vorteil|Bedeutung|
|---|---|
|**Klare Trennung der Verantwortlichkeiten**|Domain = Regeln, Application = Abläufe, Infrastructure = Technik, UI = Ein-/Ausgabe. Man weiß beim Lesen sofort, welche Art Logik wo hingehört.|
|**Framework-Unabhängigkeit**|Der Kern importiert weder Angular noch RxJS noch `HttpClient`. Er könnte in React oder sogar in einem Node.js-Backend wiederverwendet werden.|
|**Austauschbare Infrastruktur**|REST → GraphQL, Offline-Support, IndexedDB-Cache, neues Backend: **nur der Adapter**ändert sich.|
|**Hohe Testbarkeit**|Drei klar getrennte Testebenen, Kern-Tests sind schnell und ohne Angular.|
|**Skalierbarkeit im Team**|Fachlogik, UI und API-Anbindung können parallel und mit weniger Konflikten bearbeitet werden.|

---

## 8. Häufige Fehler

|❌ Fehler|Warum problematisch|✅ Besser|
|---|---|---|
|**Geschäftslogik in Angular-Services**|Ein Service, der HTTP aufruft, validiert, entscheidet und State ändert, mischt alle Schichten.|Regeln in Domain/Use Case; Services sind nur Adapter.|
|**Adapter-Details lecken in die Domain**|DTO-Typen in Entities, `HttpClient` im Use Case, `Observable` im Port.|Ports framework-neutral halten; Adapter übersetzen. _Die Domain soll nicht wissen, wie JSON aussieht._|
|`**HttpClient**` **direkt in Komponenten**|UI wird zur Infrastruktur, Regeln landen in `submit()`, Tests werden schwer.|Komponente ruft **nur** den Use Case auf.|
|**Zu früh over-engineeren**|Dutzende Ports für triviale Features erzeugen nur Komplexität.|Klein starten: **1 Port, 1 Use Case, 1 Adapter** – aufteilen erst bei Bedarf.|

---

## 9. Wann einsetzen – und wann nicht?

```mermaid
flowchart TD
    Q1{"Gibt es echte<br/>Geschäftslogik?"} -->|Nein, nur CRUD/Demo| NO["❌ Eher nicht nötig"]
    Q1 -->|Ja| Q2{"Lange Lebensdauer /<br/>mehrere Entwickler /<br/>wechselnde Datenquellen?"}
    Q2 -->|Nein, Prototyp / Wegwerf-Code| NO
    Q2 -->|Ja| YES["✅ Hexagonale Architektur lohnt sich"]
```

**Einsetzen, wenn:** echte Fachlogik vorhanden ist, sich Regeln weiterentwickeln, mehrere Datenquellen denkbar sind, die App lange gewartet wird und mehrere Leute daran arbeiten.

**Eher nicht, wenn:** Prototyp, reine CRUD-Demo, triviale Logik oder Code, der bald weggeworfen wird. **Architektur kostet etwas** – sie sollte sich durch Komplexität rechtfertigen.

---

## 10. Fazit

> **Angular ist nicht deine Architektur – es ist ein UI-Framework.** Wenn Angular morgen verschwindet, sollte deine Geschäftslogik überleben.

Hexagonale Architektur sorgt dafür, dass

- die **Domain stabil** bleibt,
    
- die **Application-Schicht explizit** ist,
    
- die **Infrastruktur austauschbar** ist,
    
- die **UI dünn** bleibt.
    

---

## 11. Ergänzung: Fachlicher Schnitt nach Manfred Steyer

Der Artikel beantwortet die Frage **„Wie schütze ich den fachlichen Kern vor Technik?“** – also den **horizontalen**Schnitt in Schichten. Für größere Anwendungen ist eine zweite Frage mindestens genauso wichtig: **„Wie schneide ich die Anwendung _fachlich_ so, dass Teile (und Teams) unabhängig bleiben?“** – der **vertikale** Schnitt. Den behandelt der Artikel nicht. Manfred Steyer (Angular Architects, Google Developer Expert) hat dafür einen in der Angular-Welt weit verbreiteten Ansatz geprägt.

> ℹ️ Grundlage sind Steyers frei verfügbare Artikel (siehe Quellen unten). Sein E-Book _Modern Angular_ ist kostenpflichtig und wurde hier nicht ausgewertet.

### 11.1 Die Idee: erst vertikal, dann horizontal

1. **Strategic Design (DDD):** Zuerst werden fachliche Bereiche (**Subdomains**) gesucht – z. B. über Event Storming mit Fachexpert:innen. Diese werden als **Bounded Contexts** in die Software übertragen. Jeder Kontext hat sein **eigenes Modell** und seine **eigene Sprache** („Flug“ bedeutet bei _Buchung_ etwas anderes als bei _Boarding_).
    
2. **Architektur-Matrix:** Jeder Kontext wird in Schichten unterteilt. Steyer nutzt die Kategorien **feature** (Use-Case-Komponenten), **ui** (wiederverwendbare Präsentationskomponenten), **data/domain** (Modell, Backend-Zugriff, State) und **util** (Hilfsfunktionen). Dazu kommt ein **shared**-Bereich für technischen Code.
    
3. **Zwei Regeln:** Ein Kontext darf nur auf **sich selbst und** `**shared**` zugreifen. Eine Schicht darf nur auf **tiefere Schichten** zugreifen.
    
4. **Erzwingen per Lint:** Mit **Sheriff** oder **Nx Module Boundaries** werden diese Regeln automatisch geprüft.
    

```mermaid
flowchart TB
    subgraph Booking["Kontext: Booking"]
        BF["feature"] --> BU["ui"]
        BF --> BD["data / domain"]
        BD --> BUT["util"]
    end
    subgraph Boarding["Kontext: Boarding"]
        OF["feature"] --> OU["ui"]
        OF --> OD["data / domain"]
        OD --> OUT["util"]
    end
    subgraph Shared["shared (technisch)"]
        SU["ui / util / auth / i18n"]
    end
    Booking --> Shared
    Boarding --> Shared
    Booking -.-x|"verboten"| Boarding
```

### 11.2 Vergleich: Artikel vs. Steyer

|Dimension|Artikel (Toledo)|Steyer|
|---|---|---|
|**Ausgangsfrage**|Kern vor Technik schützen|System fachlich in unabhängige Teile schneiden|
|**Schnitt**|Nur horizontal (Schichten)|**Erst vertikal** (Bounded Contexts), **dann horizontal**|
|**Schichten**|domain / application / infrastructure / ui|feature / ui / data (domain) / util|
|**Backend-Zugriff**|Port (Interface) + Adapter + DI-Verdrahtung|Service im data/domain-Layer, i. d. R. ohne Port-Abstraktion|
|**State**|nicht behandelt|zentrales Thema (NgRx Signal Store, je nach Bedarf in jeder Schicht)|
|**Reaktivität**|Promise im Kern, RxJS im Adapter|signal-first (Resources, Signal Forms)|
|**Erzwingen der Grenzen**|nicht behandelt|Sheriff / Nx Module Boundaries|
|**Taktisches DDD** (Entity, Value Object)|im Fokus|optional – Fokus auf _strategischem_ Design|

### 11.3 Was heißt das für ein neues Projekt?

Die beiden Ansätze **schließen sich nicht aus, sondern ergänzen sich**:

- **Vertikal nach Steyer:** Jeder Bounded Context bekommt eigene Libs und darf nur auf sich selbst und `shared`zugreifen.
    
- **Horizontal hexagonal:** Innerhalb eines Kontexts gilt die Dependency Rule mit Ports & Adaptern.
    
- **Ports nur, wo sie sich lohnen:** Ports + Adapter + Use Case bringen Aufwand. Sie lohnen sich bei **echter Frontend-Fachlogik** (z. B. Berechnungen, Plausibilitätsregeln) oder **mehreren Implementierungen** (Mock vs. echt, mehrere Backends). Für reine Lese-Features ohne Logik reicht oft ein schlanker Service mit `httpResource` – so wie Steyer es empfiehlt.
    

> 📚 **Quellen:** → [Steyer: All about DDD for Angular & Frontend Architectures](https://www.angulararchitects.io/blog/all-about-ddd-for-frontend-architectures-with-angular-co/) → [Steyer: Modern Architectures with Angular – Strategic Design with Sheriff](https://www.angulararchitects.io/en/blog/modern-architectures-with-angular-part-1-strategic-design-with-sheriff-and-standalone-components/) → [Steyer: The NGRX Signal Store and Your Architecture](https://www.angulararchitects.io/en/blog/the-ngrx-signal-store-and-your-architecture/) → [Steyer: Modern Angular (E-Book, Inhaltsübersicht)](https://www.angulararchitects.io/en/ebooks/modern2/) → [Martin Fowler: Bounded Context](https://martinfowler.com/bliki/BoundedContext.html) → [Sheriff](https://github.com/softarc-consulting/sheriff) · [Nx: Enforce Module Boundaries](https://nx.dev/features/enforce-module-boundaries)

---

## 12. Blaupause: Ein neues Projekt aufsetzen

Dieses Kapitel fasst zusammen, wie man ein **neues** Angular-Projekt nach den Ideen aus Kapitel 1–11 aufsetzt. Es beruht auf Erfahrungen aus einem bestehenden Nx-Projekt – auch auf den Stellen, die man dort im Nachhinein anders machen würde (gesammelt in [12.12](#1212-fallstricke-aus-der-praxis)).

**Durchgehendes Beispiel:** ein Bounded Context `catalog` (Produktkatalog mit Produktsuche). In Pfaden steht `<context>`als Platzhalter für den Namen eines Kontexts.

> Die Code-Beispiele sind **Vorlagen** – nicht kompiliert und bewusst gekürzt. Befehle und APIs bitte gegen die eingesetzten Versionen prüfen.

### 12.1 Vor dem ersten Commit: Entscheidungen

|Frage|Empfehlung|Siehe|
|---|---|---|
|Welche **fachlichen Bereiche** (Bounded Contexts) gibt es?|Mit dem Fachbereich klären (z. B. Event Storming). Mit **einem** Kontext zu starten ist in Ordnung – aber den Namen festlegen und die Struktur so anlegen, dass weitere dazukommen können.|Kap. 11|
|Lohnt sich **Ports & Adapters**?|Ja bei **echter Frontend-Fachlogik** (Berechnungen, Plausibilitätsregeln) oder **mehreren Implementierungen** (Mock/echt, mehrere Backends). Für reine Lese-Features genügt ein schlanker Service.|Kap. 9, 11.3|
|Womit werden **Grenzen erzwungen**?|**Nx** (Tags + `@nx/enforce-module-boundaries`), wenn mehrere Apps/Libs geplant sind; **Sheriff** für eine einzelne Angular-CLI-App mit Ordner-Modulen.|12.3|
|**Formulare**: Signal Forms oder Reactive Forms?|Signal Forms sind seit Angular 22 stabil und für neue Projekte erste Wahl – **sofern** die eingesetzte UI-Komponentenbibliothek sie unterstützt. Sonst Reactive Forms.|12.5|
|**State**: Signal-Service oder Signal Store?|Mit dem schlanken Signal-Service (Variante A) starten; bei klaren Auslösern auf NgRx Signal Store (Variante B) wechseln.|12.9, Kap. 13|
|**Backend-Typen**|Aus dem Schema **generieren** (OpenAPI → z. B. `openapi-generator`; GraphQL → `graphql-codegen`), nicht von Hand pflegen.|12.7|
|**Dokumentation**|Ein echtes `README.md` (Start, Struktur, Regeln) und Architekturentscheidungen als **ADR**festhalten.|12.12|

### 12.2 Workspace und Projektstruktur

Jeder Bounded Context bekommt **eigene Libs pro Schicht**. Jedes Projekt trägt **zwei Tags**: `domain:<context>` (vertikal) und `type:<schicht>` (horizontal).

> 💡 **Feature- und UI-Schicht von Anfang an als eigene Libs anlegen.** Liegen `feature/` und `ui/` nur als Ordner in der App, gelten für sie die Regeln der App – die Lint-Grenzen greifen dort nicht (siehe [12.12](#1212-fallstricke-aus-der-praxis)).

```
apps/
  shop/                        → type:app             (Composition Root: app.config.ts, Routen)
libs/
  catalog/
    domain/                    → type:domain          domain:catalog
    application/               → type:application     domain:catalog
    infrastructure/            → type:infrastructure  domain:catalog
    feature-search/            → type:feature         domain:catalog
    ui/                        → type:ui              domain:catalog
  shared/
    util/                      → type:util            domain:shared   (ValidationResult, CodedError, Datum …)
    ui/                        → type:ui              domain:shared   (Design-System, i18n)
    api-client/                → type:infrastructure  domain:shared   (HTTP- oder GraphQL-Client)
```

```mermaid
flowchart TB
    APP["apps/shop<br/>(type:app) – Composition Root"]
    FEAT["catalog/feature-search<br/>(type:feature)<br/>Seiten, State, Formulare"]
    UI["catalog/ui<br/>(type:ui)<br/>Präsentationskomponenten"]
    APPL["catalog/application<br/>(type:application)<br/>Use Cases, Ports"]
    DOM["catalog/domain<br/>(type:domain)<br/>Value Objects, Regeln"]
    INFRA["catalog/infrastructure<br/>(type:infrastructure)<br/>Adapter, DTOs, Mapper"]
    UTIL["shared/util (type:util)"]

    APP --> FEAT
    APP --> INFRA
    FEAT --> UI
    FEAT --> APPL
    FEAT --> DOM
    INFRA --> APPL
    INFRA --> DOM
    APPL --> DOM
    DOM --> UTIL
    style DOM fill:#ffe08a,stroke:#b8860b
    style APPL fill:#cfe8ff,stroke:#1e6fb8
```

Libs mit den Nx-Generatoren anlegen und die Tags gleich mitgeben (Syntax je nach Nx-Version prüfen):

```bash
npx nx g @nx/js:library      libs/catalog/domain         --tags="type:domain,domain:catalog"
npx nx g @nx/js:library      libs/catalog/application    --tags="type:application,domain:catalog"
npx nx g @nx/angular:library libs/catalog/infrastructure --tags="type:infrastructure,domain:catalog"
npx nx g @nx/angular:library libs/catalog/feature-search --tags="type:feature,domain:catalog"
npx nx g @nx/angular:library libs/catalog/ui             --tags="type:ui,domain:catalog"
```

> ⚠️ Libs **generieren statt kopieren**. Wer eine `project.json` kopiert, übersieht leicht Pfade wie `sourceRoot`– Generatoren und Test-Runner arbeiten dann im falschen Ordner.

### 12.3 Grenzen von Anfang an erzwingen

**1. Nx Module Boundaries** – eine zentrale Datei, z. B. `tools/eslint/module-boundaries.mjs`, eingebunden in die Root-`eslint.config.mjs`:

```typescript
export const domains = ['catalog']; // neue Kontexte hier ergänzen

const layerConstraints = [
  {sourceTag: 'type:app',            onlyDependOnLibsWithTags: ['type:feature', 'type:ui', 'type:application', 'type:infrastructure', 'type:domain', 'type:util']},
  {sourceTag: 'type:feature',        onlyDependOnLibsWithTags: ['type:feature', 'type:ui', 'type:application', 'type:domain', 'type:util']},
  {sourceTag: 'type:ui',             onlyDependOnLibsWithTags: ['type:ui', 'type:util']},
  {sourceTag: 'type:application',    onlyDependOnLibsWithTags: ['type:domain', 'type:util']},
  {sourceTag: 'type:infrastructure', onlyDependOnLibsWithTags: ['type:infrastructure', 'type:application', 'type:domain', 'type:util']},
  {sourceTag: 'type:domain',         onlyDependOnLibsWithTags: ['type:util']},
  {sourceTag: 'type:util',           onlyDependOnLibsWithTags: ['type:util']},
];

const domainConstraints = [
  ...domains.map((d) => ({sourceTag: `domain:${d}`, onlyDependOnLibsWithTags: [`domain:${d}`, 'domain:shared']})),
  {sourceTag: 'domain:shared', onlyDependOnLibsWithTags: ['domain:shared']},
];

export const depConstraints = [...layerConstraints, ...domainConstraints];
```

- **Nur** `**type:app**` darf `application` **und** `infrastructure` gleichzeitig sehen – dort werden Ports an Adapter gebunden (Composition Root).
    
- `**type:ui**` **sieht die Domain nicht.** Alles, was Domain-Regeln aufruft (z. B. Formular-Validatoren, siehe 12.5), gehört deshalb in die **Feature-Schicht**.
    

**2. Framework-Verbot im Kern** – in `eslint.config.mjs` von `domain` und `application`:

```typescript
rules: {
  'no-restricted-imports': ['error', {
    patterns: [{
      group: ['@angular/*', 'rxjs', 'rxjs/*'],
      message: 'Der Kern bleibt framework-frei. Angular/RxJS gehören in Adapter oder Feature-Schicht.',
    }],
  }],
},
```

So ist ein `import {HttpClient}` im Use Case ein **Lint-Fehler** – nicht erst ein Kommentar im Code-Review.

### 12.4 Domain: Value Objects, Einheiten und Fehlercodes

**Gemeinsame Fehlertypen** in `shared/util` – einmal definiert, in allen Kontexten genutzt:

```typescript
// libs/shared/util/src/lib/error-handling.ts
export type ValidationResult<TCode extends string> =
  | {ok: true}
  | {ok: false; error: {code: TCode; params?: Record<string, unknown>}};

export class CodedError<TCode extends string> extends Error {
  constructor(readonly code: TCode, readonly params: Record<string, unknown> = {}) {
    super(code);
    this.name = 'CodedError';
  }
}
```

**Fehlercodes pro Kontext** in der Domain – keine Texte:

```typescript
// libs/catalog/domain/src/lib/error-code.ts
export const ErrorCode = {
  PRODUCT_NAME_EMPTY: 'productNameEmpty',
  PRICE_NOT_POSITIVE: 'priceNotPositive',
} as const;
export type ErrorCode = (typeof ErrorCode)[keyof typeof ErrorCode];
```

**Gebrandete Einheiten** – zur Laufzeit normale `number`/`string`, im Typsystem unterscheidbar. **Jede** Einheit prüft beim Erzeugen, was für sie gilt („parse, don't validate“):

```typescript
declare const brand: unique symbol;
export type Euro = number & {readonly [brand]: 'EUR'};

export const Euro = {
  tryOf(value: number): ValidationResult<ErrorCode> {
    return Number.isFinite(value) && value > 0 ? {ok: true} : {ok: false, error: {code: ErrorCode.PRICE_NOT_POSITIVE, params: {value}}};
  },
  of(value: number): Euro {
    const result = Euro.tryOf(value);
    if (!result.ok) throw new CodedError(result.error.code, result.error.params);
    return value as Euro;
  },
} as const;
```

**Value Objects mit privatem Konstruktor** und zwei Fabrikmethoden:

- `tryCreate(props)` → `ValidationResult` (**wirft nicht**) – für Formulare.
    
- `create(props)` → wirft `CodedError` – für Use Cases.
    

```typescript
export class ProductDraft {
  private constructor(readonly name: string, readonly price: Euro) {}

  static tryCreate({name}: Partial<{name: string}>): ValidationResult<ErrorCode> {
    if (name !== undefined && name.trim().length === 0) {
      return {ok: false, error: {code: ErrorCode.PRODUCT_NAME_EMPTY}};
    }
    return {ok: true};
  }

  static create({name, price}: {name: string; price: Euro}): ProductDraft {
    const result = this.tryCreate({name});
    if (!result.ok) throw new CodedError(result.error.code, result.error.params);
    return new ProductDraft(name.trim(), price);
  }
}
```

> 💡 `tryCreate` akzeptiert **Teilwerte** (`Partial`) – so kann ein Formular einzelne Felder prüfen, bevor alles ausgefüllt ist.

> 📚 → [Alexis King: Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) · [Learning TypeScript: Branded Types](https://www.learningtypescript.com/articles/branded-types)

### 12.5 Formularvalidierung: die Domain ist die einzige Quelle der Regeln

Das ist der wichtigste Unterschied zum Artikel. Dort wird „mind. 20 Zeichen“ im Formular-Validator **nachgebaut**. In der Blaupause **rufen die Formular-Validatoren die Domain auf** – die Regel existiert im Frontend genau einmal.

```typescript
// libs/catalog/feature-search/src/lib/validators/product-validators.ts  (Feature-Schicht!)
export function productName(): ValidatorFn {
  return (control: AbstractControl<string | null>): ValidationErrors | null => {
    if (control.value === null) return null;
    const result = ProductDraft.tryCreate({name: control.value});
    // Fehlerschlüssel = ErrorCode; der Text wird erst bei der Anzeige übersetzt
    return result.ok ? null : {[result.error.code]: result.error.params ?? true};
  };
}
```

```mermaid
flowchart LR
    INPUT["Formularfeld"] --> VAL["Validator<br/>(Feature-Schicht)"]
    VAL -->|"tryCreate()"| DOM["Domain<br/>Value Object"]
    DOM -->|"ValidationResult (ErrorCode)"| VAL
    VAL -->|"{ [ErrorCode]: params }"| UI["Fehleranzeige"]
    I18N["Übersetzungen<br/>errors[ErrorCode]"] --> UI
    UC["Use Case<br/>create()"] -->|"gleiche Regel, wirft CodedError"| DOM
```

**Konventionen:**

- **Werte parsen, bevor sie die Domain erreichen.** Ein `<input type="number">` liefert in Reactive Forms oft einen **String**. Erst in die richtige Einheit umwandeln (`Euro.tryOf(Number.parseFloat(value))`), dann prüfen – keine Rohwerte an Domain-Methoden übergeben.
    
- **Halb ausgefüllt = „nicht vorhanden“, nicht „ungültig“.** Bei Regeln, die mehrere Felder brauchen, liefert der Validator `null`, solange nicht alles ausgefüllt ist.
    
- **Regeln über mehrere Felder** (z. B. „Ende nach Start“): Ein **Gruppen-Validator** besitzt die Fehlermeldung; optional markiert ein Feld-Validator die beteiligten Felder ohne eigenen Text. Achtung: Reactive Forms führen Feld-Validatoren **nicht** neu aus, wenn sich ein Nachbarfeld ändert – das muss man selbst anstoßen.
    
- **Regeln, die vom Kontext abhängen** (z. B. „Menge ≤ Lagerbestand des _gewählten_ Produkts“): Den Kontext als **Signal** in den Validator geben und bei Änderung neu validieren.
    
- **Übersetzen bei der Anzeige**, nicht beim Erzeugen des Validators. Wird der Text schon beim Formularaufbau eingesetzt, ändert ein Sprachwechsel zur Laufzeit die Meldung nicht.
    
- **Doppelte Absicherung ohne doppelte Regel:** Der Use Case ruft `create()` erneut auf. Es ist dieselbe Regel – nur die Fehlerform unterscheidet sich (`ValidationResult` vs. `CodedError`).
    
- **Ort:** Validatoren, die die Domain aufrufen, liegen in der **Feature-Schicht** (`type:ui` darf die Domain nicht sehen, siehe 12.3).
    

> 💡 **Mit Signal Forms** gilt dasselbe Prinzip: Im Validierungsschema des Formulars wird `tryCreate()`aufgerufen, und der `ErrorCode` wird zur Fehlerart. Die Regel bleibt in der Domain. → [Angular: Signal Forms](https://angular.dev/guide/forms/signals/overview)

### 12.6 Application: Use Cases und Ports

- **Ports** liegen in der **Application-Schicht** (nicht in der Domain), liefern `Promise` und nehmen optional ein `AbortSignal` entgegen.
    
- **Use Cases** nehmen ein **Command** mit UI-nahen Typen entgegen, bauen daraus Domain-Objekte und rufen den Port auf. Sie **orchestrieren** – die Regeln liegen in der Domain.
    
- **Kein** `**null**` **als „nichts tun“** im Use Case. Ob überhaupt geladen wird, entscheidet der Aufrufer (bei `resource()`über `params: () => undefined`).
    

```typescript
// libs/catalog/application/src/lib/ports/product-repository-port.ts
export interface RequestOptions {
  abortSignal?: AbortSignal;
}

export interface ProductRepositoryPort {
  search(filter: ProductFilter, options?: RequestOptions): Promise<Product[]>;
}

// libs/catalog/application/src/lib/use-cases/search-products-use-case.ts
export class SearchProductsUseCase {
  constructor(private readonly repository: ProductRepositoryPort) {}

  execute(filter: ProductFilterProps, options?: RequestOptions): Promise<Product[]> {
    // Rohwerte aus der UI → Domain-Objekt (wirft CodedError bei Regelverletzung)
    return this.repository.search(ProductFilter.create(filter), options);
  }
}
```

### 12.7 Infrastructure: Adapter, DTOs, Mapper

- **Request- und Response-Mapper.** Nicht nur Antworten übersetzen, sondern auch Anfragen: **Domain-Objekte nie direkt** als Request-Body oder GraphQL-Variablen verschicken (sonst ändert eine Umbenennung in der Domain unbemerkt den API-Vertrag).
    
- **DTO-Typen generieren** (OpenAPI/GraphQL-Codegen) und pro Adapter ablegen: `dtos/`, `mappers/`, `queries/` + Adapter-Klasse.
    
- **Keine stillen Ersatzwerte im Mapper.** Fehlt ein Pflichtfeld in der Antwort, ist das ein Fehler – nicht „heute“, `''`oder `NaN`. Lieber einen klaren Mapping-Fehler werfen.
    
- **Abbruch durchreichen.** Das `AbortSignal` des Ports beendet die laufende HTTP-Anfrage.
    

```typescript
@Injectable()
export class HttpProductRepositoryAdapter implements ProductRepositoryPort {
  readonly #http = inject(HttpClient);

  async search(filter: ProductFilter, {abortSignal}: RequestOptions = {}): Promise<Product[]> {
    const request$ = this.#http.get<ProductResponseDto[]>('/api/products', {params: toSearchParamsDto(filter)});
    // Abmelden bricht den HTTP-Request ab; firstValueFrom verwirft dann das Promise
    const abort$ = abortSignal ? fromEvent(abortSignal, 'abort') : NEVER;

    const dtos = await firstValueFrom(request$.pipe(takeUntil(abort$)));
    return dtos.map(toDomainProduct);
  }
}
```

### 12.8 Composition Root: Provider-Funktion

Pro Kontext **eine** Provider-Funktion in der Infrastructure-Lib (Begründung in Kapitel 5.4):

```typescript
// libs/catalog/infrastructure/src/lib/provide-catalog.ts
const PRODUCT_REPOSITORY = new InjectionToken<ProductRepositoryPort>('ProductRepositoryPort'); // nicht exportiert

export const provideCatalog = (
  repository: Type<ProductRepositoryPort> = HttpProductRepositoryAdapter,
): EnvironmentProviders =>
  makeEnvironmentProviders([
    {provide: PRODUCT_REPOSITORY, useClass: repository},
    {provide: SearchProductsUseCase, useFactory: () => new SearchProductsUseCase(inject(PRODUCT_REPOSITORY))},
  ]);

// apps/shop/src/app/app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(), provideCatalog()],
};
```

- `**inject()**` **statt** `**deps**` – typsicher, der Compiler prüft die Verdrahtung.
    
- **Mocks für die lokale Entwicklung** in eine **eigene Datei** legen und über die Environment-Konfiguration (`fileReplacements`) auswählen. Eine Laufzeit-Weiche (`env === 'dev' ? Mock : Echt`) bringt die Mock-Daten mit ins Produktions-Bundle.
    

### 12.9 State-Management

**Vier Arten von State – vier Werkzeuge:**

|Art|Beispiel|Werkzeug|
|---|---|---|
|**Server-State**|Suchergebnis|`resource()` mit Use Case als Loader|
|**Eingabe-State**|Suchformular|Signal Forms bzw. Reactive Forms|
|**UI-/Auswahl-State**|gewähltes Produkt|`signal`|
|**Abgeleiteter State**|„Anzahl Treffer“|`computed`|

**Variante A – Signal-Service (Start-Empfehlung):**

```typescript
// libs/catalog/feature-search/src/lib/product-search-state.ts
@Injectable()
export class ProductSearchState {
  readonly #searchProducts = inject(SearchProductsUseCase);

  readonly #filter = signal<ProductFilterProps>({query: '', category: null});
  readonly #selectedId = signal<string | null>(null);

  readonly filter = this.#filter.asReadonly();
  readonly selectedId = this.#selectedId.asReadonly();

  readonly #products = resource({
    params: () => (this.#filter().query.length >= 2 ? this.#filter() : undefined), // undefined → idle
    loader: ({params, abortSignal}) => this.#searchProducts.execute(params, {abortSignal}),
  });

  readonly products = computed(() => (this.#products.hasValue() ? this.#products.value() : []));
  readonly isLoading = this.#products.isLoading;
  readonly error = this.#products.error;

  updateQuery(query: string): void {
    this.#filter.update((filter) => ({...filter, query}));
  }

  select(id: string | null): void {
    this.#selectedId.set(id);
  }

  reset(): void {
    // ALLES zurücksetzen, wovon die Resource abhängt – sonst bleiben alte Ergebnisse sichtbar
    this.#filter.set({query: '', category: null});
    this.#selectedId.set(null);
  }
}

// Route: Lebensdauer = Lebensdauer der Route
{path: 'products', providers: [ProductSearchState], loadComponent: () => import('./product-search-page').then((m) => m.ProductSearchPage)}
```

**Regeln:**

1. Der State spricht **nur mit Use Cases**, nie mit Adaptern oder `HttpClient`.
    
2. `**computed**` **ist frei von Seiteneffekten.** Benachrichtigungen und Logging gehören in ein `effect` oder in eine Methode.
    
3. **Ein State-Service pro Verantwortung** – kein Sammel-Service für Formulare, Server-State, Benachrichtigungen und Übersetzungen zugleich.
    
4. **Feature-State über die Route bereitstellen**, nicht als app-weites Singleton – sonst überlebt er unbemerkt die Navigation.
    
5. **Zeitabhängige Werte** (z. B. „heute“) als `computed` oder beim Auslösen berechnen, nicht einmalig beim Erzeugen des Service.
    
6. `**abortSignal**` **durchreichen** bis zum Adapter (siehe 12.6 und 12.7).
    

**Auslöser für Variante B (NgRx Signal Store, [Kapitel 13](#13-state-management-mit-ngrx-signal-store-allgemeine-vorlage))** – wechseln, sobald mindestens zwei zutreffen:

- mehrere Teams oder Kontexte, die State **einheitlich** aufbauen sollen,
    
- mehrere Features teilen sich **komplexen** State (Listen mit Auswahl, Filter, Paginierung),
    
- **schreibende Operationen**, bei denen sich überlappende Aufrufe stören können,
    
- **DevTools/Zeitreise-Debugging** wird fachlich gebraucht.
    

### 12.10 Fehlerbehandlung von Ende zu Ende

|Fehlerart|Entsteht in|Form|Anzeige|
|---|---|---|---|
|**Eingabefehler**|Formular-Validator → `tryCreate()`|`ValidationResult` → `{[ErrorCode]: params}`|am Feld, übersetzt über `ErrorCode`|
|**Fachlicher Fehler**|Use Case → `create()`|`CodedError`|Meldung, übersetzt über `code`|
|**Technischer Fehler**|Adapter (Netzwerk, HTTP 5xx, Mapping)|beliebiger `Error`|allgemeine Meldung + Logging|

Eine kleine Hilfsfunktion in der Feature- oder UI-Schicht verhindert, dass rohe Codes oder englische `error.message`-Texte beim Nutzer landen:

```typescript
export function toUserMessage(error: unknown, texts: {byCode: Record<string, string>; unexpected: string}): string {
  if (error instanceof CodedError) {
    return texts.byCode[error.code] ?? texts.unexpected;
  }
  return texts.unexpected; // technische Details nur ins Log, nicht in die UI
}
```

Ausgelöst wird die Meldung in einem `effect` (oder in `withHooks` beim Signal Store) – nicht in einem `computed`.

### 12.11 Tests

|Ebene|Wie|Geprüft wird|
|---|---|---|
|**Domain**|Reines Vitest, kein TestBed|Regeln, `tryCreate`/`create`, Einheiten|
|**Application**|Reines Vitest; Port als Fake oder `vi.fn()`-Objekt|Orchestrierung, Fehlerfälle|
|**Infrastructure**|TestBed + `HttpTestingController` bzw. gemockter API-Client|Request-Mapping, Response-Mapping, Fehlerweitergabe|
|**Validatoren**|Direkt gegen eine `FormGroup`/ein Signal-Form, ohne Komponente|Fehlerschlüssel = `ErrorCode`|
|**State**|TestBed, Use Cases gemockt|Laden, Leerlauf (`idle`), Reset, Fehler|
|**Komponenten**|TestBed / Testing Library, State als Fake|Darstellung und Interaktion|

> 💡 Für Domain und Application lohnt sich **Mutation-Testing** (z. B. Stryker): Es zeigt, ob die Tests Regelverletzungen wirklich erkennen – nicht nur, ob Zeilen ausgeführt werden.

### 12.12 Fallstricke aus der Praxis

Diese Punkte stammen aus einem bestehenden Projekt mit derselben Architektur. Sie sind leicht zu übersehen und später aufwendig zu korrigieren:

|#|Fallstrick|Folge|Besser|
|---|---|---|---|
|1|Feature- und UI-Schicht nur als **Ordner in der App**|Lint-Grenzen greifen dort nicht|Eigene Libs mit `type:feature`/ `type:ui` (12.2)|
|2|**Domain-Objekte direkt** als Request/Variablen|API-Vertrag ändert sich unbemerkt|Request-Mapper (12.7)|
|3|**Stille Ersatzwerte im Mapper** (`?? heute`, `?? ''`, `?? NaN`)|Falsche Daten sehen gültig aus|Fehlende Pflichtfelder als Fehler behandeln (12.7)|
|4|**Einheiten ohne Prüfung** (`of()` castet nur)|Ungültige Werte im „sicheren“ Typ|Jede Einheit prüft in `tryOf`/`of`(12.4)|
|5|**Rohwerte aus Formularen** (String statt Zahl) an die Domain|Typlücke, Vergleiche per JS-Umwandlung|Erst parsen, dann prüfen (12.5)|
|6|Fehlertexte **beim Formularaufbau** übersetzt|Sprachwechsel greift nicht|Bei der Anzeige über `ErrorCode` übersetzen (12.5)|
|7|`error.message` bzw. **roher Fehlercode** in der UI|Unverständliche Meldungen|`toUserMessage()` (12.10)|
|8|`**null**` **als „nichts tun“** im Use Case|UI-Belang im Kern|`params: () => undefined`(12.6, 12.9)|
|9|`**abortSignal**` **nicht durchgereicht**|Veraltete Anfragen laufen weiter|Port-Option + Adapter (12.6, 12.7)|
|10|**Reset vergisst** einen Auslöser der Resource|Alte Ergebnisse bleiben sichtbar|Alles zurücksetzen, wovon `params` abhängt (12.9)|
|11|**Seiteneffekte in** `**computed**`|Meldungen erscheinen zufällig oft oder gar nicht|`effect` / Methode (12.9)|
|12|**Ein Sammel-Service** für Formulare, Server-State, Meldungen, Übersetzungen|Schwer zu testen und zu ändern|Ein Service pro Verantwortung (12.9)|
|13|Feature-State als **app-weites Singleton**|State überlebt die Navigation|Über die Route bereitstellen (12.9)|
|14|**„Heute“ einmalig** beim Erzeugen berechnet|Nach Mitternacht falsche Werte|Beim Auslösen berechnen (12.9)|
|15|`**deps**` statt `inject()` in Factories|Verdrahtung nicht typgeprüft|`inject()` (12.8)|
|16|**Mock-Daten in der Provider-Datei** / Laufzeit-Weiche|Mocks im Produktions-Bundle|Eigene Datei + `fileReplacements` (12.8)|
|17|`**project.json**` **kopiert** statt generiert|Falscher `sourceRoot`, Tests/Generatoren im falschen Ordner|Nx-Generatoren nutzen (12.2)|
|18|**Standard-README** des Generators bleibt stehen|Neue Teammitglieder finden keinen Einstieg|Echtes README + ADRs (12.1)|

### 12.13 Blaupause und Artikel im Vergleich

|Thema|Artikel|Blaupause|
|---|---|---|
|Fachlicher Schnitt|–|Bounded Contexts als Nx-Tags `domain:*`|
|Grenzen erzwingen|–|Nx Module Boundaries + `no-restricted-imports`|
|Ort der Ports|uneinheitlich|`application/ports`|
|Geschäftsregeln|im Use Case|in Value Objects (`tryCreate` / `create`)|
|Formularvalidierung|Regeln nachgebaut|Validatoren **rufen die Domain auf**|
|Fehler|freie Strings|`ErrorCode` + `ValidationResult` / `CodedError`, Übersetzung in der UI|
|Typsicherheit von Zahlen|`number`|gebrandete Einheiten mit Prüfung|
|Mapping|nur Response|Request **und** Response, ohne stille Ersatzwerte|
|DI-Verdrahtung|`Provider[]` + `deps`|Provider-Funktion mit `makeEnvironmentProviders` + `inject()`|
|Abbruch|–|`AbortSignal` vom `resource()` bis zum Adapter|
|State|–|Signal-Service mit `resource()`; Signal Store bei klaren Auslösern|
|Tests|Vitest + Fakes|Vitest + Fakes, zusätzlich Mutation-Testing für den Kern|

---

## 13. State-Management mit NgRx Signal Store (allgemeine Vorlage)

> ℹ️ **Einordnung:** Dieses Kapitel verwendet dasselbe Beispiel wie Kapitel 12 (Produktsuche im Kontext `catalog`). Es beschreibt **Variante B** (NgRx Signal Store) als Gegenstück zu **Variante A** – einem selbstgeschriebenen Service mit Angular-Signals und `resource()`, wie in [12.9](#129-state-management) beschrieben. Welche Variante passt, entscheidet man anhand der Auslöser in 12.9. API-Stand: `@ngrx/signals` 22.x (Angular 22). Die Code-Beispiele sind Vorlagen und nicht kompiliert.

### 13.1 Wann diese Variante?

Ein Signal Store ist im Kern **ein Angular-Service mit festem Aufbau**. Er lohnt sich gegenüber einem selbstgeschriebenen Signal-Service, wenn:

- **mehrere Teams oder viele Features** State einheitlich aufbauen sollen,
    
- **wiederkehrende Muster** (Laden/Fehler, Listen mit Auswahl, Filter) als wiederverwendbare Bausteine gebraucht werden,
    
- State **geschützt** sein soll – Änderungen nur über Methoden des Stores, nicht von außen,
    
- **Listen von Objekten mit ID** verwaltet werden (dafür gibt es `withEntities`).
    

Für eine kleine App mit wenig gemeinsamem State reicht in der Regel Variante A.

### 13.2 Die Bausteine

|Baustein|Zweck|
|---|---|
|`signalStore(...)`|Erzeugt den Store als injizierbaren Service|
|`withState(initial)`|State-Felder; jedes Feld wird automatisch ein Signal, verschachtelte Objekte ebenfalls|
|`withComputed(...)`|Abgeleitete Werte; eine einfache Funktion wird automatisch zu `computed`|
|`withProps(...)`|Abhängigkeiten (`inject`), Resources, Observables, sonstige Eigenschaften|
|`withMethods(...)`|Öffentliche Methoden; State wird nur hier per `patchState` geändert|
|`withHooks({ onInit, onDestroy })`|Lebenszyklus, z. B. Effekte starten|
|`_`-Präfix|Macht State, Eigenschaften und Methoden **privat**, also von außen nicht erreichbar|
|`signalMethod` / `rxMethod`|Methoden, die neben einem Wert auch ein Signal oder ein Observable annehmen|
|`withEntities`|Listen von Objekten mit ID (hinzufügen, ändern, entfernen, auswählen)|
|`withLinkedState`|Verknüpfter State, also eine Arbeitskopie, die sich bei Änderungen der Quelle neu ableitet|
|Events-Plugin|Redux-artiger Ablauf mit Ereignissen, Reducern und Effects – nur bei Bedarf|
|`@ngrx/signals/testing` → `unprotected`|Erlaubt im Test, den geschützten State direkt zu setzen|

> **Wichtig:** Der State ist **standardmäßig geschützt** – Komponenten können `patchState` nicht direkt aufrufen. Das ist so gewollt, damit klar ist, wer State ändern darf.

### 13.3 Wo der Store in der Architektur liegt

```mermaid
flowchart LR
    C["Komponente<br/>(liest Signals, ruft Methoden)"] --> S["Signal Store<br/>(Feature-Schicht, Angular)"]
    S -->|"resource() mit Use Case als Loader"| UC["Use Case<br/>(application, reines TS)"]
    UC --> D["Domain"]
    UC --> P{{"Port"}}
    A["Adapter<br/>(HttpClient / GraphQL)"] -. implementiert .-> P
```

- Der Store hängt von Angular ab und gehört deshalb in die **Feature-Schicht** – **nicht in den Kern** (domain oder application).
    
- Der Store ruft **Use Cases** auf, **nie** direkt `HttpClient` oder Adapter. Sonst wird die hexagonale Grenze umgangen.
    
- Der Store ist **kein Domain-Modell**. Geschäftsregeln bleiben in der Domain; der Store hält Zustand und Ablauf aus Sicht der UI.
    

### 13.4 Beispiel: Store für eine Produktsuche

```typescript
// product-search.store.ts  (Feature-Schicht)
import {computed, effect, inject, resource} from '@angular/core';
import {patchState, signalStore, withComputed, withHooks, withMethods, withProps, withState} from '@ngrx/signals';
import {SearchProductsUseCase, type ProductFilterProps} from '@app/catalog-application';
import {NotificationService} from '@app/shared-ui';

type ProductSearchState = {
  filter: ProductFilterProps;      // { query: string; category: string | null }
  selectedId: string | null;
};

const initialState: ProductSearchState = {
  filter: {query: '', category: null},
  selectedId: null,
};

export const ProductSearchStore = signalStore(
  withState(initialState),

  // 1) Abhängigkeiten + Server-State (privat dank `_`)
  withProps((store) => {
    const searchProducts = inject(SearchProductsUseCase);

    return {
      _products: resource({
        // undefined → Resource bleibt 'idle', der Loader läuft nicht
        params: () => (store.filter.query().length >= 2 ? store.filter() : undefined),
        // abortSignal: eine veraltete Anfrage wird abgebrochen, wenn sich der Filter ändert
        loader: ({params, abortSignal}) => searchProducts.execute(params, {abortSignal}),
      }),
    };
  }),

  // 2) Öffentliche, abgeleitete Sicht
  withComputed(({_products, selectedId}) => ({
    products: () => (_products.hasValue() ? _products.value() : []),
    isLoading: () => _products.isLoading(),
    error: () => _products.error(),
    selectedProduct: computed(() => {
      const id = selectedId();
      return _products.hasValue() ? (_products.value().find((p) => p.id === id) ?? null) : null;
    }),
  })),

  // 3) Einzige Stelle, an der State geändert wird
  withMethods((store) => ({
    updateQuery(query: string): void {
      patchState(store, (state) => ({filter: {...state.filter, query}}));
    },
    updateCategory(category: string | null): void {
      patchState(store, (state) => ({filter: {...state.filter, category}}));
    },
    select(id: string | null): void {
      patchState(store, {selectedId: id});
    },
    reload(): void {
      store._products.reload();
    },
    reset(): void {
      patchState(store, initialState);
    },
  })),

  // 4) Seiteneffekte zentral und bewusst – nicht versteckt in einem computed
  withHooks({
    onInit(store) {
      const notifications = inject(NotificationService);

      effect(() => {
        const error = store.error();
        if (error) {
          notifications.error(error);
        }
      });
    },
  }),
);
```

**Was das Beispiel zeigt:**

- **Server-State** über `resource()` mit einem Use Case als Loader. NgRx hat im Kern kein eigenes `withResource`; `withProps` plus `resource()` ist der direkte Weg.
    
- **Privates Innenleben** (`_products`) und eine **öffentliche, schmale Schnittstelle** (`products`, `isLoading`, `error`, `selectedProduct`).
    
- **„Nichts laden“** wird über `undefined` in `params` ausgedrückt – der Use Case muss dafür keinen `null`-Sonderfall kennen.
    
- **Abbruch:** `abortSignal` wird an den Use Case gereicht. Damit es bis zum HTTP-Aufruf wirkt, muss der Port es bis zum Adapter weitergeben.
    
- **Seiteneffekte** wie Fehlermeldungen liegen gebündelt in `withHooks` statt in Komponenten oder in `computed`.
    

### 13.5 Bereitstellen: der Ort bestimmt die Lebensdauer

|Wo bereitgestellt|Lebensdauer|Geeignet für|
|---|---|---|
|`signalStore({providedIn: 'root'}, ...)`|gesamte App-Laufzeit|wirklich globalen State (Nutzer, Einstellungen)|
|`Route.providers: [ProductSearchStore]`|solange die Route aktiv ist|**Feature-State** – meist die beste Wahl|
|`@Component({providers: [ProductSearchStore]})`|solange die Komponente lebt|lokalen State, z. B. einen Wizard oder Dialog|

Ohne `providedIn` ist ein Signal Store **nirgends registriert** und muss bewusst bereitgestellt werden. Das ist hilfreich, weil man so die Lebensdauer explizit festlegt.

```typescript
// routes
{
  path: 'products',
  providers: [ProductSearchStore],
  loadComponent: () => import('./product-search-page').then((m) => m.ProductSearchPage),
}
```

### 13.6 Nutzung in der Komponente

```
@Component({
  selector: 'app-product-search-page',
  template: `
    <input [value]="store.filter.query()" (input)="store.updateQuery($any($event.target).value)" />

    @if (store.isLoading()) {
      <app-spinner />
    } @else {
      <app-product-list [products]="store.products()" (selected)="store.select($event)" />
    }
  `,
})
export class ProductSearchPage {
  protected readonly store = inject(ProductSearchStore);
}
```

Die Komponente **liest nur Signals und ruft Methoden auf**. Sie kennt weder Use Cases noch HTTP.

### 13.7 Schreibende Operationen (Mutationen)

Laut Angular-Doku ist `httpResource` **nicht für POST, PUT oder DELETE** gedacht. Es gibt zwei saubere Wege.

**a) Ohne Zusatzbibliothek** – eine `async`-Methode mit eigenem Status-State:

```typescript
withState({saving: false, saveError: null as unknown}),
withMethods((store, saveProduct = inject(SaveProductUseCase)) => ({
  async save(product: ProductDraft): Promise<void> {
    patchState(store, {saving: true, saveError: null});
    try {
      await saveProduct.execute(product);
      store._products.reload();
    } catch (error) {
      patchState(store, {saveError: error});
    } finally {
      patchState(store, {saving: false});
    }
  },
})),
```

**b) Mit dem NgRx Toolkit** (Community-Projekt): `withMutations` bzw. `httpMutation` liefern Status-Signals und regeln, was bei überlappenden Aufrufen passiert (`concatOp`, `switchOp`, `exhaustOp` …). Das kostet eine zusätzliche Abhängigkeit.

### 13.8 Testen

```typescript
describe('ProductSearchStore', () => {
  const execute = vi.fn();

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        ProductSearchStore,
        {provide: SearchProductsUseCase, useValue: {execute}},
        {provide: NotificationService, useValue: {error: vi.fn()}},
      ],
    });
  });

  it('loads products once the query has at least 2 characters', async () => {
    execute.mockResolvedValue([{id: '1', name: 'Kabel'}]);
    const store = TestBed.inject(ProductSearchStore);

    store.updateQuery('ka');
    await vi.waitFor(() => expect(store.products()).toHaveLength(1));
    expect(execute).toHaveBeenCalledWith({query: 'ka', category: null}, expect.anything());
  });

  it('stays idle for short queries', () => {
    const store = TestBed.inject(ProductSearchStore);

    store.updateQuery('k');
    TestBed.tick();
    expect(execute).not.toHaveBeenCalled();
  });
});
```

Die NgRx-Doku empfiehlt:

- **nur die öffentliche Schnittstelle testen** – keine Spies auf Store-Methoden;
    
- `**TestBed**` **verwenden**, weil `inject`, `resource` und `effect` einen Injection-Kontext brauchen;
    
- **in Komponententests den Store durch einen Fake ersetzen**.
    

### 13.9 Regeln (Do's und Don'ts)

|✅ Tun|❌ Lassen|
|---|---|
|Ein Store pro Feature oder Verantwortung|Ein einziger globaler Store für alles|
|Store über Route oder Komponente bereitstellen, wenn der State nicht global ist|Alles mit `providedIn: 'root'` – State überlebt unbemerkt die Navigation|
|Use Cases im Loader aufrufen|`HttpClient` oder Adapter direkt im Store|
|Interna mit `_` privat halten|Den gesamten State öffentlich machen|
|Seiteneffekte in `withHooks` oder `withMethods`|Seiteneffekte in `withComputed`|
|`undefined` in `params` für „nicht laden“|`null`-Sonderfälle bis in den Use Case durchziehen|
|`abortSignal` durchreichen|Veraltete Anfragen ungebremst weiterlaufen lassen|
|Geschäftsregeln in der Domain|Validierung und Regeln im Store nachbauen|
|`protectedState` aktiv lassen|`protectedState: false`, „weil es bequemer ist“|

### 13.10 Gegenüberstellung: Variante A und Variante B

||A: Signal-Service (Bordmittel)|B: NgRx Signal Store|
|---|---|---|
|Abhängigkeit|keine|`@ngrx/signals`|
|Aufbau|frei, Konvention nötig|fest (`withState`, `withComputed`, `withMethods` …)|
|Schutz des State|per `#private` bzw. `asReadonly()` von Hand|standardmäßig geschützt|
|Wiederverwendung|Hilfsfunktionen|eigene Store-Features (`signalStoreFeature`)|
|Listen mit IDs|von Hand|`withEntities`|
|Redux-Stil bei Bedarf|–|Events-Plugin|
|Lernaufwand|niedrig|mittel|
|Umstieg A → B|–|einfach, wenn A schon nach State-Arten getrennt ist|

**Fazit:** Beide Varianten haben **dieselbe architektonische Form**: Der State liegt in der Feature-Schicht, ruft Use Cases auf, hält Server-State in einer Resource und ändert sich nur über Methoden. Der Signal Store **erzwingt** diese Form, der Signal-Service **verlangt Disziplin**. Wer A sauber aufbaut, kann später ohne Bruch auf B umsteigen.

> 📚 **Quellen:** → [NgRx: SignalStore (Grundlagen)](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/index.md) → [NgRx: Custom Store Properties (](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/custom-store-properties.md)`[withProps](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/custom-store-properties.md)`[)](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/custom-store-properties.md) → [NgRx: Private Store Members](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/private-store-members.md) → [NgRx: Lifecycle Hooks](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/lifecycle-hooks.md) → [NgRx: Testing](https://github.com/ngrx/platform/blob/main/projects/www/src/app/pages/guide/signals/signal-store/testing.md) → [Angular: Resource](https://angular.dev/guide/signals/resource) · [Angular: httpResource](https://angular.dev/guide/http/http-resource) → [Steyer: Full-Cycle Reactivity (Toolkit,](https://www.angulararchitects.io/en/blog/full-cycle-reativity-in-angular-signal-forms-signal-store-resources-mutation-api/) `[withMutations](https://www.angulararchitects.io/en/blog/full-cycle-reativity-in-angular-signal-forms-signal-store-resources-mutation-api/)`[)](https://www.angulararchitects.io/en/blog/full-cycle-reativity-in-angular-signal-forms-signal-store-resources-mutation-api/)

---

## Anhang A: Kleine Unstimmigkeiten im Originalartikel

Beim Nachbauen hilfreich zu wissen:

- **Port-Ordner:** Erst `domain/ports`, später wird aus `application/ports` importiert → einen Ort wählen und konsistent bleiben.
    
- **Erste Adapter-Version** gibt im `create()` nichts zurück, obwohl `Promise<Ticket>` erwartet wird (soll ohnehin „fehlerhaft“ sein).
    
- `**CreateTicketRequestDto**` enthält ein Feld `status`, das der Mapper aber nicht befüllt → TypeScript-Fehler; entweder Feld entfernen oder im Mapper setzen.
    
- **Dateinamen:** `tickets-providers.ts` vs. Import aus `tickets.providers`; `ticket-response-dto.ts` vs. `ticket-response.dto`; Import `'./ http-ticket.mapper'` enthält ein Leerzeichen.
    
- **Template:** Die Fehlermeldungen in `<small class="error"></small>` sind leer – vermutlich fehlt `{{ err }}` (in der Web-Darstellung verschluckt).
    
- **Regel 3 (Rate Limit)** wird nur erwähnt und ins Backend verlagert, nicht im Frontend-Kern umgesetzt.
    

## Anhang B: Glossar

|Begriff|Kurz erklärt|
|---|---|
|**Adapter**|Konkrete Implementierung eines Ports mit einer bestimmten Technik.|
|**Bounded Context**|Fachlich abgegrenzter Bereich mit eigenem Modell und eigener Sprache; in Nx z. B. als Tag `domain:*`abgebildet.|
|**Branded Type**|Typ, der zur Laufzeit ein normaler `number`/`string` ist, im Typsystem aber unterscheidbar (z. B. `Megawatt` vs. `Euro`).|
|**CodedError**|Fehler mit maschinenlesbarem `code` (+ `params`) statt freiem Text; wird in der UI übersetzt.|
|**Command**|Datenobjekt, das eine Aktion samt Eingabedaten beschreibt.|
|**Dependency Injection (DI)**|Abhängigkeiten werden von außen übergeben statt intern mit `new` erzeugt.|
|**Dependency Rule**|Abhängigkeiten zeigen nur nach innen zum Kern.|
|**DTO**|Datenstruktur für den Transport über eine Systemgrenze (z. B. JSON über HTTP).|
|**Entity**|Fachobjekt mit eigener Identität (`id`).|
|**Fake**|Vereinfachte, aber funktionierende Test-Implementierung (z. B. In-Memory-Speicher).|
|**InjectionToken**|Angular-Schlüssel, um Dinge ohne Klasse (z. B. Interfaces) injizierbar zu machen.|
|**Invariante**|Regel, die für ein gültiges Objekt immer erfüllt sein muss.|
|**Mapper**|Funktion, die zwischen zwei Datenformaten übersetzt (Domain ↔ DTO).|
|**Port**|Interface/Vertrag, über den der Kern mit der Außenwelt spricht.|
|**Provider-Funktion**|Funktion wie `provideTickets()`, die per `makeEnvironmentProviders` alle DI-Registrierungen eines Features bündelt und als `EnvironmentProviders` zurückgibt.|
|**Resource**|Angular-Baustein (`resource()`, `httpResource()`), der asynchron geladene Daten samt Lade- und Fehlerzustand als Signals bereitstellt.|
|**Signal Store**|State-Container aus `@ngrx/signals` mit festem Aufbau (`withState`, `withComputed`, `withMethods` …) und standardmäßig geschütztem State.|
|**Use Case**|Ein konkreter fachlicher Anwendungsfall, z. B. „Ticket erstellen“.|
|**ValidationResult**|Rückgabe von `tryCreate()`: `{ ok: true }` oder `{ ok: false, error: { code, params } }` – prüft, ohne zu werfen.|
|**Value Object**|Unveränderliches Fachobjekt ohne Identität, definiert über seinen Wert (z. B. `Email`).|

## Anhang C: Weiterführende Quellen

- Alistair Cockburn – _Hexagonal Architecture_: [https://alistair.cockburn.us/hexagonal-architecture/](https://alistair.cockburn.us/hexagonal-architecture/)
    
- Robert C. Martin – _The Clean Architecture_: [https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
    
- Martin Fowler – _Value Object_: [https://martinfowler.com/bliki/ValueObject.html](https://martinfowler.com/bliki/ValueObject.html)
    
- Martin Fowler – _Data Transfer Object_: [https://martinfowler.com/eaaCatalog/dataTransferObject.html](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
    
- Martin Fowler – _Repository_: [https://martinfowler.com/eaaCatalog/repository.html](https://martinfowler.com/eaaCatalog/repository.html)
    
- Martin Fowler – _Test Double_: [https://martinfowler.com/bliki/TestDouble.html](https://martinfowler.com/bliki/TestDouble.html)
    
- Martin Fowler – _CQRS_: [https://martinfowler.com/bliki/CQRS.html](https://martinfowler.com/bliki/CQRS.html)
    
- Wikipedia – _Dependency-Inversion-Prinzip_: [https://de.wikipedia.org/wiki/Dependency-Inversion-Prinzip](https://de.wikipedia.org/wiki/Dependency-Inversion-Prinzip)
    
- Wikipedia – _Domain-driven Design_: [https://de.wikipedia.org/wiki/Domain-driven_Design](https://de.wikipedia.org/wiki/Domain-driven_Design)
    
- Angular – _Dependency Injection_: [https://angular.dev/guide/di](https://angular.dev/guide/di)
    
- Angular – _HTTP testen_: [https://angular.dev/guide/http/testing](https://angular.dev/guide/http/testing)
    
- RxJS – _firstValueFrom_: [https://rxjs.dev/api/index/function/firstValueFrom](https://rxjs.dev/api/index/function/firstValueFrom)
    
- MDN – _Promise_: [https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise)
    
- Vitest – _Guide_: [https://vitest.dev/guide/](https://vitest.dev/guide/)
    
- Martin Fowler – _Anemic Domain Model_: [https://martinfowler.com/bliki/AnemicDomainModel.html](https://martinfowler.com/bliki/AnemicDomainModel.html)
    
- Martin Fowler – _Bounded Context_: [https://martinfowler.com/bliki/BoundedContext.html](https://martinfowler.com/bliki/BoundedContext.html)
    
- Manfred Steyer – _All about DDD for Angular & Frontend Architectures_: [https://www.angulararchitects.io/blog/all-about-ddd-for-frontend-architectures-with-angular-co/](https://www.angulararchitects.io/blog/all-about-ddd-for-frontend-architectures-with-angular-co/)
    
- Manfred Steyer – _Modern Architectures with Angular – Strategic Design with Sheriff_: [https://www.angulararchitects.io/en/blog/modern-architectures-with-angular-part-1-strategic-design-with-sheriff-and-standalone-components/](https://www.angulararchitects.io/en/blog/modern-architectures-with-angular-part-1-strategic-design-with-sheriff-and-standalone-components/)
    
- Manfred Steyer – _The NGRX Signal Store and Your Architecture_: [https://www.angulararchitects.io/en/blog/the-ngrx-signal-store-and-your-architecture/](https://www.angulararchitects.io/en/blog/the-ngrx-signal-store-and-your-architecture/)
    
- Manfred Steyer – _Modern Angular_ (E-Book): [https://www.angulararchitects.io/en/ebooks/modern2/](https://www.angulararchitects.io/en/ebooks/modern2/)
    
- Nx – _Enforce Module Boundaries_: [https://nx.dev/features/enforce-module-boundaries](https://nx.dev/features/enforce-module-boundaries)
    
- Alexis King – _Parse, don't validate_: [https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
    
- Learning TypeScript – _Branded Types_: [https://www.learningtypescript.com/articles/branded-types](https://www.learningtypescript.com/articles/branded-types)
    
- NgRx – _SignalStore_: [https://github.com/ngrx/platform/tree/main/projects/www/src/app/pages/guide/signals/signal-store](https://github.com/ngrx/platform/tree/main/projects/www/src/app/pages/guide/signals/signal-store)
    
- Angular – _Async reactivity with resources_: [https://angular.dev/guide/signals/resource](https://angular.dev/guide/signals/resource)