# Angular Interview Questions — Frontend Scenarios

---

## Architecture & Scalability

### 1. How would you structure a large-scale Angular application?

**Answer:**
Use a **Domain-Driven folder structure** with clear module boundaries:

```
src/
├── app/
│   ├── core/                   # Singleton services, guards, interceptors
│   │   ├── auth/
│   │   ├── http/
│   │   └── core.module.ts
│   ├── shared/                 # Reusable UI components, pipes, directives
│   │   ├── components/
│   │   ├── directives/
│   │   ├── pipes/
│   │   └── shared.module.ts
│   ├── features/               # Lazy-loaded domain features
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── store/          # NgRx feature store
│   │   │   └── dashboard.module.ts
│   │   ├── orders/
│   │   └── users/
│   ├── layout/                 # Shell components (nav, header, footer)
│   └── app-routing.module.ts
└── environments/
```

Key rules:
- `CoreModule` imported **once** in `AppModule` — guards against re-import
- `SharedModule` imported in every feature module
- Features communicate via a shared state store or service, never directly
- Each feature module is lazy-loaded

---

### 2. How do you implement a reusable table component?

**Answer:**

```typescript
// generic-table.component.ts
@Component({
  standalone: true,
  selector: 'app-table',
  imports: [CommonModule],
  template: `
    <table>
      <thead>
        <tr>
          <th *ngFor="let col of columns" (click)="sort(col.key)">
            {{ col.label }}
            <span *ngIf="sortKey === col.key">{{ sortAsc ? '↑' : '↓' }}</span>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr *ngFor="let row of sortedRows; trackBy: trackById">
          <td *ngFor="let col of columns">
            <ng-container *ngIf="col.template; else plainCell">
              <ng-container *ngTemplateOutlet="col.template; context: { $implicit: row }">
              </ng-container>
            </ng-container>
            <ng-template #plainCell>{{ row[col.key] }}</ng-template>
          </td>
        </tr>
      </tbody>
    </table>
  `
})
export class TableComponent<T extends { id: any }> {
  @Input() columns: TableColumn<T>[] = [];
  @Input() rows: T[] = [];

  sortKey = '';
  sortAsc = true;

  get sortedRows(): T[] {
    if (!this.sortKey) return this.rows;
    return [...this.rows].sort((a, b) => {
      const dir = this.sortAsc ? 1 : -1;
      return String(a[this.sortKey]).localeCompare(String(b[this.sortKey])) * dir;
    });
  }

  sort(key: string) {
    this.sortAsc = this.sortKey === key ? !this.sortAsc : true;
    this.sortKey = key;
  }

  trackById = (index: number, item: T) => item.id;
}
```

---

### 3. How do you implement an HTTP caching interceptor?

**Answer:**

```typescript
@Injectable()
export class CacheInterceptor implements HttpInterceptor {
  private cache = new Map<string, { data: any; timestamp: number }>();
  private readonly TTL = 5 * 60 * 1000; // 5 minutes

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    if (req.method !== 'GET') return next.handle(req);
    if (req.headers.has('X-Skip-Cache')) return next.handle(req);

    const cached = this.cache.get(req.urlWithParams);
    if (cached && Date.now() - cached.timestamp < this.TTL) {
      return of(new HttpResponse({ body: cached.data, status: 200 }));
    }

    return next.handle(req).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          this.cache.set(req.urlWithParams, { data: event.body, timestamp: Date.now() });
        }
      })
    );
  }

  invalidate(urlPattern?: string) {
    if (urlPattern) {
      this.cache.forEach((_, key) => {
        if (key.includes(urlPattern)) this.cache.delete(key);
      });
    } else {
      this.cache.clear();
    }
  }
}
```

---

### 4. How do you implement authentication with token refresh?

**Answer:**

