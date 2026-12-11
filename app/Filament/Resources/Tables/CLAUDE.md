---
description: Reusable Table schema classes (columns, filters, recordActions, toolbarActions)
paths:
  - app/Filament/**/Tables/**/*.php
---

# Tables

**Purpose:** the index view of a Resource (or a relation manager / table widget). Declarative columns + filters + actions.

## Checklist

The rules most tasks here need, each with the section that explains it. Read this list first; read a section in full only when your task touches it.

- **MUST** extract `{Models}Table` with a static `configure()` ("Naming", "Rules").
- **MUST** eager-load relations columns read, and never query per row from a column callback or view; aggregate in the table query ("Rules", "Custom columns").
- **MUST** make only indexed columns `->searchable()` / `->sortable()`, and index filtered columns ("Rules", "Filters").
- **MUST** `->authorize()` custom row actions; `->visible()` is for state only, enforced again in the business action ("Row actions").
- **MUST** authorize bulk actions and inline-editable columns explicitly ("Bulk actions", "Rules").
- **MUST** use `TextColumn::make(...)->badge()`, not `BadgeColumn` ("Rules").
- **MUST** set a full empty state: heading, description and icon ("Empty state").

## Where they live

Per-resource, under `app/Filament/Resources/{Models}/Tables/`:

```
app/Filament/Resources/Orders/
├── OrderResource.php
└── Tables/
    └── OrdersTable.php
```

## Naming

- **MUST** be `{Models}Table` (plural): `OrdersTable`, `UsersTable`.

## Shape

```php
final class OrdersTable
{
    public static function configure(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('reference')->searchable()->sortable(),
                TextColumn::make('customer.name')->searchable()->sortable(),
                TextColumn::make('status')->badge(),
                TextColumn::make('total_cents')->money('USD', divideBy: 100)->sortable(),
                TextColumn::make('created_at')->dateTime()->sortable(),
            ])
            ->filters([
                SelectFilter::make('status')->options(OrderStatus::class),
                Filter::make('high_value')->query(fn (Builder $q) => $q->where('total_cents', '>', 100_00)),
                TrashedFilter::make(),
            ])
            ->recordActions([
                ViewAction::make(),
                EditAction::make(),
            ])
            ->toolbarActions([
                BulkActionGroup::make([
                    DeleteBulkAction::make(),
                    ForceDeleteBulkAction::make(),
                    RestoreBulkAction::make(),
                ]),
            ])
            ->defaultSort('created_at', 'desc')
            ->persistFiltersInSession()
            ->persistSortInSession()
            ->persistSearchInSession();
    }
}
```

## Rules

- **MUST** make `configure()` `static` and return the `$table`.
- **MUST NOT** extend a parent class or interface on `*Table` classes — keep them open so `configure()` can accept extra context args (`configure(Table $table, ?Customer $forCustomer = null)`) for reuse across panels / pages.
- **MUST** eager-load any relation referenced by a column via dot-notation (`customer.name`) in the Resource's `getEloquentQuery()` — see `app/Filament/Resources/CLAUDE.md`.
- **MUST** call `->searchable()` and `->sortable()` only on indexed columns: `->searchable()` on a non-indexed column runs an unindexed `LIKE` on every keystroke.
- **MUST** prefer `TextColumn::make('relation.column')->searchable()` over a raw query — Filament builds a correct join.
- **SHOULD** persist user state across reloads via `->persistFiltersInSession()` / `->persistSortInSession()` / `->persistSearchInSession()`. **AVOID** persisting search if it leaks across users on shared admin accounts.
- **MUST** authorize bulk actions — the policy is **not** auto-checked; see "Bulk actions".

## Per-column / per-filter extraction — `Tables/Columns/`, `Tables/Filters/`

Extract a single heavily-configured column or filter into its own class with a static `make()`. Mirrors the `Schemas/Components/` pattern.

```php
// app/Filament/Resources/Customers/Tables/Columns/CustomerCountryColumn.php
final class CustomerCountryColumn
{
    public static function make(): TextColumn
    {
        return TextColumn::make('country.name')
            ->label('Country')
            ->searchable(['name', 'iso_code'])
            ->sortable()
            ->badge()
            ->color(fn (Customer $record) => $record->country?->is_eu ? 'info' : 'gray');
    }
}

// app/Filament/Resources/Customers/Tables/Filters/CustomerCountryFilter.php
final class CustomerCountryFilter
{
    public static function make(): SelectFilter
    {
        return SelectFilter::make('country_id')
            ->relationship('country', 'name')
            ->searchable()
            ->preload()
            ->multiple();
    }
}
```

