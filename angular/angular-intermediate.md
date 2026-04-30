# Angular Interview Questions — Intermediate

---

## RxJS & Reactivity

### 1. What is an Observable and how does it differ from a Promise?

**Answer:**

| | Observable | Promise |
|--|-----------|---------|
| Values | Multiple (stream) | Single |
| Lazy | Yes — runs only when subscribed | No — runs immediately |
| Cancellable | Yes — `unsubscribe()` | No |
| Operators | Powerful (map, filter, retry, ...) | Limited (then, catch) |
| Sync or Async | Either | Always async |

```typescript
// Observable — lazy, multiple values
const obs$ = new Observable<number>(subscriber => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.next(3);
  subscriber.complete();
});

obs$.subscribe(v => console.log(v)); // 1, 2, 3

// Promise — eager, one value
const p = new Promise<number>(resolve => resolve(42));
p.then(v => console.log(v)); // 42
```

---

### 2. What are the most important RxJS operators?

**Answer:**

**Transformation:**
```typescript
// map — transform each value
users$.pipe(map(users => users.filter(u => u.active)))

// switchMap — cancel previous inner observable (best for HTTP requests)
searchTerm$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(term => this.http.get(`/search?q=${term}`))
)

// mergeMap — run all inner observables concurrently
// concatMap — queue inner observables (preserve order)
// exhaustMap — ignore new values while current is active (form submit)
```

**Filtering:**
```typescript
filter(user => user.age >= 18)
distinctUntilChanged()           // emit only when value changes
debounceTime(300)                // wait 300ms after last emission
throttleTime(1000)               // emit at most once per 1000ms
take(5)                          // complete after 5 emissions
takeUntil(destroy$)              // complete when destroy$ emits
```

**Combination:**
```typescript
forkJoin([user$, orders$, reviews$])  // wait for all to complete
combineLatest([a$, b$])               // emit when any source emits
merge(stream1$, stream2$)             // emit from any source
zip(a$, b$)                           // pair emissions by index
```

---

### 3. What is the difference between `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`?

**Answer:**

| Operator | Behavior | Use case |
|----------|----------|----------|
| `switchMap` | Cancels previous inner observable | Live search, autocomplete |
| `mergeMap` | Runs all inner observables concurrently | Parallel HTTP calls |
| `concatMap` | Queues — waits for each to complete | Sequential operations |
| `exhaustMap` | Ignores new emissions while current is active | Login button, form submit |

```typescript
// switchMap — typing fast cancels older requests
this.searchInput.valueChanges.pipe(
  debounceTime(300),
  switchMap(term => this.api.search(term)) // cancels if user keeps typing
);

// exhaustMap — prevents double-submit
this.submitClick$.pipe(
  exhaustMap(() => this.api.createOrder(orderData)) // ignores clicks while posting
);
```

---

### 4. How do you prevent memory leaks from Observables?

**Answer:**
Always unsubscribe from long-lived Observables when a component is destroyed.

**Method 1 — `takeUntilDestroyed` (Angular 16+, recommended):**
```typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class UserComponent {
  constructor(private userService: UserService) {
    this.userService.users$.pipe(
      takeUntilDestroyed() // automatically completes on destroy
    ).subscribe(users => this.users = users);
  }
}
```

**Method 2 — `Subject` destroy pattern:**
```typescript
private destroy$ = new Subject<void>();

ngOnInit() {
  this.dataService.data$.pipe(
    takeUntil(this.destroy$)
  ).subscribe(data => this.data = data);
}

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}
```

**Method 3 — `async` pipe (automatic unsubscribe):**
```html
<div *ngFor="let user of users$ | async">{{ user.name }}</div>
```

---

### 5. What is a `Subject`, `BehaviorSubject`, and `ReplaySubject`?

**Answer:**

| | `Subject` | `BehaviorSubject` | `ReplaySubject` |
|--|-----------|------------------|----------------|
| Initial value | None | Required | None |
| Late subscriber gets | Nothing (misses past) | Current value | N buffered values |
| Use case | Events, notifications | Shared state | Audit log, caching |

```typescript
// BehaviorSubject — perfect for shared state
const user$ = new BehaviorSubject<User | null>(null);

user$.next({ name: 'Alice' });       // emit new value
user$.getValue();                    // read current without subscribing
user$.subscribe(u => console.log(u)); // immediate: { name: 'Alice' }

// ReplaySubject — buffer last N values
const log$ = new ReplaySubject<string>(5); // buffer 5
log$.next('Event 1');
log$.next('Event 2');
log$.subscribe(v => console.log(v)); // gets 'Event 1', 'Event 2'
```