```typescript
@Injectable()
export class TokenInterceptor implements HttpInterceptor {
  private isRefreshing = false;
  private refreshToken$ = new BehaviorSubject<string | null>(null);

  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.auth.getAccessToken();
    const authedReq = token ? this.addToken(req, token) : req;

    return next.handle(authedReq).pipe(
      catchError(error => {
        if (error instanceof HttpErrorResponse && error.status === 401) {
          return this.handle401(req, next);
        }
        return throwError(() => error);
      })
    );
  }

  private handle401(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    if (!this.isRefreshing) {
      this.isRefreshing = true;
      this.refreshToken$.next(null);

      return this.auth.refreshToken().pipe(
        switchMap(token => {
          this.isRefreshing = false;
          this.refreshToken$.next(token);
          return next.handle(this.addToken(req, token));
        }),
        catchError(err => {
          this.isRefreshing = false;
          this.auth.logout();
          return throwError(() => err);
        })
      );
    }

    // Queue requests while refresh is in progress
    return this.refreshToken$.pipe(
      filter(token => token !== null),
      take(1),
      switchMap(token => next.handle(this.addToken(req, token!)))
    );
  }

  private addToken(req: HttpRequest<any>, token: string): HttpRequest<any> {
    return req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
}
```

---

### 5. How do you implement a global loading indicator?

**Answer:**

```typescript
// loading.service.ts
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private activeRequests = 0;
  private loading$ = new BehaviorSubject<boolean>(false);

  isLoading$ = this.loading$.asObservable().pipe(distinctUntilChanged());

  start() {
    this.activeRequests++;
    this.loading$.next(true);
  }

  stop() {
    this.activeRequests = Math.max(0, this.activeRequests - 1);
    if (this.activeRequests === 0) this.loading$.next(false);
  }
}

// loading.interceptor.ts
@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  constructor(private loadingService: LoadingService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    if (req.headers.has('X-Skip-Loading')) return next.handle(req);

    this.loadingService.start();
    return next.handle(req).pipe(
      finalize(() => this.loadingService.stop())
    );
  }
}

// app.component.html
<app-progress-bar *ngIf="loadingService.isLoading$ | async"></app-progress-bar>
<router-outlet></router-outlet>
```

---

## Forms — Advanced

### 6. How do you create dynamic forms with `FormArray`?

**Answer:**

```typescript
@Component({
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <div formArrayName="items">
        <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
          <input formControlName="name" placeholder="Item name" />
          <input formControlName="quantity" type="number" />
          <button type="button" (click)="removeItem(i)">Remove</button>
        </div>
      </div>
      <button type="button" (click)="addItem()">+ Add Item</button>
      <button type="submit" [disabled]="form.invalid">Submit Order</button>
    </form>
  `
})
export class OrderFormComponent {
  form = this.fb.group({
    customerName: ['', Validators.required],
    items: this.fb.array([this.createItem()]),
  });

  constructor(private fb: FormBuilder) {}

  get items(): FormArray {
    return this.form.get('items') as FormArray;
  }

  createItem(): FormGroup {
    return this.fb.group({
      name: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]],
    });
  }

  addItem() { this.items.push(this.createItem()); }
  removeItem(i: number) { this.items.removeAt(i); }

  onSubmit() {
    if (this.form.valid) console.log(this.form.value);
  }
}
```

---

### 7. How do you implement custom validators?

**Answer:**

```typescript
// Synchronous validator
export function passwordStrengthValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value as string;
    if (!value) return null;

    const hasUpperCase = /[A-Z]/.test(value);
    const hasLowerCase = /[a-z]/.test(value);
    const hasNumber = /[0-9]/.test(value);
    const hasSpecial = /[!@#$%^&*]/.test(value);

    const valid = hasUpperCase && hasLowerCase && hasNumber && hasSpecial;
    return valid ? null : {
      passwordStrength: { hasUpperCase, hasLowerCase, hasNumber, hasSpecial }
    };
  };
}