Used in the table:

```php
$table
    ->columns([
        CustomerNameColumn::make(),
        CustomerCountryColumn::make(),
    ])
    ->filters([
        CustomerCountryFilter::make(),
    ]);
```

- **MUST** return one column/filter from `make()`. For grouped columns (e.g. `Group::make([...])`), use a fragment returning `array` instead.
- **MUST NOT** extend `TextColumn` / `SelectFilter` / etc. Wrap, don't subclass.
- **SHOULD** extract when a column has >5 chained modifiers (badge + color callback + state + tooltip + copyable…), or appears in ≥2 tables (resource table + relation manager + widget).
- **AVOID** extracting trivial columns (`TextColumn::make('reference')->searchable()`) — keeps the table file readable.

## Column types

| Column         | Use for                                                  |
| -------------- | -------------------------------------------------------- |
| `TextColumn`   | plain text, money, datetime, dot-notation relations; call `->badge()` for enum chips |
| `IconColumn`   | boolean / enum → icon (`->boolean()`, `->options(...)`)  |
| `ImageColumn`  | thumbnails (use `->disk('s3')` for cloud)                |
| `ColorColumn`  | hex color swatch                                         |
| `ToggleColumn` | inline edit a boolean — **commits on click**             |
| `SelectColumn` / `TextInputColumn` | inline edit — commit on blur         |
| `CheckboxColumn` | inline edit a boolean checkbox                          |
| `ViewColumn`   | arbitrary Blade markup when no built-in column fits — see "Custom columns" |

- **MUST NOT** use `BadgeColumn`; use `TextColumn::make(...)->badge()` instead. An enum cast supplies the colour; add `->color(fn ($state) => ...)` only for a value with no `HasColor` enum.

- **MUST** show the *effective* status when a status lapses with time (a `pending` row past its `expires_at`, a `trial` past its end date) and a scheduled job only catches up later. Badge the computed state, and make the status filter match it, so the table never shows a lapsed hold as Pending:

  ```php
  TextColumn::make('status')->badge()
      ->state(fn (Reservation $record): ReservationStatus => $record->effectiveStatus()); // Expired once expires_at has passed

  SelectFilter::make('status')->options(ReservationStatus::class)
      ->query(fn (Builder $query, array $data) => filled($data['value'])
          ? $query->whereEffectiveStatus(ReservationStatus::from($data['value'])) // model scope, same rule as effectiveStatus()
          : $query);
  ```

- **MUST** authorize inline-editable columns (`ToggleColumn`, `SelectColumn`, etc.) — Filament does NOT auto-check the policy's `update` ability.

```php
ToggleColumn::make('is_published')
    ->disabled(fn (Order $record) => ! auth()->user()->can('update', $record));
```

## Custom columns — when the built-ins can't render it

First exhaust built-in columns and modifiers (`->state()`, `->formatStateUsing()`, `->badge()->color()->icon()`, `->description()`, trusted `->html()`). When no combination renders the cell, use `ViewColumn` for one-offs or a custom column class for reused/configurable cells.

### `ViewColumn` — point a column at a Blade view (no class)

`Filament\Tables\Columns\ViewColumn` is a real column whose body is your Blade view. Undocumented, but first-class and long-lived. Use it for **one-off** bespoke markup.

```php
use Filament\Tables\Columns\ViewColumn;

ViewColumn::make('rating')
    ->view('filament.tables.columns.star-rating')
    ->viewData(['max' => 5])          // extra data for the view
    ->sortable();                     // still a real column — state/sort/search hit the underlying attribute
```

```blade
{{-- resources/views/filament/tables/columns/star-rating.blade.php --}}
@php($rating = (int) $getState())
<div class="flex gap-0.5">
    @for ($i = 1; $i <= $max; $i++)
        <x-filament::icon
            :icon="$i <= $rating ? \Filament\Support\Icons\Heroicon::Star : \Filament\Support\Icons\Heroicon::OutlinedStar"
            @class([
                'h-4 w-4',
                'text-warning-500' => $i <= $rating,
                'text-gray-300 dark:text-gray-600' => $i > $rating,
            ])
        />
    @endfor
</div>
```

Inside the view: `$getState()` is the cell value, `$record` is the row's model, `$column` is the column instance, `$this` is the Livewire component.

