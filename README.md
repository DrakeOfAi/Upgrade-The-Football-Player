# Upgrade The Football Player

**An AI-assisted multiplayer Roblox game developed by DrakeOfAi.**

[![Play on Roblox](https://img.shields.io/badge/Play%20on-Roblox-222222?style=for-the-badge&logo=roblox)](https://www.roblox.com/ko/games/124507024645143/Upgrade-The-Football-Player)
[![Development Report](https://img.shields.io/badge/Development%20Report-PDF-2563EB?style=for-the-badge)](./Development_Report_DrakeOfAi.pdf)

A football-themed collection and progression game where players acquire eggs, escape chasers, hatch collectible footballers, upgrade their roster and trade with other players.

## Project overview

| | |
|---|---|
| Developer | DrakeOfAi |
| Platform | Roblox |
| Development | December 26–27, 2026 |
| Initial release | v191 |
| Documented final version | v230 |
| Stack | Roblox Studio, Luau, Roblox DataStore, Claude |
| Workflow | Human-led design, AI-assisted implementation and testing |

The initial release took approximately **22 elapsed hours**, with around four additional hours of improvements documented in the report.

## Gameplay and systems

- Seven themed zones, with egg acquisition, pursuit and hatching mechanics.
- 49 collectible footballers and a 13-level probability-based upgrade system.
- Persistent player progression, gold economy, speed training and base expansion.
- A fixed-price transfer market shared across game servers.
- Collection index, Best XI and team chemistry.
- Day/night cycle, special eggs and mutations.
- Interactive tutorial and mobile-oriented loading optimizations.

## Engineering highlights

The main engineering challenge was keeping cross-server transactions consistent during simultaneous requests and unexpected shutdowns. The project used authoritative trade records, atomic updates and persistent recovery tokens to reduce duplication and item loss.

| Evidence documented in the report | Result |
|---|---:|
| Simulated trades after a test-environment fix | 357,058 |
| Forced simulated server shutdowns in those runs | 63,437 |
| Observed item duplications/losses in those runs | 0 |
| Script count at v194 (AI-written) | 113 |
| Lines of code at v194 (AI-written) | 23,861 |

**Important limitation:** the trade counts come from simulations, not live Roblox traffic. Cross-server trading with two real accounts, full eight-player servers and low-end phones had not been verified at the time of the report.

## Human–AI collaboration

DrakeOfAi led the game concept, requirements, balance decisions, review, playtesting and release. Claude implemented the Luau code, automated tests and simulations, and helped analyze defects. The report documents the development decisions, test findings, limitations and implementation history.

## Development report

[**Read the full development portfolio (PDF)**](./Development_Report_DrakeOfAi.pdf)

The 67-page report includes the development timeline, system architecture, debugging case studies, balance simulations, test results and post-launch improvements. It is written primarily in Korean with an English abstract.

## 프로젝트 소개 (한국어)

축구 선수 알을 획득하고 방해꾼의 추격을 피해 부화시킨 뒤, 선수를 강화하고 수집·거래하는 Roblox 멀티플레이 게임입니다. 개발자 DrakeOfAi가 기획, 요구사항 정의, 의사결정, 결과 검토 및 출시를 주도하고 Claude가 코드 구현과 자동화 테스트를 담당했습니다.

- [실제 게임 플레이](https://www.roblox.com/ko/games/124507024645143/Upgrade-The-Football-Player)
- [개발 포트폴리오 보고서](./Development_Report_DrakeOfAi.pdf)

This repository is a development portfolio; the full game source is not included.