// Async validator (e.g., check username availability)
export function usernameAvailableValidator(userService: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    return timer(400).pipe(  // debounce
      switchMap(() => userService.checkUsername(control.value)),
      map(available => available ? null : { usernameTaken: true }),
      catchError(() => of(null))
    );
  };
}

// Cross-field validator (passwords match)
export function passwordsMatchValidator(group: AbstractControl): ValidationErrors | null {
  const password = group.get('password')?.value;
  const confirm = group.get('confirmPassword')?.value;
  return password === confirm ? null : { passwordsMismatch: true };
}

// Usage
this.fb.group({
  username: ['', Validators.required, usernameAvailableValidator(this.userService)],
  password: ['', [Validators.required, passwordStrengthValidator()]],
  confirmPassword: ['', Validators.required],
}, { validators: passwordsMatchValidator });
```

---

## Performance

### 8. How do you optimize Angular application performance?

**Answer:**

**Change Detection:**
```typescript
// Use OnPush on all components
@Component({ changeDetection: ChangeDetectionStrategy.OnPush })

// Use trackBy in *ngFor to avoid re-rendering unchanged items
<li *ngFor="let item of items; trackBy: trackByFn">
trackByFn = (index: number, item: Item) => item.id;
```

**Bundle size:**
```typescript
// Lazy load all feature modules
{ path: 'admin', loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule) }

// Use Angular CLI to analyze bundle
ng build --stats-json
npx webpack-bundle-analyzer dist/stats.json
```

**Runtime:**
```html
<!-- Virtual scrolling for large lists -->
<cdk-virtual-scroll-viewport itemSize="50" style="height: 400px">
  <div *cdkVirtualFor="let item of items">{{ item.name }}</div>
</cdk-virtual-scroll-viewport>
```

**Build:**
```bash
ng build --configuration production  # AOT, tree-shaking, minification
```

---

### 9. How do you implement server-side rendering (SSR) with Angular Universal?

**Answer:**

```bash
ng add @angular/ssr
```

```typescript
// server.ts (auto-generated)
const app = express();

app.get('*', (req, res) => {
  res.render('index', { req });
});

// app.config.server.ts
export const config: ApplicationConfig = {
  providers: [
    provideServerRendering(),
    provideRouter(routes, withEnabledBlockingInitialNavigation()),
  ],
};
```

SSR considerations:
- No `window`, `document`, `localStorage` — use `isPlatformBrowser` check
- Transfer state to avoid duplicate HTTP calls:

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private transferState = inject(TransferState);
  private http = inject(HttpClient);

  getUsers(): Observable<User[]> {
    const key = makeStateKey<User[]>('users');
    const cached = this.transferState.get(key, null);

    if (cached) {
      this.transferState.remove(key);
      return of(cached);
    }

    return this.http.get<User[]>('/api/users').pipe(
      tap(users => this.transferState.set(key, users))
    );
  }
}
```

---

### 10. What is `@defer` and how does it work?

**Answer:**
`@defer` (Angular 17+) is a built-in template syntax for lazy-loading component subtrees.

```html
<!-- Defer until component enters viewport -->
@defer (on viewport) {
  <app-heavy-chart [data]="chartData" />
} @loading (minimum 200ms) {
  <app-chart-skeleton />
} @error {
  <p>Failed to load chart.</p>
} @placeholder {
  <div class="chart-placeholder">Chart loading soon...</div>
}

<!-- Defer on interaction -->
@defer (on interaction) {
  <app-comment-section />
}

<!-- Defer on idle (browser idle time) -->
@defer (on idle) {
  <app-recommendation-engine />
}

<!-- Defer conditionally -->
@defer (when isAdmin) {
  <app-admin-panel />
}
```

Unlike `loadComponent`, `@defer` works at the template level, handles loading/error states declaratively, and integrates with Signals.

---

## Accessibility & UX

### 11. How do you build accessible Angular components?

**Answer:**

