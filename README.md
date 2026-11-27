<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nayreed/oai-gnb-image/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/nayreed/oai-gnb-image/main/assets/banner-light.svg" alt="oai-gnb: the 5G gNB that is also an Ambient IoT Reader" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.3gpp.org/dynareport/38291.htm"><img src="https://img.shields.io/badge/3GPP-Rel--19%20Ambient%20IoT-1f6feb?style=flat-square" alt="3GPP Rel-19 Ambient IoT"></a>
  <a href="https://www.3gpp.org/dynareport/38291.htm"><img src="https://img.shields.io/badge/TS%2038.291-V19.3.0-1f6feb?style=flat-square" alt="TS 38.291 V19.3.0"></a>
  <a href="https://www.3gpp.org/dynareport/38391.htm"><img src="https://img.shields.io/badge/TS%2038.391-V19.4.0-1f6feb?style=flat-square" alt="TS 38.391 V19.4.0"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/ghcr.io-nayreed%2Foai--gnb-24292f?style=flat-square&logo=docker&logoColor=white" alt="ghcr.io/nayreed/oai-gnb">
  <img src="https://img.shields.io/badge/platform-linux%2Famd64%20(AVX2)-24292f?style=flat-square" alt="linux/amd64 with AVX2">
  <img src="https://img.shields.io/badge/base-Ubuntu%2024.04-24292f?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu 24.04">
  <a href="https://github.com/duranta-project/openairinterface5g/blob/develop/LICENSE"><img src="https://img.shields.io/badge/license-CSSL%20v1.0-24292f?style=flat-square" alt="License CSSL v1.0"></a>
</p>

**oai-gnb** is OpenAirInterface's 5G gNB with a **3GPP Rel-19 Ambient IoT (A-IoT) Reader built in**. One
`nr-softmodem` runs the 5G cell *and* reads battery-free A-IoT devices (Tags) in the same carrier: it sends
Reader-to-device (R2D) commands in downlink PRBs the 5G scheduler leaves free, and decodes the devices' backscattered
device-to-Reader (D2R) answers in reserved uplink PRBs, as TS 38.291 and TS 38.391 define them.

Everything else is OAI's gNB: the same entrypoint, configuration files and options. It replaces
`oaisoftwarealliance/oai-gnb` in an existing deployment by changing one image name, and A-IoT stays off until you
configure it.

