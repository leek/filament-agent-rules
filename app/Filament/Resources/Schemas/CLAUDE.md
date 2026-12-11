---
description: Reusable Form and Infolist schema classes (declarative component trees, state callbacks)
paths:
  - app/Filament/**/Schemas/**/*.php
---

# Schemas (Forms + Infolists)

**Purpose:** declarative component trees for editing (Form) and viewing (Infolist) records. Both share the same `Schema` base class.

## Checklist

The rules most tasks here need, each with the section that explains it. Read this list first; read a section in full only when your task touches it.

- **MUST** give the top-level schema `->components([...])` and layout children `->schema([...])`, and pick each component's namespace by category (hub → "How schemas work — the component tree").
- **MUST** extract `{Model}Form` / `{Model}Infolist` with a static `configure()` ("Shape").
- **MUST** mark required columns `->required()`, fit `->maxLength()` to the column, and pick the component for the data: a select for finite sets, pickers for dates, a textarea for prose ("Rules", "Field affordances").
- **MUST** handle the unique-constraint violation at write time as well as declaring `->unique()` ("Rules").
- **MUST** gate `->dehydrated(fn ...)` on a hidden field that must not persist ("Conditional visibility").
- **MUST** build a Select's options and its accepted values from one eligibility query (tenant, view access, business rule), and keep an edit's stored value valid ("Select and CheckboxList gotchas").
- **MUST** constrain every `FileUpload` (types, size, disk, visibility) ("FileUpload — always constrain").
- **MUST** size fields to their content and group related fields on one row ("Layout").
- **MUST** use `->live(onBlur: true)` on text triggers and narrow what re-renders ("State callbacks", "Reactivity & rendering").

## Where they live

Per-resource, under `app/Filament/Resources/{Models}/Schemas/`:

```
app/Filament/Resources/Orders/
├── OrderResource.php
└── Schemas/
    ├── OrderForm.php
    └── OrderInfolist.php
```

## Naming

- **Form** — `{Model}Form` (singular): `OrderForm`, `UserForm`
- **Infolist** — `{Model}Infolist`: `OrderInfolist`

## Shape

```php
final class OrderForm
{
    public static function configure(Schema $schema): Schema
    {
        return $schema->components([
            Section::make('Customer')
                ->schema([
                    Select::make('customer_id')
                        ->relationship('customer', 'name')
                        ->searchable()
                        ->preload()
                        ->required(),
                ])
                ->columns(2),

            Section::make('Items')
                ->schema([
                    Repeater::make('items')
                        ->relationship()
                        ->orderColumn('sort')
                        ->schema([
                            TextInput::make('name')->required(),
                            TextInput::make('quantity')->numeric()->required(),
                        ])
                        ->reorderable(),
                ]),
        ]);
    }
}
```

Resource wires it:

```php
public static function form(Schema $schema): Schema
{
    return OrderForm::configure($schema);
}
```

- **MUST** make `configure()` `static` and return the `$schema`.
- **MUST NOT** extend a parent class or interface on `*Form` / `*Infolist` classes — Filament deliberately leaves them open so `configure()` can accept extra context args (`configure(Schema $schema, ?Customer $forCustomer = null)`) for reuse across panels / pages. Compose, don't inherit.

## Rules

- **MUST** provide the related model's integer `sort` column before using the relationship repeater example's `->orderColumn('sort')`. UI reordering alone does not persist relationship order.
- **MUST** extract resource form and infolist definitions from day one, following `app/Filament/Resources/CLAUDE.md` → "Code Quality — extract everything". Page/action schemas may remain inline when they are small and used once.
- **MUST** mark every required column from the model as `->required()` on the form — Filament does not infer this from the migration.
- **MUST** handle the database's unique violation as well as declaring `->unique()`. The rule only checks before the write, so a double submit or a concurrent save passes validation twice and the second write throws `Illuminate\Database\UniqueConstraintViolationException`: a 500. Catch it where the record is written, send a `->persistent()` danger notification that names the conflict, and throw `Filament\Support\Exceptions\Halt` so the form stays open.
- **MUST** mirror `$casts` in form/infolist component choice: enum cast → `Select::make(...)->options(Status::class)`, datetime cast → `DateTimePicker::make(...)`, JSON cast → `KeyValue::make(...)` or `Repeater::make(...)`.
- **MUST** use `->dehydrated(false)` on display-only fields that must NOT be saved.
- **SHOULD** group related fields into `Section::make('...')` blocks and lay them out on a grid — see "Layout" below.

## Layout — size to content, group into rows

Filament stacks components vertically by default, one full-width field per row, which is almost never the best layout. Size each field to its content and group related fields onto shared rows.

### The 12-column grid

Give a `Section` (or `Grid`) `->columns(12)` and size each child with `->columnSpan(n)`. Twelve divides into halves (6), thirds (4), quarters (3), sixths (2).

```php
Section::make('Patient')
    ->columns(12)
    ->schema([
        TextInput::make('given_name')->columnSpan(6),
        TextInput::make('family_name')->columnSpan(6),

        // A 5-char field has no business being full width.
        TextInput::make('postal_code')->label('ZIP')->columnSpan(2),
        TextInput::make('city')->columnSpan(6),
        Select::make('state')->columnSpan(4),

        // Three name parts share one row.
        TextInput::make('first_name')->columnSpan(4),
        TextInput::make('middle_name')->columnSpan(4),
        TextInput::make('last_name')->columnSpan(4),
    ]),
```

- **MUST** size every field to its content, not to the full row. A ZIP (5 chars), quantity, state, or unit selector belongs in a narrow span (2–4); a free-text name or email in ~6; only long values (descriptions, URLs) go full width.
- **MUST** group fields read or entered together onto one row — first/middle/last name, city/state/ZIP, value/unit pairs. Stacking them wastes vertical space and breaks the visual relationship.
- **PREFER** a 12-column grid (`->columns(12)`) with explicit `->columnSpan(n)` over smaller column counts — consistent math, resizes without re-thinking.
- **MUST** use `->columnSpanFull()` for a full-width field, **not** `->columnSpan(12)` or `->columnSpan('full')`. `columnSpanFull()` is full width on *every* breakpoint; `columnSpan(12)`/`('full')` only fill the row at `lg`+ and behave differently below it.

