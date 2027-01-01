# 단아의 토끼 수학 동화 (v7.3 · ?v=19 · 중복 0 · Lv.2½ 적응형 · 정답 손맛/콤보 · 그림책 애니메이션 · 엄마 목소리 198클립 100% · 아이패드 연타에도 끊김 0 · 경량 모드)

단아가 손가락으로 톡톡 누르며 수 세기·비교·패턴·상황극 더하기빼기·수 가르기·토끼 코딩을 배우고,
숲속 친구들과 함께 **1화부터 6화까지 이어지는 그림책 모험**(숲속 소풍 → 별빛 연못 캠핑 → 당근 텃밭과 보물상자 → 비 오는 날과 무지개 다리 → 숲속 빵집과 도토리 계산 → 눈꽃 생일 파티)을 끝까지 해내는 놀이책입니다.
놀이마다 Lv.1~5 적응형 레벨(3연속 정답 레벨 업, 2연속 오답 레벨 다운)이 자동으로 맞춰지고,
별·스티커·레벨·동화 완료 기록은 이 기기의 브라우저에 자동 저장됩니다.

## v7.3 — 아이패드 연타 끊김·경량화 패치 (?v=19)
- **원인**: 구형 아이패드에서 단아가 버튼을 마구 누르면 ① 탭마다 공용 `<audio>` 의 `src` 를 임베드 base64 data URI(~200KB 문자열)나 mp3 로 즉시 갈아끼우며 이전 `play()` 가 `AbortError` 로 거부되고, ② 그 거부 콜백이 **새 재생의 `onplaying`/`onended`/`onerror` 핸들러와 감시 타이머를 그대로 지워버려** 소리가 뒤따라오지 못했으며 ③ 실패가 남은 `<audio>` 요소는 `a.error` 가 쌓인 채 다음 탭에서도 살아나지 못해 "처음엔 나다가 연타하면 안 나는" 상태가 됐습니다. 게다가 iOS 에서는 무한 반복 장식 애니메이션(숨쉬기·부유 반짝이·지속 까딱)이 계속 돌아 구형 기기를 잡아먹었습니다.
- **수정 1 — 연타 디바운스(140ms)**: `sayLine()` 을 래퍼로 두고 `<audio>` 재생 시작 직후이거나 직전 요청으로부터 300ms 안의 연속 호출은 이전 타이머·재생 노드를 즉시 정리(`stopVoice()`)하고 **140ms 디바운스로 마지막 요청만** `<audio>.src` 교체 + `play()` 로 들어갑니다. 첫 터치·300ms 이상 공백 뒤 첫 호출은 **지연 0ms 즉시** 실행하고, 클립 체인의 `next()` 자동 재생(`playClipItem` 직접 호출)은 디바운스하지 않습니다. Web Audio 버퍼 경로(비-iOS)는 종전처럼 0ms 즉시입니다.
- **수정 2 — `<audio>` 오류 자동 복구·파이프라인 교체**: `AbortError`(연타로 `src` 가 바뀌며 생기는 정상 취소)·`MEDIA_ERR_ABORTED` 는 `clipMissing` 마킹도 에러 카운트도 하지 않습니다. 재생마다 토큰을 두어 밀려난 옛 콜백이 새 핸들러·타이머를 지우지 못하게 했고, `a.error` 잔존·치명적 `play()` 거부·2연속 실패(미시작 타임아웃 포함) 시 `resetAudioEl()` 로 기존 요소를 정리(`pause()`·`removeAttribute('src')`·`load()`)하고 새 `new Audio()`(`preload='auto'`·`playsinline`·`webkit-playsinline`·`muted=false`·`volume=1`)로 교체해 다음 탭에서 바로 살아납니다. iOS 미시작 대기 타임아웃은 8초 → **2.8초**로 줄이고, 정상 재생 중에는 `onended` + `클립 길이 + 4초` 폴백을 그대로 유지합니다.
- **수정 3 — `EMBED_CLIPS` base64 → `Blob URL` 1회 변환 캐시**: 임베드 클립 127개는 첫 재생 때 한 번만 `Blob` → `URL.createObjectURL()` 로 바꿔 `blobUrlCache[name]` 에 저장하고 이후 탭에서는 같은 `blob:` URL 을 재사용합니다(`URL.createObjectURL` 미지원 환경은 기존 data URI 로 폴백).
- **수정 4 — 구형 아이패드 경량화 `ios-lite`**: `IS_IOS` 이면 `html`·`body` 에 `ios-lite` 클래스를 붙여 `infinite` 장식 애니메이션(홈 카드·책장 숨쉬기/까딱, 동화 사진 숨쉬기, 떠오르는 파스텔 반짝이, 힌트 손·전구·별·수정 구슬 등)을 정지하고, 탭 젤리(`kf-jelly` 260ms)·정답 팝(`kf-pick-pop`·`kf-micro-shake`)·페이지 전환·탭 팝 같은 **짧은 액션 피드백만** 유지합니다. 비-iOS(안드로이드·데스크톱)는 기존 애니메이션 그대로.
- **유지**: v7(연속 중복 0 · Lv.2½ 적응형 · 정답 손맛/콤보) · v7.1 오디오 끊김 수정 · v7.2 iOS `<audio>` 전용(무음 모드 우회, Web Audio 미사용, `IS_IOS` 백그라운드 디코드 생략, `SILENT_WAV` 잠금 해제) · 엄마 목소리 198클립·`ttsHits === 0` · 구형 iPad 홈 카드 폭 방어(324 / 238.7 / 178px) · 1~6화 책장·이어하기 · ES5 문법 · 금지 CSS 0건.
- **검증**: Playwright 자동 **252 PASS / 0 FAIL** — v7 코어 48 · v7 기능 46 · v7 회귀 16 · v17 오디오 36 · **v19 106**. iPad UA 시뮬레이션: 첫 탭 0ms 즉시, 25ms 간격 20회 연타에서 중간 재생 0·마지막 클립 1회만 재생(`AbortError` 1건은 무시: fails 0·resets 0·clipMissing 오염 0), 체인 `next()` 는 클립 길이대로(≈1.05s 간격, +140ms 없음) 이어 재생, `dingdong` 첫 재생 때 Blob URL 1회 생성 후 재생 시 `blobCreated 1 · blobHits 1` 로 재사용, `createObjectURL` 제거 시 data URI 폴백 정상 재생, `a.error` 시 새 Audio 교체(`resets 1`, 기존 요소 `src` 제거·일시정지, 새 요소 `muted=false·volume=1·preload=auto·playsinline`) 후 다음 탭 정상 재생, `NotAllowedError` 2연속 실패 시 교체·치명적 `NotSupportedError` 1회에 즉시 교체, iOS 미시작 타임아웃 2801ms 실측. `ios-lite` 에서 홈 그림·float-bit `animation-name: none`·반짝이 투명, 탭 젤리·오답 흔들림·정답 팝은 유지, 비-iOS 는 `kf-breathe`/`kf-float-up` `infinite` 그대로. 콘솔 오류 0 · HTTP 404 0.