```typescript
// Focus management after navigation
@Injectable({ providedIn: 'root' })
export class A11yService {
  constructor(private router: Router) {
    this.router.events.pipe(
      filter(e => e instanceof NavigationEnd)
    ).subscribe(() => {
      // Move focus to main content on route change
      const main = document.querySelector('main');
      if (main) (main as HTMLElement).focus();
    });
  }
}

// Live region for dynamic announcements
@Component({
  standalone: true,
  template: `
    <div aria-live="polite" aria-atomic="true" class="sr-only">
      {{ announcement }}
    </div>
  `
})
export class AnnouncerComponent {
  @Input() announcement = '';
}

// CDK Accessibility
import { A11yModule } from '@angular/cdk/a11y';

// Focus trap inside modal
<div cdkTrapFocus cdkTrapFocusAutoCapture>
  <app-modal-content />
</div>

// High contrast media query
@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; animation: none !important; }
}
```

---

## Real-World Scenarios

### 12. How do you implement real-time updates with WebSocket in Angular?

**Answer:**

```typescript
@Injectable({ providedIn: 'root' })
export class WebSocketService {
  private socket$: WebSocketSubject<any> | null = null;

  connect(url: string): Observable<any> {
    if (!this.socket$ || this.socket$.closed) {
      this.socket$ = webSocket({
        url,
        openObserver: { next: () => console.log('WS connected') },
        closeObserver: { next: () => console.log('WS closed') },
      });
    }

    return this.socket$.pipe(
      retryWhen(errors => errors.pipe(
        tap(err => console.warn('WS error, retrying...', err)),
        delayWhen(() => timer(3000))
      ))
    );
  }

  send(message: any) {
    this.socket$?.next(message);
  }

  disconnect() {
    this.socket$?.complete();
  }
}

// Component
@Component({ ... })
export class LiveDashboardComponent implements OnInit, OnDestroy {
  metrics$: Observable<Metric[]>;

  constructor(private ws: WebSocketService) {}

  ngOnInit() {
    this.metrics$ = this.ws.connect('wss://api.example.com/metrics').pipe(
      filter(msg => msg.type === 'METRICS_UPDATE'),
      map(msg => msg.data),
      takeUntilDestroyed(this.destroyRef),
    );
  }
}
```

---

### 13. How do you implement a search with autocomplete?

**Answer:**

```typescript
@Component({
  standalone: true,
  imports: [ReactiveFormsModule, CommonModule, MatAutocompleteModule],
  template: `
    <mat-form-field>
      <input matInput [formControl]="searchCtrl" [matAutocomplete]="auto" />
      <mat-autocomplete #auto="matAutocomplete" [displayWith]="displayFn">
        <mat-option *ngFor="let option of results$ | async" [value]="option">
          {{ option.name }}
        </mat-option>
      </mat-autocomplete>
    </mat-form-field>
  `
})
export class AutocompleteComponent {
  searchCtrl = new FormControl('');

  results$: Observable<SearchResult[]> = this.searchCtrl.valueChanges.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    filter(v => typeof v === 'string' && v.length > 1),
    switchMap(term => this.searchService.search(term as string).pipe(
      catchError(() => of([]))
    ))
  );

  displayFn = (result: SearchResult) => result?.name ?? '';

  constructor(private searchService: SearchService) {}
}
```

---

### 14. How do you implement role-based access control (RBAC)?

**Answer:**

```typescript
// permission.guard.ts
export const permissionGuard = (requiredPermission: string) => {
  return () => {
    const auth = inject(AuthService);
    const router = inject(Router);

    if (auth.hasPermission(requiredPermission)) return true;
    return router.createUrlTree(['/forbidden']);
  };
};

// Route config
{
  path: 'admin',
  children: [
    { path: 'users', component: UserManagementComponent,
      canActivate: [permissionGuard('users:manage')] },
    { path: 'reports', component: ReportsComponent,
      canActivate: [permissionGuard('reports:view')] },
  ]
}

// Permission directive — hides elements without permission
@Directive({ standalone: true, selector: '[appHasPermission]' })
export class HasPermissionDirective implements OnInit {
  @Input('appHasPermission') permission = '';

  constructor(private auth: AuthService, private vcr: ViewContainerRef,
              private templateRef: TemplateRef<any>) {}

  ngOnInit() {
    if (this.auth.hasPermission(this.permission)) {
      this.vcr.createEmbeddedView(this.templateRef);
    }
  }
}

// Template usage
<button *appHasPermission="'users:delete'" (click)="deleteUser(user)">Delete</button>
```

