# ADHD·실행력 위젯 4종

ADHD·실행력 올인원 노션 템플릿에 들어가는 위젯의 정적 호스팅입니다. HTML 파일 하나씩이고, 계정·API 키·서버가 없습니다. 기록은 그 브라우저의 `localStorage`에만 남습니다.

## 주소

| 위젯 | 주소 | 권장 높이 |
| --- | --- | --- |
| 01 사분면 | `/widgets/widget-1-eisenhower.html` | 640 |
| 02 타이머 | `/widgets/widget-2-timer.html` | 560 |
| 03 디데이 | `/widgets/widget-3-dday.html` | 460 |
| 04 브레인 덤프 | `/widgets/widget-4-braindump.html` | 520 |
| Lite (무료) | `/widgets-lite/widget-lite-pick3.html` | 460 |

전체 주소는 `https://daeseji.github.io/adhd-notion-widgets` 뒤에 위 경로를 붙입니다.

## 노션에 붙이기

1. 주소를 복사합니다 (설치할 것은 없습니다).
2. 노션 페이지에서 `/임베드` → `임베드 블록` → 주소 붙여넣기. 폭 100%, 높이는 위 표 참고.
3. 테마 고정은 주소 끝에 `?theme=neon&mode=dark&bare=1`.

| 파라미터 | 값 | 하는 일 |
| --- | --- | --- |
| `theme` | pastel, mono, neon | 색 |
| `mode` | light, dark | 밝기 |
| `bg` | transparent | 배경 투명 |
| `bare` | 1 | 제목·테마 버튼 숨김 |
| `id` | 아무 이름 | 같은 위젯 두 개의 저장소 분리 |

## 데이터

서버로 나가는 요청은 폰트 파일 하나뿐이고, 외부 스크립트·트래커는 없습니다. 폰과 PC는 따로 쌓이고, 브라우저 기록을 지우면 같이 사라집니다.

## 라이선스

- 위젯 코드: 구매자 본인 사용. 재판매·재배포·공유는 안 됩니다.
- Pretendard 폰트: SIL Open Font License 1.1.

이 저장소는 위젯 파일만 담습니다. 노션 템플릿 본품(페이지 6개, DB 2개, 뷰 8개, 버튼 3개)과 세팅 가이드는 별도 상품입니다.
