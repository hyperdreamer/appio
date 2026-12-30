# Configurable database location and history export — design

- **Topic:** `configurable-db-location-and-export`
- **Run:** `pm-run-20261229-105636-613c7839`
- **Date:** 2026-12-29
- **Status:** revision 41 — normative design repaired for journal-before-public-link identity binding and deterministic prior-inode rollback; fresh independent review pending
- **Approved baseline:** original design digest `1b75122a004663f7b6203c23a14d24abed72dd4964f6e48beff17160a349e448` at `e432a83ba74b7489af58671cd7255568ebb50ca0`
- **Intent:** each database can use a remembered path, `--db` stays per-launch, and complete export/move preserves every retired database family for late external commits.

## 1. Goals and governing invariants

The console history database and system collector database each have an independent remembered path. A console `--db` value remains a one-launch override. Export produces one complete, independently usable SQLite database file.

The following invariants are normative.

1. A move never asks SQLite to create a missing source or destination. Recovery classifies durable records and filesystem identities first. First-use creation is an explicit OS operation using `O_CREAT|O_EXCL|O_NOFOLLOW` before SQLite opens the existing file.
2. Every transaction, migration, backup, guard, validation, console export and root export SQLite connection uses an admitted file descriptor retained through connection close. The descriptor identity is the transaction proof. `open_database_fd` opens the final component with `O_NOFOLLOW|O_CLOEXEC`, without `O_CREAT`, and validates file type, owner, mode, link count, parent identity, and `(dev, ino)`. SQLite connects through `/proc/self/fd/<fd>?mode=ro` or `mode=rw`. `PRAGMA database_list` is informational resolved-path evidence and is not required to echo the descriptor URI.

Steady-state `AppIoStore`, managed-source and daemon connections retain their existing path-based APIs under the instance or service lifetime lock after explicit first-use handling. They are not used for migration, copy, guard, verification or export. A console move holds exclusive instance admission and a system move stops the daemon before retirement, so no cooperating live writer overlaps the move. The design does not claim that an already-open steady-state connection remains bound to its original inode if its public path is replaced by the same owner or a privileged actor outside this move protocol. Such same-owner filesystem mutation is outside the feature threat model.
3. A move has one authoritative `BEGIN IMMEDIATE` guard on the existing source and a separate descriptor-bound read-only backup connection. Export takes no source writer guard.
4. A prepared copy is not published. One explicit `publish_verified` call performs no-replace publication and records the durable result.
5. Retired database history is never unlinked. The main file and any recorded SQLite sidecars move to a durable retained family whose names preserve the SQLite suffix relationship.
6. The filesystem-only retention reconciler cannot publish receipts, remove a transaction, clear a witness, edit settings, or change service state. It runs only after the owning record reaches console `CONFIG_WRITTEN` or system `DURABLE` through a durable journal replacement.
7. The console owner publishes `RetentionReceiptV1` before operation-bound record removal. The system owner retains its DURABLE journal and witness through retention, receipt publication, service startup when applicable, and path verification. It publishes `SystemCompletionReceiptV1` before operation-bound record removal, then removes the witness.
8. A system service that was initially `inactive` or `failed` stays stopped. Its completion may have `reported_database_path: null`. Only a service that was `active` before the operation is started for completion verification.
9. Configured and daemon-reported paths are separate facts. Status is bound to the existing caller request and its operation ID. There is no mutable latest-result pointer.
10. Setup helper argv stays fixed. `SetupClient` keeps the one-argument `launch(argv)` seam. Production `_launch_helper(argv)` chooses a 900-second timeout for `set-database`, `export-history`, and `disable` without adding argv parameters.
11. Pure argument syntax is validated before NSS or filesystem access. Authenticated filesystem and namespace checks follow caller identity establishment and precede mutation.
12. Existing schema-1 sources are migrated only in the private copy. Complete schema-2 semantic validation includes file-hour state, sampler checkpoints, and handover state.

The feature is not implemented in this worktree. The acceptance contracts below describe future implementation evidence and do not claim that future APIs or tests currently pass.

## 2. Baseline and compatibility facts

The implementation baseline is `02ecc673feb6f8336d726679988e10e3d91c4659`.

- `src/appio/schema.py` declares schema version 2 and the 27 application tables `boot`, `app`, `launch`, `sample`, `sample_coverage`, `sample_dev`, `path`, `path_alias`, `file_sample`, `file_coverage`, `file_hour_state`, `sampler_checkpoint`, `file_overflow_unknown`, `boot_file_overflow_unknown`, `collector_epoch`, `collector_interval`, `handover`, `clock_map`, `rollup_app`, `rollup_dev`, `app_boot_total`, `app_boot_dev_total`, `app_boot_file_total`, `app_boot_file_coverage`, `app_lifetime_total`, `gap`, and `store_diagnostic`.
- `migrations.validate_schema(connection)` returns `None` on success and raises on failure. It does not return a schema or table inventory.
- The console database default is `$XDG_DATA_HOME/appio/history.db` when `XDG_DATA_HOME` is non-empty, otherwise `~/.local/share/appio/history.db`. Its setting is `$XDG_CONFIG_HOME/appio/settings.json`, otherwise `~/.config/appio/settings.json`. `--db` remains a one-launch override.
- The system database default is `/var/lib/appio/iod.db` when `APPIO_DATABASE_PATH` is absent or empty.
- The console opens its database through the bootstrap `AppIoStore`, primary managed local source, and local collector. Production startup must pass one resolved path to all three.
- `--once`, `run_legacy_once(args)`, and `run_interactive(args)` are compatibility seams. Keep Qt, setup-client, and helper imports outside the `--once` path. Direct composition callers retain their existing argument shape.
- `src/appio/history_export.py` already uses online backup, root staging, `O_TMPFILE`, caller ownership, fsync, generated non-replacing publication, and an `ExportResult` carrying `path`, `boot_id`, `iod_epoch`, `seq`, and `cutoff_mono_ns`.
- `disable` already prepares an export, stops the service, verifies shutdown, publishes the caller-owned output, and passes the existing `ExportResult` into `CollectorCoordinator.accept_export`. Preserve that flow.
- `setup_client.py` rejects unknown response fields. New response decoding must retain exact-schema admission.
- `data/systemd/appio-iod.service` uses `ProtectSystem=strict` and currently grants writes to `/var/lib/appio` and `/run/appio`.

## 3. Shared schema section

This is the single schema inventory for the companion specification. It exactly mirrors the version-1 record, receipt, request, and result schemas in the current design's exact record-and-writer contract. Later sections use these names and fields. They must not introduce alternate record classes, aliases, fields, or wire keys.