---

### 15. How do you implement a multi-language (i18n) Angular app?

**Answer:**

**Angular built-in i18n:**
```html
<!-- Mark strings for translation -->
<h1 i18n="Site welcome|Header@@welcomeHeader">Welcome to our site!</h1>
<p i18n>This content will be translated.</p>
```
```bash
ng extract-i18n --output-path src/locale
# Generates messages.xlf — send to translators
ng build --localize  # builds one bundle per locale
```

**ngx-translate (runtime switching):**
```typescript
// app.module.ts
TranslateModule.forRoot({
  loader: { provide: TranslateLoader, useFactory: createTranslateLoader, deps: [HttpClient] }
})

// Switch language at runtime
this.translate.use('fr');

// Template
{{ 'WELCOME.TITLE' | translate }}
{{ 'GREETING' | translate:{ name: 'Alice' } }}

// Component
this.translate.get('WELCOME.TITLE').subscribe(text => this.title = text);
```

---

### 16. How do you handle file uploads in Angular?

**Answer:**

```typescript
@Component({
  template: `
    <input type="file" (change)="onFileSelected($event)" accept="image/*,application/pdf" />
    <div *ngIf="uploadProgress$ | async as progress">
      <mat-progress-bar [value]="progress"></mat-progress-bar>
      <p>{{ progress }}%</p>
    </div>
  `
})
export class FileUploadComponent {
  uploadProgress$ = new BehaviorSubject<number>(0);

  constructor(private http: HttpClient) {}

  onFileSelected(event: Event) {
    const file = (event.target as HTMLInputElement).files?.[0];
    if (!file) return;

    if (file.size > 10 * 1024 * 1024) {
      alert('File too large (max 10MB)');
      return;
    }

    const formData = new FormData();
    formData.append('file', file);

    this.http.post('/api/upload', formData, {
      reportProgress: true,
      observe: 'events',
    }).subscribe(event => {
      if (event.type === HttpEventType.UploadProgress) {
        const progress = Math.round(100 * (event.loaded / event.total!));
        this.uploadProgress$.next(progress);
      }
      if (event.type === HttpEventType.Response) {
        this.uploadProgress$.next(100);
        console.log('Upload complete:', event.body);
      }
    });
  }
}
```

---

### 17. How do you implement a stepper/wizard form?

**Answer:**

```typescript
@Component({
  template: `
    <mat-stepper [linear]="true" #stepper>
      <mat-step [stepControl]="accountForm" label="Account">
        <form [formGroup]="accountForm">
          <input formControlName="email" matInput placeholder="Email" />
          <input formControlName="password" matInput type="password" />
          <button mat-button matStepperNext [disabled]="accountForm.invalid">Next</button>
        </form>
      </mat-step>

      <mat-step [stepControl]="profileForm" label="Profile">
        <form [formGroup]="profileForm">
          <input formControlName="name" matInput placeholder="Full name" />
          <button mat-button matStepperPrevious>Back</button>
          <button mat-button matStepperNext [disabled]="profileForm.invalid">Next</button>
        </form>
      </mat-step>

      <mat-step label="Confirm">
        <p>Email: {{ accountForm.value.email }}</p>
        <p>Name: {{ profileForm.value.name }}</p>
        <button mat-button matStepperPrevious>Back</button>
        <button mat-raised-button color="primary" (click)="submit()">Register</button>
      </mat-step>
    </mat-stepper>
  `
})
export class RegisterWizardComponent {
  accountForm = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  profileForm = this.fb.group({
    name: ['', Validators.required],
  });

  constructor(private fb: FormBuilder, private userService: UserService) {}

  submit() {
    const data = { ...this.accountForm.value, ...this.profileForm.value };
    this.userService.register(data).subscribe();
  }
}
```

