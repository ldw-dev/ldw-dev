# 안녕하세요

AI를 도구로 삼아 필요한 것을 직접 만들어 보는 학생입니다. 카메라와 모터로 움직이는 장치부터 매일 쓰는 AI 도구까지 만들고 있습니다.

## 만든 것

| 프로젝트 | 한 줄 소개 | 쓴 기술 |
|---|---|---|
| [dori](https://github.com/ldw10-sht/dori) | 카메라 AI가 페트병에 라벨이 있는지 판별하면, 서보 모터와 리니어 모터가 병을 나누는 분리 장치 | XIAO ESP32S3, Raspberry Pi Pico WH, Edge Impulse, MicroPython, Arduino |
| [claude-skills-ko](https://github.com/ldw10-sht/claude-skills-ko) | 직접 만든 Claude Code 스킬·모드와 ECC 스킬 15개의 한국어 번역본 | Claude Code, Markdown |

## dori를 만들며 배운 것

정확도 100%가 나온 모델이 실제 장치에서는 자꾸 틀렸습니다. 휴대폰 사진으로만 학습한 것이 원인이었습니다. 그래서 XIAO 카메라로 직접 찍는 촬영 도구를 만들어 600장을 다시 찍고 학습했습니다. 자세한 과정은 저장소의 시행착오 문서에 있습니다.

## 직접 만든 Claude 도구

- `/ecc`: 요청에 맞는 ECC 스킬을 골라 실행합니다
- `/contest`: 공모전 공고를 정리하고, 할 일마다 알맞은 스킬을 골라 줍니다
- relay · dashboard · thrifty: 세션끼리 메시지 주고받기, 사용량 패널, 간단한 작업은 가벼운 모델(Haiku)에 맡겨 사용량 아끼기

## 쓰는 도구

Python · MicroPython · C++(Arduino) · Edge Impulse · OpenCV · Claude Code

<!-- 대회가 끝나면 작품 추가 -->