## v7.2 — 아이패드 무음 모드(종 모양 ON)에서도 엄마 목소리 100% · iOS 는 항상 `<audio>` 로 재생 (?v=18)
- **원인**: 여경님 아이패드 제어센터의 무음 모드(종 모양)가 켜져 있을 때, 기존 코드는 백그라운드 `preloadClips()` 가 디코드를 마치기 전에는 `<audio>`(무음 모드를 뚫고 재생됨)로 소리가 나다가, 디코드가 끝나면 Web Audio `AudioBufferSourceNode`(iOS 무음 모드에서 차단됨)로 자동 전환되어 "나다 안 나다"가 반복됐습니다.
- **수정 1 — `IS_IOS` 판별**: `iPad|iPhone|iPod` UA + iPadOS 13+ 데스크톱 UA(`navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1`). 테스트용 `window.__danaForceIOS` 플래그, 디버그 `getAudioState().isIOS` 노출.
- **수정 2 — iOS 는 음성 클립을 항상 `<audio>` 로만 재생**: `playClipItem()` 의 Web Audio 분기를 `if (!IS_IOS && buf && ctx && ctx.createBufferSource)` 로 바꿔, iOS 에서는 `bufferCache` 에 버퍼가 채워져 있어도 절대 Web Audio 로 넘어가지 않고 항상 `HTMLAudioElement`(media 채널) 로 재생합니다. 재생 직전 `a.muted = false; a.volume = 1; a.playsInline = true; playsinline 속성` 강제.
- **수정 3 — iOS 백그라운드 디코드 생략**: `preloadClips()` · `decodeCachedClips()` · `requestClip()` 이 iOS 에서는 즉시 반환해 198클립 XHR+`decodeAudioData` 낭비를 없앴습니다(127개 임베드 클립은 `EMBED_CLIPS` data URI, 나머지는 `audio/` mp3 를 `<audio>` 가 직접 로드). non-iOS(안드로이드·데스크톱)는 기존 0ms Web Audio 버퍼 경로 그대로.
- **수정 4 — `<audio>` 연속 재생 안정화**: 첫 터치 잠금 해제는 내용이 무음인 `SILENT_WAV` 를 iOS 에서 muted 없이 재생(iOS 는 muted 재생을 잠금 해제로 인정하지 않을 수 있음)하고 v17 의 `.then/.catch` reset + 300ms 안전 타이머 유지. 연속 클립은 `onended` 로 이어지고, 구형 iPad 에서 `onended` 가 유실돼도 다음 클립으로 넘어가도록 재생 시작(`onplaying`) 뒤 `클립 길이 + 4초` fallback 타임아웃을 겁니다. `stopVoice()` 는 체인을 즉시 멈춥니다.
- **유지**: v7 전체 기능·v7.1 오디오 끊김 수정(AC `state !== 'running'` 전역 복구 · `navigator.audioSession.type='playback'` · detach 방지), 엄마 목소리 198클립(117개 mp3 + 127개 임베드, 합집합 198) · `ttsHits === 0`, 구형 iPad 홈 카드 폭 방어(324 / 238.7 / 178px), ES5 문법, 금지 CSS 0건.
- **검증**: Playwright 자동 191 PASS / 0 FAIL — v7 코어 48 · v7 기능 46 · v7 회귀 16 · v17 오디오 36 · v18 iOS 45. iPad UA 시뮬레이션에서 `isIOS === true`, 백그라운드 preload 0, `bufferCache['num_1']` 에 버퍼를 강제로 넣어도 `bufHits === 0` · `elHits` +3 (`num_1` mp3 → `op_add` 임베드 data URI → `num_2` mp3 순서로 `onended` 체인, 한 번에 하나씩), `audioEl.muted === false` · `volume === 1` · `playsinline`, `ttsHits === 0`, 연속 재생 중 `stopVoice()` 즉시 정지, 단일 임베드(`dingdong`)·파일(`cnt_1`) 클립 정상 종료 확인. `__danaForceIOS` 데스크톱 UA 에서도 동일. non-iOS 회귀는 198클립 디코드 · `bufHits > 0` · `elHits 0` · `ttsHits 0` · 홈 카드 324px · `calc Lv.2½` 정상. 콘솔 오류 0 · HTTP 404 0.

