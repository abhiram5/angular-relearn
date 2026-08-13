# 00 — The v12 → v21 map

The only history worth keeping. **Do not read the v13–v20 changelogs.**
Add a row every time you meet something that replaced something you knew.

## Bootstrapping & structure

| Concept | v12 | v21 | Notes |
|---|---|---|---|
| App bootstrap | `platformBrowserDynamic().bootstrapModule(AppModule)` | `bootstrapApplication(App, appConfig)` | |
| Declaring deps | `@NgModule({ declarations, imports })` | `imports: []` on the component | |
| App-wide providers | `@NgModule({ providers })` | `app.config.ts` → `provide*()` | |
| Component naming | `app.component.ts` / `AppComponent` | `app.ts` / `App` | |
| Component styles | `styleUrls: []` | `styleUrl: ''` | |

## Templates

| Concept | v12 | v21 | Notes |
|---|---|---|---|
| Conditional | `*ngIf` | `@if` / `@else` | |
| Loop | `*ngFor` | `@for` — `track` is **mandatory** | |
| Switch | `*ngSwitch` | `@switch` | |
| Lazy chunk | (manual) | `@defer` + triggers | |
| Local var | `*ngIf="x as y"` | `@let` | |

## Reactivity

| Concept | v12 | v21 | Notes |
|---|---|---|---|
| Change detection | Zone.js monkey-patching | **Zoneless** — signals drive it | `zone.js` is not a dependency |
| Local state | class field + CD | `signal()` | |
| Derived state | getter | `computed()` | |
| Inputs | `@Input()` | `input()` | |
| Outputs | `@Output() EventEmitter` | `output()` | |
| Two-way | `@Input()` + `@Output()` pair | `model()` | |
| Queries | `@ViewChild()` | `viewChild()` | |

## DI & plumbing

| Concept | v12 | v21 | Notes |
|---|---|---|---|
| Injection | constructor params | `inject()` | |
| Router setup | `RouterModule.forRoot()` | `provideRouter()` | |
| HTTP setup | `HttpClientModule` | `provideHttpClient()` | |
| Guards | class implementing `CanActivate` | plain function | |
| Interceptors | class + `HTTP_INTERCEPTORS` | plain function | |
| Teardown | `ngOnDestroy` + `takeUntil` | `DestroyRef` / `takeUntilDestroyed()` | |
| Async data | service + `| async` | `resource()` / `httpResource()` | |

## Tooling

| Concept | v12 | v21 | Notes |
|---|---|---|---|
| Builder | webpack (`:browser`) | esbuild + Vite (`@angular/build:application`) | |
| Test runner | Karma + Jasmine | Vitest | |
| Test sync | `fixture.detectChanges()` | `await fixture.whenStable()` | zoneless consequence |
| Static assets | `src/assets/` | `public/` | |
| Env files | `src/environments/` | opt in: `ng generate environments` | |
| Polyfills | `src/polyfills.ts` | gone | |
| Strictness | opt-in prompt | on by default, incl. `strictTemplates` | |
