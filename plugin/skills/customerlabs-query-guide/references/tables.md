# Table reference

`list_tables` reports `available` for each name. All seven are available in production. The test environment has five plain tables. Its two unavailable names have no columns or examples in `describe_table`.

Use `describe_table` for the full column list and example queries for this session. For a column with a visible twin, masked sessions see the name ending in `_masked` and unmasked sessions see the original. The six time-based names take both `start_date` and `end_date` as tool arguments.

## `staging_events`

Event records. The date range uses `cl_triggered_ts` (TIMESTAMP). Both environments expose `event_name`, `user_id`, `message_id`, `session_id` and `page_link` in both modes. Production also exposes `utm_params`.

`user_traits` and `external_ids` have masked twins. `event_json` is unmasked only: a masked session has no event JSON column. The traits and identifiers, including their twins, are strings in production and repeated records in the test environment. Use the day-count example for test data. The JSON example for this table expects traits that can be read as JSON.

## `staging_ats_events`

Production only. This view of ATS events is unavailable in the test environment. It uses the same columns and types as production `staging_events`, including `message_id` in both modes. The date range uses `cl_triggered_ts` (TIMESTAMP). `user_traits` and `external_ids` have masked twins. `event_json` is unmasked only.

## `summary_events`

In production this view combines event records from `staging_events` and `staging_ats_events`. The date range uses `cl_triggered_ts` (TIMESTAMP). Both environments expose `event_name`, `workflow_id`, `message_id`, `event_source` and `event_from`. This table has no workflow status column.

`user_traits` and `external_ids` have masked twins. `event_json` is unmasked only. Traits and identifiers have the same types as on `staging_events`. Use the day-count example for test data. The JSON example for this table expects identifiers that can be read as JSON.

## `summary_source`

Source and workflow processing records. The date range uses `cl_triggered_ts` (TIMESTAMP). Both modes expose `source_id`, `source_message_id`, `message_id`, `event_name` and the integer `log_status`.

Production also exposes `workflow_id` and `step_name`. Its `source_data_in` and `workflow_data_out` have masked twins. `event_json` and `source_data_out` are unmasked only. The test table has no masked twins. Workflow step configuration is excluded in both modes.

## `summary_destination_logs`

Destination delivery records. The date range uses `cl_triggered_ts` (TIMESTAMP). Both environments expose `destination_id`, `event_name`, `transformed_event_name`, `processed_at` and `status`.

In production, both modes expose `message_id`, `cl_error_type` and `cl_error_code`. Only unmasked sessions expose `error_message` (STRING) and `cl_error_message` (JSON). Neither has a masked twin. The test table has no message ID or destination error fields.

Production `event_data` has a visible masked twin. The test table has no masked twins. Both modes exclude request payloads, including the masked copy.

## `data_taxonomy`

Taxonomy entries. This table has no date column and no masked twins. For a taxonomy-only query or sample, omit both dates. If a valid pair is supplied, the query tools report the dates with `range_applied` set to false because no date range is applied. `list_events` accepts no date arguments.

The test table exposes `attribute_name`, `attribute_type`, `description`, `taxonomy_type`, `attribute_group` and `action_required`. Query these fields directly for attribute questions.

Production also exposes `event_name`, `event_source`, `event_from`, `unique_id` and `updated_at`. `list_events` refuses in the test environment because its taxonomy has no `event_name`.

## `aggregated_events_count`

Production only. This table of precomputed counts is unavailable in the test environment. The date range uses `aggregated_timestamp` (TIMESTAMP), the daily partition column. Sum `event_count` for the number of events. A row can represent many events.

Its nine columns are `event_name`, `event_source`, `event_from`, `aggregated_timestamp`, `event_count`, `source_table`, `period_start`, `period_end` and `updated_at`. It has no masked twins.