A pair that lives *outside* a 12-column section can carry its own `Grid::make(2)` — the relationship reads at a glance and the two validate together:

```php
Grid::make(2)->schema([
    DateTimePicker::make('starts_at')->seconds(false)->required(),
    DateTimePicker::make('ends_at')->seconds(false)->required()->after('starts_at'),
]);
```

### Responsiveness is automatic at `lg` — but only there

Integer `->columns(n)` and `->columnSpan(n)` apply at the `lg` breakpoint and up; **below `lg` everything collapses to a single column**, so a plain `->columns(12)` form already stacks on phones.

For control between mobile and desktop, pass a responsive array:

```php
Grid::make(['default' => 1, 'md' => 2, 'xl' => 12])
    ->schema([
        TextInput::make('email')->columnSpan(['xl' => 6]),
        TextInput::make('phone')->columnSpan(['xl' => 3]),
        TextInput::make('ext')->label('Ext.')->columnSpan(['xl' => 3]),
    ]);
```

### Modals & slide-overs — choose viewport or container breakpoints

A numeric `Grid::make(2)` activates two columns at the `lg` **viewport** breakpoint. A narrow modal on a wide browser can therefore have two columns. Changing `lg` to `sm` still measures the viewport.

- **MUST** use `->gridContainer()` and container breakpoint keys when columns should depend on the component's available width. Ordinary `sm` / `md` / `lg` keys remain appropriate for viewport-dependent layouts.

```php
Grid::make(['default' => 1, '@xl' => 2])
    ->gridContainer()
    ->schema([
        TextInput::make('email'),
        TextInput::make('phone'),
    ]);
```

- **SHOULD** check modal layouts in both a narrow container on desktop and a narrow mobile viewport. `@xl` responds to a container width of 576px.

### Sections, and side-by-side sections

A form should read as a few labeled groups, not one long list. Put fields directly in a `Section` with its own `->columns(12)`; reach for an outer `Grid::make(12)` only when you want **sections side by side**:

```php
$schema->components([
    Grid::make(12)->schema([
        Section::make('Account')->columnSpan(8)->columns(12)->schema([...]),
        Section::make('Meta')->columnSpan(4)->schema([...]),   // narrow sidebar
    ]),
]);
```

- **MUST** group by **domain meaning, not data type or creation order** — each `Section` is one concept the admin reasons about as a unit ("Identity", "Specifications", "Billing"), not a bucket of same-typed inputs. `name` next to `engine_hp` next to `color` forces a context-switch on every field.
- **SHOULD** give a form labeled `Section`s per logical group, fields sized to content, related fields paired on rows. A wall of stacked full-width inputs is a failed layout even if every field works.
- **PREFER** (house polish) `->compact()` sections with an `->icon(...)->iconColor('primary')` header — tighter and more scannable than the default. Match whatever the project's existing sections do.
- **SHOULD** keep a `Section`'s own `->columns()` at 12 to match the page grid, so a `columnSpan(6)` means the same thing everywhere.

- **SHOULD** balance adjacent section heights — stack short sidebar sections opposite tall sections (`RichEditor`, large repeaters) so side-by-side layouts do not leave a lopsided gap.

## Field affordances — make every field self-explanatory

Communicate the expected format, units, constraints, and meaning so admins don't guess — every guess is an inconsistent row or a support ticket.

### Right component for the data

Beyond mirroring `$casts` (see Rules), pick the component that makes invalid input *impossible*, not just one that stores the value:

- **MUST NOT** use a `TextInput` for a value from a finite set — a year, country, currency, status, or any enum. A free-text "year" accepts `20025`; a `Select` can't.
  ```php
  Select::make('year')
      ->options(array_combine(range(now()->year + 1, 1990), range(now()->year + 1, 1990)))
      ->searchable();
  Select::make('country_id')->relationship('country', 'name')->searchable();
  ```
- **MUST** use `DatePicker` / `DateTimePicker` (not `TextInput`) for temporal values, and `Toggle` / `Checkbox` for booleans.
- **MUST** use `Textarea` (not `TextInput`) for multi-line content — descriptions, bios, notes, reasons, excerpts. A single-line input for a paragraph hides what the admin typed.
- **MUST** add `->columnSpanFull()` to every `Textarea` and `RichEditor` — squeezed into a half-width grid column they're unusable (see "Layout").
- **MUST** give a `ToggleButtons` field `->required()` when its column is `NOT NULL`, or make the column nullable. Clicking the selected option a second time deselects it and sets the state to `null`, so an optional field over a `NOT NULL` column saves as a database error, not a validation message. A default value does not prevent this.
- **MUST** validate decimal places on a numeric field whose column has a fixed scale: `->rule('decimal:0,2')` for a `decimal(12, 2)` column. `->numeric()` accepts `22.125`, and the database rounds it to `22.13` without an error.

### Guidance text — only where it earns its place

- **SHOULD** add `->helperText('e.g. ACCA, ACA, CIMA')` to fields whose label doesn't pin down the expected values (`qualifications`, `specialties`, vague `type`/`code` fields).
- **MUST** add `->helperText(...)` to a `->nullable()` field whose empty state carries meaning — "Leave empty if no deposit required" vs an admin who simply forgot. Null and zero are not the same; say which you mean.
- **PREFER** `->placeholder('+1 555 123 4567')` only when a concrete example removes format ambiguity. A placeholder *supports* a label; it never replaces the label or helper text.

### Units and length