### Custom column class — when it's reused or configurable

When the same custom cell ships in ≥2 tables, or needs its own fluent config (`->speed(0.5)`, `->max(10)`), generate a class that **extends the base `Column`** and declares a `$view`:

```bash
php artisan make:filament-table-column AudioPlayerColumn
```

```php
namespace App\Filament\Tables\Columns;

use Closure;
use Filament\Tables\Columns\Column;

final class AudioPlayerColumn extends Column
{
    protected string $view = 'filament.tables.columns.audio-player-column';

    protected float | Closure | null $speed = null;

    public function speed(float | Closure | null $speed): static
    {
        $this->speed = $speed;

        return $this;
    }

    public function getSpeed(): ?float
    {
        return $this->evaluate($this->speed);   // resolves a closure + injects utilities ($record, etc.)
    }
}
```

Every public getter is callable from the view as a "variable function" — `getSpeed()` → `$getSpeed()`:

```blade
{{-- resources/views/filament/tables/columns/audio-player-column.blade.php --}}
<audio src="{{ $getState() }}" controls data-speed="{{ $getSpeed() }}"></audio>
```

```php
AudioPlayerColumn::make('recording')
    ->speed(fn (Recording $record) => $record->isGlobal() ? 1 : 0.5);
```

- **MUST** put resource-specific custom columns in `app/Filament/Resources/{Models}/Tables/Columns/`; generic, model-agnostic columns may live in `app/Filament/Tables/Columns/`.
- **MUST** keep custom-column Blade views under `resources/views/filament/tables/columns/` and namespace resource-specific views to avoid collisions.
- **MUST** extend only the abstract base `Filament\Tables\Columns\Column` for custom column types. Do not subclass concrete columns like `TextColumn`; wrap them with `static make()`.
- **MUST** keep custom-column Blade dark-mode-aware (Filament/Tailwind classes, `dark:` variants).
- **MUST NOT** run queries or heavy computation inside the column's Blade view — it renders once per row (25+ times per page). Compute in `->state(fn ($record) => ...)` and eager-load on the Resource's `getEloquentQuery()`.

## Filters

| Filter         | Use for                                                  |
| -------------- | -------------------------------------------------------- |
| `SelectFilter` | one-of-N enum                                            |
| `Filter` + `->schema([...])` | custom (date range, numeric range, multi-select) |
| `TernaryFilter`| boolean (yes / no / all)                                 |
| `TrashedFilter`| soft-deleted records                                     |

Custom filter:

```php
Filter::make('created_at')
    ->schema([
        DatePicker::make('from'),
        DatePicker::make('until'),
    ])
    ->query(function (Builder $query, array $data): Builder {
        return $query
            ->when($data['from'], fn ($q, $d) => $q->whereDate('created_at', '>=', $d))
            ->when($data['until'], fn ($q, $d) => $q->whereDate('created_at', '<=', $d));
    })
    ->indicateUsing(fn (array $data): array => [
        ...(($data['from'] ?? null) ? [Indicator::make('Created from '.$data['from'])->removeField('from')] : []),
        ...(($data['until'] ?? null) ? [Indicator::make('Created until '.$data['until'])->removeField('until')] : []),
    ]);
```

- **MUST** index columns referenced in filters — they run as part of the index query. In a tenant panel, lead the index with the tenant key: `(organization_id, status)`, not `status` alone.
- Filters open in a dropdown by default. To show them above the table, pass a layout as the second argument: `->filters([...], layout: FiltersLayout::AboveContent)` (`Filament\Tables\Enums\FiltersLayout`).
- **MUST** add `->indicateUsing(...)` to custom filters with form state so admins can see why records disappeared and clear individual fields from the active-filter chips.

## Row actions

```php
->recordActions([
    ViewAction::make(),
    EditAction::make(),
    Action::make('approve')
        ->icon(Heroicon::Check)
        ->color('success')
        ->requiresConfirmation()
        ->authorize('approve')                                                    // who
        ->visible(fn (Order $record) => $record->status === OrderStatus::Pending) // offered when
        ->action(fn (Order $record) => app(ApproveOrderAction::class)->handle($record)), // enforces state under lock
])
```

Use `->recordActions(...)` for per-row actions.