---

### 18. How do you implement state persistence (local storage sync)?

**Answer:**

```typescript
// storage.service.ts
@Injectable({ providedIn: 'root' })
export class StorageService {
  set<T>(key: string, value: T): void {
    localStorage.setItem(key, JSON.stringify(value));
  }

  get<T>(key: string): T | null {
    const item = localStorage.getItem(key);
    return item ? JSON.parse(item) : null;
  }

  remove(key: string): void {
    localStorage.removeItem(key);
  }
}

// NgRx meta-reducer for hydration
export function hydrationMetaReducer(reducer: ActionReducer<AppState>): ActionReducer<AppState> {
  return (state, action) => {
    if (action.type === INIT) {
      const stored = localStorage.getItem('appState');
      if (stored) {
        try { return JSON.parse(stored); } catch {}
      }
    }
    const nextState = reducer(state, action);
    localStorage.setItem('appState', JSON.stringify(nextState));
    return nextState;
  };
}

// Register in StoreModule
StoreModule.forRoot(reducers, { metaReducers: [hydrationMetaReducer] })
```

---

### 19. How do you implement a notification system in Angular?

**Answer:**

```typescript
export interface Notification {
  id: string;
  type: 'success' | 'error' | 'warning' | 'info';
  message: string;
  duration?: number;
}

@Injectable({ providedIn: 'root' })
export class NotificationService {
  private notifications$ = new BehaviorSubject<Notification[]>([]);
  toasts$ = this.notifications$.asObservable();

  show(type: Notification['type'], message: string, duration = 4000) {
    const id = crypto.randomUUID();
    const notification: Notification = { id, type, message, duration };

    this.notifications$.next([...this.notifications$.value, notification]);

    if (duration > 0) {
      timer(duration).subscribe(() => this.dismiss(id));
    }
  }

  dismiss(id: string) {
    this.notifications$.next(
      this.notifications$.value.filter(n => n.id !== id)
    );
  }

  success = (msg: string) => this.show('success', msg);
  error   = (msg: string) => this.show('error', msg, 0); // persist errors
  warn    = (msg: string) => this.show('warning', msg);
  info    = (msg: string) => this.show('info', msg);
}

// toast-container.component.html
<div class="toast-container">
  <div *ngFor="let toast of notifications$ | async; trackBy: trackById"
       class="toast toast-{{ toast.type }}"
       (click)="dismiss(toast.id)">
    {{ toast.message }}
  </div>
</div>
```

---

### 20. How do you profile and optimize an Angular application?

**Answer:**

**DevTools profiling:**
```bash
# Enable Angular DevTools in Chrome
# Profile tab → Record → Interact → Stop → Analyze
```

**Bundle analysis:**
```bash
ng build --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
# Look for: duplicate packages, large third-party libraries
```

**Common fixes:**

| Issue | Fix |
|-------|-----|
| Too many change detection cycles | Use `OnPush` + immutable data |
| Large bundle | Lazy load features, tree-shake, `@defer` |
| Slow list rendering | `trackBy`, virtual scrolling (CDK) |
| Unnecessary HTTP calls | HTTP caching interceptor, share operators |
| Memory leaks | `takeUntilDestroyed`, `async` pipe |
| Blocking main thread | Web Workers for CPU-intensive work |

```typescript
// Web Worker for heavy computation
const worker = new Worker(new URL('./heavy-computation.worker', import.meta.url));
worker.onmessage = ({ data }) => this.result = data;
worker.postMessage({ items: this.largeDataset });
```

---