- **MUST** mark numeric units with `->prefix('$')` / `->suffix('/hr')` / `->suffix('kg')` — `Rate: 50` is ambiguous; `$50 /hr` isn't. Use both prefix and suffix for a rate.
- **SHOULD** set `->maxLength(n)` on short-string fields (postcode, code, plate, PIN) — it caps input, surfaces a live character counter, and prevents silent DB truncation. Pair with a `->placeholder` showing the format.
- **MUST** make every free-text field fit the column it is saved to: `->maxLength(255)` for a `string` column, or a `text` column for a note, reason or comment. This includes an action modal's `Textarea` whose value an Action writes to another model. PostgreSQL rejects an over-long value (SQLSTATE 22001) and the whole save rolls back; MySQL outside strict mode truncates it silently. When several entry points write the same column, share one length constant between them.

### Field-level validation — stop bad data at entry

Validation *rules* (not just messages — see "Custom validation messages") prevent invalid input before submit:

- **MUST** constrain dates that have a valid direction: `->minDate(now())` for expiries/bookings, `->maxDate(now())` for birth dates / historical records. Add `->seconds(false)` on `DateTimePicker` unless seconds matter.
- **MUST** validate cross-field ranges on paired fields — `->after('starts_at')` on an end date, min/max relationships. A start and end that are each individually valid can still form a backwards range.
  ```php
  DateTimePicker::make('ends_at')->after('starts_at')->seconds(false);
  ```
- **SHOULD** add `->url()` to `*_url` / `website` / `link` fields (plus `->suffixIcon(Heroicon::OutlinedLink)` or `->prefix('https://')`) — otherwise "not a url" sails through and breaks the frontend.

### FileUpload — always constrain

- **MUST** set `->acceptedFileTypes([...])` and `->maxSize(kb)` on every `FileUpload` — unconstrained uploads are a performance and security hole.
- **MUST** treat disk visibility explicitly: Filament uploads are **private** by default. Use `->visibility('public')` only when the file is public, and scope the disk (`->disk('s3')`).
- **SHOULD** queue expensive image processing / conversions rather than doing them in the request path.
  ```php
  FileUpload::make('attachment')
      ->acceptedFileTypes(['application/pdf', 'image/jpeg', 'image/png'])
      ->maxSize(5120)
      ->disk('s3');
  ```

### Custom upload fields — honour the form contract

**PREFER** the stock `FileUpload`. A hand-built field that calls `$wire.upload()` inherits none of its behaviour: the form can be submitted while the file is still in flight, and the record saves without its attachment. Filament's submit buttons (`<x-filament::button type="submit" form="...">`, and any action configured with `->submit(...)`) disable themselves between two DOM events on their closest `<form>` and keep a counter, so the events must balance. A hand-rolled Save button that is not one of these listens to nothing: make it one.

- **MUST** dispatch `form-processing-started` on `$el.closest('form')` when the first upload starts, with `detail: { message }` (the button reads `event.detail.message`, so a missing `detail` throws), and `form-processing-finished` when the last one ends.
- **MUST** dispatch the finish on **every** exit: success, error, cancel, and the component's `destroy()`. A missed finish leaves Save disabled until reload; a missed start lets the form save early.
- **MUST** pass the error and cancel callbacks, `$wire.upload(name, file, finish, error, progress, cancel)`, and show the failure to the user. Livewire reports a failed upload only through that callback and a validation error keyed by `name`.

  ```js
  const form = this.$el.closest('form')
  const done = () => form?.dispatchEvent(new CustomEvent('form-processing-finished'))

  form?.dispatchEvent(new CustomEvent('form-processing-started', { detail: { message: 'Uploading…' } }))
  this.$wire.upload(path, file, done, () => { done(); this.error = 'Upload failed.' }, () => {}, done)
  ```

- **MUST** dispatch `upload:errored` to the component itself before refusing a file in an overridden `_startUpload()` (`$this->dispatch('upload:errored', name: $name)->self()`). Livewire's upload queue releases an entry only on `upload:finished` or `upload:errored`, so a refused file otherwise blocks every later upload to that property until reload.
- **MUST** still validate a required attachment on the server. The submit guard is browser-side only.
- The host component also needs `RestrictsFileUploadsToSchemaComponents`; see `app/Filament/CLAUDE.md` → "Custom FileUpload & custom queries".

### Consistency for codes and toggles

- **SHOULD** enforce casing on codes that are uppercase by convention (VIN, currency code, plate): `->dehydrateStateUsing(fn ($s) => strtoupper($s))` for storage, plus `->extraInputAttributes(['style' => 'text-transform:uppercase'])` for live feedback.
- **PREFER** explicit `->onColor('success')` / `->offColor('danger')` on a `Toggle` **only** in toggle-dense forms where state must be scanned fast — semantic colors on every lone boolean overstate the meaning.
- **PREFER** `->autofocus()` on the first field of high-frequency *create* flows only; skip it in modals, on mobile, and on edit forms, where it yanks the viewport.

## Relationship-aware components

- **`Select::make('user_id')->relationship('user', 'name')`** — auto-loads options from related model, persists FK.
- **`Select::make(...)->createOptionForm([...])`** — quick-create related record from inside the select.
- **`Repeater::make('items')->relationship()`** — HasMany editor; saves on parent save.
- **`CheckboxList::make('tags')->relationship('tags', 'name')`** — BelongsToMany pivot.

**MUST** pass the search column to `->searchable()` when the displayed column differs from the search target:

```php
Select::make('customer_id')
    ->relationship('customer', 'name')
    ->searchable(['name', 'email']);
```

**MUST** call `->preload()` only on small relations (<200 rows). For larger sets, leave the async search behavior.

**MUST** raise `->optionsLimit(n)` to cover the whole list when every option has to be reachable without typing. A non-native Select renders at most 50 options (the default limit), and a searchable relationship Select also limits the preloaded query and each search to 50. Option 51 onward is silently missing: reachable only by search on a searchable Select, and not at all otherwise.

**MUST**, before narrowing any Select or CheckboxList option query, read "Select and CheckboxList gotchas" at the end of this file: the option query is also the validation, so it has to keep the record's stored value and match what the save path accepts.