- **MUST** call `->requiresConfirmation()` on any destructive action.
- **MUST** authorize custom row actions with `->authorize(...)`, which both hides the action and refuses a crafted call. Use `->visible(...)` / `->hidden(...)` for state only, and enforce that state again in the business action; see `app/Filament/Actions/CLAUDE.md` → "Authorization".
- **PREFER** wrapping >2 row actions in `ActionGroup::make([...])->dropdown()` — otherwise the table actions column eats half the row width on dense lists.

## Header actions

Use table headers for table-scoped operations, such as importing into this table or attaching related records. Resource-wide Create/Import/Export actions belong on the List page; see `app/Filament/Actions/CLAUDE.md` → "Header actions vs row actions vs page actions".

```php
->headerActions([
    Action::make('import')
        ->icon(\Filament\Support\Icons\Heroicon::OutlinedArrowUpTray)
        ->schema([
            FileUpload::make('file')
                ->required()
                ->acceptedFileTypes(['text/csv', 'text/plain'])
                ->maxSize(10240)
                ->disk('local')
                ->visibility('private'),
        ])
        ->action(fn (array $data) => app(ImportOrdersAction::class)->handle($data['file'])),
])
```

- **MUST** delegate non-trivial work to an `app/Actions/` class.
- **MUST** place the Resource list's Create action in `getHeaderActions()` on its List page, following `app/Filament/Resources/Pages/CLAUDE.md`. Use table `headerActions()` for table-scoped operations and relation-manager Create actions; add only one primary Create button.
- **AVOID** putting record-scoped actions in `headerActions()` — they have no `$record` and confuse the admin.

## ImageColumn options

```php
ImageColumn::make('avatar')->circular()->imageSize(40);            // single (or ->imageWidth()/->imageHeight())
ImageColumn::make('images')->stacked()->limit(3)->limitedRemainingText();  // multi
ImageColumn::make('logo')->defaultImageUrl(asset('placeholder.svg')); // fallback
```

- **MUST** set `->defaultImageUrl(...)` on any column where the value can be null — broken `<img>` placeholders look like bugs.
- **MUST** scope file-disk thumbnails via `->disk('s3')` (or whichever) — the panel server may not have the same default disk as the queue worker.

## Bulk actions

```php
->toolbarActions([
    BulkActionGroup::make([
        DeleteBulkAction::make(),
        BulkAction::make('archive')
            ->requiresConfirmation()
            ->authorizeIndividualRecords('archive')
            ->schema([
                Textarea::make('reason')->required(),
            ])
            ->action(fn (Collection $records) => app(ArchiveOrdersAction::class)->handle($records)),
    ]),
])

// Shorthand when every bulk action is in one group:
->groupedBulkActions([
    DeleteBulkAction::make(),
    BulkAction::make('archive')
        ->requiresConfirmation()
        ->authorizeIndividualRecords('archive')
        ->action(fn (Collection $records) => app(ArchiveOrdersAction::class)->handle($records)),
])
```

- Use `->toolbarActions(...)` for toolbar and bulk actions; `->groupedBulkActions([...])` is shorthand for a single `BulkActionGroup`.
- **MUST** authorize bulk actions explicitly — policies do not run automatically. Use `->authorizeIndividualRecords('ability')` when each selected record needs an individual policy check.
- **MUST** chunk bulk operations for >1k rows; do not iterate the full `$records` collection in memory.
- **PREFER** giving non-trivial bulk actions their own `->schema([...])` when the operation needs input (reason, channel, message, assignee). Validate through the schema, then delegate the selected records and data to an `app/Actions/` class.

## Polling

```php
->poll('10s')
```

- **MUST NOT** poll faster than 5 seconds in production — every poll runs the full index query.

## Striped / grouped

```php
->striped()
->groups([
    Group::make('status')->collapsible(),
])
```

## Card grid layout — a table rendered as cards, not rows

A people directory, product gallery, or media library can be a responsive card grid inside the `*Table` class. `Filament\Tables\Columns\Layout\*` components arrange each card; `->contentGrid()` arranges cards across the page. Keep the table unless the UI needs behavior the table layout cannot express (kanban drag/drop, per-card multi-field editing, non-grid canvas).

### Example — a user directory as cards

