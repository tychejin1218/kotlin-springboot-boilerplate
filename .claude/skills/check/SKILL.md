---
name: check
description: 사용자가 "check", "정적 분석", "ktlint", "detekt", "코드 검사", "포맷 정렬"을 요청할 때 이 스킬을 사용합니다. Kotlin 코드를 생성하거나 수정하거나 리팩토링했다면, 명시적으로 요청하지 않아도 반드시 이 스킬을 실행하세요. 코드 변경이 있었다면 항상 마지막 단계로 자동 실행합니다.
argument-hint: "[파일명]"
allowed-tools: Bash
---

# 정적 분석 & 포맷 검증

ktlint 포맷 정렬과 ktlint + detekt 정적 분석을 순서대로 실행합니다.

포맷 정렬을 먼저 하는 이유는 ktlint 가 들여쓰기·줄바꿈·import 순서를 검사하기 때문에,
정렬 없이 분석하면 실제 코드 문제가 아닌 스타일 오류가 섞여 노이즈가 발생합니다.

## 실행 순서

1. 저장소 루트에서 `./gradlew ktlintFormat` 실행 (자동으로 고칠 수 있는 포맷 오류를 고친다)
2. `./gradlew ktlintCheck detekt` 실행
3. 오류가 있으면 내용을 분석해 수정한 뒤 재실행
   - ktlint 리포트: `build/reports/ktlint/`
   - detekt 리포트: `build/reports/detekt/`
   - detekt 규칙 설정: `config/detekt/detekt.yml`, 포맷 설정: `.editorconfig`
   - detekt 오류를 `@Suppress` 로 덮지 않는다. 꼭 필요하면 이유를 주석으로 남긴다
4. 통과하면 결과 보고

> 같은 검사를 `.githooks/pre-commit` 도 돌린다. 테스트까지 확인하려면 `./gradlew build` (컴파일 + ktlint + detekt + 테스트, Docker 필요)를 실행한다.

---

대상: $ARGUMENTS