## v7.1 — 구형 아이패드 Safari 오디오 끊김("나온다 → 안 나온다") 수정 (?v=17)
- **원인 1 — AudioContext 가 `suspended` 말고 `interrupted` 로 멈춤**: iOS Safari 는 화면 잠금·탭 전환·전화/알림·제어 센터를 오가면 AudioContext 를 `interrupted` 상태로 만들었다가 소리 요청이 없으면 그대로 둡니다. 기존 코드는 `AC.state === 'suspended'` 일 때만 `AC.resume()` 을 불러 `interrupted` 를 되살리지 못했습니다.
  - **수정**: `ensureAudio()` · `unlockVoice()` · `tone()` · 버퍼 재생 직전(`playClipItem`) 모두 `AC.state !== 'running' && AC.resume` 로 `AC.resume()` 호출. `visibilitychange`(화면 복귀) · `pageshow` · 전역 `touchstart`/`pointerdown`(passive, capture)에서도 `nudgeAudio()` 로 즉시 재개. `navigator.audioSession` 이 있으면 `type = 'playback'` 으로 무음 모드에서도 재생.
- **원인 2 — 공용 `<audio>` 의 `muted = true` 고착**: 첫 터치 때 `unlockVoice()` 가 `SILENT_WAV` 를 `muted=true` 로 재생하는데, `play()` 약속이 성공/실패로 안 풀리거나 `reset()` 이 실행되지 않으면 `audioEl.muted` 가 `true` 로 남아 이후 `<audio>` 폴백 재생이 전부 무음이었습니다.
  - **수정**: `SILENT_WAV` 의 `.then` · `.catch` 양쪽에서 `reset()` 실행, 300ms 안전 타이머 추가, 실제 재생 직전에 `a.muted = false; a.volume = 1;` 강제.
- **원인 3 — `decodeAudioData` 가 `ArrayBuffer` 를 detach**: iOS Safari 의 `decodeAudioData(ab)` 는 넘긴 버퍼를 `byteLength 0` 으로 detach 해버려 `abCache[name]` 원본이 비고, 이후 재디코드·재시도가 전부 실패했습니다.
  - **수정**: `decodeClipBuffer(ab, cb)` 안에서 `ab.slice(0)` 복사본을 디코드해 원본 `abCache[name]` 을 보존. `abCache[name].byteLength === 0` 이면 버리고 다시 로드(`requestClip` · `startClipLoad` · `decodeCachedClips` 가드).
- **유지**: v7 전체 기능(연속 중복 0 · `Lv.2½` 적응형 · 오답 `톡` · 정답 콤보 · 11종 애니메이션), 엄마 목소리 198클립 · `ttsHits === 0`, 구형 iPad 홈 카드 폭 방어(324 / 238.7 / 178px), ES5 문법, 금지 CSS 0건.
- **검증**: Playwright 자동 146 PASS / 0 FAIL — v7 코어 48 · v7 기능 46 · v7 회귀 16 · v17 오디오 시뮬레이션 36. `AC.state='interrupted'`·`'suspended'` 에서 `ensureAudio()`/전역 `touchstart`·`pointerdown`/버퍼 재생/`visibilitychange`/`pageshow` 모두 `AC.resume()` 호출, `audioEl.muted=true` 강제 후 음성 재생 시 `muted === false` 복구, `SILENT_WAV` 약속 미완료 시 300ms 타이머·거부 시 `.catch` 모두 `muted=false`·`src` 정리, `decodeClipBuffer` 후 원본 `abCache` 198개 전부 `byteLength > 0` 유지, detach 된 항목 재로드·재디코드 확인. 198클립 디코드 정상 · `ttsHits === 0` · 콘솔 오류 0 · HTTP 404 0.