```text
FileIdentity = {dev:u64, ino:u64, uid:u32, gid:u32, mode:u32, nlink:u64, size:u64}
DirectoryIdentity = {dev:u64, ino:u64, uid:u32, gid:u32, mode:u32}
TempSidecar = {suffix:"-wal"|"-shm"|"-journal", identity:FileIdentity|null}
RetiredEntry = {suffix:""|"-wal"|"-shm"|"-journal", original:absolute_path,
                retired:absolute_path, retained:absolute_path, identity:FileIdentity}
Verification = {integrity:"ok", foreign_key_violations:0, schema_version:2,
                application_id:u64, table_counts:TableCount[], semantic_rows:u64}
Replacement = null | {stage:"PREPARED"|"PUBLISHED", old_identity:FileIdentity,
                      new_temp_identity:FileIdentity, backup_name:basename}
Retention = null | {state:"PREPARED"|"COMPLETE", entries:RetiredEntry[],
                    receipt_name:basename|null, receipt_identity:FileIdentity|null}
DurableWitness = {schema:1, operation_id:lowercase_hex32,
                  destination:absolute_path, destination_identity:FileIdentity,
                  namespace_sha256:lowercase_hex64, dropin_sha256:lowercase_hex64,
                  boot_id:uuid36, nonce:lowercase_hex32}
RetentionReceiptV1 = {schema:1, operation_id:lowercase_hex32, owner_uid:u32,
                      source:absolute_path, destination:absolute_path,
                      source_identity:FileIdentity, destination_identity:FileIdentity,
                      settings_path:absolute_path|null, settings_generation:u64|null,
                      service_active_state:"active"|"inactive"|"failed"|null,
                      effective_namespace_sha256:lowercase_hex64|null,
                      entries:RetiredEntry[]}
SystemCompletionReceiptV1 = {schema:1, operation_id:lowercase_hex32, owner_uid:0,
                            destination:absolute_path, namespace_sha256:lowercase_hex64,
                            retention_receipt_identity:FileIdentity,
                            service_was_active:boolean,
                            service_active_state:"active"|"inactive"|"failed",
                            reported_database_path:absolute_path|null, verified_at_utc_ns:u64,
                            state:"VERIFIED"}
RecordRemoval = "NOT_REMOVED" | "VISIBLE_UNPROVEN" | "REMOVED_DURABLE"
TableCount = {name:string, count:u64}
CopyReceipt = {operation_id:lowercase_hex32, source:absolute_path, destination:absolute_path,
               source_identity:FileIdentity, source_parent:DirectoryIdentity,
               destination_parent:DirectoryIdentity, schema_from:1|2, schema_to:2,
               application_id:u64, table_counts:TableCount[], verification:Verification,
               temp_identity:FileIdentity, published_identity:FileIdentity|null}
ExportReceipt = {operation_id:lowercase_hex32, source:absolute_path, source_identity:FileIdentity,
                 source_parent:DirectoryIdentity, destination_parent:DirectoryIdentity,
                 staging_identity:FileIdentity, schema_version:2, application_id:u64,
                 table_counts:TableCount[], verification:Verification, published_identity:FileIdentity|null}
RootExportIntentV1 = {schema:1, operation_id:lowercase_hex32, caller_uid:u32,
                      source:absolute_path, source_identity:FileIdentity,
                      destination:absolute_path, staging_identity:FileIdentity,
                      boot_id:string|null, iod_epoch:u64|null, seq:u64|null,
                      cutoff_mono_ns:u64|null, verification:Verification, state:"PREPARED"}
RootExportReceiptV1 = {schema:1, operation_id:lowercase_hex32, caller_uid:u32,
                       source:absolute_path, source_identity:FileIdentity,
                       destination:absolute_path, published_identity:FileIdentity,
                       boot_id:string|null, iod_epoch:u64|null, seq:u64|null,
                       cutoff_mono_ns:u64|null, verification:Verification, state:"PUBLISHED"}
RootExportWriter.write_intent(intent:RootExportIntentV1) -> RecordDurability
RootExportWriter.publish_receipt(receipt:RootExportReceiptV1) -> RecordDurability
RootExportWriter.remove_intent(operation_id:lowercase_hex32,
                                expected_identity:FileIdentity,
                                receipt_identity:FileIdentity) -> RecordRemoval
SetupRequestV1 = {schema:1, operation_id:lowercase_hex32, caller_uid:u32,
                  verb:"set-database"|"export-history"|"disable",
                  destination:absolute_path|null, created_at_utc_ns:u64}
ServiceSummaryState = "unknown"|"off"|"enabled, not answering"|"on, answering"|
                       "on, needs activation"|"delegation present, accounting inactive"|
                       "not delegated"
DatabaseOperationState = "applied"|"applied_not_running"|"unchanged"|"repair"|
                         "source_in_use"|"holder_scan_unknown"|"service_stop_failed"|
                         "service_state_indeterminate"|"source_missing"|"source_not_a_database"|
                         "database_in_use"|"destination_exists"|"temporary_conflict"|
                         "verification_failed"|"dropin_write_failed"|
                         "configuration_durability_unknown"|"service_reload_failed"|
                         "database_path_indeterminate"|"database_path_invalid"|
                         "database_path_unsupported_characters"|"settings_durability_unknown"|
                         "record_durability_unknown"|"moved_old_file_retained"|
                         "recovery_target_exists"|"recovery_missing_entry"|
                         "database_not_in_effect"|"rollback_failed"|"service_start_failed"|
                         "operation_unresolved"
ExportOperationState = "PUBLISHED"|"operation_unresolved"|"destination_exists"|null
SetupResultV1 = {version:1, verb:string, uid:u32, enabled:boolean|null,
                 answering:boolean|null, pending_activation:boolean|null,
                 state:ServiceSummaryState, export_path:string|null,
                 export_cutoff:ExportCutoff|null, error:string|null,
                 sample_period:u32|null, sample_period_state:string|null,
                 database_path:absolute_path|null,
                 database_state:DatabaseOperationState|null,
                 configured_database_path:absolute_path|null, reported_database_path:absolute_path|null,
                 database_identity:FileIdentity|null, database_readable:boolean|null,
                 database_stage:string|null,
                 service_active_state:"active"|"inactive"|"failed"|null,
                 observed_at_utc_ns:u64|null,
                 retained_paths:absolute_path[]|null, operation_id:lowercase_hex32|null,
                 receipt_identity:FileIdentity|null, export_state:ExportOperationState}
ExportCutoff = {boot_id:string|null, iod_epoch:u64|null, seq:u64|null,
                cutoff_mono_ns:u64|null}
IodStatusV1 = {protocol:1, type:"status", request_id:string, enabled:boolean,
               answering:boolean, pending_activation:boolean,
               ownership_start_mono_ns:u64|null, cursor:Cursor|null, sample_ns:u64|null,
               database_path:absolute_path|null}

MoveRecordV1 = {
  schema:1, record_revision:u64, operation_id:lowercase_hex32, owner_uid:u32,
  request_path:absolute_path|null, request_operation_id:lowercase_hex32|null,
  request_verb:"set-database"|"export-history"|"disable"|null,
  request_identity:FileIdentity|null,
  source:absolute_path, resolved_source:absolute_path, destination:absolute_path,
  source_parent:DirectoryIdentity|null, destination_parent:DirectoryIdentity|null,
  source_identity:FileIdentity|null, source_schema_version:1|2|null,
  copied_schema_version:2|null, application_id:u64|null, table_counts:TableCount[],
  verification:Verification|null,
  stage:"PREPARED"|"CREATING"|"COPIED"|"PUBLISHED"|"RETIRED"|"CONFIG_WRITTEN"|
        "DURABLE"|"ABORTED_OLD_VALIDATED",
  temp_name:basename, temp_identity:FileIdentity|null, temp_sidecars:TempSidecar[],
  published_identity:FileIdentity|null, retired:RetiredEntry[],
  retention:Retention, replacement:Replacement,
  settings_path:absolute_path|null, settings_generation:u64|null,
  settings_was_absent:boolean|null, settings_parent:DirectoryIdentity|null,
  committed_settings_sha256:lowercase_hex64|null,
  service_active_state:"active"|"inactive"|"failed"|null,
  prior_dropin_bytes_b64:string|null, prior_dropin_identity:FileIdentity|null,
  written_dropin_identity:FileIdentity|null,
  dropin_parent_identity:DirectoryIdentity|null, prior_parent_mode:u32|null,
  effective_namespace_sha256:lowercase_hex64|null,
  durable_dropin_sha256:lowercase_hex64|null, transaction_nonce:lowercase_hex32|null,
  witness_name:basename|null,
  retention_receipt_name:basename|null, retention_receipt_identity:FileIdentity|null,
  completion_receipt_name:basename|null, completion_receipt_identity:FileIdentity|null,
  stage_write_boot_id:uuid36|null,
  last_outcome:string|null, created_at_utc_ns:u64
}

RecordDurability = "NOT_PUBLISHED" | "VISIBLE_UNPROVEN" | "DURABLE"
DropInWriteResult = {durability:RecordDurability,
                     reason:"none"|"precondition_failed"|"prior_identity_changed"|"write_failed"|
                            "record_binding_unproven"|"prior_restore_failed"|"readback_failed"|
                            "parent_sync_failed",
                     prior_identity:FileIdentity|null, visible_identity:FileIdentity|null}
DropInWriter.apply(record:MoveRecordV1, desired_bytes:bytes,
                   journal:JournalWriter) -> DropInWriteResult
DropInRestoreResult = {durability:RecordDurability,
                       reason:"none"|"precondition_failed"|"prior_identity_changed"|"restore_failed"|
                              "readback_failed"|"file_write_failed"|"file_sync_failed"|
                              "parent_restore_failed"|"parent_state_changed"|"parent_sync_failed",
                       target_state:"PRESENT"|"ABSENT"|null,
                       visible_identity:FileIdentity|null, parent_mode:u32|null}
DropInWriter.restore_prior(record:MoveRecordV1) -> DropInRestoreResult
JournalWriter.replace(record:MoveRecordV1) -> RecordDurability
JournalWriter.remove(operation_id:lowercase_hex32, expected_identity:FileIdentity,
                     terminal_receipt_identity:FileIdentity) -> RecordRemoval
```

All named records use sorted canonical ASCII-safe JSON with exactly one trailing LF. Decoders reject duplicate keys, unknown fields, booleans in integer fields, invalid field/stage combinations, malformed identities and records over 1 MiB before filesystem action. Paths are absolute UTF-8 POSIX strings no longer than 4096 bytes. `prior_dropin_bytes_b64` uses standard padded RFC 4648 base64. `table_counts` is sorted by name. `uuid36` is canonical lowercase UUID syntax. `record_revision` increases on every record replacement. `VISIBLE_UNPROVEN` is a writer return value only and is never persisted as a stage.

`ServiceSummaryState` preserves the seven values emitted by baseline `_empty`, `_shape` and `ActivationResult.state`. `DatabaseOperationState` and `ExportOperationState` enumerate the operation outcomes. Section 7.3 defines their field and verb admission rules.

CREATING precedes main creation. COPIED requires a complete verified temp and table vector.
PUBLISHED requires a destination link whose directory fsync is proven. RETIRED requires the full
suffix-derived manifest. For console records, `CONFIG_WRITTEN` requires canonical settings that
select the published destination at exactly generation `settings_generation + 1`, a verified
settings-parent identity, the digest of those exact settings bytes, and a proven settings-parent
fsync. It has no system namespace, fixed-drop-in parent, prior-drop-in or witness fields. For system records, `DURABLE` requires
proven effective configuration, destination identity, namespace/drop-in digests, transaction nonce
and the matching immutable witness tuple. It has no console settings-parent commit digest. The
console initial record uses CREATING with null system fields and null committed settings evidence.
System PREPARED records use null console fields and the captured stable prior ActiveState, prior
drop-in bytes/identity or absence, fixed-parent identity and any prior parent mode.
`record_revision` increases on every replacement. Retention entries in the record and receipt
must agree exactly.

The settings JSON remains the exact three-key shape `{database_path, generation, schema}` defined in section 5.1. It is separate from `MoveRecordV1` and contains no pending-operation key. The durable and wire records are exactly the inventoried types in section 3.

Only `CONFIG_WRITTEN` admits console retention reconciliation and receipt publication after settings
bytes, parent identity and digest are revalidated and the settings parent is fsynced. Only system
`DURABLE` admits service start or system completion publication. Both stage writes require
`JournalWriter.replace -> DURABLE`. `VISIBLE_UNPROVEN` is a return value, never an on-disk stage.

## 4. Database module and filesystem contract

Add or extend `src/appio/database.py` as the shared descriptor-bound SQLite and filesystem module. It imports no Qt or setup module. Runtime-only types used by its public operations include `DatabaseVerification`, `SourceGuard`, `OpenDatabase`, `Published`, `RetentionReady`, `Retired`, and `Deferred`. They are not persistent schema aliases and do not add fields to the schema in section 3. Its public operation shapes are the current-design contracts:

```text
open_database_fd(path, *, mode) -> OpenDatabase
prepare_copy(source_fd, destination_dir_fd, *, record, guard) -> CopyReceipt
publish_verified(receipt, destination_dir_fd, *, record) -> Published
retire_source(record, guard) -> Deferred | Retired
reconcile_retention(record, state_root_fd) -> RetentionReady
export_verified(source_fd, destination_dir_fd, *, record) -> ExportReceipt
```

`DatabaseOps` is the rootless-testable Linux filesystem seam. It exposes pinned directory open, `openat`, `lstatat`, descriptor SQLite connect, no-replace link and rename, identity-checked unlink for operation-owned temporary aliases only, fsync, metadata setting, holder scan, and monotonic clock. Production no-replace rename is exactly `renameat2(..., RENAME_NOREPLACE)`. `ENOSYS`, `EINVAL`, and `EOPNOTSUPP` refuse before the first retirement move. There is no replacing-rename or check-then-rename fallback.

