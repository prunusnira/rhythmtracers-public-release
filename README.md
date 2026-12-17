# Rhythm Tracers - Download GitHub Page

## 최신버전

![Version](https://img.shields.io/badge/RhythmTracers-v0.2.00.00-brightgreen.svg)
![Publish](https://img.shields.io/badge/Published_at-2026-12-17T03:06:58Z-blue.svg)

https://github.com/prunusnira/rhythmtracers-public-release/releases/tag/0.2.00.00

## Rhythm Tracers에 대해

- Rhythm Tracers는 BMS 형식의 파일을 플레이 할 수 있는 BMS 구동기입니다
- 통상 BMS를 4, 5, 6, 8키로 플레이 할 수 있습니다

## 특징

- 재생 디바이스로 ASIO를 사용할 수 있습니다
- 노트 이펙트 (배치) 로 사용자가 위치를 지정하는 '커스텀 랜덤' 기능이 있습니다
- 플레이 데이터를 보관하여 자신과의 실시간 1:1 대결을 해볼 수 있습니다

### 지원 형식

- U_E팩 4, 6, 8키를 지원합니다
- Aery팩 5키를 지원합니다
- 통상 BMS는 4, 5, 6, 8 어떤 형식으로도 플레이 할 수 있습니다

## 설명서

https://prunusnira.notion.site/Rhythm-Tracers-Alpha-Test-34216cef3d1647a58af6350509dfd9cc

## 최신 릴리즈 변경사항

# 설명서

https://prunusnira.notion.site/Rhythm-Tracers-34216cef3d1647a58af6350509dfd9cc

---

## 변경사항

### 네트워크 모드 추가

- 기존 PLAY MODE의 이름을 SINGLE PLAY로 변경
- 새롭게 MULTI PLAY 모드를 추가
- SINGLE PLAY에서는 네트워크 관련 메뉴 선택이 불가능하도록 변경되었습니다

### 네트워크 모드 동작

- 기존의 1:1 대전만 지원하던 방식을 최대 8인 대전이 가능하도록 변경했습니다
- 호스트는 플레이어/관전자를 자신 포함하여 최대 8명까지 받을 수 있는 방을 만들 수 있습니다
- 플레이어는 최소 2명에서 최대 8명까지 설정할 수 있습니다
- 플레이어가 2명이라면 1:1 화면에서 플레이가 진행되며, 3명 이상의 플레이어가 존재하면 전용 멀티플레이 화면에서 진행됩니다
- 호스트와 별개로 방장 개념이 존재하여 방장이 원하는 곡과 모드를 선택하고 다른 플레이어의 준비 상태가 확인되면 게임을 진행합니다
- 이 때 관전자는 준비 설정이 필요하지 않습니다
- 방장을 다른 사람에게 이관하더라도 호스트 기능은 유지되며, 호스트의 연결이 종료되면 방의 모든 플레이어의 접속이 종료되어 모드 선택 화면으로 이동합니다


!! 중요: 네트워크 모드는 BETA 입니다

---
