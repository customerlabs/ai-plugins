# Table reference

`list_tables` reports `available` for each name. An unavailable name has no columns or examples in `describe_table`.

Use `describe_table` for the full column list and example queries for this session. For a column with a visible twin, masked sessions see the name ending in `_masked` and unmasked sessions see the original. The five time-based names take both `start_date` and `end_date` as tool arguments.

## `staging_events`

Every event except segment activity. Use this table for event analysis. The date range uses `cl_triggered_ts` (TIMESTAMP). Both modes expose `event_name`, `user_id`, `message_id`, `session_id`, `page_link` and `utm_params`.

`user_traits` and `external_ids` have masked twins. `event_json` is unmasked only: a masked session has no event JSON column. Check the types `describe_table` reports for the traits and identifiers before reading them as JSON.

## `staging_ats_events`

ATS (added to segment) events only: `added_to_segment` and `removed_from_segment`. CustomerLabs creates one for each user who enters or leaves an audience when it is built or refreshed. `event_attributes` holds `segment_name` and `segment_id`. Use it only when the user asks about segment changes. It has the same columns and types as `staging_events`, including `message_id` in both modes. The date range uses `cl_triggered_ts` (TIMESTAMP). `user_traits` and `external_ids` have masked twins. `event_json` is unmasked only.

## `summary_events`

Combines event records from `staging_events` and `staging_ats_events`, so each query also reads all segment activity. Use `staging_events` instead unless the user asks about segment activity or for the overall total of all events. The date range uses `cl_triggered_ts` (TIMESTAMP). Both modes expose `event_name`, `workflow_id`, `message_id`, `event_source` and `event_from`. This table has no workflow status column.

`user_traits` and `external_ids` have masked twins. `event_json` is unmasked only. Traits and identifiers have the same types as on `staging_events`.

## `summary_source`

Source and workflow processing records. The date range uses `cl_triggered_ts` (TIMESTAMP). Both modes expose `source_id`, `source_message_id`, `message_id`, `event_name`, `workflow_id`, `step_name` and the integer `log_status`.

`source_data_in` and `workflow_data_out` have masked twins. `event_json` and `source_data_out` are unmasked only. Workflow step configuration is excluded in both modes.

## `summary_destination_logs`

Destination delivery records. The date range uses `cl_triggered_ts` (TIMESTAMP). Both modes expose `destination_id`, `event_name`, `transformed_event_name`, `processed_at` and `status`, and both modes expose `message_id`, `cl_error_type` and `cl_error_code`.

Only unmasked sessions expose `error_message` (STRING) and `cl_error_message` (JSON). Neither has a masked twin. `event_data` has a visible masked twin. Both modes exclude request payloads, including the masked copy.

## `data_taxonomy`

Taxonomy entries. This table has no date column and no masked twins. For a taxonomy-only query or sample, omit both dates. If a valid pair is supplied, the query tools report the dates with `range_applied` set to false because no date range is applied. `list_events` reads this table when it is called without dates.

It exposes `attribute_name`, `attribute_type`, `description`, `taxonomy_type`, `attribute_group`, `action_required`, `event_name`, `event_source`, `event_from`, `unique_id` and `updated_at`. Query these fields directly for attribute questions.