Holder observation is tri-state. Scan numeric `/proc/<pid>/fd` entries by the source `(dev, ino)`. A result is complete only when every enumerable process directory has been checked. Permission errors, malformed paths, enumeration errors, and a PID that disappears after one retry remain `unknown_pids` and make the scan incomplete. Before retirement, any holder is `source_in_use` and an incomplete scan is `holder_scan_unknown`. Both preserve source, destination and record. After retirement, every database and recorded sidecar is retained regardless of a negative scan. There is no generation barrier that authorizes removal of retired history.

`open_database_fd` opens the final component with `O_NOFOLLOW|O_CLOEXEC`, without `O_CREAT`, and validates file type, owner, mode, link count, parent identity, and `(dev, ino)`. SQLite connects through `/proc/self/fd/<fd>?mode=ro` or `mode=rw`. The descriptor remains open through connection close. `PRAGMA database_list` is informational resolved-path evidence. It is not required to echo the fd URI and cannot establish inode identity. The fd and pinned parent entry identities establish that proof. `migrations.validate_schema` may create its private `:memory:` compiled-schema reference connection; it never opens a user database by pathname.

`guard_source` obtains `BEGIN IMMEDIATE` with `busy_timeout=0`. It owns the source connection, fd, and pinned parent. The backup reader is a separate read-only descriptor-bound connection. The same descriptor lifetime rule applies to private temporary migration/verification connections and console or root-export readers. A missing file is never admitted through SQLite create mode.

A temporary main file uses an operation-bound name and is created with `O_RDWR|O_CREAT|O_EXCL|O_NOFOLLOW|O_CLOEXEC`, mode `0600`. Before its first SQLite open, `MoveRecordV1.temp_sidecars` names the exact `-wal`, `-shm`, and `-journal` suffixes with null identities. After SQLite closes, each observed sidecar is checked through the pinned parent and its exact identity is recorded before any operation-owned temporary sidecar cleanup. A source retirement manifest contains one main entry and every present sidecar, with `original`, `retired`, and `retained` paths derived from one main basename plus the exact SQLite suffix. Independently named sidecars are invalid.

The retained main basename is `<source basename>.retained-<operation_id>`, and each retained sidecar is that exact basename plus its recorded SQLite suffix. The retired main is `.<source basename>.retired-<operation_id>`, with each retired sidecar using that basename plus its suffix. Record the complete mapping and identities and fsync the record and parent before the first rename. Forward retirement moves main first. Rollback restores sidecars first and main last. Retained sidecars remain independently usable beside the retained main.

For recovery from a `CREATING` record, an absent temp permits preparation to begin. An existing temp is adopted only at its predeclared operation-bound temp name after no-follow type/owner/mode/link checks, unchanged parent identity, exact sidecar suffix checks, complete database verification, and exact inode re-recording. Ambiguous names or identities preserve the family and return `temporary_conflict`. A matching final destination link is adopted only when it equals the recorded temp inode.

For a copy, the source may have `user_version` 1 or 2. Backup is taken from one consistent snapshot into the private temp. Version 1 is upgraded only in that temp with `migrations.migrate_empty`. The source is never migrated in place. The result must be schema 2, pass `migrations.validate_schema`, `integrity_check(1)`, empty `foreign_key_check`, exact table inventory, table-count checks, and semantic decoding of every sampler checkpoint, handover row, and file-hour state row. Normalize the temp to `journal_mode=DELETE`, verify metadata and sidecars, and record complete verification before publication.

`verify_database` returns the design's runtime `DatabaseVerification`. Serialization into a durable `Verification` uses the exact fields in section 3. `prepare_copy` and `export_verified` return the design's `CopyReceipt` and `ExportReceipt` respectively. `publish_verified` validates the receipt, parent and temp identities, links the exact temp inode without replacement, verifies the visible inode, fsyncs the destination directory, and only then records PUBLISHED through `JournalWriter.replace`. It removes the temporary alias only after checking its identity and the PUBLISHED record durability. A second publication of one in-memory receipt fails. Once a final link is visible, recovery owns cleanup through the durable record. Temporary cleanup before a visible final link is limited to exact operation-owned identities.

### 4.1 Record durability and cleanup

`JournalWriter.replace` atomically writes canonical bytes, reads them back, fsyncs file and parent, then returns `NOT_PUBLISHED`, `VISIBLE_UNPROVEN`, or `DURABLE`. `NOT_PUBLISHED` proves old record bytes and identity remain. `VISIBLE_UNPROVEN` means the new bytes may be visible but parent durability is unproven. Every caller branches on the return before any database rename, config rollback, service start, or record/receipt removal. `VISIBLE_UNPROVEN` preserves source, destination, config, record, and any witness evidence. Recovery rereads and fsyncs the same exact bytes.

`JournalWriter.remove` verifies the expected operation ID, exact current record identity and the
caller-owned durable terminal-receipt identity. It permits a console `CONFIG_WRITTEN` record only
with its matching `RetentionReceiptV1`, or a system `DURABLE` record only with its matching
`SystemCompletionReceiptV1`. Every other stage/receipt pair is refused before unlink. It then
unlinks only through the pinned state-root descriptor and fsyncs the parent. `NOT_REMOVED` requires
the previous record identity to remain visible. `VISIBLE_UNPROVEN` means absence may be visible
but the parent fsync failed, so the receipt and system witness stay in place and retry fsyncs the
same parent. If the record is absent on retry, the caller verifies the matching terminal receipt
and fsyncs the state-root directory before returning `REMOVED_DURABLE`. This single contract owns
temporary write, file fsync, atomic replacement, parent fsync and visible-byte/inode reread.

Receipt publication uses an operation-specific sibling temporary, file fsync, no-replacement link, and parent fsync. Re-admission requires exact canonical bytes, matching operation/owner, regular mode-0600 single-link file, pinned parent, and matching entry/descriptor identity. A caller records receipt identity only after `DURABLE`.

## 5. Console settings, first use, and move recovery

### 5.1 Path and settings binding

Resolve the console path as `--db`, then canonical setting, then the existing default. Preserve `XDG_DATA_HOME` behavior, and preserve an explicit relative `--db` interpretation relative to the process working directory before making it absolute. `--db` is never persisted and skips a pending move for that launch. A missing explicitly configured setting path or journal-bound source is a refusal, not permission to create an empty history.

The settings file resolves to `$XDG_CONFIG_HOME/appio/settings.json`, defaulting to `~/.config/appio/settings.json`. The default database resolves to `$XDG_DATA_HOME/appio/history.db` when `XDG_DATA_HOME` is non-empty, defaulting to `~/.local/share/appio/history.db`. Preserve per-launch XDG semantics. The settings file keeps exactly `{database_path, generation, schema}`. Canonical bytes use sorted compact JSON and one LF. `schema` is integer 1, generation is a positive integer except the absent initial state treated as generation 0, and the path is absolute with no `..` or control characters. Empty/absent settings mean default. Invalid nonempty settings without a pending record are preserved, logged once as `settings_invalid`, and ignored in favor of default. A change or pending transaction with foreign bytes is refused without overwriting them.

The pending record is `MoveRecordV1` at the passwd-derived `<home>/.local/state/appio/pending-move.json`. The stable account directory is mode `0700`. `instance.lock` and `settings.json.lock` are mode `0600`, pinned, created once, fsynced, and never replaced or removed. The path derives from `pwd.getpwuid(os.getuid()).pw_dir`, never HOME or XDG state/runtime variables. Lock order is instance then settings. Exclusive/shared admission waits at most 180 seconds, and the settings lock waits at most five seconds. No shared-to-exclusive flock upgrade is allowed.

At startup, settings/profile/source/generation are checked before opening SQLite. The absent profile is admitted only when the record captures `settings_was_absent=true`, generation 0, matching settings path, and matching default source. A canonical setting must match the exact path/source/generation. The only post-commit state is generation `record.settings_generation + 1` selecting the recorded destination, with matching publication and retirement evidence. Other changes return `settings_foreign` or `changed_elsewhere` and preserve bytes and file identities.

Console default or permitted `--db` first use explicitly creates its main file with `O_CREAT|O_EXCL|O_NOFOLLOW` beneath an existing user-owned parent before the first SQLite connection. A missing canonical settings path or journal-bound source is a refusal and is never created. Production `main()` acquires startup admission and passes the resolved path/lease to both legacy and interactive branches. Direct-call compatibility remains, with direct calls taking shared admission and following the same explicit first-use order.

### 5.2 Console move owner

Change writes a schema-1 `MoveRecordV1` with a fresh lowercase 32-hex operation ID and stage `CREATING` under the stable settings lock. It records settings profile/source/generation binding and exact destination. Same path or same existing inode returns `unchanged` before record creation. Cancel is allowed only before an operation-owned temporary exists and checks current settings path, source binding, displayed operation ID, and generation under lock.

At the next normal start, the exclusive instance owner classifies journal and filesystem state before SQLite. It guards only an existing authoritative source. The same source guard remains owned by this caller through copy, publication, retirement and retention receipt publication, then closes before the destination is opened for normal console operation. It prepares/publishes the destination, records the complete retirement mapping before the first move, renames main and sidecars with `RENAME_NOREPLACE`, syncs the source parent, and commits canonical destination settings at generation + 1. After verifying settings bytes, it pins the settings parent, records its identity and the exact-settings digest, and fsyncs that parent. It then stores the complete PREPARED retention map in a CONFIG_WRITTEN record. `JournalWriter.replace` must return DURABLE before retention begins. If settings are committed while that stage write is not DURABLE, preserve destination/journal evidence and recover by revalidating settings, parent identity, generation and digest, repeating the parent fsync, and retrying CONFIG_WRITTEN. A VISIBLE_UNPROVEN journal update returns `record_durability_unknown`; NOT_PUBLISHED returns `operation_unresolved`. Neither rolls back or starts retention.

After settings are durable, the console owner runs filesystem retention reconciliation. The reconciler may advance the exact retention mapping and persist `retention.state="COMPLETE"`, but it cannot publish the receipt or remove the transaction. The console owner publishes `RetentionReceiptV1` under `retained-database-<operation_id>.json` in the canonical account state directory, fsyncs it, stores its exact identity in MoveRecordV1 through another DURABLE journal replacement, then removes the matching journal only with CONFIG_WRITTEN and the matching receipt identity. The UI/result path reports exact retained paths from that durable receipt.

