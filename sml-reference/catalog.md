# Catalog

`catalog.yml` (the catalog file) is the control file for a SML
repository. It contains all repository-level definitions, such as the
repository name and settings for building aggregates. Each repository
must contain a file called `catalog.yml` at the root level.

Sample `catalog` file:

```yaml
unique_name: sml-models
object_type: catalog
label: SML Model Library
version: 1.0
aggressive_agg_promotion: false
build_speculative_aggs: false
hidden_models:
  - Supply Model
  - Sales Model
```

Sample `catalog` file whose aggregates are Snowflake dynamic tables
(v1.11 and later):

```yaml
unique_name: sml-models
object_type: catalog
label: SML Model Library
version: "1.11"
aggressive_agg_promotion: false
build_speculative_aggs: false
alternate_agg_format: dynamic
dynamic_refresh_mode: incremental
dynamic_target_lag: 12 hours
```

# Entitity Relationships

```mermaid
classDiagram
    class Catalog{
      String unique_name
      const object_type
      String label
      String version
      Boolean aggressive_agg_promotion
      Boolean build_speculative_aggs
      Object dataset_properties
      Array~String hidden_models
      String description
      String alternate_agg_format
      String dynamic_refresh_mode
      String dynamic_target_lag
    }
```

# Catalog Properties

## unique_name

- **Type:** string
- **Required:** Y

The name of the repository. This must be unique across all repositories
and subrepositories.

## object_type

- **Type:** const
- **Required:** Y

The type of object defined by the file. For `catalog.yml`, this must be
`catalog`.

## label

- **Type:** string
- **Required:** Y

The name of the repository, as it appears in the consumption tool. This value does
not need to be unique.

## version

- **Type:** string or number
- **Required:** Y

The version of SML being used, in `"major.minor"` format. For example:
`version: "1.10"`.

From v1.10, write the version as a string, with quotation marks. YAML
reads the number `1.10` as `1.1`, so `version: 1.10` without quotation
marks means version 1.1.

For versions up to 1.9, you can still use a number, such as
`version: 1.9`. Existing catalogs with a numeric version do not need
any changes.

## hidden_models

- **Type:** array<string>
- **Required:** Y
- **Added in** v1.2
- **Use case:** When deploying a composite model the referenced component models may not need to be accessible as separate models.

A list of the models that will be excluded from the deploy. Cannot reference composite models, only regular models.

## aggressive_agg_promotion

- **Type:** boolean
- **Required:** Y

Enables/disables aggressive aggregate promotion for the repository. When
enabled, all aggregates referenced by a query are considered for
promotion, regardless of whether a join to other non-preferred or
non-aggregate datasets was required.

Supported values:

- `true`
- `false`

## build_speculative_aggs

- **Type:** boolean
- **Required:** Y

Enables/disables speculative aggregates for the repository.

When enabled, the query engine automatically creates aggregate tables
that it anticipates being useful based on your models. These are
intended to improve the performance of queries from client BI tools
faster than with demand-defined aggregates alone.

**Note:** Speculative aggregates are also called prediction-defined aggregates.

Supported values:

- `true`
- `false`

## dataset_properties

- **Type:** object
- **Required:** N

Defines dataset properties to use within the repository.

Supported properties:

- `allow_aggregates`: Boolean, optional. Enables the query engine to
  create aggregates for datasets in the repository.
- `allow_local_aggs`: Boolean, optional. Enables local aggregation for
  datasets in the repository.
- `allow_preferred_aggs`: Boolean, optional. Allow aggregates to be built
  in preferred storage.

Specify the `unique_name` of the dataset followed by the properties and
values you want to set for it at the repository level. For example:

    dataset1:
        allow_aggregates: true

**Note:** Datasets are typically defined at the repository level, in
`catalog.yml`; however, datasets used by a specific model (typically
fact datasets) can be defined within the model itself.

## description

- **Type:** string
- **Required:** N
- **Added in** v1.6

A description of the catalog.

Supported values:

- String (optional)

## alternate_agg_format

- **Type:** string
- **Required:** N
- **Added in** v1.11

The format of the aggregates built for the repository. When omitted,
the query engine builds standard aggregate tables and rebuilds them
itself.

Supported values:

- `dynamic`: the query engine creates the repository's aggregates as
  Snowflake dynamic tables. Snowflake refreshes each table itself, as
  set by `dynamic_refresh_mode` and `dynamic_target_lag`, instead of
  the query engine rebuilding it.

The format applies only when the AtScale engine has dynamic table
aggregates turned on. Otherwise, the repository keeps standard
aggregates and the engine logs a warning for the project. Only
Snowflake connections support dynamic tables; the engine logs a
warning that names any other connection the repository uses.

`alternate_agg_format: dynamic` cannot be combined with
`aggregate_store`. A catalog with a preferred aggregate store keeps
standard aggregates, so the combination is a validation error:

```
alternate_agg_format: dynamic cannot be combined with aggregate_store. Remove one of them: a catalog with a preferred aggregate store keeps standard aggregates.
```

Dynamic tables are refreshed by Snowflake, so the incremental build
settings of the repository's datasets do not apply to them. When
`alternate_agg_format` is `dynamic`, each dataset that sets `immutable`
or `incremental` gets a validation warning that the settings are
ignored:

```
Dataset "<dataset>" sets immutable or incremental, which the catalog's dynamic table aggregates ignore: the data platform refreshes them itself.
```

For the same reason, partitions do not apply either: dynamic tables are
built without partition keys. When `alternate_agg_format` is `dynamic`,
each model that sets `partitions` gets a validation warning:

```
Model "<model>" sets partitions, which the catalog's dynamic table aggregates ignore: dynamic tables are built without partition keys.
```

## dynamic_refresh_mode

- **Type:** string
- **Required:** N
- **Added in** v1.11

The refresh mode of the repository's dynamic table aggregates. The
value is passed to Snowflake unchanged as the table's `REFRESH_MODE`.

Supported values:

- `auto`
- `adaptive`
- `incremental`
- `full`

When omitted, the AtScale engine's default refresh mode applies. That
default is an engine setting; out of the box it is `auto`.

Takes effect only together with `alternate_agg_format: dynamic`. Without
it, the property gets a validation warning that it has no effect.

## dynamic_target_lag

- **Type:** string
- **Required:** N
- **Added in** v1.11

The target lag of the repository's dynamic table aggregates: how far
behind its source data Snowflake lets each table fall before refreshing
it.

The value is a whole number from 1 to 99,999, a space, and a time
unit: `minute`, `hour` or `day`, singular or plural. For example:
`30 minutes`, `1 hour`, `12 hours`, `7 days`.

Seconds are not supported: Snowflake's minimum target lag is 1 minute.
Write a lag such as 90 seconds as `2 minutes` instead.

When omitted, the AtScale engine's default target lag applies. That
default is an engine setting; out of the box it is `24 hours`.

Takes effect only together with `alternate_agg_format: dynamic`. Without
it, the property gets a validation warning that it has no effect:

```
dynamic_refresh_mode and dynamic_target_lag have no effect without alternate_agg_format: dynamic.
```

## Version requirement for dynamic table properties

`alternate_agg_format`, `dynamic_refresh_mode` and
`dynamic_target_lag` require `version: "1.11"` or later in
`catalog.yml`. In a catalog with an earlier version, each of them is a
validation error, for example:

```
Property with path: "alternate_agg_format" was introduced in version "1.11"
```