```php
use Filament\Support\Enums\FontWeight;
use Filament\Support\Icons\Heroicon;
use Filament\Tables\Columns\ImageColumn;
use Filament\Tables\Columns\Layout\{Split, Stack};
use Filament\Tables\Columns\TextColumn;

public static function configure(Table $table): Table
{
    return $table
        ->columns([
            Split::make([
                ImageColumn::make('profile_image')
                    ->imageHeight(150)
                    ->imageWidth(120)
                    ->extraImgAttributes(['class' => 'rounded-md'])
                    ->grow(false),                 // fixed-width image side

                Stack::make([
                    TextColumn::make('name')->weight(FontWeight::Medium)->searchable(),
                    TextColumn::make('location')->icon(Heroicon::OutlinedMapPin),
                    TextColumn::make('profession')->color('gray'),
                ])
                    ->extraAttributes(['class' => 'space-y-2'])
                    ->grow(),                      // text side consumes the remaining width
            ]),
        ])
        ->contentGrid(['md' => 2, 'xl' => 3])      // 2 cards/row at md, 3 at xl
        ->recordUrl(fn (User $record) => UserResource::getUrl('view', [$record]))
        ->paginated([9, 18, 27]);                  // multiples of the column count keep rows full
}
```

- **MUST** pair `->contentGrid([...])` with pagination options that are **multiples of the widest column count** (`9, 18, 27` for a 3-up grid) — otherwise the last row is ragged.
- **MUST** put the fixed-size element (avatar/thumbnail) on `->grow(false)` and the flexible content on `->grow()` inside a `Split`, or the image stretches to fill.
- **SHOULD** wrap the card body in `Panel::make([...])` when you want a visible card surface (border/background) and optional `->collapsible()` — a bare `Stack` has no chrome.
- **SHOULD** keep `->searchable()` / `->sortable()` on the columns and lift filters above the grid with `FiltersLayout::AboveContent` (see "Filters") — a card grid with no visible filter bar is hard to scan.
- Distinct from `->stackedAt('md')`, which renders an ordinary **row** table as cards only below a breakpoint. `contentGrid()` is a card grid at every breakpoint.

- **MUST NOT** hack a card button into `TextColumn->default()` with raw Blade/`HtmlString`. Use `->recordUrl(...)`, a real `Action` in `->recordActions([...])`, or `ViewColumn` for bespoke markup.
- **MUST NOT** render each card as a bare `Filament\Tables\Columns\Layout\View` wrapping one blade — a `Layout\View` is not a bindable column, so the global **search box and sort menu disappear**. Build the card from real columns inside `Split`/`Stack` (keep `->searchable()`/`->sortable()` on them), or, for a single fully-custom card body, a custom column that `extends Filament\Tables\Columns\Column` with a `$view` — it renders your blade **and** stays a real column, so search/sort/filters keep working.

## Empty state

Filament's generic empty state (a faded icon + "No records") reads as a bug, not a designed state. **MUST** give every table a full empty state — heading **and** description **and** icon — and an action when one makes sense.

```php
->emptyStateIcon(Heroicon::OutlinedShoppingCart)
->emptyStateHeading('No Orders Yet')
->emptyStateDescription('Orders placed by customers will appear here. Create one to get started.')
->emptyStateActions([
    CreateAction::make()
        ->visible(fn () => auth()->user()?->can('create', Order::class)),
])
```

- **MUST** set all three of `->emptyStateHeading()`, `->emptyStateDescription()`, `->emptyStateIcon()` — the description tells the admin *why* it's empty and *what to do*.
- **SHOULD** write the heading in Title Case and the description in sentence case; see `app/Filament/Actions/CLAUDE.md` → "Rules".
- **SHOULD** pick an `emptyStateIcon` that matches the model (reuse the resource's nav icon) so the empty table still reads as "Orders."
- **SHOULD** add `->emptyStateActions([CreateAction::make()])` when the admin can act from here — but gate it on the policy so you don't dangle a button they can't use.
- **PREFER** distinguishing "never had any" from "filtered to nothing": when the table is filtered, an `emptyStateHeading` like "No Orders Match These Filters" with a description nudging the admin to clear filters beats the generic create prompt. Branch with a closure reading the active filters/`$livewire`.
- Applies equally to **relation manager** tables and **table widgets** — same `emptyState*` methods. Use `->emptyStateActions([])` to suppress the default create button on read-only relations.

## Never spread integer-keyed option maps

PHP's spread operator renumbers integer keys. `['__none__' => 'Unassigned', ...$userIdToName]` turns user id 84 into key `0`, so the dropdown shows the right label and the filter matches nobody. **MUST** merge option maps with `+` (`['__none__' => 'Unassigned'] + $userIdToName`) for `SelectFilter`, `Select` and `CheckboxList` options.
