# Filament schema examples

Use the section that matches your task. The schema guide owns the rules.

## Form and Resource wiring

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

## Prime components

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
]);
```

## Callout

```php
use Filament\Schemas\Components\Callout;
use Filament\Support\Icons\Heroicon;

Callout::make('This order is locked')          // first arg is the HEADING
    ->description('Unlock it from the payments tab before editing line items.')
    ->warning()                                 // success() | warning() | danger() | info()
    ->icon(Heroicon::OutlinedLockClosed)        // optional; the status sets a sensible default
    ->columnSpanFull();
```

## Infolist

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

## One-off ViewEntry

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

## Reusable entry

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

## Reusable entry view and usage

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