## Per-component extraction — `Schemas/Components/`

For a single heavily-configured field, extract into its own class with a static `make()` returning one component. Lives under `Schemas/Components/` per resource.

```php
// app/Filament/Resources/Customers/Schemas/Components/CustomerNameInput.php
final class CustomerNameInput
{
    public static function make(): TextInput
    {
        return TextInput::make('name')
            ->label('Full name')
            ->required()
            ->maxLength(255)
            ->rules(['regex:/^[\pL\s\-\.]+$/u'])
            ->validationMessages(['regex' => 'Letters, spaces, hyphens, and periods only.']);
    }
}

// app/Filament/Resources/Customers/Schemas/Components/CustomerCountrySelect.php
final class CustomerCountrySelect
{
    public static function make(): Select
    {
        return Select::make('country_id')
            ->relationship('country', 'name')
            ->searchable(['name', 'iso_code'])
            ->preload()
            ->required();
    }
}
```

Used in the form:

```php
$schema->components([
    CustomerNameInput::make(),
    CustomerCountrySelect::make(),
]);
```

- **MUST** return one component from `make()` (`TextInput`, `Select`, etc.). For a cluster of fields, use the fragment pattern below.
- **MUST NOT** extend `TextInput` / `Select` / etc. Wrap, don't subclass — Filament component classes use static factories.
- **PREFER** a dedicated component class (one that returns a configured Filament component) over a generic `Support/` or `Helpers/` class for building UI — keep Filament construction in Filament-shaped classes, where the next reader expects it. This is Filament's own documented "component classes" pattern.
- **SHOULD** extract when a field has >5 chained modifiers, custom rules, conditional visibility, or appears in ≥2 schemas.
- **PREFER** parameterising over duplicating: `CustomerNameInput::make(label: 'Billing contact')` for one-off labels.

### Component vs fragment — pick by return type, named by method

| Pattern              | Method → returns        | Use when                                                  |
| -------------------- | ----------------------- | --------------------------------------------------------- |
| Component (`Components/`) | `make(): TextInput`/`Select`/… — one component | single field, heavy config, reused or scannability win |
| Fragment (below)     | `get(): array` — cluster of components | logical cluster (contact info, address, audit metadata) |

**MUST** name by return type: `make()` returns **one** Filament component (mirrors Filament's own `Component::make()`); `get()` returns an **array** of components. Never use `make()` for an array — `ContactFields::make()` reads like it returns one component but spreads a cluster.

## Reusable schema fragments

Share field clusters across multiple resources without inheritance — return an array from a static `get()` and spread it:

```php
final class ContactFields
{
    public static function get(): array
    {
        return [
            TextInput::make('email')->email()->required(),
            TextInput::make('phone')->tel(),
            TextInput::make('website')->url()->prefix('https://'),
        ];
    }
}

// Resource:
$schema->components([
    Section::make('Contact')->schema([...ContactFields::get()]),
]);
```

- **MUST** name the array-returning method `get()`, not `make()` (see "Component vs fragment — pick by return type, named by method").
- **MUST** keep fragments stateless — no `$this`, no constructor args that vary by record. If the fragment needs record context, accept it as a parameter (`get(?Model $record = null)`).
- **PREFER** this over a base class that defines `getSharedFields()` — composition reads better than inheritance for schemas.

## Dynamic schemas from config

For repeated config-driven groups (locales, currencies, channels, feature variants), **PREFER** building the component list from config with `collect(...)->map(...)->all()` instead of copy-pasting one field group per option. Keep the config structure typed and stable, and keep the generated field names predictable.

```php
Tabs::make('Translations')
    ->tabs(
        collect(config('locales.supported'))
            ->map(fn (array $locale, string $code): Tabs\Tab => Tabs\Tab::make($locale['name'])
                ->schema([
                    TextInput::make("title.{$code}")
                        ->required($code === config('locales.default'))
                        ->live(onBlur: true),
                    TextInput::make("slug.{$code}")
                        ->required($code === config('locales.default')),
                ]))
            ->all(),
    );
```

## State callbacks

**MUST** import schema state utilities from their current namespace:

```php
use Filament\Schemas\Components\Utilities\{Get, Set};
```

These utilities apply to form fields and other schema components. A cleared
field can supply null state even when required validation will reject it later;
**MUST** allow null in callbacks that run while users edit the field.

| Callback                   | Runs when                                                      |
| -------------------------- | -------------------------------------------------------------- |
| `->afterStateHydrated(fn)` | After form is filled from the model (Edit page)                |
| `->afterStateUpdated(fn)`  | After the field's state changes (requires `->live()`)          |
| `->formatStateUsing(fn)`   | Before display — transform DB value into form value            |
| `->dehydrateStateUsing(fn)`| Before save — transform form value into DB value               |
| `->dehydrated(false)`      | Skip persistence entirely (display-only fields)                |

Slug-from-title pattern:

```php
TextInput::make('title')
    ->required()
    ->live(onBlur: true)
    ->afterStateUpdated(fn (?string $state, Set $set) => $set('slug', Str::slug($state ?? '')))
    ->partiallyRenderComponentsAfterStateUpdated(['slug']);   // re-render ONLY slug, not the whole form

TextInput::make('slug')
    ->required()
    ->unique();   // ignores the current record on a model-bound form
```

Computed total (display-only):

```php
TextInput::make('subtotal_cents')
    ->numeric()
    ->dehydrated(false)
    ->afterStateHydrated(fn ($state, $record, Set $set) => $set('subtotal_cents', $record?->subtotal_cents))
    ->formatStateUsing(fn (Get $get) => collect($get('items'))->sum(fn ($i) => $i['quantity'] * $i['price_cents']));
```

- **MUST** call `->live(onBlur: true)` on the trigger field (not `->live()`) for text inputs — every keystroke otherwise round-trips to the server.
- **AVOID** chaining `->formatStateUsing()` + `->dehydrateStateUsing()` to silently transform values — admins editing a record see one value, save a different one. Use it for unit conversion (cents ↔ dollars) only when documented.

### `Get` / `Set` paths are relative to the component's container

`$get('x')` and `$set('x', ...)` resolve `x` against the state path of the **schema the calling component sits in**, not the form root and not the component's own state path. A path that matches no component does not fail: `$get` falls back to `data_get()` on the Livewire component and returns `null`, and `$set` writes the value to that stray path. A wrong path therefore reads as "empty" and the condition silently never fires.

| Calling component is in | `$get('qty')` reads | To reach a field beside the container |
| ----------------------- | ------------------- | ------------------------------------- |
| the top-level schema | `data.qty` | already there |
| a `Repeater` item (`data.items.{key}`) | the sibling in the same row | `$get('../../currency')` |
| a `Builder` block (`data.blocks.{key}.data`) | the sibling in the same block | `$get('../../../currency')` |
| a layout component with its own `statePath('address')` | `data.address.qty` | `$get('../currency')` |

- Each `../` drops one segment of the container's path (item key, then the repeater's name). Count segments rather than guessing.
- A leading `/` (or `isAbsolute: true`) makes the path absolute from the Livewire component, so it must include the schema's `statePath`: `$get('/data.currency')`.
- A component that has its own `statePath` and reads **its own child** is the usual trap: `$get('child')` on the parent looks beside the parent. Prefix the parent's own path, `$get('address.child')`.
- **MUST** cover a nested `$get` with a test that sets the outer field and asserts the dependent behaviour; a wrong path is invisible when reading the code.

