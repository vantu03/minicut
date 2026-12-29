<p align="center">
  <img src="../../assets/app-icon.svg" alt="MiniCut Logo" width="76" height="76">
</p>

<h1 align="center">MiniCut</h1>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.zh.md">中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>빠르고 무료인 크로스 플랫폼 데스크톱 영상 편집기 — 실시간 GPU 프리뷰, 벡터 모션 그래픽, 크로마키 및 내장 MCP AI 자동화를 하나로.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Windows용 MiniCut 다운로드 (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="macOS용 MiniCut 다운로드 (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Linux용 MiniCut 다운로드 (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.14</strong> ·
    <a href="#download">기타 형식 (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">시작하기</a> ·
    <a href="../features.md">전체 기능</a> ·
    <a href="../benchmarks.md">벤치마크</a> ·
    <a href="../mcp-guide.md">MCP AI 가이드</a> ·
    <a href="../shortcuts.md">단축키</a> ·
    <a href="../../CHANGELOG.md">변경 기록</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut 데스크톱 편집기 — 멀티트랙 타임라인, 이펙트, 색보정, 실시간 GPU 프리뷰" width="100%">
</p>

---

## 주요 기능

- **멀티트랙 편집 및 실시간 프리뷰** — 영상, 오디오, 이미지, 텍스트, 스티커, 벡터 도형, 이펙트, 필터를 자유롭게 배치하며 복합 클립, 중첩 프로젝트, 다중 창 편집을 지원합니다.
- **직접 캔버스 조작 및 키프레임** — 이동, 크기 조절, 사용자 지정 피벗 회전(`Pivot X/Y`), 자르기, **35**종의 벡터 마스크(*Torn Paper* 포함), Hold/Linear/Cubic Bezier 키프레임 애니메이션.
- **크로마키 및 AI 배경 제거** — 100 px 링 스포이드와 강도·그림자·가장자리 페더·가장자리 정리 슬라이더로 정교한 크로마키 합성을 지원하며 원클릭 인물/사물 배경 제거도 제공합니다.
- **벡터 도형 및 자유 그리기** — 다중 패스 도형, 베지어 곡선, 프리핸드 브러시, 그라데이션 채우기, **Trim Path** 애니메이션, **223**종 벡터 도형, **90**종 스티커.
- **자막 가져오기 및 단어별 애니메이션 자막** — `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` 자막 파일을 가져와 타임라인에 드래그하면 연속 자막으로 자동 전개되며 **31**종 폰트와 **8**종 애니메이션 자막 스타일을 제공합니다.
- **이펙트, 색보정 및 오디오** — **93**종 시각 효과, **23**종 필터, **37**종 전환 효과, **248**종 모션, 기본/HSL/커브 색보정, 3D LUT, SDR/HDR 출력, **81**종 음성 변조기.
- **내장 로컬 MCP 서버** — **설정 → MCP**에서 켜면(기본 꺼짐) **34**개 도구와 **4**개 실시간 리소스로 Claude, Cursor, Codex, Antigravity 등과 연동할 수 있습니다.
- **다양한 내보내기 및 다국어** — `MP4`, `MOV`, `WebM`, `MKV`(최대 4K 120 fps), 오디오 전용, 애니메이션 `GIF`/`WebP`, 4가지 테마 및 10개 언어 지원.

---

## 성능 벤치마크

데스크톱 워크스테이션(**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**)에서 **MiniCut `v1.0.5`**를 실측한 결과입니다. 자세한 내용은 [docs/benchmarks.md](../benchmarks.md)를 참고하세요.

| 테스트 항목 | 실측 결과 | 비고 |
| --- | --- | --- |
| **1080p 30 fps 재생 (단일 트랙)** | **300 / 300 프레임 (드롭 0)** | 첫 프레임 `38.4 ms` · 평균 렌더 `2.11 ms/f` · CPU `23.2%` · 최대 RAM `380 MB` |
| **1080p 30 fps 재생 (2레이어 합성)** | **300 / 300 프레임 (드롭 0)** | 첫 프레임 `40.1 ms` · 평균 렌더 `2.13 ms/f` · CPU `23.4%` · 최대 RAM `381 MB` |
| **4K UHD 30 fps 재생** | **300 / 300 프레임 (드롭 0)** | 첫 프레임 `130.1 ms` · 평균 렌더 `7.73 ms/f` (`~129 fps` 여유) · 최대 RAM `598 MB` |
| **1080p 30 fps 멀티클립 MP4 내보내기** | **299 – 473 fps (실시간의 `10.0× – 15.8×`)** | 16초(3클립) 타임라인 `1.61초`(콜드) / `1.02초`(웜) |
| **4K → 1080p 30 fps MP4 내보내기** | **318 – 409 fps (실시간의 `10.6× – 13.6×`)** | 16초 4K 타임라인 `1.51초` / `1.17초` |
| **벡터 그래픽 (1080p, 64 패스)** | **0.22 ms / 프레임 (`4,533 fps`)** | Trim Path `0.14 ms/f` (`7,151 fps`) · 16× 곡선 줌 `0.14 ms/f` |
| **텍스트 및 애니메이션 자막 (1080p)** | **0.075 – 0.091 ms / 프레임** | 정적 제목 `0.077 ms` · 단어 자막 `0.075 ms` · 글자별 `0.091 ms` |
| **오디오 이펙트 및 음성 변조 (20초)** | **실시간의 `35.6× – 2,168×`** | 리버브 `272×` · 컴프레서 `543×` · 음성 변조 체인 `61.8×` |
| **설치 파일 및 증분 업데이트 크기** | **전체 ~53 – 55 MB · 업데이트 2.8 – 3.1 MB** | 외부 의존성 없음; v1.0.5 → v1.0.6 업데이트는 전체의 `5.0% – 6.6%` |

---

<a id="download"></a>
## 다운로드 (v1.2.14)

| 플랫폼 | 권장 설치 파일 | 기타 형식 | 시스템 요구사항 |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**설치 파일 `.exe`** (54.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-setup.exe) | [포터블 `.zip` (58.4 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**디스크 이미지 `.dmg`** (55.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.dmg) | [`.pkg` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.pkg) · [포터블 `.zip` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.deb) | [`.rpm` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.rpm) · [`setup` (60.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64-setup) · [`.tar.zst` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **첫 실행 보안 알림:** 무료 독립 배포판으로 유료 OS 코드 서명 인증서가 아직 적용되지 않았습니다. Windows에서는 **추가 정보 → 실행**, macOS에서는 **시스템 설정 → 개인정보 보호 및 보안 → 확인 없이 열기** 또는 `xattr -cr /Applications/MiniCut.app`으로 실행할 수 있습니다.

**상세 문서:** [시작하기](../getting-started.md) · [기능 가이드](../features.md) · [벤치마크](../benchmarks.md) · [단축키](../shortcuts.md) · [MCP AI 가이드](../mcp-guide.md) · [문제 해결](../troubleshooting.md) · [변경 기록](../../CHANGELOG.md)