---

## Dependency Injection Advanced

### 6. What is the Angular DI hierarchy?

**Answer:**
Angular has a hierarchical injector tree that mirrors the component tree:

```
Root Injector (providedIn: 'root')
  └── Module Injector (providers in NgModule)
        └── Component Injector (providers in @Component)
              └── Child Component Injector
```

```typescript
// Singleton — one instance for the whole app
@Injectable({ providedIn: 'root' })
class AppService {}

// Module-scoped — new instance per module load
@Injectable({ providedIn: SomeModule })
class ModuleService {}

// Component-scoped — new instance per component (including its children)
@Component({
  providers: [LocalService], // fresh instance per component instance
})
class MyComponent {}
```

Child injectors shadow parent providers — a child can override a service for its subtree.

---

### 7. What are `InjectionToken` and `useValue` / `useFactory` / `useClass`?

**Answer:**

```typescript
// InjectionToken — for non-class values
export const API_URL = new InjectionToken<string>('API_URL');
export const MAX_RETRIES = new InjectionToken<number>('MAX_RETRIES');

// In module / component providers
providers: [
  { provide: API_URL, useValue: 'https://api.example.com' },
  { provide: MAX_RETRIES, useValue: 3 },

  // useClass — swap implementation
  { provide: LogService, useClass: environment.production ? ProdLogService : DevLogService },

  // useFactory — dynamic creation
  {
    provide: HttpClient,
    useFactory: (handler: HttpHandler) => new HttpClient(handler),
    deps: [HttpHandler],
  },

  // useExisting — alias one token to another
  { provide: NewService, useExisting: LegacyService },
]

// Inject in component/service
constructor(@Inject(API_URL) private apiUrl: string) {}
```

---

### 8. What is `@Optional`, `@Self`, `@SkipSelf`, and `@Host`?

**Answer:**

```typescript
// @Optional — don't throw if not provided
constructor(@Optional() private logger?: LogService) {}

// @Self — only look in current component's injector
constructor(@Self() private service: MyService) {}

// @SkipSelf — skip current injector, look in parent
constructor(@SkipSelf() private parentService: ParentService) {}

// @Host — stop at the host element injector (for directives)
constructor(@Host() private form: NgForm) {}
```

---

## Change Detection Deep Dive

### 9. How does `ChangeDetectionStrategy.OnPush` work?

**Answer:**
With `OnPush`, a component is only checked when:
1. An `@Input` reference changes (not mutated — new object/array reference)
2. An event from the component or its children fires
3. An Observable via `async` pipe emits a new value
4. `ChangeDetectorRef.markForCheck()` is called manually

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<li *ngFor="let item of items">{{ item.name }}</li>`
})
export class ItemListComponent {
  @Input() items: Item[] = [];
}

// ❌ Mutation — does NOT trigger re-render with OnPush
this.items.push(newItem); // same array reference

// ✅ New reference — triggers re-render
this.items = [...this.items, newItem];
```

---

### 10. How do you manually trigger change detection?

**Answer:**

```typescript
import { ChangeDetectorRef } from '@angular/core';

@Component({ changeDetection: ChangeDetectionStrategy.OnPush })
export class MyComponent {
  data: any;

  constructor(private cdr: ChangeDetectorRef) {}

  // Mark component and ancestors dirty — schedule check on next cycle
  updateFromExternalSource(data: any) {
    this.data = data;
    this.cdr.markForCheck();
  }

  // Run change detection immediately for this component and its children
  forceUpdate() {
    this.cdr.detectChanges();
  }

  // Detach from change detection entirely (manual control)
  optimize() {
    this.cdr.detach();
    setInterval(() => {
      this.cdr.detectChanges(); // manually check every 5s
    }, 5000);
  }
}
```

---

## Routing Advanced

### 11. What are Route Guards?

**Answer:**
Route Guards control navigation — allowing or blocking access to routes.

```typescript
// CanActivate — prevent access to a route
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private auth: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    if (this.auth.isLoggedIn()) return true;
    this.router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
    return false;
  }
}

// Functional guard (Angular 15+ — preferred)
export const authGuard = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() || router.createUrlTree(['/login']);
};

// Usage
{ path: 'admin', component: AdminComponent, canActivate: [authGuard] }
```

