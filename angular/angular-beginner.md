# Angular Interview Questions — Beginner

---

## Core Concepts

### 1. What is Angular and what are its key features?

**Answer:**
Angular is a **platform and framework** for building single-page applications using HTML, CSS, and TypeScript. It is maintained by Google.

Key features:
- **Component-based architecture** — UIs built from self-contained components
- **Two-way data binding** — automatic sync between model and view
- **Dependency Injection (DI)** — built-in DI container for services
- **TypeScript-first** — full TypeScript support with decorators
- **RxJS integration** — reactive programming with Observables throughout
- **Angular CLI** — scaffolding, building, testing, and deployment tooling
- **Directives & Pipes** — extend HTML with custom behavior and transformations

---

### 2. What is the difference between Angular, AngularJS, and React?

**Answer:**

| | AngularJS (Angular 1) | Angular (2+) | React |
|--|----------------------|--------------|-------|
| Language | JavaScript | TypeScript | JavaScript/JSX |
| Architecture | MVC | Component-based | Component-based |
| Data binding | Two-way (`ng-model`) | Two-way + one-way | One-way |
| DI | Basic | Hierarchical DI | None (use libraries) |
| Rendering | Dirty checking | Zone.js / Signals | Virtual DOM |
| Type | Full framework | Full framework | UI library |

Angular (2+) is a **complete rewrite** of AngularJS — not an upgrade.

---

### 3. What is a Component in Angular?

**Answer:**
A Component is the basic building block of an Angular UI. It consists of three parts: a TypeScript class (logic), an HTML template (view), and CSS styles.

```typescript
// user-card.component.ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-user-card',   // HTML tag name
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.css'],
})
export class UserCardComponent {
  @Input() name: string = '';
  @Input() email: string = '';
}
```

```html
<!-- user-card.component.html -->
<div class="card">
  <h3>{{ name }}</h3>
  <p>{{ email }}</p>
</div>

<!-- Usage -->
<app-user-card name="Alice" email="alice@example.com" />
```

---

### 4. What is an NgModule?

**Answer:**
An `NgModule` is a class decorated with `@NgModule` that groups related components, directives, pipes, and services into a cohesive block.

```typescript
@NgModule({
  declarations: [AppComponent, UserCardComponent, UserListComponent],
  imports: [BrowserModule, FormsModule, HttpClientModule],
  providers: [UserService],
  bootstrap: [AppComponent],  // root component to bootstrap
})
export class AppModule {}
```

| Property | Purpose |
|----------|---------|
| `declarations` | Components, directives, and pipes that belong to this module |
| `imports` | Other modules whose exports are needed |
| `providers` | Services registered in this module's injector |
| `exports` | Declarations accessible to other modules |
| `bootstrap` | Root component (only in root module) |

> **Note:** In Angular 14+, **Standalone Components** reduce the need for NgModules.

---

### 5. What is data binding in Angular?

**Answer:**
Data binding connects the template (HTML) to the component class (TypeScript).

```html
<!-- Interpolation — component → template (display) -->
<p>Welcome, {{ username }}!</p>

<!-- Property binding — component → template (DOM property) -->
<img [src]="imageUrl" [alt]="imageAlt" />
<button [disabled]="isLoading">Submit</button>

<!-- Event binding — template → component -->
<button (click)="handleClick()">Click me</button>
<input (keyup.enter)="search()" />

<!-- Two-way binding — both directions -->
<input [(ngModel)]="searchTerm" />
<!-- Equivalent to: -->
<input [value]="searchTerm" (input)="searchTerm = $event.target.value" />
```

---

### 6. What are Directives in Angular?

**Answer:**
Directives add behavior to DOM elements. Three types:

**1. Component Directives** — components themselves are directives with a template.

**2. Structural Directives** — alter the DOM layout:
```html
<!-- *ngIf — conditionally adds/removes element -->
<div *ngIf="isLoggedIn; else loginBlock">Dashboard</div>
<ng-template #loginBlock><a href="/login">Login</a></ng-template>

<!-- *ngFor — repeat element for each item -->
<li *ngFor="let user of users; let i = index; trackBy: trackById">
  {{ i + 1 }}. {{ user.name }}
</li>

<!-- *ngSwitch -->
<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">Active</p>
  <p *ngSwitchCase="'inactive'">Inactive</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

**3. Attribute Directives** — change appearance/behavior:
```html
<p [ngClass]="{ 'active': isActive, 'disabled': isDisabled }">Status</p>
<div [ngStyle]="{ 'color': textColor, 'font-size': fontSize + 'px' }">Text</div>
```

---

### 7. What are Pipes in Angular?

**Answer:**
Pipes transform values in templates without changing the underlying data.

```html
<!-- Built-in pipes -->
{{ name | uppercase }}                          <!-- ALICE -->
{{ price | currency:'USD':'symbol':'1.2-2' }}   <!-- $1,234.50 -->
{{ createdAt | date:'mediumDate' }}             <!-- Apr 29, 2026 -->
{{ longText | slice:0:100 }}                    <!-- first 100 chars -->
{{ jsonData | json }}                           <!-- pretty print JSON -->
{{ items | async }}                             <!-- subscribe to Observable -->
```

**Custom pipe:**
```typescript
@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 50): string {
    return value.length > limit ? value.substring(0, limit) + '...' : value;
  }
}
```
```html
{{ description | truncate:80 }}
```

---

### 8. What is Dependency Injection in Angular?

**Answer:**
Angular's DI system provides class instances (services) to components and other services, managing their creation and lifecycle.

```typescript
// Service
@Injectable({ providedIn: 'root' }) // Singleton across the app
export class UserService {
  constructor(private http: HttpClient) {}

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }
}

