# 추론 통계 & 실험 설계 (KANT 5차 과제)

주택 판매 관측과 게임 사용자 실험 데이터를 분석한다. 분석 보조 도구(AI)를 사용하여 코드·해석 초안을 구성하고 제공 데이터에서 실행 검증하였다. 이 파일은 검토용이며 본인 실행 결과와 해석을 확인한 후 제출한다.

## 데이터 출처 및 위치
- [교육기관 제공 데이터 폴더](https://drive.google.com/drive/folders/1f9J5ZA7Uk3I3TY17fBbRjXdoaWjuYmLI?usp=drive_link): ames_housing.csv (1,460행, 10열), cookie_cats.csv (90,189행, 5열), 각 컬럼정의서.
- 두 원본 CSV를 내려받아 노트북과 같은 폴더 에 배치한다. Colab 사용 시 파일 패널에 해당 CSV를 업로드한다. 원본을 수정하지 않는다. 원자료의 외부 재배포 권한이 확인되지 않아 공개 저장소용 압축 파일에서는 CSV를 제외했다.
- Part 0 자료 점검은 주택은 Part 1, 게임은 Part 4에 포함하였다.

## 환경 및 실행
- 검증 환경: Python 3.13.5, pandas 2.2.3, NumPy 2.3.5, SciPy 1.17.0, matplotlib 3.10.8, Jupyter Python 3 커널.
- Colab 또는 Jupyter에서 아래 순서로 열어 커널을 재시작하고 모든 셀을 위에서 아래로 실행한다. 각 노트북은 독립적으로 실행할 수 있다. SciPy의 `tukey_hsd`와 matplotlib `tick_labels`를 지원하는 환경이 필요하다(matplotlib 3.9 이상).
1. `Part1_주방품질_두집단비교.ipynb`
2. `Part2_주방품질_다집단비교.ipynb`
3. `Part3_건축연도_회귀분석.ipynb`
4. `Part4_게임_AB테스트.ipynb`
5. `의사결정_요약.md` 확인

유의수준 0.05, Part 2는 등급별 비복원 20건 및 random_state=18. 가격 단위 USD. 계산과 판단은 반올림 전 값을 사용한다. 노트북의 실행 결과가 저장되어 있으며, 환경별 소수점 차이가 있을 수 있다.
