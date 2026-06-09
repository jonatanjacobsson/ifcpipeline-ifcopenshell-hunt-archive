# IfcPipeline IfcOpenShell concurrency hunt archive

Archived **2026-06-09** from the main
[`ifcpipeline`](https://github.com/jonatanjacobsson/ifcpipeline) repo so May 2026
SIGSEGV / concurrency research does not clutter production development.

This directory is **outside** the ifcpipeline git repo. Production mitigation
remains: cap concurrent heavy ifcopenshell jobs per host (see
`IFCOPENSHELL_CONCURRENCY_RESEARCH.md`).

## Contents

| Path | What |
| --- | --- |
| `HUNT_REPORT_*.md` | Host-hunt write-ups (May 2026) |
| `IFCOPENSHELL_*.md` | Regression notes and concurrency research |
| `UPSTREAM_ISSUE_DRAFT.md` | Draft IfcOpenShell upstream issue |
| `scripts/` | Parallel hunt harness, kernel experiments, repro wrapper |
| `patches/` | Candidate IfcOpenShell fixes (not applied to workers) |

## Related archives

- [`ifcpipeline-minio-pilot-archive`](../ifcpipeline-minio-pilot-archive/) — MinIO → SeaweedFS pilot (2026-06)