Before settings durability, a failure restores every moved manifest entry in reverse order using no-replace rename, sidecars before main, verifies identities, and preserves the record on any conflict. A visible but unproven settings write does not roll back. After settings durability, the destination remains authoritative and retired history remains retained. A retention conflict preserves both inode sets and the transaction.

### 5.3 Recovery branches

The recovery owner uses only `MoveRecordV1` and classifies names before opening SQLite.

| State | Required behavior |
| --- | --- |
| Retention mapping is present | First require console `CONFIG_WRITTEN` with exact committed-settings digest/parent identity, or system `DURABLE` with namespace/drop-in/witness tuple. If console settings already select the destination but the record has an earlier stage, re-read settings, pin/fsync the parent, verify generation + 1 and persist the complete PREPARED map with a durable CONFIG_WRITTEN record. Reconcile every derived retired/retained entry with no-replace moves only after that admission. Return filesystem readiness and keep transaction and caller lifecycle evidence. |
| Destination equals recorded published inode and source exists | Check source identity first, then holder scan. A mismatch or holder preserves both copies and record. Otherwise take a fresh guard and replacement snapshot. |
| Destination is published and retirement entries exist | Finish forward retirement. The console owner proves settings generation/parent durability, persists CONFIG_WRITTEN with the PREPARED retention map, then may complete receipt and remove its record. The system owner proves DURABLE and keeps journal/witness through service checks. |
| Destination is published and source plus all retired names are absent | Reconfirm settings/config durability and verify the existing receipt state. The owner still performs finalization. |
| No destination, source exists at its recorded name | Acquire a guard and copy/publish again. |
| No destination, no source, retired entry exists | Restore manifest in reverse order with `RENAME_NOREPLACE`, sync and verify, then copy again. |
| No destination, source and retired entries absent | Return `source_missing`, preserve the record, and do not open a missing SQLite path. |
| Unrecognized destination or occupied no-replace target | Return the exact conflict, preserve the target and all record-bound entries. |

`VISIBLE_UNPROVEN` is resolved before any source-exists replacement branch. It denies startup/service start and rollback until exact record/config bytes and required parent durability are re-established. A console `CONFIG_WRITTEN` record is eligible only after `JournalWriter.replace` returned `DURABLE`.

## 6. System path, namespace, and lifecycle contract

### 6.1 Path and effective systemd policy

The fixed drop-in is `/etc/systemd/system/appio-iod.service.d/30-database.conf`, with canonical bytes:

```ini
[Service]
Environment=APPIO_DATABASE_PATH=/absolute/path/iod.db
ReadWritePaths=/absolute/path
```

The path is absolute, at most 4096 UTF-8 bytes, has no `..` component or control character, does not end in `/`, is not `/`, and uses only `[A-Za-z0-9._/+-]`. Reject unsupported characters as `database_path_unsupported_characters`. Never quote, escape, or rewrite a selected path.

The system parent must already exist, be root-owned and not group/world writable, and every direct entry must be root-owned and not a symlink. It must already be mode `0711`, or be empty so the helper can set `0711` while recording the prior mode. A populated parent is never widened. The helper never creates it. Reject `/`, `/etc`, `/usr`, `/bin`, `/sbin`, `/lib*`, `/boot`, `/proc`, `/sys`, `/dev`, `/run/systemd`, `/home`, `/root`, `/run/user`, and any path whose canonical ancestor is beneath those trees. The feature adds only the selected database parent to effective writable paths beyond the unit's existing base grants.

One fixed argv-only query is used for effective configuration:

```text
systemctl show appio-iod.service --property=LoadState,Environment,EnvironmentFiles,UnsetEnvironment,DropInPaths,UnitFileState,ActiveState,ProtectSystem,ProtectHome,ReadWritePaths,ReadOnlyPaths,InaccessiblePaths,RootDirectory,RootImage,BindPaths,BindReadOnlyPaths --no-pager
```

Only systemd's collection-valued `EnvironmentFiles` property may be omitted. Omission is the exact empty-collection representation observed for a loaded unit and is normalized to `[]`. One property line with an empty value is also normalized to `[]`. Repeated lines are retained in order for diagnostics; any nonempty value is rejected, and multiple empty values are malformed. All scalar properties in the fixed query remain mandatory, including `LoadState`, `Environment`, `UnsetEnvironment`, `DropInPaths`, unit/active state, and every namespace property. A missing scalar or unsuccessful query fails closed. `LoadState` must be `loaded`. The normalized `EnvironmentFiles` collection must be empty. `UnsetEnvironment` must not name or pattern-match `APPIO_DATABASE_PATH`. Environment tokenization must identify zero or one unambiguous `APPIO_DATABASE_PATH=<value>` assignment. Other complete, unambiguous environment tokens are ignored. An absent or empty assignment selects `/var/lib/appio/iod.db`. An invalid target value follows daemon fallback semantics for passive reporting but is marked invalid, and every mutation refuses until the old source is unambiguous. Parse property lines at the first `=` and accumulate repeated `EnvironmentFiles` values. `DropInPaths` is retained for diagnostics and must include the appio database drop-in for a non-default configured path. Never infer effective state from `systemctl cat`.

`ProtectSystem` must be one of `no`, `yes`, `full`, or `strict`. Verify that effective `ReadWritePaths` makes the selected database parent writable while retaining the existing unit's base grants. `ProtectHome` must be `no` for a database path beneath `/home`, `/root`, or `/run/user`. Values `read-only`, `tmpfs`, or `yes` reject paths beneath those trees. Reject any database path beneath a normalized `InaccessiblePaths` or effective `ReadOnlyPaths` entry. Any nonempty `RootDirectory`, `RootImage`, `BindPaths`, or `BindReadOnlyPaths` is unsupported. Run every namespace check when the service is inactive. Never use service start as the first visibility test. `ActiveState` must be a stable `active`, `inactive`, or `failed` value before mutation.

The canonical namespace digest is SHA-256 over canonical JSON for exactly `ProtectSystem`, `ProtectHome`, normalized `ReadWritePaths`, `ReadOnlyPaths`, `InaccessiblePaths`, `RootDirectory`, `RootImage`, `BindPaths`, `BindReadOnlyPaths`, and the resolved destination. Exclude `ActiveState`, timestamps, journal identities, and receipt identities. Recheck the exact digest before durable admission and startup.

### 6.2 System transaction owner

`DropInWriter.apply(record, desired_bytes, journal)` opens the fixed parent no-follow and requires its stable `(dev, ino, uid, gid)` identity to equal the durably recorded `dropin_parent_identity`. Before any mode change, service stop or target publication, a system `PREPARED` record must be `DURABLE` and contain the exact prior target bytes/identity or absence, parent identity, prior mode and stable service state. If that journal write returns `NOT_PUBLISHED` or `VISIBLE_UNPROVEN`, do not change parent mode, service state or fixed target.

The apply stages desired bytes and root/mode metadata in an `O_TMPFILE` inode under the pinned fixed parent. It fsyncs the anonymous inode, captures its `(dev, ino)`, and uses the supplied journal writer to durably bind `MoveRecordV1.written_dropin_identity` before creating a public link. If identity binding returns `NOT_PUBLISHED`, the fixed target and prior-parent state remain unchanged and no operation link exists. Return `NOT_PUBLISHED/write_failed`. If binding returns `VISIBLE_UNPROVEN`, return `VISIBLE_UNPROVEN/record_binding_unproven` without changing the fixed target or creating any operation link. The owner reports `record_durability_unknown`, keeps the service stopped and preserves PREPARED evidence. No rollback, start, retention or evidence removal is allowed until exact journal bytes are reread and fsynced.

After the identity is durably bound, apply handles the exact prior target without replacement of unrelated entries. For an absent prior target, link the anonymous inode directly to the fixed basename with no-replace publication. An occupied basename is `NOT_PUBLISHED/prior_identity_changed` and remains untouched. For a present prior target, derive the only permitted backup alias as `30-database.conf.previous-<operation_id>` in the pinned parent. Rename the exact `prior_dropin_identity` inode to that absent alias with `renameat2(RENAME_NOREPLACE)`, then link the anonymous operation inode at the now-absent fixed basename with no-replace publication. Verify the fixed target matches the durably bound `written_dropin_identity`, and the backup alias matches `prior_dropin_identity`. If the fixed target is occupied by a different inode, preserve it and the prior backup and return `NOT_PUBLISHED/prior_identity_changed`. If publication fails with the fixed basename absent, restore the prior backup to the fixed name with `RENAME_NOREPLACE`, verify its inode and fsync the parent before `NOT_PUBLISHED/write_failed`. If restoration cannot be proven, return `VISIBLE_UNPROVEN/prior_restore_failed` and preserve all evidence. After successful publication, verify exact target bytes/metadata and prior-target disposition, fsync the fixed parent, and return `DURABLE` only after every required file and parent fsync succeeds.

On retry, first resolve an uncertain journal replacement by rereading and fsyncing the exact bytes. A fixed target containing desired bytes is adoptable only when its no-follow `(dev, ino)` equals the now-DURABLE `written_dropin_identity`. A null or different recorded identity means preserve the target, return `prior_identity_changed`, and never bind ownership from public bytes or metadata. For a prior-present operation without a durable written identity, retry may prepare a new anonymous output only when the fixed target still equals the exact recorded `prior_dropin_identity` and the deterministic backup alias is absent. For a prior-absent operation, the fixed target must remain absent. Any newly staged inode is durably bound before public target or backup-link mutation. If a visible target has the already-bound operation identity, retry verifies exact bytes/metadata and fsyncs the inode and parent before returning `DURABLE`. Every other target/backup combination remains unresolved and is preserved.


Before stopping an active service or changing the fixed parent's mode, the owner captures the exact prior drop-in bytes/identity or absence, the fixed parent's full `dropin_parent_identity`, the prior mode when a change is needed, the stable service state, and the transaction operation ID in a system `PREPARED` record. `JournalWriter.replace -> DURABLE` is required before parent-mode widening, service stop, or target publication. If that write is `NOT_PUBLISHED` or `VISIBLE_UNPROVEN`, no service or parent-mode change occurs. The recorded parent identity and mode therefore remain durable inputs to rollback.