## Reactivity & rendering — keep `live()` cheap

`->live()` makes a field reactive, but **by default every `live()` update re-renders the entire schema** over the network. On a large form that's visible lag on every keystroke/blur. Scope the work, and prefer the client when no server logic is involved.

### Narrow what re-renders

| Method | Re-renders | Use when |
| ------ | ---------- | -------- |
| `->live()` (alone) | the whole schema | last resort; small forms only |
| `->partiallyRenderComponentsAfterStateUpdated(['a', 'b'])` | only the named fields | the update touches a few known fields (slug, a dependent select) |
| `->partiallyRenderAfterStateUpdated()` | only this field | the field updates its own affixes/helper text |
| `->skipRenderAfterStateUpdated()` | nothing | the `afterStateUpdated` callback only runs side-effect logic, changes nothing visible |

```php
Select::make('product_variant_id')
    ->live()
    ->afterStateUpdated(fn (Set $set) => $set('price_cents', null))
    ->partiallyRenderComponentsAfterStateUpdated(['price_cents']);
```

- **MUST** narrow `live()` re-renders with one of the partial-render methods on any form longer than a couple of fields. A bare `->live()` re-rendering a 30-field form on every change is the most common Filament performance complaint.
- **MUST** still call `->live()` — the partial-render methods modify *what* re-renders after an update; they don't make a field reactive on their own.

### Do it on the client with `*Js` when no PHP is needed

If the reaction depends only on form state (not the database, auth, or PHP enums/casts), use the JS variants — they run **entirely in the browser, no network round-trip**, and `$get()` works **without** marking the dependency `->live()`.

```php
// Clear a dependent select the instant the parent changes — no server hop.
Select::make('insurance_provider_id')
    ->afterStateUpdatedJs(<<<'JS'
        $set('insurance_plan_id', null)
        JS);

// Show/hide based on another field's value, client-side.
TextInput::make('other_reason')->visibleJs("\$get('reason') === 'other'");
Toggle::make('is_staff')->hiddenJs("\$get('role') !== 'staff'");
```

Inside a `*Js` expression: `$get('field')` reads state, `$set('field', value)` mutates it, `$state` is the current field's value.

- **PREFER** `visibleJs()` / `hiddenJs()` and `afterStateUpdatedJs()` when the condition is pure form state — it removes a round-trip and the `->live()` requirement on the dependency.
- **MUST** fall back to PHP callbacks for database, auth, relationship, enum, or cast logic. `$get()` in JS only sees state already on the page.
- **MUST NOT** concatenate user input into JS strings; read user values via `$get()` / `$state` instead.
- **MUST** write JavaScript syntax (`===`, `!==`, `&&`), not PHP.
- **MUST** commit Livewire property changes with `$wire.set('prop', value)`, never bare `$wire.prop = value`, when the change must trigger a **server re-render**. Bare proxy assignment updates the client-side proxy *optimistically only* — no round-trip, no re-render — so a display-mode / tab / filter toggle set that way silently never re-renders (from Alpine/blade handlers, use `Livewire.find(id).set('prop', value)`). Use bare assignment only for a value you don't need the server to react to.

## Custom validation messages

```php
TextInput::make('email')
    ->email()
    ->required()
    ->validationMessages([
        'email'    => 'That doesn\'t look like a valid email.',
        'required' => 'We need an email to reach you.',
    ]);
```

- **PREFER** validation messages over generic Laravel defaults on customer-visible fields. Don't bother on staff-only admin fields.

## Dependent fields — `live()` + `->options(fn ...)`

When one field's options depend on another's value, **MUST** mark the parent `->live()`:

```php
Select::make('country_id')
    ->relationship('country', 'name')
    ->live(),

Select::make('state_id')
    ->options(fn (Get $get) => State::query()
        ->where('country_id', $get('country_id'))
        ->pluck('name', 'id'))
    ->required(fn (Get $get) => filled($get('country_id'))),
```

`->live(onBlur: true)` defers the request until the field loses focus — preferred for `TextInput` to avoid one request per keystroke.

- **MUST** keep `->live()` here: the options come from the database, so a server round-trip is unavoidable. Scope the re-render with `->partiallyRenderComponentsAfterStateUpdated(['state_id'])` so only the dependent select refreshes. If the dependency merely toggles visibility or copies a value (no DB), use the `*Js` variants instead — no `live()` needed. See "Reactivity & rendering".

## Conditional visibility

