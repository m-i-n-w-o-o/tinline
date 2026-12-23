# TINLINE 3V3 — 테이블 위의 전술 슈터 (v0.1 플레이어블 프로토타입)

가로 화면 3:3 탑다운 전술 슈터. **20초 블라인드 구축 → 장막 오픈 → 90초 느린 총알 교전 → 25초 서든데스 중앙 점령 → 5판 3선승(Bo5)**.
플레이어 1명 + 아군 AI 2명 vs 적군 AI 3명, 오프라인 단일 플레이. 설치 없이 브라우저에서 바로 실행됩니다.

- 실행: https://m-i-n-w-o-o.github.io/tinline/
- 조작: `WASD`/왼쪽 스틱 이동, 마우스/오른쪽 스틱 조준·사격, `Space`/대시 버튼 대시, `E` 들기·놓기, `Q` 스킬(치료 비콘), `R` 재장전, `Esc` 안내 닫기. 터치(가로·세로 모바일 모두) 지원 — 회전 잠금 상태나 앱 내 브라우저에서도 세로 화면 그대로 플레이됩니다. 세로에서는 타이틀 상단의 얇은 가로 화면 권장 띠만 표시되고(탭하면 닫힘) 게임을 가리지 않습니다.
- 클래스: 딜러(화이트+오렌지, 고화력) / 방어(올리브, 중장갑·방패) / 치료(화이트+민트, 회복 비콘).
- 구조물: 나무 바리케이드 · 녹슨 드럼통 · 주황 저지 배리어 · 콘크리트 블록 (준비 20초 동안 옮겨 방호벽 구축).
- 맵: 1호 맵 "작업실 책상/전술 데크" 1종.

## 폰트 (SIL Open Font License 1.1 · Google Fonts)

전쟁·전술 테마용 조합. `index.html`의 Google Fonts 링크로 불러옵니다.

| 용도 | 폰트 |
| --- | --- |
| 영문 타이틀·엠블럼 로고 | **Black Ops One** (밀리터리 스텐실) |
| 전술 라벨·숫자·시계·점수·버튼 서브 | **Chakra Petch** |
| 한글 제목·클래스명·「작전 투입」 등 헤드라인 | **Black Han Sans** |
| 한글 부제·버튼·버튼 라벨·작전 요령 소제목 | **Do Hyeon** |
| 한글 본문·설명·안내 | **Noto Sans KR** |

## 구성

정적 웹 앱(HTML/CSS/JS + GLB). Three.js와 게임 코드가 `app.js` 한 파일로 번들되어 있습니다. 폰트만 Google Fonts에서 불러오며, 오프라인이거나 로드되지 않으면 시스템 폰트로 깔끔하게 대체됩니다.

```
index.html            타이틀·HUD·오버레이·터치 UI (Google Fonts 링크 포함)
styles.css            UI 스타일 (세로·가로 모바일 레이아웃 포함)
app.js                게임 번들 (Three.js 포함)
assets/models/*.glb   CC0 GLB 프롭 7종
assets/basis/         Three.js KTX2/Basis 트랜스코더 런타임
.nojekyll             GitHub Pages Jekyll 처리 비활성화
```

## 에셋 출처 (CC0 1.0)

3D 모델은 **tevy.dev**의 CC0 1.0 퍼블릭 도메인 에셋입니다.

| 파일 | 원본 | 원본 페이지 | 라이선스 |
| --- | --- | --- | --- |
| `drum_teal.glb` | Steel Oil Drum | https://tevy.dev/models/steel-drum | CC0 1.0 |
| `drum_red.glb` | Rusty Red Steel Drum | https://tevy.dev/models/steel-drum-red | CC0 1.0 |
| `crate_wood.glb` | Wooden Crate | https://tevy.dev/models/wooden-crate | CC0 1.0 |
| `concrete_block.glb` | Concrete Block Barricade | https://tevy.dev/models/concrete-block-barricade | CC0 1.0 |
| `mug_enamel.glb` | Blue Enamel Mug | https://tevy.dev/models/blue-enamel-mug | CC0 1.0 |
| `open_book.glb` | Open Book | https://tevy.dev/models/open-book | CC0 1.0 |
| `book_row.glb` | Upright Book Row | https://tevy.dev/models/upright-book-row | CC0 1.0 |

- `assets/basis/basis_transcoder.js/.wasm`: Three.js r169의 KTX2/Basis 디코더 런타임 (모델 텍스처 로딩용, 아트 에셋 아님).
- 그 밖의 텍스처·요원 모델·이펙트·사운드는 모두 코드로 절차적 생성했으며 외부 에셋이 아닙니다.

## 알려진 한계 (v0.1)

- 오프라인 단일 플레이 vs AI 봇 전용 (실시간 멀티·계정 없음), 맵 1종.
- 요원은 리깅/스켈레탈 애니메이션 없이 절차적 지오메트리와 코드 트랜스폼으로 움직입니다.
- 사운드는 Web Audio 합성 SFX만 사용합니다.
- 빌드에 디버그 훅(`window.__shooter`)이 포함되어 있습니다.
