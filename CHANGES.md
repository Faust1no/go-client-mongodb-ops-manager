# Fork Changes

This file records every divergence from the upstream
[go-client-mongodb-ops-manager](https://github.com/mongodb/go-client-mongodb-ops-manager)
SDK. Keep it up to date whenever a change is made so that upstream patches can
be re-applied without a full tree diff.

---

## 1. `opsmngr/projects.go` — `Update` method added

**Why:** The upstream `ProjectsService` interface had no method for mutating an
existing project. The Ops Manager API only allows one field to be updated after
creation: `ldapGroupMappings`. Without this method the Crossplane Project
controller cannot reconcile LDAP group drift.

**What was added:**

- `Update` added to the `ProjectsService` interface (line 66).
- `ProjectsServiceOp.Update` implementation: sends
  `PATCH /api/public/v1.0/groups/{projectId}` with a partial `Project` body.

**Re-apply guidance:** Check whether upstream has added its own `Update` (or
equivalent) to `ProjectsService`. If so, verify the method signature and HTTP
verb match (upstream may use PUT or a different path). If not, re-apply this
addition after merging.

---

## 2. `opsmngr/s3_oplog_store_config.go` — new file

**Why:** The upstream SDK covers snapshot blockstores
(`/admin/backup/snapshot/s3Configs`) but not oplog stores
(`/admin/backup/oplog/s3Configs`). The Crossplane S3OplogStore controller
requires CRUD access to the oplog store endpoint.

**What was added:**

- New file `opsmngr/s3_oplog_store_config.go` (90 lines).
- `S3OplogStoreConfigService` interface with `List`, `Get`, `Create`,
  `Update`, `Delete`.
- `S3OplogStoreConfigServiceOp` implementation following the standard `service`
  alias pattern used by every other service in this SDK.
- Reuses the existing `S3Blockstore` and `S3Blockstores` types — the oplog
  store API returns the identical JSON shape. No new types were added.
- API base path constant: `api/public/v1.0/admin/backup/oplog/s3Configs`.

## 3. `opsmngr/opsmngr.go` — two lines to register the new service

**Why:** Required companion change to expose `S3OplogStoreConfigService` on the
`Client` struct, consistent with how every other service is registered.

**What was added:**

- Field `S3OplogStoreConfig S3OplogStoreConfigService` on the `Client` struct.
- Initialization `c.S3OplogStoreConfig = &S3OplogStoreConfigServiceOp{Client: c}`
  in `NewClient()`.

**Re-apply guidance:** When merging an upstream `opsmngr.go`, add these two
lines in the same positions relative to the `S3BlockstoreConfig` field and its
initialization — they follow the exact same pattern.

---

## Adding a new service — prompt template

When a new Ops Manager API endpoint needs to be exposed, use the following
prompt. It captures all the conventions this SDK uses so the output is
consistent with existing services.

```
We are working in the forked go-client-mongodb-ops-manager SDK at
../go-client-mongodb-ops-manager. The fork follows these strict conventions:

1. Every service is a new file named after the resource, e.g.
   opsmngr/s3_oplog_store_config.go.

2. The file declares:
   - A package-level const for the base path:
       const <name>BasePath = "api/public/v1.0/<path>"
   - A Service interface with List, Get, Create, Update, Delete
     (omit any that the API does not support).
   - A ServiceOp type that is just:
       type <Name>ServiceOp service
   - A compile-time interface guard:
       var _ <Name>Service = &<Name>ServiceOp{}
   - Method implementations that call s.Client.NewRequest / s.Client.Do.
   - Get and Update must guard against empty id with NewArgError("id", "must be set").
   - Reuse existing types from the SDK if the API returns the same JSON shape.
     Only define new types if the shape is genuinely different.

3. opsmngr.go gets exactly two lines:
   - A field on Client:  <Name>Service  <Name>Service
   - An init line in NewClient():  c.<Name> = &<Name>ServiceOp{Client: c}
   Both go immediately after the closest related existing service.

4. After writing the code, add an entry to CHANGES.md following the format
   of the existing entries: Why, What was added, Re-apply guidance.

The new endpoint is: <HTTP method> <path>
The response type is: <describe or paste the JSON shape>
Reuse existing type <ExistingType> / define a new type <NewType> because <reason>.
```
