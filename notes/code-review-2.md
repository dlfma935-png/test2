# 문제 2 리뷰 — /code-review (경로 B, oss-2...HEAD)

고정점 `oss-2`(2bf79b0) · 리뷰한 커밋 `ddc002d 문제 2 수정(오픈 소스 스킬)` · 두 축을 따로 띄운 서브에이전트가 봤다.

## Standards

문서화된 규칙 위반: **없음.** 바뀐 앱 파일 5개 모두 CONTRACT-2 「바꿀 파일」 안, `harness/*.py` · 테스트 · seed · `bakery/diagnostics.py` · `bakery/settings.py` 변경 없음, 뷰 · 템플릿에서 `0.9` · `10%` · `ROUND_HALF_UP`이 빠졌고 설정 참조는 `catalog/pricing.py:12` 한 곳(제약 1~4 준수).

판단(모두 가능성):
1. 메모 이름 — 「이름 규칙」은 `notes/analysis-N.md`인데 `notes/diagnosis-2.md`를 썼고, 「자세한 분석」 줄이 없는 `analysis-2.md`를 가리켰다 → **처리함**: 그 줄을 `notes/diagnosis-2.md`로 고쳤다(「문제 기록」 절이라 베이스라인 뒤에도 고쳐 적는다).
2. 가능성 Middle Man — `catalog/templatetags/member.py`의 필터가 `pricing.member_price`에 위임만 한다. 템플릿은 함수를 직접 부를 수 없고 템플릿은 그대로 둬야 해서(제약 4) 필요한 어댑터 → 유지.
3. import 꼴이 셋(`from .pricing import` · `from catalog.pricing import` · `from catalog import pricing`) → 권고 수준, 유지.
4. `pricing.py` docstring의 호출처 나열은 낡기 쉽다 → 유지(다음에 호출처가 바뀌면 함께 고친다).
5. diff 밖 기존 코드: 등급을 문자열로 다루고 `tier != "basic"`이 두 곳 → 한 번에 한 문제 원칙으로 이번 범위 밖.

## Spec

빠진 요구 · 틀린 구현: **없음.** `check.py 2` 회귀 4/4 · 재현 3/3. 4,350 → 3,915 → 3,910원, 15%일 때 3,697 → 3,690원으로 규칙 예시와 같다. 장바구니 · 주문이 같은 함수로 단가를 구한다(P3).

참고:
1. 배너 조건이 「골드 등급」에서 「적용 할인율 > 0」으로 바뀌었다 — 지금 설정에서 화면은 같고 P4에 맞는 방향이지만, 운영팀이 일반 등급 할인율을 정하면 「일반 회원 N% 할인」이 새로 보인다. 요청서에 적힌 동작은 아니므로 기록해 둔다.
2. `notes/diagnosis-2.md` 새 파일 — 앱 코드 아님, 범위 밖 변경 아님.

요약: Standards 0건 위반 · 판단 5건(가장 큰 것: 끊긴 메모 링크 — 처리함) / Spec 0건 위반 · 참고 2건(가장 큰 것: 배너 표시 조건 변화).
