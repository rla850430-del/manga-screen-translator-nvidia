# 화면 번역기 — NVIDIA판 / Live Screen Translator — NVIDIA edition

[English ↓](#english)

NVIDIA 그래픽카드로 일본어 만화 OCR, 만화 글자 감지, 배경 복원을 가속하는 배포판입니다.
이 저장소에는 **NVIDIA판 릴리즈와 앱 업데이트 정보만** 있습니다. 소스 코드, 사용 설명서, 다른 배포판은 [원본 저장소](https://github.com/rla850430-del/manga-screen-translator)에 있습니다.

## 다운로드

- [최신 릴리즈](https://github.com/rla850430-del/manga-screen-translator-nvidia/releases/latest)
- **설치형 (권장):** `MangaScreenTranslator-NVIDIA-…-setup.exe`와 모든 `…-setup-N.bin` 파일을 같은 폴더에 내려받아 EXE를 실행하세요.
- **포터블:** `…-portable-partN.zip`을 모두 받아 같은 폴더에 풀고 `MangaScreenTranslator.exe`를 실행하세요.
- 필요 환경: Windows x64, 호환 NVIDIA 드라이버. CUDA 런타임은 배포판에 포함되어 있습니다.

## 다른 배포판

| 배포판 | 권장 환경 | 저장소 |
| --- | --- | --- |
| Standard | 어느 PC나 (지원 GPU는 DirectML 가속) | [manga-screen-translator](https://github.com/rla850430-del/manga-screen-translator/releases/latest) |
| NVIDIA | NVIDIA 그래픽카드 | 이 저장소 |
| AMD ROCm | AMD Radeon RX 6000 이후 | [manga-screen-translator-amd-rocm](https://github.com/rla850430-del/manga-screen-translator-amd-rocm/releases/latest) |

## 업데이트

- 앱의 **업데이트 확인**은 이 저장소에서 NVIDIA판만 확인합니다. 버전 표시에 마우스를 올리면 확인하는 저장소가 보입니다.
- v0.8.6 이하 NVIDIA판을 쓰던 분은 앱의 업데이트 버튼으로 v0.8.7 NVIDIA판에 옮겨 옵니다. 설정과 내려받은 모델은 그대로입니다.

## 라이선스

GPL-3.0. 포함된 구성 요소의 라이선스는 프로그램 폴더의 `licenses`와 원본 저장소의 [THIRD_PARTY_NOTICES.md](https://github.com/rla850430-del/manga-screen-translator/blob/main/THIRD_PARTY_NOTICES.md)를 보세요.

---

## English

This edition uses an NVIDIA GPU to accelerate Japanese comic OCR, comic text detection and background restoration.
This repository holds **only NVIDIA edition releases and the app's update data**. Source code, the user guide and other editions are in the [main repository](https://github.com/rla850430-del/manga-screen-translator).

**Download:** [latest release](https://github.com/rla850430-del/manga-screen-translator-nvidia/releases/latest)
- **Installer (recommended):** put `MangaScreenTranslator-NVIDIA-…-setup.exe` and every `…-setup-N.bin` file in one folder, then run the EXE.
- **Portable:** extract every `…-portable-partN.zip` into the same folder and run `MangaScreenTranslator.exe`.
- Requires Windows x64 and a compatible NVIDIA driver. The CUDA runtime is included.

**Other editions:** [Standard](https://github.com/rla850430-del/manga-screen-translator/releases/latest) (any PC, DirectML on supported GPUs) · [AMD ROCm](https://github.com/rla850430-del/manga-screen-translator-amd-rocm/releases/latest) (AMD Radeon RX 6000 and later)

**Updates:** the in-app update check looks only at this repository. Hover over the version label to see it. NVIDIA installs of v0.8.6 and older move to the v0.8.7 NVIDIA edition through the in-app update button; settings and downloaded models are kept.

**License:** GPL-3.0. See the `licenses` folder in the program and [THIRD_PARTY_NOTICES.md](https://github.com/rla850430-del/manga-screen-translator/blob/main/THIRD_PARTY_NOTICES.md).