`DropInWriter.restore_prior(record)` requires the pinned fixed parent identity to match the durable `dropin_parent_identity` and restores the fixed target and parent state captured by `MoveRecordV1`, using no-follow target operations. If prior drop-in bytes and identity are present, the current target must have the same stable `(dev, ino)` pair as `written_dropin_identity` and remain a regular single-link file. Restore the prior bytes in place on that exact inode, then apply the prior uid, gid and mode. In-place restoration preserves the operation-owned inode pair across a crash. On retry, prior bytes and metadata are accepted only on that same pair; a partial write on that pair is rewritten to the exact prior state. A same-byte file with any other inode is `prior_identity_changed` and remains untouched.

If the prior drop-in bytes and identity are null, remove only the no-follow target with the operation-written `(dev, ino)` pair and exact `database_payload(record.destination)`. If it is already absent, retry revalidates the pinned parent and absence. `prior_parent_mode` is non-null only when the operation changed an initially empty parent's mode to `0711`; it therefore requires null prior-drop-in bytes and identity. A recorded prior file requires null `prior_parent_mode`. Before changing a target in that case, require that it is the parent's only entry, or that the directory is already empty on retry. After removing it, verify the directory remains empty, restore `prior_parent_mode` with the pinned directory descriptor, verify the resulting mode, and fsync the parent. If an entry appears after target removal, preserve it and return visible-unproven `parent_state_changed`. When `prior_parent_mode` is null, leave and verify the required `0711` mode. Every durable restore returns a non-null `parent_mode` equal to the recorded prior mode when present, or `0711` otherwise.



`DropInRestoreResult` has closed state/reason pairs. `NOT_PUBLISHED` permits only `precondition_failed`, `prior_identity_changed`, or `restore_failed`, and proves no target or parent-mode mutation occurred during the call. `VISIBLE_UNPROVEN` permits only `readback_failed`, `file_write_failed`, `file_sync_failed`, `parent_restore_failed`, `parent_state_changed`, or `parent_sync_failed`; target bytes, identity, or parent mode may be visible but are not durably resolved. `DURABLE` permits only `reason:"none"`. For a recorded prior file it requires `target_state:"PRESENT"`, exact prior bytes and metadata, and non-null `visible_identity` with the same `(dev, ino)` as `written_dropin_identity`. For a recorded prior absence it requires `target_state:"ABSENT"` and null `visible_identity`. In both cases `parent_mode` is non-null and equals the prior mode when `prior_parent_mode` is recorded, otherwise `0711`. A present target requires file and parent fsync; an absent target requires parent fsync. Invalid combinations of prior bytes, prior identity and prior parent mode are refused before mutation.



If the service was active, stop it and verify inactive. If it was initially inactive or failed, do
not start it for validation. Classify journal and paths before SQLite, then guard only the existing
authoritative database. Perform copy, publication and complete main-plus-sidecar retirement.

Call `DropInWriter.apply(record, database_payload(destination), journal_writer)`. It stages the operation inode and durably records `written_dropin_identity` before creating any public link. The owner runs daemon-reload and effective destination validation only after `DURABLE/none`. `NOT_PUBLISHED/write_failed` proves the exact prior target and parent mode remain and no publication occurred, so the owner reverses database retirement, verifies old source/configuration and restarts only if previously active. `NOT_PUBLISHED/prior_identity_changed` preserves the target and all record/database evidence, keeps the service stopped, and refuses rollback or overwrite. `VISIBLE_UNPROVEN/record_binding_unproven` returns `record_durability_unknown`; all VISIBLE_UNPROVEN outcomes preserve source, destination, target, prior backup and journal and forbid rollback, start, retention or removal. If reload/effective validation fails after `DURABLE`, restore prior state using the identity-bound backup contract and verify old effective path before source restoration. A restore identity conflict maps to `database_path_indeterminate`; other NOT_PUBLISHED restore failures map to `rollback_failed`; VISIBLE_UNPROVEN restore maps to `configuration_durability_unknown`. Restart only if the service was originally active and only after prior configuration and source restoration are durable. A subsequent service-start failure maps to `service_start_failed`.



Only proven `DURABLE/none` drop-in publication and configuration, followed by the durable `MoveRecordV1.stage="DURABLE"` and matching same-boot witness, permits post-switch work. The witness at `durable_witness_path(operation_id)` binds the immutable destination identity, namespace/drop-in digests, boot ID and transaction nonce. Cleanup-only journal replacements may replace the journal inode without invalidating the witness. The witness does not bind mutable full-journal bytes or inode. A journal `VISIBLE_UNPROVEN` preserves source, destination, config, record and witness evidence and denies start, rollback and retention. A pre-DURABLE rollback is allowed only after a fresh read proves no DURABLE record can be visible. After reboot, persisted DURABLE stage bytes with a changed `stage_write_boot_id` prove their durability, while destination, configuration and namespace fields are revalidated.

If the source holder scan finds a holder or cannot complete, do not retire or switch configuration. For a system request, persist `ABORTED_OLD_VALIDATED` only after verifying old effective config and source identity, close the guard, and restart only when prior ActiveState was `active`. Keep the target request/journal for retry. Otherwise continue with the guarded copy and complete retirement manifest. The source guard remains owned by the transaction caller through retirement, retention, and receipt publication, but `reconcile_retention` does not receive or act on the guard. The caller closes it before any daemon restart.

Only after the drop-in is proven durable does the owner write and fsync `MoveRecordV1.stage="DURABLE"` with the current boot ID, destination identity, effective namespace digest, drop-in digest, nonce, and derived witness basename. A `VISIBLE_UNPROVEN` record replacement is a return outcome, never a stage. It blocks both rollback and start until a later read/fsync resolves authority. A pre-DURABLE rollback is allowed only after a fresh read proves no DURABLE stage can be visible. Once DURABLE may be visible, preserve all source, destination, config, and journal evidence.

After `JournalWriter.replace` for the console CONFIG_WRITTEN state is proven DURABLE, the owner runs filesystem retention. The system owner requires system DURABLE and its witness. System retention receipts and the complete retention record update are each durably published before start. Service state follows the exact rule below. For an initially active service, successful completion requires `active` and an authenticated report of the destination. For prior `inactive` or `failed`, no start occurs and the completion reply uses that stable state with a null reported path. Transitional or unknown service state cannot produce a terminal completion receipt.

After service/path verification or inactive completion, publish and fsync `SystemCompletionReceiptV1`. Persist the exact completion receipt name and identity in `MoveRecordV1` through a `JournalWriter.replace` returning DURABLE before operation-bound record removal. A VISIBLE_UNPROVEN journal update returns `record_durability_unknown`, preserves all evidence and forbids cleanup. `JournalWriter.remove` requires the exact system DURABLE stage and receipt identity, and must return `REMOVED_DURABLE` before witness removal. An uncertain unlink retains completion receipt and witness for retry. There is no mutable fixed latest-result receipt.

- **Failure after retirement but before settings durability**: restore every moved source entry in
  reverse order and verify it before cleanup. A durable settings write makes the destination
  authoritative. If writing the subsequent `CONFIG_WRITTEN` record returns `NOT_PUBLISHED` or
  `VISIBLE_UNPROVEN`, preserve the destination and complete record evidence. Recovery re-reads the
  exact settings, pins/revalidates `settings_parent`, fsyncs it, verifies generation + 1 and the
  committed-settings digest, then persists `CONFIG_WRITTEN` with the complete PREPARED retention
  map. No retention move, receipt publication or journal removal proceeds until that stage write
  returns `DURABLE`.
- **UNPROVEN settings durability**: do not roll back or remove the record. Preserve destination,
  retired manifest and record, and report `settings_durability_unknown`. A later start retries the
  settings-directory fsync. Only durable `CONFIG_WRITTEN` for console or `DURABLE` for system
  permits retention reconciliation and caller-owned receipt/record finalization.

If a retention no-replace collision occurs after a successful start, stop the service, verify it is inactive, preserve post-start destination rows and all source/retained entries, and keep the DURABLE journal and witness. Retry must reconcile, restart an originally active service on the destination, verify reported path, publish completion, and remove the journal only after those checks.

### 6.3 Daemon path and explicit first-use creation

`configured_database(environ=None, *, db_override=None) -> DatabaseSelection` runs only from module-level `main()`. `DatabaseSelection` carries the absolute path, source (`DEFAULT`, `CONFIGURED`, `INVALID_FALLBACK`, or `CLI_OVERRIDE`) and whether first use may initialize it. Absent/empty environment selects the default and permits first-use. A canonical custom environment path selects `CONFIGURED` and missing-file creation is forbidden. A valid explicit `--db` selects `CLI_OVERRIDE` and may initialize only that selected path when no move journal binds it. An invalid environment value emits one bounded `database_path_invalid` warning, selects the resolved default as `INVALID_FALLBACK`, and never opens or creates the invalid value. Do not resolve environment in a `DaemonPaths` default expression. Direct `Daemon(paths)` callers and existing temporary-path tests remain compatible. `setup-state.json` stays at fixed `/var/lib/appio/setup-state.json`. `iod.lock` remains adjacent to the selected database.

`FirstUseAdmission` is immutable runtime data with `{path:absolute_path,
identity:FileIdentity,created:boolean}`. `ensure_database_first_use(selection, parent_fd)` validates
and pins the parent, then creates the database with O_EXCL only when authorized. It returns the
admitted identity and closes its descriptor before handing the resolved path to the existing
steady-state daemon API. The service lock remains held through admission and open.

The startup gate performs no SQLite connection and never creates the main database. With no change journal, it validates effective path/namespace and the system database-parent ownership/mode policy in section 6.1. For an absent default database with no journal, it performs only a parent write/fsync/unlink/fsync probe and leaves main-file creation to `iod.py`. For an existing selected database, it opens the main and known sidecar entries no-follow, verifies their metadata/identities and probes the parent write/fsync/unlink/fsync path inside the unit sandbox. It never opens SQLite. An absent configured non-default path fails closed. `PREPARED`, `CREATING`, `COPIED`, `PUBLISHED`, `RETIRED`, or unresolved `VISIBLE_UNPROVEN` evidence blocks a new system service start. A durable PREPARED record leaves the old path authoritative and refuses any new start; an already-active service is not altered by the gate, and helper retry validates old config/source before resume or rollback. `CONFIG_WRITTEN` is console-only and is not admitted by the system gate. `ABORTED_OLD_VALIDATED` permits only verified old effective config/source. A same-boot `DURABLE` state requires the exact root-owned witness. An earlier-boot persisted DURABLE record is admitted only after verifying current boot identity, destination, effective path/namespace, complete retention state, valid receipt and successful sandbox parent-write probe. An absent journal with matching completion receipt and witness is validated but the gate performs no cleanup.

