<!-- wiki-page: Docker-community | source: docker/community/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-28T05:20:03Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Operations > Docker

# ThemisDB Community Docker Images

Community Docker images are located at the **repository root** for backwards
compatibility and ease of use:

| File                         | Description                                  |
|------------------------------|----------------------------------------------|
| `../../Dockerfile`           | Production multi-stage image (COMMUNITY)     |
| `../../Dockerfile.community-simple` | Simplified image (faster local builds) |
| `../../docker-compose.yml`   | Community compose setup                      |

## Usage

```bash
# Production image
docker build -f Dockerfile -t themisdb:latest .

# Simplified image (faster, no vcpkg)
docker build -f Dockerfile.community-simple -t themisdb:community-simple .
```

## Branch policy

Community Docker images are the **only** Docker images allowed in the `community`
branch (Community release lane). Hyperscaler and Enterprise Docker images live
in `docker/hyperscaler/` and `docker/enterprise/` respectively and are blocked
from `community` by the PR path gate.

The historical branch name `main` is legacy-only and has been replaced by `community`
for new release-lane work.

See [RELEASE_STRATEGY.md](https://github.com/makr-code/ThemisDB/blob/develop/RELEASE_STRATEGY.md) and [BRANCHING_STRATEGY.md](https://github.com/makr-code/ThemisDB/blob/develop/BRANCHING_STRATEGY.md) for details.


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)