## v7 — 중복 0 · Lv.2½ 징검다리 · 정답 손맛/콤보 · 그림책 애니메이션 (?v=16)
- **연속 중복 금지 + 문제 변주**: 6개 영역(count·compare·pattern·calc·split·coding)마다 최근 3문제 시그니처 히스토리를 두고, 연속으로 같은 (유형, 숫자/정답) 조합이 나오지 않게 재추첨(최대 20회, 다 겹치면 가장 오래된 후보). calc는 상황극 5테마·간식, split은 아이템, pattern은 아이템 조합이 번갈아 나오고, coding은 시작 칸·당근 칸을 무작위로 뽑아 저레벨(3×3/4×4)에서도 같은 판이 반복되지 않습니다.
- **자유 놀이 유도 배지**: 같은 영역 3문제를 마치면 "다른 놀이도 해 볼까?" 가벼운 배지가 뜨고, 탭하면 다음 영역으로 넘어갑니다(강제 이동 없음).
- **Lv.2½ 징검다리**: calc(합·차 ≤ 8, 투명도 0.42 반투명 실루엣 가림막 → 첫 오답 시 0.15로 거의 열림·보기 3개), split(6~8개를 직접 두 접시에 나눈 뒤 "한 접시는 몇 개일까?" 숫자 카드 2개 2지선다), count(9~12개·3지선다), compare(두 그림 차이 정확히 1), pattern(6칸·뒤쪽 빈칸·단위 3~4 힌트 점선), coding(4×4·바위 1개).
- **적응형 반 칸**: 2연속 첫 시도 정답 → 반 칸 상승(최대 Lv.5) + 작은 축하 배지 "▲ 조금 더 재미있는 문제! Lv.2½" (모달 없음), 2연속 오답 → 반 칸 완화(최소 Lv.1), 좌절 문구 없이 조용히. 부모 성장 기록에서 영역별 레벨을 0.5칸씩 수동 조정 가능(`Lv.2½` 표기·반 칸 막대).
- **오답은 짧고 담담하게**: 0.12초 미세 흔들림 + 저음 `톡`(Web Audio)만. 첫 오답에만 기존 녹음 멘트·힌트 유지, 같은 문제 2번째 이후 연속 오답은 목소리 없이 `톡`만.
- **정답 손맛·콤보**: 정답 순간 토끼 껑충 점프 + 간식 빙글 확대 + 파스텔 꽃가루/별(700ms). 2연속 `🔥 2연속!`, 3연속+ `🌈 3연속!` 콤보 배지와 상승 아르페지오 차임, 파티클 한 단계 업.
- **그림책 애니메이션**: 홈 카드·동화 사진·캐릭터 숨 쉬기/살랑(`kf-breathe`·`kf-sway`, 3~5초 루프), 홈·동화 카드 위에 떠오르는 파스텔 반짝이 4~6개(`kf-float-up`), 탭할 때마다 젤리 탄력(`kf-jelly` 260ms) + 탭 위치 별/하트 팝(3개, 450ms 뒤 제거), 새 문제·새 장면 `kf-page-in`(300ms). transform/opacity 위주 GPU 가속, `-webkit-keyframes` 병기, 금지 CSS 0건, ES5 유지.
- **유지**: 엄마 목소리 198클립·`ttsHits === 0`, 구형 Safari 홈 카드 `align-items: stretch; width: 100%` 방어(실측 324px / 238.7px / 178px), 1~6화 책장·이어하기(`dana_story_prog_v1`), 오답 뒤 딩동댕/딩동댕동, 58장 동화.
- **검증**: Playwright — 6개 영역 × 30문제 연속 중복 0건(최근 3문제 내 재등장도 0), Lv.2½ 6종 화면 동작, 적응형 2→2.5→3 / 3→2.5→2, 2번째 오답 음성 미재생, 콤보 배지·점프·파티클, 애니메이션 클래스/키프레임 실동작, 1화·4화 완주, 콘솔 오류 0·HTTP 404 0.

## v6.1.1 — 구형 iPad Safari 홈 카드 폭 찌그러짐 긴급 수정 (?v=15)
- **원인**: 구형 iPad Safari(WebKit)가 `<button class="mode-card">`에 UA 기본값 `align-items: center`를 적용하는데, v6.1 `.mode-card`는 `display: flex; flex-direction: column`만 지정하고 `align-items: stretch`가 없어 자식 `.card-win`이 내용 최소 폭으로 좁아졌습니다(큰 수 세기·양 비교·패턴 탐정·수 가르기·토끼 길 찾기가 세로 띠처럼 찌그러짐, 사진 확인 완료).
- **수정**: `<style>` 맨 끝(최우선)에 방어 규칙 추가 — `.home-grid { width: 100%; justify-items: stretch; align-items: stretch; }`, `.mode-card { display: -webkit-flex; display: flex; -webkit-flex-direction: column; flex-direction: column; -webkit-align-items: stretch; align-items: stretch; width: 100%; height: 100%; align-self: stretch; box-sizing: border-box; }`, `.mode-card > .card-win { width: 100%; align-self: stretch; flex: 1 1 auto; min-width: 0; box-sizing: border-box; }`, `.mode-card > .card-label { width: 100%; align-self: stretch; box-sizing: border-box; }`. 같은 `<button>` + 세로 flex 카드인 `.shelf-book`(1~6화 책장)·`.shelf-grid`도 동일하게 `align-items: stretch; width: 100%` 보강(가운데 정렬 의도인 `.num-card`·`.hx-opt`·`.bk-tile`은 그대로). JS·문법 변경 없음(ES5 유지), 금지 CSS(`@container`·`cqw`·`dvh`·`aspect-ratio`·`place-items`·`inset`) 0건.
- **검증**: Playwright Chromium으로 1024×768·768×1024·390×844에서 `button.mode-card` computed `align-items: stretch`, `.card-win` `align-self: stretch`, 6개 카드 모두 그리드 칼럼과 같은 폭(±0.1px 이내, 실측 1024×768 324px · 768×1024 238.7px · 390×844 178px) 확인. 구형 WebKit UA `button { align-items: center }` 강제 주입 시뮬레이션에서 v6.1은 카드 폭 [86, 158.1, 254, 256.5, 106, 129.6]px로 실제 아이패드 사진과 동일하게 재현됐고, v6.1.1은 같은 조건에서도 6개 모두 324px로 꽉 찼습니다. 콘솔 오류 0, HTTP 404·4xx 0, 6개 놀이 화면 진입 정상.