Prefer the client-side `visibleJs()` / `hiddenJs()` for show/hide driven by form state (see "Reactivity & rendering") — no round-trip, no `->live()` on the dependency. Keep validation and persistence as PHP closures, since they run on the server:

```php
TextInput::make('tax_id')
    ->visibleJs("\$get('type') === 'company'")
    ->required(fn (Get $get) => $get('type') === 'company')          // validation runs server-side
    ->dehydrated(fn (Get $get) => $get('type') === 'company'),       // don't persist when hidden
```

- **MUST** also gate `->dehydrated(fn ...)` (PHP) when a hidden field must not be persisted — a crafted Livewire request can still submit a value the UI hid. Client-side visibility is presentational, **not** a security boundary.
- Reach for the PHP `->visible(fn (Get $get) => ...)` instead only when the condition needs the server (a DB lookup, auth, a PHP enum) — then mark the dependency `->live()`.
- A field hidden in PHP (`->visible(false)` / `->hidden()`, or inside a hidden parent) is skipped by both validation and `getState()`: its value is not saved. **MUST** add `->dehydratedWhenHidden()` when the value has to survive a save while the field is hidden.
- **MUST** make that field's rules conditional on its visibility once it has `->dehydratedWhenHidden()`. The flag turns validation back on as well, so the save can fail on a field the user cannot see, with no visible error.
- **MUST NOT** add `->dehydratedWhenHidden()` to a field whose stored value should stay as it is while the field is hidden. The flag saves whatever state the hidden field holds, so an empty state overwrites the stored value. Test it: hide the field, save, and assert the column is unchanged.

## Wizards

For long forms, break into steps:

```php
$schema->components([
    Wizard::make([
        Wizard\Step::make('Customer')->schema([...]),
        Wizard\Step::make('Items')->schema([...]),
        Wizard\Step::make('Confirm')->schema([...]),
    ]),
]);
```

Use on `CreateRecord` pages; on Edit pages, prefer Tabs.

- **SHOULD** call `->persistStepInQueryString('step')` for long create/setup wizards where refresh, browser history, or sharing a direct step link matters. Use stable step keys so bookmarked URLs survive label changes.

## Prime components — arbitrary content without Blade

Prime components render *arbitrary* content directly in a schema (form, infolist, or page) with no Blade view. Use them before hand-writing markup. They live in `Filament\Schemas\Components\*`.

| Prime | Renders |
| ----- | ------- |
| `Text` | string / HTML string / inline Markdown, with color, badge, size, weight, tooltip, JS content |
| `Icon` | `Heroicon` or icon string |
| `Image` | image by URL |
| `UnorderedList` | bullet list of strings or `Text` items |

```php
use Filament\Schemas\Components\{Text, Icon, UnorderedList};
use Filament\Support\Enums\FontWeight;
use Filament\Support\Icons\Heroicon;

Section::make('Permissions')->schema([
    Text::make('Modifying these permissions may expose sensitive data.')
        ->color('warning')
        ->weight(FontWeight::Bold),

    UnorderedList::make([
        'Admins can edit every record.',
        'Editors can edit their own.',
        'Viewers are read-only.',
    ]),

    Icon::make(Heroicon::ShieldCheck)->color('success')->tooltip('Audited'),
]),
```

- **MUST** use a prime over a custom Blade view or a `Placeholder` with raw HTML for static or computed display content. Primes are themed, dark-mode-aware, and support utility injection (`->color(fn ($record) => ...)`).
- **MUST NOT** confuse a prime with an infolist **entry**: entries (`TextEntry`, `IconEntry`, …) render a labeled *field of the record* (a `<dl>` row); primes render free content not tied to a model attribute. Use a `TextEntry` for "Customer: Acme", a `Text` for "These changes are irreversible."
- **PREFER** `Text::make(<<<'JS' ... JS)->js()` for content that depends on live form state but needs no PHP — it updates client-side, like the other `*Js` methods (see "Reactivity & rendering").
- For inline HTML wrap the string in `HtmlString`; for Markdown use `str(...)->inlineMarkdown()->toHtmlString()`. Both still go through `Text`, never a Blade partial.

## Callout — inline info / warning blocks

Use the `Callout` schema component for any inline info, tip, warning, or error block inside a form or infolist. **MUST NOT** hand-roll this with a custom Blade view, a `Placeholder`, or raw HTML — `Callout` already handles status colors, icons, dark mode, and footer actions.

```php
use Filament\Schemas\Components\Callout;

Callout::make('This order is locked')          // first arg is the HEADING
    ->description('Unlock it from the payments tab before editing line items.')
    ->warning()                                 // success() | warning() | danger() | info()
    ->icon(Heroicon::OutlinedLockClosed)        // optional; the status sets a sensible default
    ->columnSpanFull();
```