## 7. Helper boundary, request, status, and result decoding

### 7.1 Syntax and authenticated validation

Add `set-database <absolute-path>` to the existing fixed helper verb set. The installed stdlib-only shim accepts exactly three argv elements for this verb and performs only pure syntax checks first. `parse_invocation` validates executable, verb, arity, absolute lexical path shape, byte length, NUL/control characters, `..`, and the allowed path grammar without NSS or filesystem access.

After caller identity is established, `accept_invocation` validates trusted runtime, NSS-derived caller paths, the system database-parent policy in section 6.1, and system namespace policy through `SetupDeps` before dispatch or helper lock mutation. The entry point performs this acceptance after pure syntax preflight. `Invocation.database_path: str | None = None` is appended after existing fields. `dispatch` repeats lexical and authenticated filesystem validation for manually constructed `Invocation` values. Existing verbs reject extra argv. Keep fixed forms `HELPER_ARGV + ("export-history",)`, `HELPER_ARGV + ("set-sample-period", seconds)`, and `HELPER_ARGV + ("set-database", absolute_path)`. The fixed policy remains the existing single polkit action for `/usr/bin/appio-setup`.

### 7.2 Caller-owned request correlation

Before launching `set-database`, `export-history`, or `disable`, `SetupClient.invoke(verb, *, period_seconds=None, database_path=None)` allocates an operation ID and creates the exact `SetupRequestV1` at the passwd-derived caller path `<home>/.local/state/appio/setup-request.json`. It accepts `database_path` only for `set-database`, adds only that verb's one absolute path argv element, and preserves helper argv for the other verbs. It uses the stable user settings lock, verifies no nonterminal request exists, creates the record with `O_EXCL|O_NOFOLLOW`, mode `0600`, fsyncs file and parent, and binds operation ID, caller UID, verb, destination/null, and creation time. There is no request age expiration. A slow operation keeps its request and retries the same operation ID.

The helper derives the request path from authenticated `PKEXEC_UID` and NSS, pins it no-follow, validates exact bytes, owner, mode, link count, verb, UID, destination, and operation ID, then adopts that ID. It never writes or removes the caller-owned request. A direct authorized CLI invocation without a request allocates a helper operation ID. It does not accept a new argv operation ID or destination for export.

`status` binds to an existing request and returns only that caller's matching operation. If it cannot prove a matching nonterminal record or terminal receipt, it returns `operation_unresolved`. With no request, it returns current configured/reported facts and null operation/result identity. It never reads a mutable latest-result pointer and never mutates records.

The `status` verb is read-only. It reads the effective `systemctl show` snapshot, validates the section 6.1 parent policy and namespace state, opens configured or reported database read-only through no-follow descriptors when determinate, and reads only fixed schema-validated journal/receipt paths through the root filesystem boundary. It does not stop/start the service or modify settings, requests, records, receipts, or witnesses.

`SetupClient` alone removes the request after validating a matching terminal reply's operation ID, UID, verb, selected destination, receipt identity when present, and result. A direct terminal pre-admission `disable` error has the exact matching operation ID, null operation fields and receipt identity, and a non-null bounded error. That correlated reply permits request removal because no export operation or service change was admitted. A `status` reply reporting `operation_unresolved` preserves the request. Removal unlinks the exact pinned request inode and fsyncs the caller state directory. Timeout, uncertain launch, malformed reply, authentication cancellation after launch, or unmatched result also preserves the request.

### 7.3 Exact result compatibility

New producers emit the complete extended `SetupResultV1` key set. The decoder accepts either the exact legacy 12-key result set or the exact complete extended set. It rejects partial extended sets and all unknown keys. Legacy fields retain their existing meanings. The canonical retained-path key is `retained_paths`, shared by helper output, status, UI, and decoder. Exact-key admission rejects all other spellings.

`retained_paths` is a unique, bounded array of absolute paths and appears only when backed by a verified retention receipt. `export_cutoff` has exactly four independently nullable values `boot_id`, `iod_epoch`, `seq`, and `cutoff_mono_ns`. The all-null shape is valid when the store has no IOD checkpoint. Preserve every existing `ExportResult` field.

`SetupResultV1.state` carries one of the seven `ServiceSummaryState` members for every verb and both response shapes. Producers preserve the baseline service-summary computation in `_empty`, `_shape` and the activation probe. The accepted helper verbs are `install-delegation`, `enable`, `disable`, `status`, `restart-user-manager`, `export-history`, `set-sample-period`, and `set-database`. The reply verb and UID must match the invocation. Exact legacy responses remain admissible for existing verbs and retain the baseline field validation, including the sample-period enum and verb restrictions. `set-database` requires the extended shape because its result requires operation evidence.

The exact extended field rules are keyed by invocation and, for a `status` reply, the pinned caller-owned `SetupRequestV1`. A status request's verb selects the operation field. If status cannot prove a matching durable record or receipt and a specific outcome, it reports `operation_unresolved` in that request's operation field and preserves the request. A passive status with no request carries null operation ID, receipt identity, `database_state`, and `export_state` while still reporting configured and daemon-reported path facts.

| Invocation or matched status request | `database_state` | `export_state` |
| --- | --- | --- |
| `set-database`, or status bound to its request | One `DatabaseOperationState` member | null |
| Direct `export-history` | null | One non-null `ExportOperationState` member |
| Status bound to `export-history` request | null | Receipt- or collision-evidence-backed outcome, otherwise `operation_unresolved` |
| Direct `disable` after export admission | null | One non-null `ExportOperationState` member |
| Status bound to `disable` request after export admission | null | Evidence-backed outcome, otherwise `operation_unresolved` |
| Direct terminal `disable` failure before export admission | null | null, with a non-null bounded `error` and matching operation ID |
| Status bound to `disable` request with no durable evidence of the pre-admission result | null | `operation_unresolved` |
| Passive `status`, `install-delegation`, `enable`, `restart-user-manager`, `set-sample-period` | null | null |

A direct terminal `disable` reply may use null operation fields only when the helper rejected the request before export admission and before changing service state; it returns its bounded failure detail in `error` and carries the matching request operation ID. The client may retire that exact request after validating the direct terminal reply. A later status call cannot infer that terminal outcome from missing records, so it returns `operation_unresolved` and preserves the request.

`PUBLISHED` requires the matching durable export receipt. `destination_exists` is returned only after a no-follow check proves that the operation's generated destination is occupied by an inode that is not its published output. A status reply requires durable operation-bound evidence identifying the generated destination before it may report that collision; without such evidence it reports `operation_unresolved`. Other errors that lack proof of one specific outcome also use `operation_unresolved` with bounded source/error detail. Thus a verified collision is never remapped to unresolved, while a missing receipt alone never proves publication or collision.

Every decoded `set-database` reply carries a database outcome, including admission failures. The client validates status correlation against its pinned request even when the reply has verb `status`. A status reply with unverifiable operation evidence cannot satisfy terminal request removal. `database_not_in_effect` remains a UI status derived from configured and reported path facts and is not encoded in `database_state` without an active database request.

Validate each non-null operation token against its own enum and the table. Reject unknown tokens in every enum, transaction tokens in service-summary `state`, service-summary strings in operation fields, cross-field substitutions, wrong-verb non-null fields, and null where the selected row requires an outcome.

The `DropInWriteResult` mappings in section 6.2 populate `database_state`. `NOT_PUBLISHED` maps to `dropin_write_failed` except `prior_identity_changed`, which maps to `database_path_indeterminate`. `VISIBLE_UNPROVEN` maps to `configuration_durability_unknown`. `service_reload_failed` is reported only after durable prior-drop-in restoration and source rollback. Each token remains subject to the table and matching operation evidence.

## 8. Root export and existing disable/import behavior

Resolve export source from the authenticated daemon-reported `database_path` when the daemon answers. Otherwise use the determinate merged systemd configuration. Refuse `source:database_path_unresolved` when neither source is safe. Admit the source through `open_database_fd`, verify ownership/parent/sidecars, and run complete shared schema and semantic validation on the staged online backup. Do not take a writer guard.

The export backup deadline is an `EXPORT_TIMEOUT_SECONDS` parameter with default `min(900, max(15, ceil(physical_size / (32 MiB/s))))` seconds. The pinned physical main/WAL/rollback-journal sizes determine `physical_size`, absent sidecars count as zero, and backup/progress plus staging-to-anonymous copying check the deadline. The system move has no fixed database-size cutoff inside its worker. The GUI/helper process deadline remains 900 seconds.

For explicit root export, keep existing anonymous caller-owned publication. Root staging is validated, copied into an `O_TMPFILE` inode, changed to the NSS-selected caller owner, fsynced, and linked under generated `iod-export-<operation_id>.db` in the caller's home using no-replace publication. The helper never accepts an arbitrary destination path from argv.

Before linking the anonymous output, publish and fsync `RootExportIntentV1` under `/var/lib/appio/export-history-intent-<operation_id>.json`. It binds caller UID, source identity, generated destination, staging identity, verification, and each nullable cutoff field including `seq`. `VISIBLE_UNPROVEN` forbids linking until retry proves intent durability. If an output is already present on retry, adopt it only when its no-follow identity matches the durable intent. If the output is absent and the operation remains PREPARED, the helper may redo the verified backup and durably replace the unpublished intent with the new staging identity before a link attempt. Once an output link is present, the intent is immutable. A different final identity is `destination_exists` and preserves intent/output.

After output link succeeds and the caller output directory is fsynced, publish immutable `RootExportReceiptV1` at `/var/lib/appio/export-history-<operation_id>.json`. The receipt includes complete source/output identities, full verification, state `PUBLISHED`, and all four nullable cutoff fields including `seq`. Only after receipt durability may `RootExportWriter.remove_intent` remove the matching intent by operation ID and exact intent/receipt identities. Intent-removal uncertainty retries idempotently from the receipts. Status matches operation ID and caller UID, never a latest-result file.