> [!NOTE]
> This is not an official OpenAirInterface image. It is built from `nayreed/openairinterface5g` (branch `aiot-rfsim`),
> a fork of [Duranta OpenAirInterface](https://github.com/duranta-project/openairinterface5g). OAI's own gNB image is
> [`oaisoftwarealliance/oai-gnb`](https://hub.docker.com/r/oaisoftwarealliance/oai-gnb).

## Why oai-gnb

- **Ambient IoT inside a live 5G cell.** The A-IoT link shares the carrier with NR instead of needing its own radio.
  The R2D goes into DL PRBs your `dl_prbblacklist` keeps free, after each slot's NR channels; the D2R into UL PRBs your
  `ul_prbblacklist` holds. CI checks that the UE keeps its 5G user plane while the Tags are being read.
- **The standard, clause by clause.** Waveforms, channel coding and MAC PDUs come from OAI's A-IoT library: TS 38.291
  V19.3.0 (R2D §6.2, D2R §6.1, coding clause 8) and TS 38.391 V19.4.0 clause 6. Where 3GPP leaves a choice open,
  such as the receivers, the documentation says so.
- **Five Reader protocols, one setting away.** `broadcast`, `unicast`, `registration`, `adaptive_aloha` and `gen2_q`,
  written in C on the 38.391 MAC.
- **A drop-in for OAI's gNB.** On 2026-11-27, OAI's own `5g_rfsimulator` deployment ran unchanged with this image
  and `oai-nr-ue`: the UE registered with the OAI 5G core (v2.2.1), got its address and pinged the data network with
  no loss.
- **Tested before it is tagged.** `:latest` moves only after a full CI run passes: unit tests of every part, the A-IoT
  link at the TS 38.191/38.194 sensitivity points, and two end-to-end 5G deployments.
- **Results you can analyse.** The Reader writes every R2D it sent and every D2R it decoded (`reader_tx.csv`,
  `reader_rx.csv`) and its protocol's own tables.

## What it does

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nayreed/oai-gnb-image/main/assets/overview-dark.svg">
    <img src="https://raw.githubusercontent.com/nayreed/oai-gnb-image/main/assets/overview-light.svg" alt="An A-IoT deployment: the gNB from oai-gnb, the UE from oai-nr-ue, rfsim_hub, Tags, a CW node and amber.sink from oai-amber, and OAI's 5G core" width="100%">
  </picture>
</p>

The gNB pages the Tags with R2D frames: OFDM symbols of Manchester-coded chips that a Tag's envelope detector can
decode. A Tag answers by switching its reflection of a carrier wave, a D2R frame at T<sub>R→D</sub> after the R2D it
answers. The gNB's receiver finds those frames under its own carrier, tens of dB stronger, and with SIC cancels each
one it decoded and searches again, so a weaker answer under a stronger one can still be read. The carrier comes from a CW node
in time-division with the R2D, the arrangement Rel-19 specifies, or from the gNB itself (`r2d_carrier = 1`).

In the deployments, every node runs as its own container and [`rfsim_hub`](https://github.com/nayreed/oai-amber-image)
adds their IQ samples up as each would hear them, so a Tag only harvests and answers while a carrier really reaches
it, and two Tags really collide.

## Features

| Feature | Settings (`aiot` section) | Reference |
|:--|:--|:--|
| R2D in DL PRBs, from symbol 0 or 7, DL slots only, never clipped | `r2d_prb_start`, `r2d_n_rb`, `r2d_power_offset_dB` | TS 38.291 §6.2 |
| D2R receiver in reserved UL PRBs | `d2r_prb_start`, `d2r_n_rb`, `d2r_noise_counts` | TS 38.291 §6.1 |
| Successive interference cancellation of D2R frames | `d2r_sic` | receiver: this code's choice |
| The gNB's own carrier whenever no R2D is sent | `r2d_carrier` | TR 38.769 §6.8.1, CW case 1-1 |
| Reader MAC and its protocol | `protocol`, `params`, `nodes` | TS 38.391; protocol policy is this code's own |
| Search of each D2R's frequency (Device 2a) | `d2r_max_freq_offset_hz` | TR 38.769 §5.2.1.2, study only |
| A UE as the Reader: its PRBs, occasions and R2D power | `ue_reader_*` | Rel-20 work, experimental |
| Tag data forwarded as UDP | `data_dest` | not specified |
| Run log for analysis | `output_dir` | — |

Every key also works on the command line, e.g. `--aiot.protocol registration --aiot.nodes 0-3`.

## Status

Each A-IoT deployment says how far 3GPP has specified it. The gNB takes part in these:

| Deployment | Reader | Status |
|:--|:--|:--|
| Topology 1, a CW node in time-division with the gNB's R2D | gNB | ![Rel-19 reference](https://img.shields.io/badge/Rel--19-reference-2da44e?style=flat-square) D1T1-B, RP-252105 §4.1 |
| Topology 1, the CW node always on | gNB | ![experiment](https://img.shields.io/badge/coexistence-experiment-8250df?style=flat-square) excluded by TS 38.194 §8.1 |
| Topology 1, Device 2a with the large frequency shift | gNB | ![study case](https://img.shields.io/badge/TR%2038.769-study%20case-8250df?style=flat-square) |
| Topology 2, the gNB configures a UE Reader, across F1 handovers | UE | ![Rel-20 experimental](https://img.shields.io/badge/Rel--20-experimental-bf8700?style=flat-square) D2T2-B |
| Topology 3, the Reader split between the gNB and a UE | gNB + UE | ![not specified](https://img.shields.io/badge/3GPP-not%20specified-6e7781?style=flat-square) TR 38.848 §4.2.1.3 only |

## Quick start

Pull it:

```bash
docker pull ghcr.io/nayreed/oai-gnb:latest
```

**As OAI's gNB.** Point any OAI deployment at this registry. With OAI's public RF-simulator deployment:

```bash
git clone --depth 1 https://github.com/duranta-project/openairinterface5g
cd openairinterface5g/ci-scripts/yaml_files/5g_rfsimulator
export REGISTRY=ghcr.io/nayreed/ TAG=latest
docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn   # then wait until docker compose ps shows them healthy
docker compose up -d oai-gnb
docker compose up -d oai-nr-ue
docker exec rfsim5g-oai-nr-ue ping -I oaitun_ue1 -c 5 192.168.72.135
```

**As an A-IoT Reader.** Add an `aiot` section to the gNB's configuration and keep its PRBs out of the NR scheduler:

```
aiot = {
  r2d_prb_start = 0;         # first DL PRB of the R2D
  r2d_n_rb = 3;
  d2r_prb_start = 15;        # first UL PRB of the D2R
  d2r_n_rb = 7;
  d2r_sic = 1;               # cancel each decoded D2R and look again
  protocol = "broadcast";    # or unicast, registration, adaptive_aloha, gen2_q
  nodes = "0-3";             # the Tags' node ids
  output_dir = "/tmp/aiot";  # reader_tx.csv, reader_rx.csv and the protocol's tables
};
gNBs = ({ ... dl_prbblacklist = "0,1,2"; ul_prbblacklist = "15,16,17,18,19,20,21"; ... });
```

The Tags, the CW node and the shared air come from [`oai-amber`](https://github.com/nayreed/oai-amber-image), whose
`amber-compose` writes a whole deployment, this gNB included, from one scenario file.

## Tags

| Tag | Is |
|:--|:--|
| `latest` | the newest `aiot-rfsim` commit whose CI run passed |
| `<commit>` | one `aiot-rfsim` commit, its first 8 characters, e.g. `2de03a49`: pin this for reproducible runs |

## Image details

| | |
|:--|:--|
| Platform | `linux/amd64`, any x86-64 CPU with AVX2 (built for `-march=haswell`, GFNI off) |
| Base | Ubuntu 24.04 |
| Size | about 180 MB compressed |
| Program | `/opt/oai-gnb/bin/nr-softmodem`, started by OAI's `entrypoint.sh` |
| Radios | rfsimulator, with OAI's UHD 4.8 and BladeRF libraries; the A-IoT Reader is tested on rfsimulator only |
| Labels | `org.opencontainers.image.revision` is the commit it was built from |

## Related images

| Image | What it adds |
|:--|:--|
| [`ghcr.io/nayreed/oai-nr-ue`](https://github.com/nayreed/oai-nr-ue-image) | the UE, from the same commit, which can be an A-IoT Reader too |
| [`ghcr.io/nayreed/oai-amber`](https://github.com/nayreed/oai-amber-image) | the Tags, the CW node, `rfsim_hub`, `amber.sink` and `amber-compose` |
| [`oaisoftwarealliance/oai-amf`, `oai-smf`, `oai-upf`](https://hub.docker.com/u/oaisoftwarealliance) | OAI's 5G core, unchanged |

## Documentation

In the fork (`nayreed/openairinterface5g`, branch `aiot-rfsim`, access on request): `openair1/PHY/AIOT/README.md` (the
PHY and every `aiot` key), `openair2/LAYER2/AIOT_MAC/README.md` (the protocols, and how to write one) and
`ci-scripts/yaml_files/5g_rfsimulator_aiot*/README.md` (each deployment, its status and its limits). For the gNB
itself: [OAI's documentation](https://github.com/duranta-project/openairinterface5g/blob/develop/doc/README.md).

## License

OpenAirInterface is distributed under the
[Collaborative Standards Software License v1.0](https://github.com/duranta-project/openairinterface5g/blob/develop/LICENSE)
(CSSL); see its [NOTICE](https://github.com/duranta-project/openairinterface5g/blob/develop/NOTICE) for the other
licenses in the software. The image also contains Ubuntu packages and other third-party software under their own
licenses. You are responsible for complying with all of them when you use, change or redistribute the image.

OpenAirInterface and Duranta are the names of their owners. This image is not affiliated with or endorsed by the
OpenAirInterface Software Alliance or LF Networking.
