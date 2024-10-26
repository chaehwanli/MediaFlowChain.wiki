# 2024-10-26: MediaFlowChain에 필요한 작업 정의

## 개요
MediaFlowChain은 1인 영화 제작 과정에서 필요한 여러 기능을 제공하기 위해 다음과 같은 주요 작업을 수행합니다. 각 단계에서의 작업을 정리하여 API 설계 및 기능 구현을 위한 기초 자료로 활용합니다.

## 필요한 작업 목록

### 1. 프리프로덕션 (Pre-Production)
- **[텍스트 생성](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%83%9D%EC%84%B1-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API-%EC%84%A4%EA%B3%84)**: LLM을 활용하여 시놉시스와 시나리오 작성
- **[스토리 구조화](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%EC%8A%A4%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0%ED%99%94-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API)**: 각 장면의 내용을 구조화하여 이야기 흐름을 명확히 함

### 2. 프로덕션 (Production)
- **[비디오 생성](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%EB%B9%84%EB%94%94%EC%98%A4-%EC%83%9D%EC%84%B1-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API-%EC%84%A4%EA%B3%84)**: 각 장면별로 영상을 생성하는 기능
- **[음악 생성](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%EC%9D%8C%EC%95%85-%EC%83%9D%EC%84%B1-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API-%EC%84%A4%EA%B3%84)**: 특정 장면에 맞는 배경음악과 효과음을 생성

### 3. 포스트프로덕션 (Post-Production)
- **[영상 편집 기능](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%EC%98%81%EC%83%81-%ED%8E%B8%EC%A7%91-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API-%EC%84%A4%EA%B3%84)**: 생성된 텍스트와 시각적 요소를 결합하여 최종 영상 파일 생성
- **[자막 생성](https://github.com/chaehwanli/MediaFlowChain/wiki/2024-10-26-%EC%9E%90%EB%A7%89-%EC%83%9D%EC%84%B1-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98-%EB%B0%8F-API-%EC%84%A4%EA%B3%84)**: 대사에 따라 자막을 자동으로 생성하는 기능

## 향후 계획
이 작업 목록을 바탕으로 API 설계 및 각 기능의 세부 구현 사항을 논의하고, 필요한 엔드포인트를 정의할 예정입니다.