| Guard | Purpose |
|-------|---------|
| `canActivate` | Prevent route activation |
| `canActivateChild` | Prevent child route activation |
| `canDeactivate` | Prevent leaving a route (unsaved form) |
| `canLoad` | Prevent lazy module from loading |
| `resolve` | Pre-fetch data before route activates |

---

### 12. What is a Resolve Guard?

**Answer:**
A Resolve guard pre-fetches data before the route is activated — the component receives the data already loaded.

```typescript
@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private userService: UserService) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    return this.userService.getById(Number(route.paramMap.get('id')));
  }
}

// Route config
{ path: 'users/:id', component: UserDetailComponent, resolve: { user: UserResolver } }

// Component
ngOnInit() {
  this.user = this.route.snapshot.data['user'];
}
```

---

### 13. How do you pass data between routes?

**Answer:**

```typescript
// 1. Route params — for required data (/users/42)
this.router.navigate(['/users', userId]);
this.route.snapshot.paramMap.get('id');

// 2. Query params — for optional data (/users?page=2&sort=name)
this.router.navigate(['/users'], { queryParams: { page: 2, sort: 'name' } });
this.route.snapshot.queryParamMap.get('page');

// 3. Route state — transient data (not in URL)
this.router.navigate(['/order-success'], { state: { orderId: 123 } });
const state = this.router.getCurrentNavigation()?.extras.state;

// 4. Static route data
{ path: 'admin', component: AdminComponent, data: { title: 'Admin Panel', roles: ['admin'] } }
this.route.snapshot.data['title'];
```

---

## HTTP & Interceptors

### 14. How do you implement an HTTP Interceptor?

**Answer:**

```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.auth.getToken();

    if (token) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }

    return next.handle(req).pipe(
      catchError(error => {
        if (error.status === 401) {
          this.auth.logout();
        }
        return throwError(() => error);
      })
    );
  }
}

// Register in AppModule
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: LoadingInterceptor, multi: true },
]
```

---

### 15. How do you implement HTTP retry logic?

**Answer:**

```typescript
getDataWithRetry(): Observable<Data[]> {
  return this.http.get<Data[]>('/api/data').pipe(
    retry({
      count: 3,
      delay: (error, retryCount) => {
        // Only retry on 5xx errors
        if (error.status >= 500) {
          return timer(retryCount * 1000); // 1s, 2s, 3s backoff
        }
        return throwError(() => error); // don't retry 4xx
      }
    }),
    catchError(error => {
      this.logger.error('Request failed after retries', error);
      return of([]); // fallback to empty array
    })
  );
}
```

---

## State Management

### 16. How do you manage state with a Service + BehaviorSubject pattern?

**Answer:**

```typescript
@Injectable({ providedIn: 'root' })
export class CartStore {
  private state = new BehaviorSubject<CartState>({ items: [], loading: false });

  // Public read-only streams
  items$ = this.state.asObservable().pipe(map(s => s.items));
  total$ = this.items$.pipe(map(items => items.reduce((sum, i) => sum + i.price, 0)));
  count$ = this.items$.pipe(map(items => items.length));

  private get snapshot(): CartState {
    return this.state.getValue();
  }

  addItem(item: CartItem): void {
    this.state.next({
      ...this.snapshot,
      items: [...this.snapshot.items, item],
    });
  }

  removeItem(id: string): void {
    this.state.next({
      ...this.snapshot,
      items: this.snapshot.items.filter(i => i.id !== id),
    });
  }
}
```

---

### 17. What is NgRx and when should you use it?

**Answer:**
NgRx is Angular's Redux implementation — a store, actions, reducers, effects, and selectors.

```typescript
// Action
export const loadUsers = createAction('[Users] Load Users');
export const loadUsersSuccess = createAction('[Users] Load Success', props<{ users: User[] }>());

// Reducer
const usersReducer = createReducer(
  { users: [], loading: false },
  on(loadUsers, state => ({ ...state, loading: true })),
  on(loadUsersSuccess, (state, { users }) => ({ ...state, users, loading: false }))
);

// Effect
loadUsers$ = createEffect(() =>
  this.actions$.pipe(
    ofType(loadUsers),
    switchMap(() => this.userService.getAll().pipe(
      map(users => loadUsersSuccess({ users })),
      catchError(err => of(loadUsersFailure({ error: err.message })))
    ))
  )
);

// Selector
const selectUsers = createSelector(selectUsersState, s => s.users);

// Component
this.users$ = this.store.select(selectUsers);
this.store.dispatch(loadUsers());
```