## v6.1 — 기계음 0% · 수 가르기 직관 개편 · 딩동댕/딩동댕동 (?v=14)
- **새 엄마 목소리 18클립**(`op_add`·`op_sub`·`q_eq_what`·`op_from`·`op_sub_what`·`q_what`·`op_is`·`op_make`·`split_tap`·`split_left`·`split_acorn`·`split_win`·`oops_next`·`coding_first`·`deco_first`·`diag_done`·`dingdong`·`dingdongdong`): 76.4초 통녹음(`음성 261231_152231`)을 `-42dB` 무음 감지(d=0.30)로 20발화 구간으로 나누고 faster-whisper `small`(ko) 전수 전사로 대조했습니다. 9번("하나씩 톡톡 눌러서 두 접시에 나눠 담아 봐!")은 두 번 녹음돼 있어 마지막 완독 테이크(29.52~32.57초)를 채택했습니다. 앞 0.08초·뒤 0.34초 여백, `loudnorm I=-16 TP=-1.5`, 모노 24kHz 48kbps MP3, 18개 모두 끝 80ms RMS ≤ -65.8dB(무음) 검증, 총 222KB. 페이지 안 `EMBED_CLIPS`(109 → 127개)에 임베드, 클립 총 198개.
- **더하기·빼기(calc) 기계음 제거**: 숫자식 Lv.4와 상황극 Lv.1~5 모두 `num_a` + `op_add/op_sub` + `num_b` + `q_eq_what`(+ 상황극 꼬리 클립 `story_*`)처럼 녹음 클립을 이어 붙여 들려줍니다. 두 단계 계산은 `num_a op_sub num_b op_add num_c q_eq_what`. 클립 사이의 무음 꼬리(최대 0.30초)는 자동으로 잘라 문장이 자연스럽게 이어집니다.
- **잔여 기계음 제거**: 수 가르기 Lv.4/5(`op_from`·`op_sub_what`·`q_what`·`op_is`·`op_make`), 오답 안내(`oops_next`), 코딩 빈 화살표(`coding_first`), 꾸미기 빈 완성(`deco_first`), 레벨 진단 완료(`diag_done`), 순서 기억 질문(위치 번호 `num_1~3`), 개수 세기 Lv.5 다른 그림 탭(`item_*` + `ask_bunny_only`), 13~20개 셀 때 `cnt` 대신 `num` 클립으로 대체했습니다. 녹음 없는 소품 이름(`item_teapot` 등)은 기계음 대신 조용히 건너뜁니다. 이제 미니게임 어디서도 `ttsHits === 0`.
- **수 가르기(split) Lv.1~2 직접 나눠 담기(share)**: 위쪽 전체 n개를 하나씩 톡톡 누르면(기본은 적은 쪽 접시로 번갈아, 접시를 누르면 그 접시로) 왼쪽/오른쪽 접시에 담기고, 옮긴 그림은 점선·흐림(불투명도 0.28)으로 남아 몇 개가 남았는지가 눈으로 보입니다. 다 나누면 `5 = 3 + 2!` 수식 카드와 함께 `split_win`(우와! 딱 맞게 나눠 담았어!)으로 축하합니다. 접시 속 그림을 누르면 반대 접시로 옮겨지고, 한쪽 접시가 비면 안내가 나옵니다.
- **수 가르기 Lv.3~4(및 진단 Lv.1~2·3화 10개 세트) 퀴즈(quiz)**: 위쪽 n개 중 왼쪽 접시로 간 k개를 흐리게·점선으로 표시해 `n = k + ?`에서 "남은 건 몇 개일까?"가 한눈에 보입니다. 정답을 고르면 오른쪽 `?` 접시에 답이 들어가고 `10 = 7 + 3!` 수식 카드가 뜹니다. Lv.3은 `num_n num_k split_left`, Lv.4는 `num_n op_from num_k op_sub_what`, 3화 10개 세트는 `num_k ask_make10`로 묻습니다. Lv.5 역산·두 수 조합도 클립 조합으로 묻습니다.
- **4화·6화 수 가르기 자막 수정**: 두 장면의 스토리 연결 문장을 "도토리를 두 접시에 나눠 담아 볼까?"(`split_acorn`)로 맞췄습니다. 3화 10개 세트 상자는 아이스크림 그림(`icecream`)으로 통일했습니다.
- **오답 후 재시도 칭찬 버그 수정**: 문제마다 `wrongCount`를 두고(틀릴 때마다 +1, 새 문제에서 0) `wrongCount === 0`일 때만 `praise_1~10`(한 번에 맞혔네! 포함) 중 하나를 랜덤 재생합니다. 한 번이라도 틀린 뒤 맞히면 `praise_7`("한 번에 맞혔네!") 대신 새 엄마 목소리 `딩동댕` / `딩동댕동`을 번갈아 재생합니다. 개수·비교 결과 클립처럼 뒤따르는 정답 클립은 그대로 유지됩니다.
- **검증**: 자동 182 PASS / 0 FAIL — 198클립 AudioBuffer 전체 디코드, ES5 문법·구형 Safari 금지 CSS 0건, 콘솔 오류 0, HTTP 404 0, calc·split·기타 미니게임 `ttsHits === 0`, 오답→정답 시 딩동댕·딩동댕동 번갈아 재생·`praise_7` 미재생, 1~6화 완주·책장·이어하기 회귀 통과.