// Component — Angular injects UserService automatically
@Component({ ... })
export class UserComponent {
  constructor(private userService: UserService) {}

  ngOnInit() {
    this.userService.getUser(1).subscribe(user => this.user = user);
  }
}
```

`providedIn: 'root'` makes the service a singleton; `providedIn: SomeModule` scopes it to that module.

---

### 9. What is the Angular component lifecycle?

**Answer:**

| Hook | When it runs |
|------|-------------|
| `ngOnChanges` | Before `ngOnInit` and when `@Input` values change |
| `ngOnInit` | Once, after first `ngOnChanges`; initialization logic goes here |
| `ngDoCheck` | Every change detection cycle |
| `ngAfterContentInit` | Once, after content (`ng-content`) is projected |
| `ngAfterContentChecked` | After every check of projected content |
| `ngAfterViewInit` | Once, after the component's view and child views initialize |
| `ngAfterViewChecked` | After every check of the view |
| `ngOnDestroy` | Just before the component is destroyed; clean up subscriptions |

```typescript
export class MyComponent implements OnInit, OnDestroy {
  private sub: Subscription;

  ngOnInit() {
    this.sub = this.service.data$.subscribe(d => this.data = d);
  }

  ngOnDestroy() {
    this.sub.unsubscribe(); // prevent memory leaks
  }
}
```

---

### 10. What are `@Input` and `@Output`?

**Answer:**

`@Input` — passes data **into** a child component (parent → child):
```typescript
@Component({ selector: 'app-card', template: `<h2>{{ title }}</h2>` })
export class CardComponent {
  @Input() title: string = '';
  @Input('user-data') userData!: User; // alias
}
```
```html
<app-card [title]="'Hello'" [user-data]="currentUser" />
```

`@Output` — emits events **from** a child to the parent (child → parent):
```typescript
@Component({ selector: 'app-counter', template: `<button (click)="increment()">+</button>` })
export class CounterComponent {
  @Output() valueChange = new EventEmitter<number>();
  count = 0;

  increment() {
    this.count++;
    this.valueChange.emit(this.count);
  }
}
```
```html
<app-counter (valueChange)="onCountChange($event)" />
```

---

## Services & HTTP

### 11. What is a Service in Angular?

**Answer:**
A Service is a class that provides reusable logic (data fetching, business rules, shared state) — separate from the component UI logic.

```typescript
@Injectable({ providedIn: 'root' })
export class ProductService {
  private products: Product[] = [];

  constructor(private http: HttpClient) {}

  getAll(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products');
  }

  getById(id: number): Observable<Product> {
    return this.http.get<Product>(`/api/products/${id}`);
  }

  create(product: Partial<Product>): Observable<Product> {
    return this.http.post<Product>('/api/products', product);
  }
}
```

---

### 12. How does `HttpClient` work in Angular?

**Answer:**
`HttpClient` is Angular's built-in HTTP module. It returns **Observables** (not Promises).

```typescript
// Import HttpClientModule in app.module.ts
imports: [HttpClientModule]

// Usage in service
@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(private http: HttpClient) {}

  getData(): Observable<User[]> {
    return this.http.get<User[]>('/api/users', {
      headers: { Authorization: `Bearer ${token}` },
      params: { page: '1', limit: '20' },
    });
  }

  postData(body: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', body);
  }
}