The returned `ExportResult` preserves `path`, `boot_id`, `iod_epoch`, `seq`, and `cutoff_mono_ns`. All nullable evidence is carried through the exact wire result. Same-operation retry after timeout returns the matching immutable receipt rather than exporting again. Different operation, UID, or output identity is refused.

`disable` still runs `prepare_export` before service shutdown, retains its anonymous caller-owned output descriptor, stops the service, verifies clean shutdown, and passes the same `ExportResult` to `CollectorCoordinator.accept_export`. Its publication phase uses the same operation-ID-generated `iod-export-<operation_id>.db` destination and durable `RootExportIntentV1`/`RootExportReceiptV1` correlation as `export-history`. After clean shutdown and validated backup transfer to the anonymous inode, the helper durably publishes the intent before no-replace linking, fsyncs the caller output directory, durably publishes the receipt, and only then returns `export_state:"PUBLISHED"` with the matching receipt identity. This preserves the existing shutdown and import order while making status/retry operation-bound. A proven destination collision returns `destination_exists`; a failure without specific receipt or intent evidence returns `operation_unresolved`. A `disable` failure before export admission has null operation states and a bounded error as specified in section 7.3.

## 9. UI and status facts

Keep `system_services` and `sampling_period` in `SettingsDialog.ROWS`, and add `history_database` and `system_history`. Keep the existing default focus and support focus requests for both new keys. The console row uses `history_database_row`, `history_database_path`, `history_database_change`, `history_database_export`, and `history_database_status`. The system row uses `system_history_row`, `system_history_path`, `system_history_change`, `system_history_export`, and `system_history_status`.

The status protocol's optional `database_path` is the daemon-reported path. Extend frozen `ServiceFacts` by adding defaulted fields after existing positional fields: `configured_database_path`, `reported_database_path`, `database_path_observed_at`, `database_path_source`, and `namespace_snapshot_sha256`. The configured path comes from the validated effective systemd snapshot. The reported path comes only from the matched daemon status request. Keep them distinct. `production_probe` remains unprivileged and never stats, opens, or parses root-only database/transaction files. Silent-service readability and journal facts come only from the explicit read-only helper status response.

The console row shows the selected resolved path, pending destination and restart message, exact retained paths after completion, and `--db` override state. Change is disabled under `--db`. Cancel independently rechecks profile/source/generation/operation ID. Console Export targets the active database, not a pending destination, and never replaces an existing target.

The system row shows configured and daemon-reported paths independently. When a determinate configured path is silent/unconfirmed, show `configured, not confirmed`. A path mismatch shows both and `database_not_in_effect`. For an initially inactive/failed service, Change may complete without starting the service and the row remains not confirmed until a later daemon report. Export is enabled only with a determinate source and positive current readability evidence.

Periodic probes do not invoke polkit and cannot refresh privileged readability facts. A user-triggered `Check…` invokes one bounded read-only status helper call. Positive readability is cached for 30 seconds and bound to configured path and file `(dev, ino)`. Expiry or path/identity/result changes invalidate it. Authentication cancellation or timeout leaves readability unknown and Export disabled.

Helper work runs through the serialized SetupClient worker. Qt updates occur on the GUI thread through immutable replies. Each result is fenced by the operation ID and UI generation. On a long-operation timeout, issue at most one read-only status request after the child is reaped and the helper slot is released. Keep the dialog open, show `Checking…`, then display the matching receipt/stage or `Outcome unknown; Retry`. Never claim success from process exit alone.

## 10. Acceptance contracts for reviewed findings and required regressions

No acceptance test in this section is represented as a test of an already-implemented feature API. Existing source/tests may establish baseline behavior only. Future implementation tests must observe the contracts below through their real caller seams.

| Finding or required regression | Normative assertion |
| --- | --- |
| F-P3-01 retention/finalization ownership | Branch 0 admits only console CONFIG_WRITTEN or system DURABLE after a durable journal replacement, returns filesystem readiness, and leaves owner evidence untouched. Console publishes `RetentionReceiptV1`, stores its identity through a durable replacement and removes only with the matching CONFIG_WRITTEN record/receipt. System keeps DURABLE record/witness through retention, receipt and service/path checks, then publishes `SystemCompletionReceiptV1` before operation-bound removal. |
| F-P3-02 exact record and durability states | Schema inventory tests assert every `MoveRecordV1`, including console settings-parent identity and committed-settings digest, witness, retention receipt, completion receipt, request, root export intent/receipt, and result field exactly once. Fsync-failure tests distinguish `NOT_PUBLISHED`, `VISIBLE_UNPROVEN`, and `DURABLE`, and `RecordRemoval` outcomes. `VISIBLE_UNPROVEN` is never an on-disk stage and cannot enter rollback/start. |
| F-P3-03 root export and timeout correlation | Timeout after anonymous link preserves request and exact intent/receipt evidence. Same-operation retry returns the matching receipt, including caller UID, generated destination, verification, `seq`, and every nullable cutoff field. Different UID/operation/output cannot satisfy the request. A timeout without matching proof returns `operation_unresolved`. |
| F-P3-04 companion protocol synchronization | Descriptor substitution test proves the opened inode remains authoritative while `PRAGMA database_list` may show the public path. Test derived main/sidecar names and late WAL visibility. Decoder tests require the single canonical retained-path key, the exact 12-key legacy or full extended result shape, and rejection of partial extended shapes and unknown keys. Systemd fixtures include every queried property. |
| F-P3-05 first-use boundary | The gate probes only the parent and leaves absent default DB untouched. A separate daemon operation performs `O_EXCL|O_NOFOLLOW` main-file creation before first SQLite open. Missing configured non-default and journal-bound move sources fail before any SQLite call or file creation. Lock-file creation is tested separately. |
| Witness survives mutable journal replacement | Replace journal bytes/inode for allowed cleanup-only fields while preserving the immutable tuple and nonce. The gate accepts the matching witness. Independently change destination, destination identity, namespace digest, drop-in digest, boot ID, operation ID, or nonce and assert refusal. |
| Initially inactive/failed completion | With prior ActiveState `inactive` and separately `failed`, assert no `systemctl start`, preserve stopped state, verify effective destination and namespace, publish completion with null reported path when daemon did not answer, then remove only after receipt durability. |
| Nullable export cutoff compatibility | Test all-null cutoff evidence and independent null/non-null combinations for `boot_id`, `iod_epoch`, `seq`, and `cutoff_mono_ns`. Preserve `seq` through intent, immutable receipt, SetupResultV1, timeout retry, and `ExportResult`. |
| Post-start retention conflict and retry | Start an originally active service on destination, inject a no-replace retention collision, stop it, preserve post-start destination rows and DURABLE evidence, resolve the collision on retry, restart on destination, verify reported path, and remove the journal only after completion receipt/status verification. |
| F-P4-01 console finalization state | A crash after settings commit but before receipt publication re-reads exact canonical destination settings, verifies generation + 1, settings-parent identity and committed-settings digest, then persists `CONFIG_WRITTEN` with a complete PREPARED retention map through a DURABLE journal replacement. Reconciliation, receipt publication and journal removal reject any earlier console stage. |
| F-P4-02 completion service-state admission | Schema and decoder tests admit only `active`, `inactive` or `failed`. An initially active move requires active plus reported destination. An initially inactive/failed move requires inactive/failed plus null reported path. Transitional, unknown or missing states cannot publish VERIFIED or remove journal/witness. |
| F-P5-01 transaction-only descriptor scope | Replace a public basename after admission and prove each transaction/migration/export connection still reads the admitted inode with its descriptor open through close. Separately assert steady-state store APIs remain lock-admitted and tests prove cooperating writers quiesce before retirement. Record the same-owner path replacement boundary as outside this feature's threat model. |
| F-P5-02 exact drop-in durability result | Exercise every legal forward `DropInWriteResult` and restore `DropInRestoreResult` state/reason pair. Forward NOT_PUBLISHED maps to `dropin_write_failed` except `prior_identity_changed`, which maps to `database_path_indeterminate`. Restore NOT_PUBLISHED preserves exact target and parent pre-call state; VISIBLE_UNPROVEN maps to `configuration_durability_unknown` and cannot rollback/start/retain/remove. Test in-place present-file restoration on the operation-written `(dev, ino)`, absence restoration, prior parent-mode restoration, reload/effective old-path checks, and source rollback before prior-active restart. |
| F-P5-03 PREPARED startup gate | A durable system PREPARED record blocks a new ExecStartPre before service stop/move. With an already-active service, the gate does not stop it. Helper retry revalidates old config/source before resume or rollback. |
| F-P7-01 exact result-state compatibility | For every existing verb and both exact response shapes, admit all seven baseline `ServiceSummaryState` members and reject an unknown service token. Test `set-database` on the complete extended shape. Exercise every database/export enum member through its admitted invocation and matched-status request, every required/null cell in section 7.3, passive status, missing-proof status, disable before/after export admission, and each drop-in mapping. Reject unknown, cross-field, wrong-verb, partial-shape and null-required outcomes. Preserve the existing UI acceptance checks below. |
| F-P8-01 exact prior drop-in restoration | Begin with absent and present prior fixed targets. Inject daemon-reload failure after durable new publication. Prove restore accepts only the operation-written inode, returns durable exact prior bytes/metadata or no-follow absence with prior parent mode and parent fsync, preserves substitutions, and treats visible-but-unsynced restore as unproven. Retry after crash and parent-fsync failure. No source rollback or prior-active restart occurs before durable prior restoration, daemon-reload/effective old-path verification, and source restoration. |
| F-P8-02 empty systemd EnvironmentFiles collection | Against the exact query, accept a loaded response with the `EnvironmentFiles` property omitted as an empty collection. Also accept one explicitly empty property line. Reject any nonempty entry, mixed/duplicate empty entries, malformed entries, and an independently missing mandatory scalar. Verify an unsuccessful query and unloaded unit also refuse. |
| F-P9-01 present prior-drop-in identity through restore crash | Start with a present prior file. Durably bind `written_dropin_identity`, move the exact `prior_dropin_identity` to the operation-bound backup alias, and publish the operation inode. On rollback, remove only the bound operation inode and restore the exact prior inode from the backup alias. Crash after operation-inode unlink and before backup restore, then retry from the absent-fixed/identity-matching-backup state. Replace either name with a same-byte different inode and require `prior_identity_changed` without unlinking or overwriting it. |
| F-P9-02 prior fixed-parent mode restoration | Start with an empty parent at a non-`0711` mode, durably record its full parent identity and prior mode, then inject a failed reload after durable publication. Restore the exact absent drop-in and original parent mode, fsync, and verify both on that same parent identity. An unrelated entry found before mutation yields NOT_PUBLISHED/precondition_failed with target and parent unchanged. An entry appearing after target removal yields VISIBLE_UNPROVEN/parent_state_changed. Inject parent-mode setting/fsync failure, preserve unrelated entries, keep service stopped, and block source rollback until retry proves exact prior state. |
| F-P9-03 exact disable/export outcome table | Test direct pre-admission `disable` terminal error as null operation fields plus bounded error, and verify exact request correlation/removal. A status follow-up without durable evidence returns `operation_unresolved`. Test `PUBLISHED` for export-bearing `disable` only after matching durable receipt. Test direct generated-destination collision as `destination_exists`. Status returns that collision only with durable request-bound destination evidence, otherwise unresolved. Match all cases to one table/prose rule and reject cross-field or wrong-verb values. |
| F-P10-01 forward retry identity before journal gap | Stage and durably bind identity before public linking for initially absent and present prior targets. Inject a crash after link. Retry may verify/fsync only when the fixed target inode matches the durable binding. An absent or mismatched binding with a visible target returns `prior_identity_changed`, preserves the target and stops rollback/start. A same-byte inode substitute is always rejected. |
| F-P11-01 stage and bind before public drop-in publication | Inject `NOT_PUBLISHED` and `VISIBLE_UNPROVEN` during journal binding. Assert the fixed target and prior backup remain in their exact pre-call state and no operation public link is visible. `record_binding_unproven` maps to `record_durability_unknown` and preserves PREPARED. Retry rereads/fsyncs the journal and never adopts/binds from a visible fixed inode. Test operation-bound no-replace backup/restore for absent and present prior targets, same-byte collision, operation-inode unlink, backup recovery and parent/fsync failures. |