## v6 — 1~6화 연작 · 1~6화 책장(목차) · 엄마 목소리 180클립
- **새 엄마 목소리 30클립**(`v6_1a`~`v6_fin2`): 4분 59.7초 통녹음(`음성 261231_120230`, 299.7초)을 `-42dB` 무음 감지(d=0.30)로 나눠 32테이크로 묶고 faster-whisper `small`(ko) 전수 전사로 30줄과 대조했습니다. `v6_3b`는 세 번 읽은 뒤 마지막 완독 테이크(85.15~90.56초)를 골랐고, 앞의 두 테이크("…별 보수"·"…별빛")는 잘린 불완전 녹음이라 버렸습니다. 앞 0.08초·뒤 0.34초 여백, `loudnorm I=-16 TP=-1.5`, 모노 24kHz 48kbps MP3, 30개 모두 끝 80ms RMS가 -66dB 이하(무음)임을 자동 검증했습니다(총 1,168KB).
- **엄마 목소리 총 180클립**: 기존 150클립은 그대로 보존하고 새 30클립은 페이지 안 `EMBED_CLIPS`(109개)에 임베드했습니다. `audio/` 폴더 117개와 합치면 180개 전부를 덮으며, 피클 미니앱의 80파일 한도에서도 미커버 클립은 0개입니다.
- **1~6화 연작 스토리(총 58장)**: 1화 숲속 소풍(12장) · 2화 별빛 연못 캠핑(12장) · 3화 당근 텃밭과 보물상자(13장) · 4화 비 오는 날과 무지개 다리(7장) · 5화 숲속 빵집과 도토리 계산(7장) · 6화 눈꽃 생일 파티(7장). 기존 1~3화의 9장은 그대로 두고, 새 연결 대사(`v6_1a~c`, `v6_2a~c`, `v6_3a~d`)를 이야기 장면으로 사이사이에 녹여 다음 화로 자연스럽게 이어집니다. 3화 마지막은 `ch3_rain_bridge.jpg`(빗방울 예고)로 4화와 연결합니다.
- **4~6화 새 장면 삽화 9장 + 빗방울 연결 컷 1장**: 3×3 장면 시트에서 흰 격자 여백을 기준으로 잘라 660px JPEG q82(한 장 78~89KB)로 임베드했습니다 — 4화(빗길 우산·무지개 다리·오두막 현관), 5화(빵집 안·쿠키 건네는 곰돌이·도토리 세는 토끼와 멍멍이), 6화(눈 내리는 오두막·생일 케이크 탁자·눈 속 단체 포옹). 그림 총 19장.
- **보너스 소품 스티커 12종**: 4×3 시트를 외곽 flood-fill로만 투명화해 180px PNG로 임베드 — 식빵·주전자·소풍 바구니·도토리·해님·빨간 우산·나비·꽃다발·숲속 오두막·돛단배·랜턴·장난감 기차. 스티커 도감 항목이 16종 → 28종이 되었고(그림 총 42종), 4~6화 꾸미기·세기·비교·패턴·기억·순서 기억·계산 놀이의 소품으로도 쓰입니다.
- **1~6화 책장(목차)**: 홈의 '1~6화 책장' 버튼(작은 책 6권이 꽂힌 선반)을 누르면 6권 표지가 보이는 그림책 책장이 열립니다(폰 2×3, 태블릿 3×2). 각 책 카드에 표지 그림·화 번호·제목·**완성 도장**(끝낸 화)·**책갈피 배지**(중간에 멈춘 화, "책갈피 N장")가 표시되고, 어떤 화든 자유롭게 다시 고를 수 있습니다. 진행 중인 화를 누르면 "N장부터 이어서 볼까?" 모달(이어서 하기 · 처음부터)이 뜹니다.
- **화마다 기억하는 책갈피**: `dana_story_prog_v1` 키 하나에 `{ch, scene, ts, map:{화:{scene, ts}}}`를 저장해 1~6화 책갈피를 각각 기억합니다(기존 v5.2 `{ch, scene, ts}` 저장값도 그대로 읽힙니다).
- **각 화 엔딩**: 모든 화 엔딩에 화별 사진·마무리 한 줄·`다음 화로 가기 →` 버튼과 `책장으로 돌아가기` 버튼이 함께 있습니다. 6화를 마치면 **6화 완주 배지**(1화부터 6화까지 숲속 모험 모두 끝!)와 `1화부터 다시 보기` 버튼이 나옵니다. `v6_fin1`은 6화 마지막 이야기 장면에서, `v6_fin2`는 완주 엔딩에서 재생됩니다.
- **유지된 것**: 피비 월 포크아트 팔레트·Jua/Gowun Dodum 글씨, ES5 문법(<= 없음·템플릿 리터럴 0), 구형 Safari 금지 CSS 0건, Lv.1~5 수식 카드 상시 표시·불투명 빼기 가림막·수 가르기 `+` 40×40 정원·마음 장면 3컷(`h1_take`/`ch2_jealous`/`h3_stop`)·XHR 206 버퍼 수용·클립 실패 시 TTS 미전환 안전장치 그대로.


