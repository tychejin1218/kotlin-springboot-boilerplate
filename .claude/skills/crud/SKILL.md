---
name: crud
description: Entity 파일 기반으로 DTO, Repository, Service, Controller, 테스트를 자동 생성합니다.
argument-hint: "<Entity 파일 경로>"
---

# Entity 기반 CRUD 레이어 생성

Agent 도구를 사용하여 `crud-generator` 에이전트를 호출하고, 아래 Entity 파일 기반으로 CRUD 레이어를 생성하세요.

에이전트가 끝나면 `/check` 스킬로 포맷 정렬과 정적 분석(ktlint + detekt)을 실행하고, 생성된 테스트를 `./gradlew test --tests "..."` 로 실행하세요.

---

대상 Entity 파일: $ARGUMENTS