// Component
this.apiService.getData().subscribe({
  next: (users) => this.users = users,
  error: (err) => console.error(err),
  complete: () => console.log('Done'),
});
```

---

### 13. What is `AsyncPipe` and why use it?

**Answer:**
The `async` pipe subscribes to an Observable (or Promise) in the template and **automatically unsubscribes** when the component is destroyed.

```typescript
// Component
@Component({
  template: `
    <div *ngIf="users$ | async as users; else loading">
      <li *ngFor="let u of users">{{ u.name }}</li>
    </div>
    <ng-template #loading>Loading...</ng-template>
  `
})
export class UserListComponent {
  users$ = this.userService.getAll(); // Observable<User[]>
  constructor(private userService: UserService) {}
}
```

Benefits:
- No manual `subscribe` / `unsubscribe` — no memory leaks
- Simpler code — no `ngOnInit`, no stored subscription
- Works with the `OnPush` change detection strategy

---

## Forms

### 14. What is the difference between Template-Driven and Reactive Forms?

**Answer:**

| | Template-Driven | Reactive Forms |
|--|----------------|---------------|
| Setup | Directives in HTML (`ngModel`) | TypeScript (`FormBuilder`) |
| Source of truth | Template | Component class |
| Validation | HTML attributes + directives | Validator functions |
| Testing | Harder (DOM-dependent) | Easier (pure TypeScript) |
| Dynamic forms | Difficult | Easy (`FormArray`) |
| Best for | Simple forms | Complex, dynamic forms |

---

### 15. How do you create a Reactive Form?

**Answer:**

```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input formControlName="email" />
      <div *ngIf="form.get('email')?.invalid && form.get('email')?.touched">
        <p *ngIf="form.get('email')?.errors?.['required']">Email is required</p>
        <p *ngIf="form.get('email')?.errors?.['email']">Invalid email</p>
      </div>

      <input type="password" formControlName="password" />
      <button type="submit" [disabled]="form.invalid">Login</button>
    </form>
  `
})
export class LoginComponent {
  form: FormGroup;

  constructor(private fb: FormBuilder) {
    this.form = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
    });
  }

  onSubmit() {
    if (this.form.valid) {
      console.log(this.form.value);
    }
  }
}
```

---

## Routing

### 16. How does Angular Router work?

**Answer:**

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'users', component: UserListComponent },
  { path: 'users/:id', component: UserDetailComponent },
  { path: '**', component: NotFoundComponent },  // wildcard
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

```html
<!-- Router outlet — where routed components render -->
<nav>
  <a routerLink="/home" routerLinkActive="active">Home</a>
  <a routerLink="/users">Users</a>
</nav>
<router-outlet></router-outlet>
```

```typescript
// Access route params in component
constructor(private route: ActivatedRoute, private router: Router) {}

ngOnInit() {
  const id = this.route.snapshot.paramMap.get('id');
  this.route.paramMap.subscribe(params => this.userId = params.get('id'));
}

// Navigate programmatically
this.router.navigate(['/users', userId]);
this.router.navigate(['/users'], { queryParams: { page: 2 } });
```

---

### 17. What is lazy loading in Angular?

**Answer:**
Lazy loading defers loading a feature module until its route is first accessed — reducing initial bundle size.

```typescript
const routes: Routes = [
  { path: 'admin', loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule) },
  { path: 'shop',  loadChildren: () => import('./shop/shop.module').then(m => m.ShopModule) },
];
```

With **Standalone Components** (Angular 14+):
```typescript
{
  path: 'admin',
  loadComponent: () => import('./admin/admin.component').then(m => m.AdminComponent),
}
```

---

## Change Detection

### 18. What is Change Detection in Angular?

**Answer:**
Change detection is the mechanism Angular uses to check if component data has changed and update the view accordingly.

Angular runs change detection top-down on every:
- DOM event (click, keyup)
- HTTP response (via Zone.js)
- Timer (setTimeout, setInterval)
- Promise resolution

**Default strategy** — checks every component in the tree on each change.

**OnPush strategy** — checks a component only when:
- An `@Input` reference changes
- An event originates in the component
- An Observable subscribed with `async` pipe emits
- `markForCheck()` or `detectChanges()` is called manually

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class OptimizedComponent {}
```

---

### 19. What is Zone.js and its role in Angular?

**Answer:**
Zone.js patches browser async APIs (setTimeout, Promise, XHR, DOM events) to intercept their execution and notify Angular when async operations complete — triggering change detection automatically.

```
User clicks button
  → Zone.js intercepts event
  → Component event handler runs
  → Zone.js notifies Angular
  → Angular runs change detection
  → View updates
```

Angular Signals (v16+) and `zoneless` mode (v18+) allow running Angular without Zone.js for better performance.

---

### 20. What are Angular Signals?

**Answer:**
Signals (Angular 16+) are reactive primitives that let Angular track data dependencies at a fine-grained level — enabling more precise, efficient updates without Zone.js.

```typescript
import { signal, computed, effect } from '@angular/core';

// Writable signal
const count = signal(0);

// Derived signal — automatically updates when `count` changes
const doubled = computed(() => count() * 2);

// Effect — runs when dependencies change (like useEffect)
effect(() => {
  console.log('Count changed:', count());
});

// Update
count.set(5);
count.update(v => v + 1);

// In template
@Component({
  template: `<p>{{ count() }} — doubled: {{ doubled() }}</p>`
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
}
```

---