Use NgRx when: multiple components share complex state, you need time-travel debugging, or the team is large and consistency matters. Prefer a simple Service + BehaviorSubject for smaller apps.

---

## Testing

### 18. How do you unit test an Angular component?

**Answer:**

```typescript
describe('UserCardComponent', () => {
  let fixture: ComponentFixture<UserCardComponent>;
  let component: UserCardComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [UserCardComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(UserCardComponent);
    component = fixture.componentInstance;
  });

  it('should display the user name', () => {
    component.name = 'Alice';
    fixture.detectChanges(); // trigger change detection

    const el = fixture.nativeElement.querySelector('h3');
    expect(el.textContent).toContain('Alice');
  });
});
```

---

### 19. How do you test a service that uses `HttpClient`?

**Answer:**

```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService],
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify()); // ensure no unexpected requests

  it('should fetch users', () => {
    const mockUsers = [{ id: 1, name: 'Alice' }];

    service.getAll().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers); // respond with mock data
  });
});
```

---

### 20. How do you test a component with a service dependency?

**Answer:**

```typescript
describe('UserListComponent', () => {
  let fixture: ComponentFixture<UserListComponent>;
  let mockUserService: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    mockUserService = jasmine.createSpyObj('UserService', ['getAll']);
    mockUserService.getAll.and.returnValue(of([{ id: 1, name: 'Alice' }]));

    await TestBed.configureTestingModule({
      declarations: [UserListComponent],
      providers: [{ provide: UserService, useValue: mockUserService }],
    }).compileComponents();

    fixture = TestBed.createComponent(UserListComponent);
    fixture.detectChanges();
  });

  it('should render users', () => {
    const items = fixture.nativeElement.querySelectorAll('li');
    expect(items.length).toBe(1);
    expect(items[0].textContent).toContain('Alice');
  });
});
```

---

## Standalone & Modern Angular

### 21. What are Standalone Components?

**Answer:**
Standalone Components (Angular 14+) don't need an NgModule — they declare their own imports directly.

```typescript
@Component({
  standalone: true,
  selector: 'app-user-card',
  imports: [CommonModule, RouterModule, DatePipe],
  template: `
    <div class="card">
      <h3>{{ user.name }}</h3>
      <p>{{ user.createdAt | date:'medium' }}</p>
      <a [routerLink]="['/users', user.id]">View Profile</a>
    </div>
  `
})
export class UserCardComponent {
  @Input() user!: User;
}

// Bootstrap without NgModule
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
  ]
});
```

Standalone Components are the **recommended approach** in Angular 17+.

---

### 22. What are Angular's `input()` and `output()` signals (Angular 17+)?

**Answer:**
Signal-based `input()` and `output()` replace `@Input` and `@Output` decorators with reactive primitives.

```typescript
import { input, output, computed } from '@angular/core';

@Component({ standalone: true, template: `<p>{{ fullName() }}</p>` })
export class UserComponent {
  // Signal input — reactive, computed depends on it
  firstName = input.required<string>();
  lastName = input('');                  // optional with default

  fullName = computed(() => `${this.firstName()} ${this.lastName()}`);

  // Signal output — replaces EventEmitter
  selected = output<User>();

  select(user: User) {
    this.selected.emit(user);
  }
}
```

Benefits: participates in the signal reactivity graph, no Zone.js needed, fine-grained updates.

---

### 23. What is the Angular `effect()` function?

**Answer:**
`effect()` runs a side effect whenever any signal it reads changes — similar to `useEffect` in React.

```typescript
@Component({ standalone: true, template: `...` })
export class ThemeComponent {
  theme = signal<'light' | 'dark'>('dark');
  fontSize = signal(16);

  constructor() {
    effect(() => {
      // Automatically re-runs when `theme` or `fontSize` changes
      document.documentElement.setAttribute('data-theme', this.theme());
      document.documentElement.style.fontSize = `${this.fontSize()}px`;
    });
  }
}
```

Effects run after change detection. Avoid setting signals inside effects — it can cause infinite loops. Use `computed()` instead for derived values.

---