## v5 — 피비 월(Phoebe Wahl) 포크아트 수채화 그림책으로 전면 리디자인
- **8비트 도트 스프라이트 100% 교체**: 토끼(기본·만세·생각·왕관·자는 토끼)·곰돌이·멍멍이·개굴이·삐약이·야옹이·판다, 딸기·당근·도넛·컵케이크·사과·사탕·아이스크림·체리·컵케이크·버섯·하트·삐진 하트·별·무지개·보물상자·선물상자·깃발·달·구름·바위까지 **수채화 스티커 30종**을 페이지 안에 PNG(투명)로 임베드했습니다. 바깥 흰 배경은 외곽 flood-fill로만 투명화해 토끼 얼굴·눈 하이라이트는 그대로입니다.
- **동화 그림 9장을 새 수채화 일러스트로 교체**: 1화 소풍(표지·나눔·포옹), 2화 밤하늘 연못(표지·질투·잠), 3화 당근 텃밭(표지·밀치기·보물상자) — 3×3 그리드에서 흰 격자 여백을 잘라 JPEG 660px로 임베드.
- **피비 월 포크아트 팔레트**: 따뜻한 크림 양피지 배경(#FBF6EC) + 숲초록(#2E5238) 주 포인트, 테라코타(#C95D42)·머스터드(#D99B2B)·더스티 스카이블루(#5E8AA6)·세이지(#6B8E67) 보조. 모든 버튼·배지·진행 점·카드·시트·대시보드·스티커 도감·엔딩을 같은 둥근 크림 카드와 그림책 그림자로 통일했습니다.
- **글씨체**: Google Fonts `Jua`(제목·숫자) + `Gowun Dodum`(본문), 오프라인에서는 Pretendard·Apple SD Gothic Neo·Malgun Gothic으로 자연스럽게 대체됩니다. 명조체·픽셀 폰트는 없습니다.
- **홈 화면**: 동화책 표지 카드 + 폰에서는 2×3, 태블릿에서는 3×2의 꽉 찬 놀이 카드. 모든 카드 그림을 새 수채화 스티커(토끼 3마리 세기, 딸기 접시 비교, 별·하트 패턴, 도넛 2+1, 보물상자 5=2+3, 토끼 길 찾기)로 다시 그렸습니다.
- **아이콘 예외**: 화살표(↑↓←→)와 손가락 아이콘만 둥근 SVG 아이콘으로 디자인을 맞췄습니다.

## v5.1 — AI 성우 33클립 → 엄마 목소리로 교체
- 동화 구연 18개(`s1_1~s3_6`)와 마음 장면 15개(`h1_sit~h3_no`)를 엄마가 직접 녹음한 목소리로 바꿨습니다. 이제 140클립 전부 엄마 목소리입니다.
- 6분 20초 통녹음에서 -42dB 무음 감지를 기준으로 발화를 나눴고(앞 0.08초·뒤 0.34초 여백, 끝 80ms 무음 RMS 검증), 중간에 틀려 다시 읽은 문장은 마지막 깨끗한 테이크를 골랐습니다.
- 24kHz 모노 48kbps MP3, -16 LUFS로 맞춰 기존 107클립과 이어 들려도 음량이 같습니다.

## v5.2 — 오늘의 동화 중간 저장 · 이어서 하기
- 동화를 장면 중간에 멈춰도 이어서 볼 수 있습니다. 진행은 기존 저장값(`stars`·`today`·`weekly`·`story`)과 분리된 전용 키 `dana_story_prog_v1`에 `{ ch, scene, ts }` JSON만 저장합니다.
- `runScene(i)`가 불릴 때마다 `scene > 0`이면 현재 화와 장면(index)을 자동 저장하고, `scene = 0`일 때는 기존 저장을 덮어쓰지 않습니다.
- 홈 '오늘의 동화' 카드에 `3 / 9장 이어보기` 배지가 떠오르고, 카드를 누르면 `"N장부터 이어서 볼까?"` 모달(이어서 하기 · 처음부터)이 열립니다. `confirm()` 없이 페이지 안 모달로 동작합니다.
- '이어서 하기'는 저장된 장면으로 바로 이동하고, '처음부터'는 저장값을 지우고 1장부터 시작합니다. 엔딩(`오늘의 동화 끝`)에 도달하면 저장값이 지워집니다.
- **마음 장면 3컷 교체**: 1화 `h1_take`(곰이 도넛을 휙 뺏어 감), 2화 `ch2_jealous`(엄마 토끼와 아기 토끼), 3화 `h3_stop`(다리 위에서 밀치고 "안 돼! 밀지 마!")를 새 2×2 그림책 시트에서 흰 격자를 떼어 JPEG 660px q82로 임베드했습니다. 3→4화 연결 컷(보물상자+비)은 HTML에 넣지 않고 `assets-v6/ch3_rain_bridge.jpg`에만 보관합니다.

## v5.3 — 누락 10클립 교체·기계음(TTS) 제거
- 일반 플레이에서 브라우저 기계음으로 떨어지던 `SLOT_TEXT` 누락 10개를 엄마가 새로 녹음한 통녹음(`음성 261231_115946`, 53.4초)에서 잘라 넣었습니다: `scene_clear`(한 장 넘겼어! 다음 장을 펼쳐 볼까?), `ask_num_compare`(어느 쪽 수가 더 클까? 왼쪽? 오른쪽?), `ask_bunny_only`(토끼만 몇 마리일까? 다른 그림은 빼고 세어 봐!), `ask_pattern_num`(빈칸에 들어갈 수는 몇 일까?), `ask_split_make`(숨은 수는 몇 일까?), `ask_split_pair`(두 수를 골라서 만들어 봐!), `story_eat_left`(몇 개 남았을까?), `ask_coding2`(당근 두 개를 다 먹으려면 어떻게 갈까?), `coding_more`(조금 더 가야 해! 이어서 길을 짜 볼까?), `deco_done`(와, 정말 멋진 그림이야!).
- `-42dB` 무음 감지로 10구간 분할(재녹음·틀린 테이크 없음, 순서 그대로 일치), 앞 0.08초·뒤 0.34초 여백, `loudnorm I=-16 TP=-1.5`, 모노 24kHz 48kbps MP3, 끝 80ms RMS 모두 -70dB 이하(무음) 검증.
- `story_end` 는 전용 파일 없이 `story_end_1` → `story_end_2` → `story_end_3` 을 순서대로 이어 재생하는 별칭(`CLIP_ALIAS`)으로 연결했습니다.
- 오디오 안전장치: 녹음 클립이 있는 슬롯(`CLIP_DUR`/`EMBED_CLIPS`/`CLIP_ALIAS`)은 재생이 늦거나 실패해도 기계음(TTS)으로 넘어가지 않습니다. 기존 1.4초 타임아웃 폴백을 없애고(클립은 끝까지 클립으로, 정말 안 될 때만 그 항목을 건너뜀) `speakTTS` 는 클립이 아예 없는 동적 문장(`{t:...}`)·녹음 없는 그림 이름에만 남깁니다.
- 패턴 놀이에서 숫자 칸을 누를 때도 TTS 대신 녹음 클립 `num_N` 을 재생합니다.
- 엄마 목소리 클립 총 **150개**(기존 140 + 새 10). 페이지 안 임베드 클립은 79개(기존 61 + 새 10 + 미니앱 80파일 한도로 폴더에서 밀리는 기존 8: `num_4~9`, `praise_1`, `praise_2`), `audio/` 폴더 mp3 117개.
- GitHub Pages 캐시에서 같은 클립을 `<audio>` 가 먼저 Range 로 받아 XHR 이 206으로 응답하는 경우도 정상 버퍼로 받도록 수정했습니다.
- 클립이 있으면 무조건 클립으로 재생하는 새 경로 검증: 150개 AudioBuffer 전체 디코드, 10개 슬롯·`story_end`·실제 화면 흐름(1장 완료 `scene_clear`, 비교 Lv4 `ask_num_compare`, 엔딩 `story_end_1~3`)에서 `ttsHits === 0`.

## 그대로 유지한 것 (v4 기능)
- 엄마 목소리 150클립(기존 107 + 2차 재녹음 33 + 3차 누락 10) = 총 150개 AudioBuffer 즉시 재생(끝 글자 안 잘림).
- 27장 연결 동화(1~3화 × 9장), 동화책 이야기 카드, 마음 이야기 3장면, Lv.1~5 적응형 레벨, 진단 테스트.
- 더하기·빼기 수식 카드 Lv.1~5 상시 표시, 가림막 커튼, 힌트 사다리, 메타인지 1줄.
- 수 가르기 `+` 배지 40×40 정원 고정, 1화 '도넛 나눠 담기' 문구·그림 일치.
- 엔딩 오늘의 집 미션, 부모 성장 기록·스티커 도감(16종)·레벨 직접 조정.

모든 화면이 index.html 한 파일 + audio/ 폴더로 동작합니다. 소리는 엄마 목소리 mp3 117개 + 페이지 안에 base64로 임베드된 127개 클립(합집합 198클립), 그림 19장과 스티커 42종도 페이지 안에 임베드되어 오프라인에서도 그대로 열립니다.
아이패드 Safari에서 링크를 연 뒤 공유 버튼 → '홈 화면에 추가'로 앱처럼 열 수 있습니다(아이패드 무음 모드가 켜져 있어도 첫 터치부터 한국어 음성이 재생됩니다).

라이브: https://jeonyeokyung-dot.github.io/Dana-math/?v=19
