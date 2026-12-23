# 김강빈 Kangbin Kim

인하대학교 산업경영공학과(아태물류학부 복수전공)<br>
관심 분야: 공급망 관리(SCM), 생산·운영 관리, 최적화

운영 문제를 지표와 제약조건으로 정의하고, 알고리즘으로 해결한 뒤 실험으로 검증한다. 각 저장소는 문제 정의, 방법, 평가 결과, 한계를 논문 형식으로 정리했다.

| 저장소 | 문제와 방법 | 결과 |
|---|---|---|
| [**uam-ai-navigation-trends**](https://github.com/kxngv1n/uam-ai-navigation-trends)<br>기술 동향 분석 | 위성항법 교란에 대응하는 AI 연구가 어느 단계까지 이루어졌는지 SciVal·Scopus 계량서지 분석으로 조사 | 위험평가·재계획 단계의 연구 공백 확인<br>**2026-2 연구동향분석 포스터 경진대회 우수상** |
| [**travel-route-repair**](https://github.com/kxngv1n/travel-route-repair)<br>경로 제약 관리 | LLM이 생성한 일정에서 거리와 순서의 제약을 위반한 장소를 규칙으로 탐지하고 보정 | 결함을 주입한 일정 20,000건에서 재현율 98.4–100%<br>실서비스의 경로 API 호출 약 26% 감소 |
| [**geo-zone-clustering**](https://github.com/kxngv1n/geo-zone-clustering)<br>권역 설정 | 도시의 장소를 하루 동선 단위의 권역으로 분할. k-means++에 외곽 장소 제외와 군집 병합을 추가 | 근교 장소가 섞인 네 도시에서 도심 권역 5개를 모두 유지(k-means++는 2–5개) |
| [**taste-vector-scoring**](https://github.com/kxngv1n/taste-vector-scoring)<br>다기준 평가 | 취향과 장소를 같은 6개 축으로 표현하고 점수와 범주별 최소 개수로 LLM에 전달할 후보를 선별 | LLM에 전달하는 후보 데이터 평균 54% 감소 |
| [**mtti-travel-type**](https://github.com/kxngv1n/mtti-travel-type)<br>측정 도구 설계 | 상황판단형 20문항의 응답을 알고리즘이 사용할 6차원 취향 벡터로 변환 | 무작위 응답 기준선으로 측정 특성 분석<br>[웹 데모](https://kxngv1n.github.io/mtti-travel-type/) |

`travel-route-repair` 이하 네 저장소는 2026년 여행 일정 서비스에 적용한 기능을 독립 모듈로 재구성한 것이다. 성향 검사, 후보 선별, 권역 배정, LLM 일정 생성, 동선 보정의 순서로 연결된다.

**사용 기술** TypeScript, Python(pandas, NumPy, Matplotlib), Jupyter, GitHub Actions, SciVal, Scopus
