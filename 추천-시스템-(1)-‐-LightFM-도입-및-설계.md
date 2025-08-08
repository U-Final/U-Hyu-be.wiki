# **1. 추천 시스템 도입 배경**

- 제휴처 정보를 잘 모르는 유저들에게 개인 맞춤 브랜드 추천하고자 도입
- 사용자 데이터를 활용하여 개인화된 추천을 제공하고, 더 나은 사용자 경험을 실현하기 위해 도입

---

# 2. 알고리즘 선정 이유

## **2-1. LightFM 이란?**

> LightFM에 대한 자세한 설명은 [LightFM 설명](https://greeksharifa.github.io/machine_learning/2020/06/01/LightFM/) 게시글을 참고해주세요!

- LightFM은 사용자와 아이템 간의 상호작용(interaction)을 학습하여 추천을 수행하는 하이브리드 추천 시스템 알고리즘
- Matrix Factorization(사용자-아이템 상호작용 행렬) 기반 및 협업 필터링(CF) + 콘텐츠 기반 추천(Content-based) 방식을 모두 지원하는 것이 특징
    - Collaborative Filtering (CF):
        
        비슷한 행동을 한 다른 사용자들은 무엇을 좋아했는가?”를 기준으로 추천
        
    - Content-based Filtering (CB):
        
        사용자의 관심사나 브랜드의 속성(예: 카테고리, 온라인/오프라인 여부 등)을 분석해 추천
        
    - Hybrid 구조 (LightFM) = CF + CB:
        
        사용자 행동 데이터(CF)와 브랜드/사용자의 특징 정보(CB)를 한 번에 학습해, 더 정확하고 다양한 추천을 제공
        
<br>

## 2-2. **U-Hyu 프로젝트에 LightFM이 적합한 이유**

1.  **다양한 추천 요소 통합 가능**
    - 다양한 유저 및 브랜드 데이터를 user_feature, item_feature, interactions 형태로 모델에 통합할 수 있으며, LightFM은 이러한 하이브리드 구조를 지원
2.  **Cold Start 유연 대응**
    - 신규 유저: 온보딩 정보 기반 user_feature 생성
    - 신규 브랜드: 브랜드 카테고리, 등급, 스토어 유형 등을 기반으로 item_feature 구성
    → 브랜드 이용 이력이 없어도 콘텐츠 기반 feature로 추천에 포함될 수 있음
3.  **빠르고 가벼운 모델**
    - 학습 속도가 빠르며 파라미터 수가 많지 않아 배치 및 실시간 재추천에 적합
    - Pandas, Numpy, SQLAlchemy 등 Python 기반 데이터 파이프라인과의 연동 용이

<br>

## 2-3. 별도의 컨텐츠 기반 필터링 + 협업 필터링을 사용하지 않고 LightFM을 사용한 이유

1. **하나의 통합 모델로 협업 + 콘텐츠 기반 동시 학습**
    - CF와 CB를 따로 만들면 각각 별도의 모델, 파이프라인, 학습 로직이 필요
    - LightFM은 interaction 데이터 + 콘텐츠 feature를 같은 latent space에서 통합 학습 가능
2. **내부적으로 비중 조절 가능 (유연한 구조)**
    - 별도 모델일 때처럼 각각 직접 가중치를 줄 수 없지만, 라이브러리가 제공하는 기능으로 간접 제어 가능
3. **추천 품질과 일관성 측면에서도 유리**
    - CF와 CB를 따로 두었을 때 발생할 수 있는 충돌 문제 해결하고 일관성 있는 추천 점수 제공 가능

---

<h1>3. 데이터셋</h1>
<h2><strong>3-1. LightFM의 구성 요소</strong></h2>

구성 요소 | 설명
-- | --
Interaction Matrix | 사용자-아이템 간의 행동 로그(매장 마커 클릭, 카테고리 필터 클릭)
User Features | 사용자의 선호도, 관심사, 프로필 정보(성별, 나이 등) 등
Item Features | 아이템(브랜드)의 카테고리, 매장 타입(온/오프라인)

<br>

<ul>
<li>사용자 행동 로그(Interaction), 사용자 프로필 및 관심 정보(User Features), 브랜드 속성(Item Features)를 조합하여 하이브리드 추천 학습을 수행</li>
</ul>
<pre><code>1. 사용자 정보 (user_features)
    - 성별
    - 나이대
    - 사용자 즐겨찾기 브랜드
    - 사용자 “방문” 브랜드
    - 사용자 “관심” 브랜드
    - 사용자가 “싫어요” 브랜드 제외
2. 브랜드 정보 (item_features)
    - 카테고리
    - 온라인 / 오프라인
3. action_logs (interactions)
    - 지도 마커(매장) 클릭
    - 카테고리 필터 클릭
</code></pre>

<br>

<h2>3-2. 데이터 수집 방식</h2>
<h3><strong>1. 사용자 정보 수집 - User Feature 구성</strong></h3>
<img width="850" height="380" alt="Image" src="https://github.com/user-attachments/assets/5ac1e413-80d7-4ef7-b9cf-a933e1f0f0e1" />
<img width="420" height="400" alt="Image" src="https://github.com/user-attachments/assets/b09328a8-2a69-4fb7-87f4-e570b5d7a06c" />


항목 | 수집 방법 | 테이블명
-- | -- | --
성별, 나이, 연령대 | 온보딩 페이지에서 직접 입력 | user
방문 브랜드 | 바코드 사용 여부로 수집 | history
즐겨찾기한 매장 | 사용자가 즐겨찾기한 매장 정보를 기록 | bookmark
관심 브랜드 | 온보딩 페이지에서 직접 선택 (최대 14개) | recommendation_base_data
제외 브랜드 (싫어요) | 사용자가 추천된 브랜드에 대해 “싫어요”를 누른 브랜드 | recommendation_base_data

<br>

<h3><strong>2. 브랜드 메타데이터 수집 - Item Feature 구성</strong></h3>
<img width="500" height="400" alt="Image" src="https://github.com/user-attachments/assets/3b6698cf-4ade-48a4-a98d-a8c88dcd7116" />

항목 | 출처 | 테이블명
-- | -- | --
브랜드 카테고리 | 유플러스 제휴처 등록 정보 기반 | categories
온/오프라인 구분 | 제휴처에서 제공하는 정보 기반으로 수동 분류 | brands

<br>

<h3><strong>3. 사용자 행동 로그 기반 수집 - Interaction Matrix 구성</strong></h3>
<img width="380" height="230" alt="Image" src="https://github.com/user-attachments/assets/192db725-a83e-4efc-ba2d-98da859654b6" />

항목 | 수집 방법 | 테이블명
-- | -- | --
지도 마커 클릭 | 메인 지도 화면에서 사용자가 클릭한 매장 정보 기록 | action_logs
카테고리 필터 사용 | 사용자가 선택한 카테고리 필터 정보를 저장 | action_logs

<br>

<h2>3-3. <strong>수집 데이터 및 추천 시스템 활용 방식</strong></h2>
<p><strong>1. User Feature (사용자 특성)</strong></p>
<p>사용자에 대한 정적/동적 정보를 기반으로 Cold-start 문제를 완화하고, 개인화된 추천 제공</p>
<p><strong>2. Item Feature (브랜드 특성)</strong></p>
<p>브랜드에 대한 메타데이터를 기반으로 콘텐츠 기반 추천 요소 학습</p>
<p><strong>3. Interaction (행동 로그)</strong></p>
<p>사용자의 실시간 행동 데이터를 바탕으로 협업 필터링 요소를 강화</p>

---

<h1>4. 추천 알고리즘 설계</h1>
<h2><strong>4-1. 사용자 행동 기반의 user_feature 가중치 설정</strong></h2>
<h3><strong>1. 사용자 특성에 가중치 부여</strong></h3>

Feature 종류 | Prefix 예시 | 가중치 | 최대 개수 | 설명
-- | -- | -- | -- | --
관심 브랜드 | interest_브랜드ID | ×3 | 최대 5개 | 온보딩에서 사용자가 선택한 관심 브랜드
최근 방문 브랜드 | recent_브랜드ID | ×2 | 최대 5개 | 사용자의 실제 방문 브랜드
북마크 브랜드 | bookmark_브랜드ID | ×1 | 최대 5개 | 사용자가 북마크한 브랜드

<ul>
<li>관심 &gt; 방문 &gt; 북마크 브랜드 순으로 추천 시스템에 영향력 부여를 목표로 가중치 차등 적용</li>
<li>사용자별로 저장된 브랜드 수가 다르므로, 최대 개수 지정</li>
</ul>

<br>

<h3><strong>2. 유저 특성에 추가 카테고리 피처 생성</strong></h3>
<p>사용자가 가진 브랜드들(관심, 방문, 북마크)에 해당하는 <strong>카테고리 ID</strong>들을 추출하여 가중치 부여</p>

Feature 종류 | Prefix 예시 | 가중치
-- | -- | --
선호 카테고리 | cat_카테고리ID | ×2

<br>

<h2>4-2. <strong>사용자 행동 로그 기반의 interactions 가중치 설정 및 Dummy 데이터 보완</strong></h2>
<h3><strong>1. 실제 행동 기반 상호작용 (interaction_df)</strong></h3>
<ul>
<li>실제 서비스 내에서 지도 마커 클릭, 카테고리 필터 사용 등의 수집된 <strong>사용자 행동</strong>을 사용 빈도 또는 중요도를 기반으로 <strong>weight</strong> 부여</li>
</ul>

<br>

<h3><strong>2. 행동 로그가 없는 사용자 (dummy_interactions)</strong></h3>
<ul>
<li>행동 로그가 없는 사용자는 dummy_interactions를 통해 유저 온보딩 정보를 기반으로 구성</li>
<li>아무 데이터도 없을 경우에는 랜덤 브랜드 1개에 대해 weight=1.0 부여 → cold start 최소 대응</li>
</ul>

<br>

행동 유형 | 설명 | 가중치
-- | -- | --
관심 브랜드 (INTEREST) | 온보딩에서 선택한 관심 브랜드 | 2.0
방문 브랜드 (RECENT) | 온보딩에서 선택한 방문 브랜드 | 3.0
기록 없음 | 아무런 정보도 없는 경우 랜덤 브랜드 선택 | 1.0

<br>

<h2><strong>4-3. 추천 결과 산출 및 응답 방식</strong></h2>
<ul>
<li>학습된 LightFM 모델은 사용자-브랜드 간의 score를 예측</li>
<li>점수(score)가 높은 브랜드일수록 해당 사용자에게 더 적합한 브랜드로 간주하여 상위 5개 브랜드를 우선 추천 후보군으로 선정</li>
</ul>
<img width="1200" height="455" alt="Image" src="https://github.com/user-attachments/assets/22f8850f-d6be-411e-ac7d-f046014db90c" />

<br>

- 프론트엔드 UX 정책에 따라 상위 최대 3개 브랜드만 사용자에게 노출

<img width="330" height="600" alt="Image" src="https://github.com/user-attachments/assets/f2badaa2-8d46-4395-a9e7-1cd031b036be" />

---

# 5. 기능적 차별화 전략
## **5-1. 사용자 의견 반영 및 실시간 재추천 제공**

- 사용자가 추천 결과에 대해 불만족(싫어요)을 표현하면, 해당 브랜드는 이후 추천 알고리즘의 학습/예측 대상에서 제거 후 재추천 결과 제공

### 1. 사용자 행동

(1) 사용자가 추천 받은 제휴처에 대해 불만족(싫어요)를 표현

<img width="360" height="650" alt="Image" src="https://github.com/user-attachments/assets/7505123f-2707-4132-85b6-8a2e9177cc29" />

<img width="360" height="650" alt="Image" src="https://github.com/user-attachments/assets/02ac448d-67e3-4b9d-a742-ba4b38126633" />

<br>

(2) 즉시 추천 알고리즘 재실행

<img width="510" height="650" alt="Image" src="https://github.com/user-attachments/assets/5deb1d87-42fb-471e-864c-72ce4322221e" />

<br>

(3) 사용자에게 즉시 "싫어요"한 브랜드를 제외한 또 다른 제휴처를 추천

<img width="360" height="650" alt="Image" src="https://github.com/user-attachments/assets/36e48809-f4de-4db3-b421-6ce816ec08fb" />

<br>

### 2. 시스템 처리

- EXCLUDE 상태는 DB 내 recommendation_base_data 테이블에 저장
    
<img width="1064" height="100" alt="Image" src="https://github.com/user-attachments/assets/94cf0d2e-d208-43ad-8bfb-530e90f04ce0" />
    
- 이는 단순히 가중치를 낮추는 방식이 아닌, 추천 리스트에서 완전히 제외하여 협업 필터링 기반 모델의 한계(비슷한 유저 때문에 다시 추천됨)를 보완

<br>

### 3. 결과 : 실시간 개인화 추천 반영

- 기존: 추천이 배치로 동작하여 사용자의 행동 로그 등에 대한 재추천 및 반영이 배치마다 시간이 걸림
- 현재: 유저 행동에 대한 즉각적인 추천 재실행 및 결과 제공 **→ 즉각적인 피드백 기반 개인화 추천 경험 제공**

<img width="1068" height="305" alt="Image" src="https://github.com/user-attachments/assets/6b53a84f-bf3f-40bf-a820-12010acc2303" />

<br>
<br>

> Next : 추천 시스템 성능 평가 및 개선 방향 고민에 대해서는 [추천 시스템(2)](https://github.com/U-Final/U-Hyu-be/wiki/%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-(2)-%E2%80%90-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%B1%EB%8A%A5-%ED%8F%89%EA%B0%80-%EB%B0%8F-%EA%B0%9C%EC%84%A0-%EB%B0%A9%ED%96%A5-%EA%B3%A0%EB%AF%BC) 에 작성하였습니다.