Additional acceptance coverage:

- Real schema-1 and schema-2 SQLite fixtures with nonzero table rows. Tests prove private-only schema-1 migration and complete schema/table/count/integrity/foreign-key and semantic-state checks.
- Transaction/migration/guard/copy/verification/export connections use the descriptor-bound opener and are tested for identity/lifetime. Steady-state console and daemon connections retain their lock-admitted APIs; tests prove cooperating writers quiesce before retirement. The same-owner path replacement boundary is stated explicitly.
- Creation, publication, retirement, retention, receipt, witness, startup, completion and record-removal crash windows preserve exact inode/bytes and recover only by schema-bound operation evidence.
- No-replace collision preserves unrelated target and transaction data. There is no history unlink path and no filename-pattern sweep.
- Console startup uses one resolved path across bootstrap store, managed source and collector. `--once`, direct calls and import boundaries retain baseline compatibility.
- Syntax failures are proven to occur before NSS/filesystem seams. Authenticated database-parent policy and namespace checks occur before helper mutation.
- `ProtectSystem`, `ProtectHome`, read-write/read-only/inaccessible paths, root/bind namespace properties, `LoadState`, and inactive-service handling are covered by real-format `systemctl show` fixtures and rootless filesystem seams.
- Systemd parser tests cover the exact query output where an empty `EnvironmentFiles` collection is omitted, a single empty value, nonempty/repeated entries, mixed/duplicate empty entries, each missing mandatory scalar, unsuccessful query, and unloaded unit. Only omission and a single empty value normalize to empty.
- Drop-in restore tests exercise exact original prior inode restoration from its backup alias, operation-inode unlink, retry after the unlink-before-rename crash point, same-byte inode substitutions at both names, prior absence, prior parent-mode restoration, fsync failures and required source-rollback/service-restart ordering.
- Stage-and-bind tests inject both journal durability outcomes and prove fixed public names remain in their exact prior state until a matching identity is durable. Tests cover no-replace prior backup, present-prior original-inode recovery, absent prior target, unrelated target collision, operation-inode unlink, prior-backup restoration failure, and parent fsync.
- **Drop-in durability results.** Inject failures at journal identity binding, public link, prior-backup rename/restore, operation-inode unlink, reload and parent fsync. Assert exact `DropInWriteResult` and `DropInRestoreResult` states/reasons and public mappings. No public link may precede durable identity binding. `NOT_PUBLISHED` proves the exact prior target state remains. `VISIBLE_UNPROVEN` blocks rollback/start/retention/removal. `DURABLE` publication requires exact desired bytes/metadata, durable journal-bound identity, exact prior-target disposition and all file/parent fsyncs. Prior-present rollback restores the original prior inode from its verified backup alias. Prior-absent rollback verifies no-follow absence and recorded parent mode. The backup alias is removed only by identity after the matching durable terminal receipt. Reload failure proves prior configuration and source restoration before prior-active restart.
- UI tests prove generation fencing, exact operation binding, one serialized timeout status follow-up, no periodic polkit, no inferred success, and truthful status for configuration/record durability outcomes.

## 11. Exact rootless regression commands

Run from the repository root after implementation. The command inventory below is preserved from the existing specification. The named new test files are implementation acceptance deliverables.

```bash
python -m pytest -q \
  tests/test_schema.py tests/test_store.py tests/test_store_overflow.py \
  tests/test_file_store.py tests/p4/test_file_history_isolation.py \
  tests/p3/test_history_export.py
```

```bash
python -m pytest -q \
  tests/test_database.py tests/test_settings.py \
  tests/p3/test_startup_move.py tests/p3/test_iod_database_path.py \
  tests/p3/test_ipc_status_database.py tests/p3/test_database_startup_gate.py
```

```bash
python -m pytest -q \
  tests/p3/test_setup_database.py tests/p3/test_setup_boundary.py \
  tests/p3/test_setup_files.py tests/p3/test_setup_service.py \
  tests/p3/test_setup_client.py tests/p3/test_history_export.py
```

```bash
python -m pytest -q \
  tests/p3/test_collector_window.py tests/p3/test_collector_owner.py \
  tests/p3/test_p3_entry.py
```

```bash
python -m pytest -q tests/test_packaging.py
bash packaging/arch/build-package.sh --check
python -m pytest -q
```

The package digest check runs after implementation sources are tracked and the package source digest is refreshed by the authorized implementation/package task. These commands do not include a host service transition or reboot.

## 12. Packaging and executable trust closure

1. Add tracked stdlib-only `data/libexec/appio-database-startup-check` with `#!/usr/bin/python -I`, installed at `/usr/lib/appio/database-startup-check`, mode `0755`, root-owned and not a symlink.
2. Add `ExecStartPre=/usr/lib/appio/database-startup-check` to `data/systemd/appio-iod.service` and install the unit at its existing package destination.
3. Keep `appio.database_startup_check` in the installed package module closure. Add the standalone installed executable path to both shim `_find_package_paths()` and `setup_boundary.production_runtime_paths()` trusted-runtime inventories. The pre-start executable has no argv path override and no environment-selected journal or witness name.
4. Add the executable, unit reference, database drop-in target, schema-specific journal/receipt decoders, request and witness checks, and startup gate to rootless packaging/trust tests.
5. Keep exactly the existing one polkit action and fixed `/usr/bin/appio-setup` path. Do not add an action or caller-selected command.
6. Keep `/usr/lib/appio` root-owned and non-writable. Update tracked-source digest only in the authorized implementation/package task, then require `packaging/arch/build-package.sh --check` to pass.

## 13. Planner sequencing

1. Define the exact shared schemas/codecs and descriptor-bound `open_database_fd`/verification operations. Prove schema-1 private migration, schema-2 validation, WAL snapshots, semantic rows and descriptor substitution. Keep the private in-memory schema reference and steady-state locked APIs distinct from transaction/database-byte openers.
2. Define temp sidecar inventory, `MoveRecordV1`, journal/receipt writers, typed forward `DropInWriteResult`, typed `DropInRestoreResult` for present/absent prior targets, O_TMPFILE stage, journal-before-public-link inode binding, no-replace backup/restore of the original prior target, parent identity/mode recovery, record durability, operation-bound removal and filesystem-only retention. Prove no public name appears before durable identity binding. Verify all forward/restore outcomes, same-byte substitution rejection, operation-inode rollback, prior backup recovery, fsync failures and owner-only finalization.
3. Implement console settings/profile locking, SetupRequestV1, typed FirstUseAdmission and startup recovery, then wire `__main__`, `--once`, bootstrap store, managed source and collector factory to one path.
4. Implement daemon DatabaseSelection/FirstUseAdmission, status path, full systemd parser including omitted-empty `EnvironmentFiles`, namespace digest, PREPARED/DURABLE startup gate and witness. The gate performs no SQLite connection. Add packaging reference only after rootless gate/parser tests.
5. Implement helper syntax-before-NSS, authenticated system database-parent policy, fixed argv, request adoption, exact decoder and `_launch_helper(argv)`. Then implement journal-bound O_TMPFILE drop-in staging and identity persistence before publication, no-replace backup/restore of the original prior target, recorded parent-mode recovery, reload, record stages, witness, retention, receipts, service checks and operation-bound removal.
6. Integrate root export intent/receipt around anonymous caller-owned publication for `export-history` and export-bearing `disable`, preserving the disable shutdown and coordinator-import order. Add console export/read-only status after request correlation and exact receipts.
7. Add UI rows last after path facts, request correlation, timeout recovery and every operation outcome are typed and observable.
8. Complete package/trust closure and source digest after tracked files exist. Run focused rootless groups above in order, then the full suite. Do not do host service operations in rootless validation.

## 14. Verification limits for this synchronization

This revision records the design and companion specification contracts. Feature implementation and acceptance execution remain pending. Static verification covers the mirrored schema block, numbered section inventory, canonical wire key, field-specific result grammar, recovery ownership, command inventory and planner ordering. Runtime verification results must identify the exact exercised implementation or baseline and retain their command and output evidence.
