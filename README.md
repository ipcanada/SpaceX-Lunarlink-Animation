# SpaceX Lunarlink Interactive Animation
## Mistral Nano 5 test

This project was created to test the performance of Mistral 5 Nano (NemoChonk-Nano-95B from Unsloth) on a Nvidia DGX Spark (GB10).

<p align="center"><img src="assets/banner.png" alt="Mistral 5 Nano NemoChonk" width="100%"></p>

[Demo](https://lunarlink.isael.com)

[Mistral 5](https://mistral.ai/news/mistral-5/)

[NemoChonk-Nano-95B](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)

<p align="center"><img src="assets/spacex-lunarlink.gif" alt="SpaceX Lunarlink Interactive Animation" width="100%"></p>

# SpaceX FCC FilingTechnical Summary

SpaceX’s **Lunarlink** is a proposed NGSO satellite system of **605 satellites** — **288 in lunar orbit** and **317 in cislunar space** — designed to provide high-speed connectivity, positioning/navigation/timing (PNT), and near-real-time lunar imagery for lunar missions and infrastructure. It uses SpaceX’s licensed NGSO systems and ground infrastructure. The filing requests **S-, Ku-, and Ka-band** spectrum for TT&C and limited user service. Satellites are **2,500 kg** each with a **400 m²** maximum cross-section and a **5-year** design life, launched by **Starship** and using their own propulsion to reach operational orbits. Primary backhaul is **optical ISLs to the Starlink LEO constellation**; RF links handle TT&C and limited user service. The filing includes detailed orbital envelopes, spectrum plans, antenna gains, PFD limits, and coordination requirements.

## 1. System Overview

| Parameter | Value |
|---|---|
| Total satellites | **605** |
| Lunar constellation | **288** |
| Cislunar constellation | **317** |
| System type | Non-geostationary orbit (NGSO) |
| Primary backhaul | Optical (laser) ISLs to Starlink LEO |
| RF bands requested | S, Ku, Ka |
| One-way latency | ~2.5 s (Earth–Moon distance ~384,000 km) |
| Spacecraft mass | 2,500 kg each |
| Max cross-sectional area | 400 m² |
| Design life | 5 years |
| Launch vehicle | Starship |
| Initial deployment orbit | LEO <300 km (or later elliptical orbits with apogee ~20,000 km or above GSO) |
| Disposal reliability goal | ≥0.99 (baseline ≥0.9) |

## 2. Orbital Parameters (Table A.2.1)

| Segment | Max sats | Orbit envelope |
|---|---:|---|
| A. Lunar constellation | 288 | Up to 10 shells; 300–1,800 km altitude; 50–90° inclination (Moon-referenced). 3–4 shells active. Additional shell <300 km with up to 10 sats for high-resolution imaging. |
| B. Cislunar cyclers | 48 | 9-day elliptical Earth–Moon cyclers; perigee 5,000–30,000 km; apogee ~323,000–348,000 km; nominal semi-major axis ~183,000 km; inclination 15–35°. |
| C1. Near-geosynchronous relays | 32 | Circular; 35,850 km nominal altitude; inclination 15–62°. |
| C2. Super-synchronous relays | 84 | Inclination 15–35°: circular 100,000–120,000 km; circular 140,000–160,000 km; elliptical perigee 180,000–200,000 km, apogee 260,000–280,000 km. |
| D1. Earth–Moon L1 | 10 | 7–20 day halo/Lissajous orbits near L1. |
| D2. Earth–Moon L2 | 10 | 7–20 day halo/Lissajous orbits near L2. |
| D3. Earth–Moon L4 | 43 | Short-period family; periods 10–28 days. |
| D4. Earth–Moon L5 | 43 | Short-period family; periods 10–28 days. |
| D5. Lunar distant retrograde | 47 | DROs around the Moon; periods 4–28 days. |
| **Total** | **605** | 288 lunar + 317 cislunar |

## 3. Spectrum — Earth/Space (Table A.2.2)

| Band | Space → Earth | Earth → Space |
|---|---|---|
| S | 2200–2290 MHz | 2025–2110 MHz |
| Ka | 18.8–19.3 GHz; 25.5–27.0 GHz | 22.55–23.15 GHz; 28.6–29.1 GHz |

## 4. Spectrum — Space/Space (Table A.2.3)

| Band | Space → Space |
|---|---|
| Ku | 10.7–13.4 GHz; 13.75–15.35 GHz; 15.43–15.63 GHz |
| Ka | 17.3–21.2 GHz; 21.4–23.6 GHz; 24.25–25.25 GHz; 25.5–31.0 GHz |

## 5. Antenna Gains

| Antenna | Gain / EIRP |
|---|---|
| Ku-band parabolic | 34–49.1 dBi |
| Ka-band parabolic | 34.8–48.3 dBi |
| S-band parabolic | 27 dBi |
| S-band low-gain | 8 dBi |
| Ka-band phased-array ISL | Max EIRP density 18.4 dBW/MHz |
| Ku-band TT&C radio | 14.0–14.5 GHz transmit; 10.7–12.7 GHz receive; 37.2 dBi; max EIRP 38.2 dBW |

## 6. Representative Altitudes, Steering Angles, Coverage (Table A.3.1)

| Altitude (km) | Max steering angle α (deg) | Coverage radius r (km) |
|---:|---:|---:|
| 5,000 | 33.51 | 5,175 |
| 35,850 | 8.55 | 7,954 |
| 100,000 | 3.39 | 8,528 |
| 140,000 | 2.46 | 8,632 |
| 180,000 | 1.93 | 8,691 |
| 218,462 | 1.60 | 8,727 |
| 320,003 | 1.10 | 8,783 |
| 374,484 | 0.94 | 8,801 |
| 378,022 | 0.94 | 8,801 |

## 7. Tx Beam Mapping (Table A.4.4-1)

| Altitude (km) | Orbit segment | Tx beams |
|---:|---|---|
| 5,000 | B. Cislunar cyclers | Tx201–Tx228 |
| 35,850 | C1. Near-GSO relays | Tx101–Tx128 |
| 100,000 | C2. Super-synchronous (100–120k) | Tx301–Tx328 |
| 140,000 | C2. Super-synchronous (140–160k) | Tx401–Tx428 |
| 180,000 | C2. Super-synchronous (elliptical) | Tx501–Tx528 |
| 218,462 | D5. Lunar distant retrograde | Tx601–Tx628 |
| 320,003 | D1, D2. L1 and L2 | Tx801–Tx828 |
| 374,484 | A. Lunar constellation | Tx1–Tx28 |
| 378,022 | D3, D4. L4, L5 | Tx701–Tx728 |

## 8. PFD Limits

| Band | Limit |
|---|---|
| Ka 18.8–19.3 GHz | N = 605; X = 14.59 dB; limit **−129.59 dB(W/m²)/MHz** for 0–5° AoA. For 5–25°: −115 − X + ((10+X)/20)(δ−5). For 25–90°: −105 dB(W/m²)/MHz. |
| S 2200–2290 MHz | −154 dB(W/m²)/4 kHz for 0–5° AoA, increasing to −144 dB(W/m²)/4 kHz for 25–90°. |
| Ka 25.5–27.0 GHz | −115 dB(W/m²)/MHz for 0–5° AoA, increasing to −105 dB(W/m²)/MHz for 25–90°. |
| Ku phased arrays | No PFD tables; limit power/pointing if Earth falls within the main beam. |

## 9. Spacecraft, Deployment, Disposal

| Parameter | Value |
|---|---|
| Launch | Starship, initially LEO <300 km (or later elliptical orbits with apogee ~20,000 km or above GSO) |
| Propulsion | Own redundant propulsion (Starlink heritage) for orbit-raise, station-keeping, collision avoidance, disposal |
| End-of-life | Lunar-orbiting sats propulsively deorbit to targeted lunar surface areas (coordinated with NASA); others use graveyard, heliocentric, or controlled Moon-impact options |
| Passivation | Yes; no operational debris; no passive decay |
| User terminals | Reinforced “Roam – Interplanetary” style for vehicles, habitats, crews; flat ground antennas similar to Starlink for the lunar surface |
| Additional capabilities | Near-real-time lunar surface imagery; PNT services |

## 10. Communications & Coordination

| Item | Detail |
|---|---|
| Primary backhaul | Optical ISLs to existing Starlink LEO constellation (outside FCC jurisdiction) |
| RF TT&C | S-band and Ka-band via the same licensed earth stations used by Starship |
| Space-to-space RF | Ku- and Ka-band for TT&C with in-orbit Starlink/Lunarlink satellites; Ku- and Ka-band phased-array ISLs for translunar satellites accompanying Starships/other spacecraft |
| GSO coordination | 18.8–19.3 GHz and 28.6–29.1 GHz |
| NGSO-NGSO sharing | Commission’s spectrum-sharing requirements |
| Radio Astronomy Service | Protected, including far side of the Moon; NASA/NSF coordination |
| U.S. government networks | Coordination including NASA’s Near Space Network |

---

*Source: SpaceX LunarLink FCC Attachment A — Technical Information to Supplement Schedule S.*
