# Equip Responses API Computer Environment

## Source

- 문서: `From model to agent: Equipping the Responses API with a computer environment`
- 게시일: `2026-03-11`
- 작성자: `Bo Xu, Danny Zhang, Rohit Arunachalam`
- URL: `https://openai.com/index/equip-responses-api-computer-environment/`

## 한줄 요약

실행 가능한 에이전트를 만들려면 모델 API만으로는 부족하고, shell tool, 격리된 컨테이너 작업공간, 네트워크 제어, 저장소, compaction, skills까지 함께 제공되어야 합니다.

## 핵심 포인트

### 1. shell tool은 에이전트의 실행 표면을 크게 넓힌다

Python만 실행하는 인터프리터보다 범용 셸이 있으면 파일 검색, 서버 실행, API 호출, 다양한 언어 프로그램 실행까지 가능해집니다.

### 2. 실행 환경은 격리된 컴퓨터여야 한다

글은 hosted container workspace를 통해 파일시스템, 산출물 저장, 선택적 구조 저장소, 제한된 네트워크 접근을 제공하는 구조를 설명합니다.

### 3. 장기 실행에는 native compaction이 중요하다

OpenAI는 Responses API 차원에서 compaction을 제공해, 클라이언트가 별도 상태 요약 시스템을 직접 만들지 않아도 긴 멀티스텝 세션을 유지할 수 있게 했습니다.

### 4. 반복 패턴은 skills로 올리는 편이 낫다

매번 같은 워크플로를 새로 계획하게 두면 결과가 흔들립니다. skills는 반복되는 멀티스텝 절차를 재사용 가능한 블록으로 고정합니다.

### 5. 에이전트는 여러 조각의 조합물이다

이 글의 관점에서 에이전트는 "Responses API 오케스트레이션 + shell tool + hosted container + skills + compaction"의 조합입니다.

## 로컬 적용 포인트

- 모델 교체보다 먼저 실행 환경과 도구 표면을 정의합니다.
- 네트워크/파일시스템/출력물 보관 정책을 하네스 설계의 일부로 다룹니다.
- 반복되는 작업은 프롬프트가 아니라 skill 또는 스크립트로 승격합니다.