- `make($heading)` takes the **heading**; `->description(...)` is the body. (It's not `->title()`.)
- Status methods `->success()` / `->warning()` / `->danger()` / `->info()` set color + default icon in one call; use `->color('primary')` / `->color(null)` for finer control.
- **SHOULD** add `->columnSpanFull()` so the callout spans the form width instead of sitting in one grid column.
- A callout can carry `->actions([Action::make('fix')->button()])` for a follow-up; gate the whole callout with `->visible(fn ($record) => ...)` to show it only when relevant.
- To extract a reusable, record-aware callout, return a configured `Callout` from a component class's `make(): Callout` (closures for heading/visibility) — same wrap-don't-subclass rule as other components.

## Infolist

Read-only view of a record. Same `Schema` base, different component palette.

| Entry             | Use for                                                  |
| ----------------- | -------------------------------------------------------- |
| `TextEntry`       | strings, money, dates, dot-notation relations, markdown via `->markdown()` |
| `IconEntry`       | boolean (`->boolean()`) or enum → icon                   |
| `ImageEntry`      | single or stacked images (`->circular()`, `->stacked()`) |
| `ColorEntry`      | display a hex color swatch                               |
| `KeyValueEntry`   | flat key/value map                                       |
| `RepeatableEntry` | HasMany list rendered with a nested schema               |

```php
final class OrderInfolist
{
    public static function configure(Schema $schema): Schema
    {
        return $schema->components([
            Section::make('Summary')->schema([
                TextEntry::make('reference')->copyable(),
                TextEntry::make('customer.name')->label('Customer')->icon(\Filament\Support\Icons\Heroicon::OutlinedUser),
                TextEntry::make('status')->badge(), // enum implements HasLabel and HasColor
                TextEntry::make('total_cents')->money('USD', divideBy: 100),
            ])->columns(2),

            Section::make('Items')->schema([
                RepeatableEntry::make('items')
                    ->schema([
                        TextEntry::make('name'),
                        TextEntry::make('quantity'),
                        TextEntry::make('price_cents')->money('USD', divideBy: 100),
                    ])
                    ->columns(3),
            ]),
        ]);
    }
}
```

- **MUST** eager-load relations referenced via dot-notation (`customer.name`) or by `RepeatableEntry::make('items')` on the Resource's `getEloquentQuery()` — same N+1 risk as table columns.
- **SHOULD** use `Flex::make([...])` with a main `Group` + sidebar `Group` for view pages that mix long-form content (description, comments) with metadata (status, dates). Schema layout uses `Filament\Schemas\Components\Flex`; `Split` belongs to table column layout.
- **PREFER** `TextEntry::make(...)->badge()` over `IconEntry` for enum status — badges include the label text, which is more scannable than an icon alone.
- **SHOULD** use a **prime component** (`Text`/`Icon`/`Image`/`UnorderedList`) for content not bound to a record attribute — section intros, instructions, computed notes. Entries are for record fields; don't abuse a `TextEntry` with a hardcoded string. See "Prime components".

## Custom entries — when no built-in entry fits

Custom entries are the infolist analog of custom columns (`app/Filament/Resources/Tables/CLAUDE.md` → "Custom columns"). Use them only when built-in entries, primes, and `Callout` cannot render the record-bound value. They keep labels, layout chrome, and dark mode intact.

### `ViewEntry` — point an entry at a Blade view (no class)

`Filament\Infolists\Components\ViewEntry` is a real entry whose body is your Blade view. Use it for **one-off** bespoke markup.

```php
use Filament\Infolists\Components\ViewEntry;

ViewEntry::make('health_score')
    ->view('filament.infolists.components.score-gauge')
    ->viewData(['max' => 100])
    ->columnSpanFull();
```

```blade
{{-- resources/views/filament/infolists/components/score-gauge.blade.php --}}
@php($score = (int) $getState())
<div class="flex items-center gap-3">
    <div class="h-2 flex-1 rounded-full bg-gray-200 dark:bg-gray-700">
        <div class="h-2 rounded-full bg-primary-500" style="width: {{ $score }}%"></div>
    </div>
    <span class="text-sm font-medium text-gray-700 dark:text-gray-200">{{ $score }}/{{ $max }}</span>
</div>
```

Inside the view: `$getState()` is the entry's value, `$record` is the model, `$get('other_field')` reads sibling state, `$operation` is `view`/`edit`/`create`, `$this` is the Livewire component, `$entry` is the entry instance.

### Custom entry class — when it's reused or configurable

When the same entry ships in ≥2 infolists, or needs its own fluent config (`->max(100)`), generate a class that **extends `Entry`**:

```bash
php artisan make:filament-infolist-entry ScoreGaugeEntry
```

```php
namespace App\Filament\Infolists\Components;

use Closure;
use Filament\Infolists\Components\Entry;

final class ScoreGaugeEntry extends Entry
{
    protected string $view = 'filament.infolists.components.score-gauge-entry';

    protected int | Closure $max = 100;

    public function max(int | Closure $max): static
    {
        $this->max = $max;

        return $this;
    }

    public function getMax(): int
    {
        return $this->evaluate($this->max);   // resolves a closure + injects $record, etc.
    }
}
```

Public getters become "variable functions" in the view (`getMax()` → `$getMax()`). **MUST** wrap the markup in the entry wrapper so the label, hint, and layout chrome render like any other entry:

```blade
{{-- resources/views/filament/infolists/components/score-gauge-entry.blade.php --}}
<x-dynamic-component :component="$getEntryWrapperView()" :entry="$entry">
    @php($score = (int) $getState())
    <div class="h-2 rounded-full bg-gray-200 dark:bg-gray-700">
        <div class="h-2 rounded-full bg-primary-500" style="width: {{ $score / $getMax() * 100 }}%"></div>
    </div>
</x-dynamic-component>
```

```php
ScoreGaugeEntry::make('health_score')->max(100);
```

- **MUST** put resource-specific entries in `app/Filament/Resources/{Models}/Schemas/Components/`; generic, model-agnostic entries may live in `app/Filament/Infolists/Components/`.
- **MUST** keep Blade views under `resources/views/filament/infolists/components/` and namespace resource-specific view files to avoid collisions.
- **MUST** keep the Blade dumb: compute in `->state(fn ($record) => ...)`, never query inside the view, and use Filament/Tailwind classes with `dark:` variants.

## Controls that depend on setup

A control whose effect depends on setup the user may not have done yet (business hours, a connected integration, a default assignee, a payer) is a trap if it can be switched on anyway: the user enables it, nothing happens, and they never learn why. Think one step past the control: what does the user hit next, and can the UI take them there?

- **MUST** disable the control, or just its "turn on" direction, while the prerequisite is missing. A control that is already on stays free to turn off, so the user is never stuck with it.
- **MUST** refuse the same write server-side (`afterStateUpdated`, the action's `action()`); `disabled()` is presentation only.
- **MUST** name the missing prerequisite next to the control (helper text, hint, tooltip) and link to the exact place it is fixed, with the page URL plus the section's `->id()` as an anchor. Show the link only when the viewer may open that page (`Page::canAccess()`); otherwise name the prerequisite as plain text.
- **SHOULD** change the copy once the prerequisite exists ("Uses your business hours.", still linked) rather than leaving a warning that is no longer true.
- **MUST** treat requirement copy you write or review ("needs X", "requires X", "set X first", "only works when X") as a to-do: make the UI enforce the requirement and link to X. Passive copy that leaves the user to find X is not done.

```php
Toggle::make('after_hours_replies')
    ->disabled(fn (): bool => ! $this->hasBusinessHours() && ! $this->isOn())
    ->helperText(fn (): HtmlString => new HtmlString(
        'Answers texts while the practice is closed. Set your '
        . '<a href="' . e(ManageLeadSettings::getUrl() . '#business-hours') . '" class="fi-link underline">business hours</a>'
        . ' to turn this on.'
    ))
    ->afterStateUpdated(function (Toggle $component, bool $state): void {
        if ($state && ! $this->hasBusinessHours()) {
            $component->state(false); // the boundary, not just the disabled UI

            return;
        }
        // …write
    });
```

## Select and CheckboxList gotchas

### A relationship Select's `modifyQueryUsing` is also its validation

Filament checks a submitted relationship value with the same query that builds the options (`relationship(modifyQueryUsing: ...)`). When that query no longer returns the record's stored value, two things happen together: the field renders the raw foreign key instead of a label, and every save fails with "The selected <label> is invalid."

- **MUST** keep an edit form's stored value inside every scoping clause. OR the stored id in at the **outermost** level of the selectable group: a nested `->where(fn ($q) => $q->active()->orWhere('id', $storedId))` rescues only the clause it sits in, and sibling `where()`s still AND it away.
- **MUST** handle soft deletes explicitly. The `SoftDeletes` scope drops a trashed stored row before any `orWhere` runs. Call `->withTrashed()` on the outer query and put `whereNull('deleted_at')` on the offered branch, so a trashed row is reachable only as the stored value.
- **SHOULD** label a rescued row with why it is no longer offered ("— Removed", "— Expired 03/01/2026"), so the form does not present dead data as current.
- The same holds for `->options(fn ...)` and custom search Selects, which validate against the options or the label resolver: **MUST** add the record's stored value back as an option (or resolve its label) whenever you narrow the list, and migrate stored values before removing or renaming a static option key. Otherwise saving an unrelated field fails on a value the user never touched.

```php
Select::make('plan_id')->relationship('plan', 'name', modifyQueryUsing: fn (Builder $query, ?Model $record) => $query
    ->withTrashed()
    ->where(fn (Builder $selectable) => $selectable
        ->where(fn (Builder $offered) => $offered->whereNull('deleted_at')->active())
        ->when($record?->plan_id, fn (Builder $q, int $id) => $q->orWhere('id', $id))));
```

### The offered options and the accepted values are one eligibility query

A picker has three readers of "which records are eligible": the option list, the validation of the submitted value, and the business Action that saves it. Written separately they drift, in both directions: the picker lists records the save path rejects (users of the wrong kind, a failure the user cannot explain), or it lists and accepts records the user may not view.

- **MUST** define eligibility once, as a model scope or query class that includes tenant, the viewer's `view` access and the business rule, and consume it in all three places. Do not restate the predicate in the form.
- A relationship Select does this for you: `modifyQueryUsing` drives options, search and validation. For a custom search Select, validation is **not** the search query. Filament accepts any submitted value for which `getOptionLabelUsing()` (`getOptionLabelsUsing()` when multiple) returns a label, so an unscoped `Model::find($value)?->name` accepts any id the client sends. **MUST** resolve labels through the same scoped query as `getSearchResultsUsing()`.

  ```php
  Select::make('reviewer_id')
      ->getSearchResultsUsing(fn (string $search): array => User::query()->eligibleReviewers()
          ->where('name', 'like', "%{$search}%")->limit(50)->pluck('name', 'id')->all())
      ->getOptionLabelUsing(fn ($value): ?string => User::query()->eligibleReviewers()->find($value)?->name);
  ```

- **MUST** search the columns the option label displays. A picker labelled by name that searches a key or code finds nothing the user types.
- Keeping a stored value that is no longer eligible is the one sanctioned exception; see "A relationship Select's `modifyQueryUsing` is also its validation" above.

### A default or prefilled value must be an offered option

A value the code puts into a Select (`->default(...)`, an action's `->fillForm([...])`, a settings page's `fill()`) is validated like one the user picked. If it is not in the option query (an inactive user, another tenant's record, a type deleted since it was stored), the form fails with "The selected <label> is invalid." on a field the user never touched.

- **MUST** resolve a prefilled id through the same eligibility query as the options, and fill `null` when it is not there.

  ```php
  ->fillForm(fn (Trainee $record): array => [
      'assignee_id' => User::query()->assignable()->whereKey($record->user_id)->value('id'),
  ])
  ```

- A value already stored on the record being edited is the exception: keep it offered, as described in "A relationship Select's `modifyQueryUsing` is also its validation" above.

### Disabled options are rejected on save

`disableOptionWhen()` removes the option from the values `in()` validation accepts. A CheckboxList or Select whose state can legitimately contain a disabled option (an option disabled because a sibling "select all" toggle implies it) fails with "The selected <label> is invalid." Override `in()` with the full option keys (`fn (CheckboxList $component) => array_keys($component->getOptions())`) and normalise the submitted state yourself.

### An `->enum()` field's state is an enum instance

A field declared `->enum(Status::class)` holds a `Status` instance in PHP, so `$get('status') === Status::Active->value` is always false and a conditional `required()` or `visible()` never fires on the server. Client-side helpers (`hiddenJs()`, `afterStateUpdatedJs()`) see the raw string, so the browser looks right while server validation silently skips the rule.

- **MUST** compare enum cases, or normalise first: `Status::tryFrom($state instanceof Status ? $state->value : (string) $state) === Status::Active`.
- **SHOULD** cover a conditional `required()` with a test that submits the dependent state and asserts the error.
