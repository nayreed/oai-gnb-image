# oai-gnb

OpenAirInterface's 5G gNB (`nr-softmodem`) from [nayreed/openairinterface5g](https://github.com/nayreed/openairinterface5g), branch `aiot-rfsim`: OAI with 3GPP Rel-19 Ambient IoT (TS 38.291, 38.391), the gNB as the A-IoT Reader and the CU/DU split over F1.

Built and pushed by the fork's A-IoT CI (`.github/workflows/aiot-ci.yml`). `:latest` moves only after every test of a run has passed.

## Tags

| Tag | Is |
|:--|:--|
| `latest` | the newest `aiot-rfsim` commit that passed CI |
| `<commit>` | an `aiot-rfsim` commit, its first 8 characters, e.g. `2de03a49` |

```bash
docker pull ghcr.io/nayreed/oai-gnb:latest
```

## Run

The image runs as OAI's gNB image does: `entrypoint.sh` fills a configuration from the environment, then starts `nr-softmodem` with `USE_ADDITIONAL_OPTIONS`. The A-IoT deployments in the fork's `ci-scripts/yaml_files/5g_rfsimulator_aiot*` run it with the OAI 5G core, `oai-nr-ue` and [`oai-amber`](https://github.com/nayreed/oai-amber-image):

```bash
# in a checkout of the fork
REGISTRY=ghcr.io/nayreed/ TAG=latest AMBER_IMG=ghcr.io/nayreed/oai-amber:latest \
  docker/scripts/aiot_check_deployment.sh ci-scripts/yaml_files/5g_rfsimulator_aiot_t2_sa
```

It runs the deployment and checks it as CI does; each deployment's own `README.md` says what it shows.

## Related images

- [oai-nr-ue](https://github.com/nayreed/oai-nr-ue-image): the UE, from the same commit
- [oai-amber](https://github.com/nayreed/oai-amber-image): the A-IoT Reader, Tags and rfsim hub
