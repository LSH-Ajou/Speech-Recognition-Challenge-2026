# Team 17 자료

KDF 페이지 (`submission/Team_JunYoungHur_202126881.html`) 의 "들어 보기" 음성 3개.
공개 평가셋 `kdf_eval_v2` (github.com/JunYoungHur/kdf-challenge) 의 FLAC 을 WAV 로 바꾼 것이며 표본 값은 같다.

| 파일 | 내용 | 출처와 라이선스 |
|---|---|---|
| `human__c0__191_003_0203.wav` | 사람의 녹음 | Zeroth-Korean (Atlas Guide / goodatlas), CC BY 4.0 |
| `openvoice_v2__c0__191_003_0203.wav` | 다른 화자의 발화를 위 화자의 목소리로 변환한 생성 음성 | 원 발화와 목표 목소리 Zeroth-Korean (CC BY 4.0), 생성기 OpenVoice v2 (MIT) |
| `qwen3_tts__c0__191_003_0203.wav` | 위 녹음과 같은 문장을 같은 화자의 목소리로 합성한 생성 음성 | 목표 목소리 Zeroth-Korean (CC BY 4.0), 생성기 Qwen3-TTS 12Hz 1.7B Base (Apache-2.0) |

처리는 세 파일이 같다: 4.04초 자르기, 평균 제거, RMS −23 dB, 20 ms 페이드, 16 kHz PCM16.

생성 음성은 말뭉치 화자의 목소리를 흉내 낸 것이다. 탐지기 평가용이며, 사칭이나 음성 생성기 학습에 쓰지 않는다.
