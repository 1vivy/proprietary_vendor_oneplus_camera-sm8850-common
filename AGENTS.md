# PROJECT KNOWLEDGE BASE
**Project:** proprietary_vendor_oneplus_camera-sm8850-common
**Seeded-at-ref:** camera-port/16.0
**Seeded-at-oid:** c9b0760407740e8853bbf660bddc3d407efe09d3
**Seeded-at-date:** 2026-08-14
**Generated-policy-sha256:** 831fceec497e89cad3d18f57f71d7d9fbc2bf2498062efbc079821f326bd17f0

## UPSTREAM DISTILLATION

### Seed authority and delivery relationship

The measured fork seed is the merge base `c9b0760407740e8853bbf660bddc3d407efe09d3`, not the moving tip of the named ref. Live `camera-port/16.0` is `2f213bc21ddac2b33c9bf9c2d6c1393a3c68bb76`, one commit ahead of that seed. The delivery parent is the distinct sibling `0c72ca8daa31d97630437bc1af49a70d2d70010d`, also one commit ahead of the seed. The live and delivery commits have distinct stable patch IDs; never collapse the live root into the seed or regenerate this guide from the live-only delta.

Seed-only comparison fact: the seed-to-delivery delta changes one existing payload object without changing the declared path set. Live camera-port instead removes five undeclared OEM camera-layer payloads. These are comparison facts, not descriptions of content added by this guidance carrier.

### Scope, layout, and ownership

This repository is a generated proprietary payload carrier. It packages prebuilt applications, native libraries, framework jars, services, firmware, permissions, configuration, and generated Android build declarations. It does not own open framework contracts, extraction policy, or SELinux policy.

Current delivery-parent paths:

- **CURRENT_PATH:** `Android.bp` declares the Soong namespace and generated prebuilt modules with measured dependency edges.
- **CURRENT_PATH:** `Android.mk` establishes the generated Make location; `camera-sm8850-common-vendor.mk` is the product integration surface that exports the namespace, copy rules, and package list.
- **CURRENT_PATH:** `BoardConfigVendor.mk` is the generated board-side entry point and is currently declaration-only.
- **CURRENT_PATH:** `.gitattributes` assigns proprietary payload patterns to Git LFS; `.lfsconfig` selects the repository's LFS endpoint.
- **CURRENT_PATH:** `proprietary/odm/` carries ODM services, init fragments, VINTF manifests, trusted firmware, and native libraries.
- **CURRENT_PATH:** `proprietary/product/` carries camera/AI applications, their native libraries, and product camera configuration.
- **CURRENT_PATH:** `proprietary/system/` and `proprietary/system_ext/` carry partition-matched applications, framework jars, permissions, and native libraries.
- **CURRENT_PATH:** `proprietary/vendor/` carries vendor libraries and sensor configuration consumed beside the camera stack.

The paired open camera integration repository owns source declarations, extraction scripts, proprietary-file inventory, fixups, and camera SELinux policy. Device/product repositories decide where to inherit `camera-sm8850-common-vendor.mk`. Keep framework APIs, typed Lineage/crDroid adapters, service policy, and device-specific payload choices in their narrow source owners rather than introducing them here.

### Build graph and integration boundaries

`Android.bp` is generated and mixes shared-library, executable, application, DEX, XML, and filegroup prebuilts. Module ownership and partition attributes are build metadata, not proof that a blob defines a public API. `camera-sm8850-common-vendor.mk` maps payloads to matching output partitions and lists packaged modules. Init, permission, and VINTF payloads are composition inputs; do not duplicate their registrations in this repository or infer SELinux allow rules from their mere presence.

When an open implementation replaces a proprietary service, update the source-side extraction declaration and regenerate this payload repository so the object, Soong module, product package/copy rule, init/VINTF reference, and any source-side policy move together. Never retire or add a payload by hand-editing only one generated declaration.

### Extraction and LFS constraints

Treat generated declarations and every file under `proprietary/` as extraction output. Do not patch binary bytes, inspect secrets, rewrite LFS pointers, or hand-edit generated module/copy lists. Use the paired extraction workflow for payload changes, then review declaration-to-payload parity, partition placement, ELF dependency closure, package replacement, and stale init/VINTF references. A clean Git checkout is not proof of LFS hydration; verify LFS state explicitly before any extraction refresh or build consumption.

### Upstream conventions

History favors camera- or repository-scoped imperative subjects and explicit regeneration/extraction intent. Preserve generated-file headers. Proprietary sync changes must explain the source-side extraction reason and keep paired source/payload changes together. This internal guidance commit is metadata only; later implementation deltas belong above it and must be recorded under `OUR DELTAS` by exact topic commit OID.

### Safe, read-only verification

Run from the repository root. These commands inspect declarations and object identity without printing proprietary payload bytes:

- **CURRENT_COMMAND:** `git status --short` checks that no generated declaration or payload is dirty.
- **CURRENT_COMMAND:** `git diff --check` checks textual changes for whitespace errors.
- **CURRENT_COMMAND:** `git lfs status` checks index/worktree LFS state; it does not establish that every required remote LFS object is available.
- **CURRENT_COMMAND:** `git lfs ls-files` inventories LFS-managed paths without dumping payload content.
- **CURRENT_COMMAND:** `git diff --name-status c9b0760407740e8853bbf660bddc3d407efe09d3..0c72ca8daa31d97630437bc1af49a70d2d70010d` reproduces the bounded seed-to-delivery path delta.
- **CURRENT_COMMAND:** `git merge-base 2f213bc21ddac2b33c9bf9c2d6c1393a3c68bb76 0c72ca8daa31d97630437bc1af49a70d2d70010d` must return the recorded seed.
- **CURRENT_COMMAND:** `git grep -n 'Automatically generated file. DO NOT MODIFY' -- Android.bp Android.mk BoardConfigVendor.mk camera-sm8850-common-vendor.mk` confirms generated entry-point headers.

Do not run extraction, mutate payloads, or perform a build merely to validate this guidance carrier.

## OUR DELTAS

None at seed. Later entries must name topic commit OIDs and must not rewrite upstream truth.
