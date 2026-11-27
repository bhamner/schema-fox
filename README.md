<img alt="Schema Fox" src="schemafox.png" width="150">

# Schema Fox

An experimental Laravel package that generates HTML forms directly from a model's database schema.

Add a trait to an Eloquent model and Schema Fox will inspect its table structure, determine the appropriate input types, and build a create or edit form without requiring you to define every field yourself.

[![Build status](https://img.shields.io/github/actions/workflow/status/bhamner/schema-fox/tests.yml?branch=main&label=build)](https://github.com/bhamner/schema-fox/actions/workflows/tests.yml)
[![Packagist version](https://img.shields.io/packagist/v/bhamner/schema-fox.svg)](https://packagist.org/packages/bhamner/schema-fox)
[![PHP compatibility](https://img.shields.io/packagist/php-v/bhamner/schema-fox.svg)](https://packagist.org/packages/bhamner/schema-fox)
[![License](https://img.shields.io/packagist/l/bhamner/schema-fox.svg)](LICENSE)

## Why This Package?

One thing I've never particularly enjoyed about building CRUD applications is writing the same information in multiple places.

I've already defined my column types, lengths, foreign keys, and constraints in a database migration. Then I turn around and write a form that describes much of that same information again.

I wanted to see how much of that work could be automated using what the database already knows about the data.

Schema Fox started as an experiment to see if I could generate a usable form directly from a database schema without having to define a single form field.

It's not intended to replace every form in an application. Some forms need a carefully designed user experience, and there are things a database schema simply can't tell us. But for internal tools, administrative interfaces, and basic CRUD operations, there's a lot of repetitive work that could potentially be avoided.

## What Does It Look Like?

Say you're building a simple product management application. You have a products table with a name, description, price, category, status, and a few other attributes.

Normally, you would write a migration, create a model, and then manually build a form with the appropriate input for each field.

With Schema Fox, the migration already contains much of the information needed to build that form.

### Database Migration

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name', 150);
    $table->text('description')->nullable();
    $table->decimal('price', 10, 2);
    $table->unsignedInteger('quantity')->default(0);
    $table->unsignedInteger('category_id');
    $table->enum('status', ['draft', 'active', 'archived']);
    $table->boolean('featured')->default(false);
    $table->date('available_at')->nullable();
    $table->timestamps();

    $table->foreign('category_id')
        ->references('id')
        ->on('categories');
});
```

This example assumes an existing `categories` table with a matching unsigned integer primary key and a `name` column.

### Eloquent Model

Add the `SchemaFox` trait to the model.

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Bhamner\SchemaFox\SchemaFox;

class Product extends Model
{
    use SchemaFox;
}
```

### Blade Template

Render the form wherever you need it.

```blade
{!! \App\Models\Product::buildForm(
    url: route('products.store')
) !!}
```

### Generated Form

![Schema and Blade side by side with the generated form](docs/images/example.jpg)

Schema Fox determines which inputs to use based on the table structure.

The description becomes a textarea, numeric columns become number inputs, the category becomes a dropdown populated from the related table, the status becomes a dropdown based on the enum values, and the featured column becomes a checkbox.

There's no separate form definition to maintain.

## When Would I Use This?

I wouldn't use an automatically generated form for every part of an application. A customer-facing checkout page, for example, needs more consideration than its underlying database structure can provide.

But there are plenty of situations where a generated form could be useful:

- Internal administrative tools.
- Back-office applications.
- Data management interfaces.
- Application prototypes.
- Basic create and update operations.
- Development and testing utilities.

The idea is to avoid spending time building forms from scratch when a straightforward interface is all you need.

## Features

- **Automatic form generation** — Build create and edit forms from an Eloquent model's table schema.
- **Input type detection** — Choose HTML inputs based on column types, names, and constraints.
- **Foreign key support** — Populate dropdowns using records from related `int` / `integer` foreign keys.
- **Enum and set support** — Generate dropdowns and checkbox groups from allowed database values.
- **Numeric constraints** — Apply input boundaries based on database column types.
- **Existing values** — Populate edit forms using model attributes.
- **Validation redirects** — Use Laravel's old input when available.
- **Hidden attributes** — Exclude attributes defined in the model's `$hidden` property.
- **Schema caching** — Avoid repeatedly querying the database for the same table metadata.
- **CSRF protection** — Include Laravel's CSRF token in generated forms.
- **HTML escaping** — Escape generated labels, values, and other dynamic content.
- **Framework-independent markup** — Generate plain HTML without requiring Bootstrap, Tailwind, or another CSS framework.

## Requirements

- PHP 8.1 or newer
- Laravel 10, 11, 12, or 13
- MySQL or MariaDB

| Laravel Version | Support |
| --- | --- |
| 10.x | Supported |
| 11.x | Supported |
| 12.x | Supported |
| 13.x | Supported |
| 9.x and earlier | Not supported |

Schema Fox uses MySQL's `information_schema` to inspect table metadata and column definitions.

PostgreSQL and SQLite are not currently supported.

See [composer.json](composer.json) for the exact dependency requirements.

## Installation

Add the GitHub repository to your application's `composer.json`:

```json
"repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/bhamner/schema-fox"
    }
]
```

Then install the package using Composer:

```bash
composer require bhamner/schema-fox:dev-main
```

## Usage

### Setting Up a Model

Add the `SchemaFox` trait to any Eloquent model that you want to generate forms for.

```php
use Illuminate\Database\Eloquent\Model;
use Bhamner\SchemaFox\SchemaFox;

class Product extends Model
{
    use SchemaFox;
}
```

Schema Fox uses the model's database connection and table to determine which columns are available and how they should be represented in a form.

### Creating Records

To generate a form for creating a new record, call `buildForm()` with the URL that should receive the submission.

```blade
{!! \App\Models\Product::buildForm(
    url: route('products.store'),
    values: null,
    method: 'post',
    files: false
) !!}
```

When `values` is `null`, Schema Fox uses Laravel's old input if it is available. Otherwise, the fields are empty.

This is useful when a form submission fails validation and Laravel redirects the user back to the form.

### Updating Records

To generate an edit form, pass the existing model attributes to `buildForm()`.

```blade
{!! \App\Models\Product::buildForm(
    url: route('products.update', $product),
    values: $product->toArray(),
    method: 'put'
) !!}
```

Schema Fox uses the supplied values to populate the generated inputs.

Laravel-style method spoofing is handled automatically. Forms using `put`, `patch`, or `delete` are submitted using POST with a hidden `_method` field.

### File Uploads

If your form includes file inputs, set `files` to `true`.

```blade
{!! \App\Models\Product::buildForm(
    url: route('products.store'),
    files: true
) !!}
```

This adds the `multipart/form-data` encoding required for file uploads.

Schema Fox generates the input, but handling, validating, and storing the uploaded file remains the responsibility of your application.

## How Input Types Are Determined

Schema Fox looks at both the database column type and, where appropriate, the column name.

Column types tell us quite a bit about the data, but they don't always tell us how the data should be presented. An email address and a password might both be stored as a `varchar`, even though they should use different HTML inputs.

Column names help make that distinction.

| Database Column | Generated Input |
| --- | --- |
| `int` / `integer` primary key | Hidden input |
| Integer or numeric column | Number input with type-appropriate min/max values |
| `int` / `integer` foreign key | Select populated from related records |
| `tinyint(1)` | Checkbox |
| `varchar`, `char`, `text` | Input determined partly by column name |
| Long text | Textarea |
| `enum` | Select with allowed values |
| `set` | Checkbox group |
| Date | Date input |
| Time | Time input |
| Datetime / timestamp | Datetime-local input |
| Blob or binary column | File input |
| Unrecognized type | Text input |

Laravel's `$table->id()` and `foreignId()` columns are `bigint`. Those currently map to number inputs rather than a hidden primary key or a related-record select. The example above uses `unsignedInteger` for `category_id` so the foreign-key dropdown path applies.

Text columns can receive more specific inputs when their names suggest a particular purpose.

For example:

| Column Name | Generated Input |
| --- | --- |
| `email` | Email input |
| `password` | Password input |
| `url` | URL input |
| `image` | File input |
| `logo` | File input |
| `photo` | File input |

Text columns with a maximum length greater than 300 characters, along with medium and long text columns, can be represented as textareas.

This approach won't be appropriate for every possible column, but it provides a useful starting point without requiring a separate field configuration.

### Excluded Columns

Some columns generally shouldn't be editable through a form.

Schema Fox automatically excludes Laravel's standard timestamp and soft-delete columns:

- `created_at`
- `updated_at`
- `deleted_at`

Attributes listed in the model's `$hidden` property are also excluded.

```php
class Product extends Model
{
    use SchemaFox;

    protected $hidden = [
        'internal_reference',
        'supplier_cost',
    ];
}
```

Hidden attributes affect which fields are generated. They should not be treated as a substitute for authorization or server-side validation.

## Foreign Key Relationships

Foreign keys are probably one of the more useful parts of generating a form from the database rather than simply inspecting a model's attributes.

If a products table has a foreign key referencing a categories table, Schema Fox can use that relationship to generate a dropdown containing the available categories.

By default, it uses the related table's `name` column as the display label.

If your related tables use a different display column, you can override it on the model.

```php
class Product extends Model
{
    use SchemaFox;

    public string $schemaFoxDisplayColumn = 'title';
}
```

The generated dropdown uses the related record's ID as the value and the configured display column as its label.

There are a few intentional limitations:

- A dropdown loads a maximum of 500 related records.
- Records are ordered by the display column.
- Soft-deleted records are excluded when the related table contains a `deleted_at` column.

For larger datasets, a searchable or paginated input would generally be more appropriate than loading every record into a dropdown.

## Working With Individual Inputs

You don't necessarily have to use the entire generated form.

Schema Fox also exposes the schema metadata and mapped inputs if you want more control over how they are used.

```php
$map = Product::getMap();

$inputs = Product::getInputs($values);
```

`getMap()` returns column metadata obtained from the database.

`getInputs()` returns mapped column objects containing the generated input HTML through their `input` property.

This gives you access to the individual inputs if you want to build your own layout instead of rendering the complete form.

## Schema Caching

A database schema doesn't normally change during a request, so there's no reason to inspect the same table every time a form is generated.

Schema Fox caches schema metadata in memory using the database connection, database name, and table name.

If you change the schema during testing or within a long-running process, you can clear the cached metadata:

```php
Product::clearSchemaCache();
```

This is particularly useful in tests that create or modify tables.

## Styling

Schema Fox generates plain HTML and doesn't require a particular CSS framework.

I wanted to keep form generation separate from the visual design of the application. You might be using Bootstrap, Tailwind, your own stylesheet, or something else entirely.

How the generated inputs look and how they fit into your application are up to you.

## Validation and Persistence

One important distinction is that Schema Fox generates the form, not the application logic behind it.

While a database schema can tell us that a column is a string with a maximum length of 150 characters, it can't necessarily tell us what makes a value valid in the context of your application.

It also doesn't know who should be allowed to change a particular record or what should happen after that record is saved.

Your application is still responsible for:

- Request validation.
- Authorization.
- Mass assignment protection.
- Creating and updating records.
- Handling file uploads.
- Business rules and side effects.

Continue using Laravel controllers, Form Requests, policies, and models the way you normally would.

The goal is to remove repetitive form markup, not to replace Laravel's application architecture.

## Security

Generating HTML from database metadata introduces a few things that need to be handled carefully.

Schema Fox escapes generated labels, attribute values, comments, option labels, and validation messages using `htmlspecialchars`.

Schema queries use parameter binding, and table and schema identifiers are restricted to letters, numbers, and underscores.

Generated forms include Laravel's CSRF token, and password inputs are never prepopulated.

The Blade examples use `{!! !!}` because the package generates its own HTML and escapes its dynamic content. You should still provide trusted form URLs rather than passing arbitrary user-controlled content into the form builder.

There are also security considerations that remain the responsibility of the application.

### Authorization

A generated input doesn't mean the user should be allowed to modify the corresponding value.

Make sure users are authorized to view and submit the form, and validate submitted attributes before saving them.

Hidden primary keys and foreign key dropdowns are not access-control mechanisms.

### File Uploads

Schema Fox can generate a file input, but it doesn't determine which files are safe to accept.

Your application should validate file types and sizes and control where uploaded files are stored.

### Database Metadata

Methods such as `getMap()` expose information about your database structure.

Avoid exposing raw schema metadata to untrusted clients.

## Limitations

There are things a database schema simply cannot tell us, and I don't want to pretend otherwise.

Some forms depend on application state, user permissions, conditional logic, or workflows that have little to do with the underlying table structure.

The current limitations include:

- Only MySQL and MariaDB are supported.
- Generated markup is plain HTML.
- Input selection is based on database metadata and column naming conventions.
- Hidden primary keys and foreign-key selects are implemented for `int` / `integer` columns; `bigint` columns (including Laravel `id()` / `foreignId()`) currently render as number inputs.
- Foreign key dropdowns are limited to 500 records.
- Related tables need a suitable display column; if the configured column is missing, Schema Fox falls back to the referenced key column.
- Schema metadata is cached in-process until the cache is cleared or the process ends.
- Complex application-specific forms still need to be built manually.
- Validation, authorization, and persistence are handled by the host application.

Schema Fox is intended to simplify straightforward forms rather than become a universal form-building framework.

## Project Status

Schema Fox is an experimental package.

I originally built it to explore whether database schema introspection could eliminate much of the repetitive work involved in building CRUD forms.

The core functionality is implemented, but I don't consider it a replacement for a mature form-building library. The API may change as I continue experimenting with the idea.

If you decide to use it in an application, review the generated output and make sure it meets your validation, security, and usability requirements.

## Development

Clone the repository:

```bash
git clone https://github.com/bhamner/schema-fox.git

cd schema-fox
```

Install the dependencies:

```bash
composer install
```

Run the test suite:

```bash
composer test
```

## Contributing

Suggestions, bug reports, and pull requests are welcome.

I'm particularly interested in hearing about situations where generating forms from database metadata is useful, as well as cases where the current approach falls short.

If you encounter an issue, please include your Laravel version, database version, and a small example of the schema that produces the problem.

## License

Schema Fox is licensed under the [GPL-3.0-only license](LICENSE).