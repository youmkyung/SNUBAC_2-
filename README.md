# learning-journal

Learn. Build. Reflect.

A living journal for AI workflows, robotics experiments,
adaptive systems, and continuous learning.

보통 사람들을 위한 실험과 학습의 공간



## 구조

```
journal/
  <series>/             ← 뉴스레터 기반 학습 시리즈
    week01/
      newsletter.md     ← 받은 뉴스레터 사본
      <결과물 파일>     ← 미션 결과물 (hello.txt, my_map.md, ...)
      README.md         ← 학습 노트 (6섹션 표준)
    week02/
      ...
```

향후 다음 버킷이 필요해질 때 추가:

- `journal/books/` — 책 학습 노트
- `journal/talks/` — 컨퍼런스·세미나
- `journal/scratch/` — 호기심 기반 즉흥 학습

## 시즌 목록

| 시즌 | 시리즈 | 폴더 | 상태 |
|------|--------|------|------|
| 1 | ☕ ROS Espresso | [`journal/ros-espresso/`](journal/ros-espresso/) | 진행 중 (W02 / 11) |

## 학습 노트 표준 (`weekXX/README.md` 6섹션)

1. **미션 결과** — 결과물 파일·생성 방법
2. **핵심 개념 (내 언어로)** — 뉴스레터 개념을 본인 표현으로
3. **검증 결과** — CLI 실행 결과 표
4. **이해된 것 / 안 된 것 / 더 파볼 것**
5. **막혔던 지점** — 실제 막힘·우회법
6. **커밋** — `learning-journal` 커밋 해시 + 작업 시간

`newsletter.sh` 가 매주 뉴스레터 생성 시 빈 템플릿을 자동 생성한다(이미 존재하면 덮어쓰지 않음).

> 💡 **생성(8섹션) ↔ 소비(6섹션) 매핑**: 뉴스레터 prompt는 *전달용 8섹션*(개념·미션·CLI·프롬프트·Codex 팁·git·Confluence·체크리스트)으로 설계되었고, 학습 노트는 *내재화용 6섹션*으로 압축됩니다. 학습 노트는 뉴스레터 1·2번 섹션을 본인 언어로 재구성하는 것이 핵심입니다.

## 관련 저장소

- 뉴스레터 생성 시스템: [`youmkyung/ros-espresso`](https://github.com/youmkyung/ros-espresso) (private)

## 의사결정 기록

본 저장소의 구조 결정은 [`ros-espresso/.mission/decisions/MDR-001`](https://github.com/youmkyung/ros-espresso) 에 보관됨.
