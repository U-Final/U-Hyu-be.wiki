<h1><strong>1. 개요 (Introduction)</strong></h1>
<h2><strong>1-1.💡 추천 시스템 도입 배경</strong></h2>
<p>U-Hyu 프로젝트는 다양한 제휴 브랜드 혜택을 사용자 맞춤형으로 추천하는 멤버십 기반 서비스입니다. 초기에는 정적인 온보딩 데이터(사용자가 입력한 방문 브랜드, 관심 브랜드 데이터)만을 활용해 추천을 구성했으나, 사용자가 서비스를 이용하면서 사용자 행동(방문 이력, 즐겨찾기, 행동 로그 등) 데이터가 축적되고 이를 활용한 개인화 추천의 필요성이 부각되었습니다. 따라서 사용자 특성을 반영한 <strong>정교한 추천 모델 도입</strong>은 사용자 경험을 개선하고, 비즈니스 KPI(혜택 사용률, 혜택 정보 제공 등)를 향상시키고자 하였습니다.</p>
<h2><strong>1-2. 🚨 기존 문제점 및 해결 필요성</strong></h2>
<ul>
<li>온보딩 선택만으로는 사용자 취향을 충분히 파악하기 어려움</li>
<li>정적인 추천 방식은 <strong>사용자 변화나 컨텍스트</strong>를 반영하지 못함</li>
<li>모든 사용자에게 동일한 브랜드 추천이 이루어지며 <strong>차별화된 경험 부족</strong></li>
<li>Cold Start 사용자나 신규 브랜드에 대한 대응 전략 부재</li>
</ul>
<p>이러한 문제를 해결하기 위해, 협업 필터링과 콘텐츠 기반 필터링을 모두 통합할 수 있는 <strong>LightFM 알고리즘</strong>을 도입하였고, 실시간 요청 대응을 위한 FastAPI 서버와 주기적인 전처리 배치를 위한 Python 기반 파이프라인을 함께 설계하였습니다.</p>
<hr>
<h1>2. 알고리즘 선정 배경</h1>
<h2><strong>2-1. LightFM 이란?</strong></h2>
<ul>
<li><strong>LightFM</strong>은 사용자와 아이템 간의 상호작용(interaction)을 학습하여 추천을 수행하는 <strong>하이브리드 추천 시스템 알고리즘</strong></li>
<li>Matrix Factorization(사용자-아이템 상호작용 행렬) 기반 및 <strong>협업 필터링(CF) + 콘텐츠 기반 추천(Content-based)</strong> 방식을 모두 지원하는 것이 특징</li>
</ul>
<h3><strong>🔧 핵심 개념</strong></h3>

구성 요소 | 설명
-- | --
Interaction Matrix | 사용자-아이템 간의 implicit/explicit 피드백 (예: 클릭, 구매, 좋아요 등)
User Features | 사용자의 선호도, 관심사, 프로필 정보(성별, 나이 등) 등
Item Features | 아이템의 카테고리 등


<p>LightFM은 이 모든 요소를 <strong>하나의 잠재 공간(latent space)</strong> 에서 학습하여 다음을 예측합니다.</p>
<p>→ 사용자가 특정 아이템(브랜드)을 얼마나 선호할 것인가 (예측 score)</p>
<h2>2-2. 알고리즘 선정 이유</h2>
<h3>2-2-1. 별도의 컨텐츠 기반 필터링 + 협업 필터링을 사용하지 않고 LightFM을 사용한 이유</h3>
<ol>
<li>
<p>하나의 통합 모델로 협업 + 콘텐츠 기반 동시 학습</p>
<ul>
<li>CF와 CB를 따로 만들면 각각 별도의 모델, 파이프라인, 학습 로직이 필요</li>
<li>LightFM은 interaction 데이터 + 콘텐츠 feature를 <strong>같은 latent space</strong>에서 통합 학습 가능</li>
</ul>
</li>
<li>
<p>운영 효율성 (개발/배포/모니터링 간결화)</p>
<ul>
<li>하나의 모델로 두 방식의 장점을 얻을 수 있음</li>
<li>API 응답 일관성, 배포/모니터링 간단</li>
<li>모델 유지보수 복잡도 ↓</li>
</ul>
</li>
<li>
<p>내부적으로 비중 조절 가능 (유연한 구조)</p>
<ul>
<li>
<p>별도 모델처럼 직접 α·β 가중치를 주지는 않지만,</p>
<ul>
<li>interaction weight</li>
<li>feature sparsity</li>
<li>loss function</li>
</ul>
<p>등의 방식으로 협업/콘텐츠 기반 영향력을 <strong>간접 제어 가능</strong></p>
</li>
</ul>
</li>
<li>
<p>추천 품질과 일관성 측면에서도 유리</p>
</li>
</ol>
<ul>
<li>CF와 CB를 따로 두면 서로 <strong>충돌</strong>하거나 일관성 없는 추천 결과가 발생할 수 있음</li>
<li>LightFM은 동일한 latent space에서 계산되므로 일관성 있는 추천 점수 제공 가능</li>
</ul>
<h3>2-2-2. <strong>U-Hyu 프로젝트에 LightFM이 적합한 이유</strong></h3>
<p>🔹 1. 다양한 추천 요소 통합 필요</p>
<p>다양한 데이터 소스를 user_feature, item_feature, interactions 형태로 모델에 통합할 수 있으며, LightFM은 이러한 하이브리드 구조를 지원</p>
<ul>
<li>user_feature : 사용자 온보딩 정보 (관심 브랜드, 최근 방문 브랜드), 즐겨찾기 브랜드 정보, 앱 이용하면서 방문한 브랜드</li>
<li>item_feature : 브랜드 카테고리, 온/오프라인</li>
<li>iteractions : action_logs (지도 마커 클릭, 필터링 클릭)</li>
</ul>
<p>🔹 2. Cold Start 유연 대응</p>
<ul>
<li>신규 유저: 온보딩 정보 기반 user_feature 생성</li>
<li>신규 브랜드: 브랜드 카테고리, 등급, 스토어 유형 등을 기반으로 item_feature 구성
→ 브랜드 이용 이력이 없어도 콘텐츠 기반 feature로 추천에 포함될 수 있음</li>
</ul>
<p>🔹3. EXCLUDE 브랜드 필터링과의 궁합</p>
<ul>
<li>LightFM은 단순히 user_id × brand_id 매트릭스를 학습하기 때문에, 추천 전후 또는 학습 전 <strong>데이터 필터링만으로 제외 가능</strong></li>
<li>복잡한 모델 내부 로직 변경 없이 interaction_df나 brand_df 수준에서 처리 가능</li>
</ul>
<p><strong>🔹</strong>4. 빠르고 가벼운 모델</p>
<ul>
<li>학습 속도가 빠르며 파라미터 수가 많지 않아 <strong>배치 및 실시간 재추천에 적합</strong></li>
<li>Pandas, Numpy, SQLAlchemy 등 Python 기반 데이터 파이프라인과의 연동이 쉬움</li>
</ul>
<p>👉 U-Hyu와 같은 멀티 소스 기반의 개인화 추천 서비스에는 LightFM 은 적합하다고 판단!</p>
<!-- notionvc: e5a76d74-5b33-48f4-8078-0050d46b03b6 -->

<hr>
<h1>3. Dataset</h1>
<ul>
<li>사용자 정보 (user_features)
<ul>
<li>성별</li>
<li>나이대</li>
<li>사용자 북마크 브랜드</li>
<li>사용자 “방문” 브랜드</li>
<li>사용자 “관심” 브랜드</li>
<li>사용자가 “싫어요” 브랜드 제외</li>
</ul>
</li>
<li>브랜드 정보 (item_features)
<ul>
<li>카테고리</li>
<li>온라인 / 오프라인</li>
</ul>
</li>
<li>action_logs (interactions)
<ul>
<li>지도 마커(매장) 클릭</li>
<li>카테고리 필터 클릭</li>
</ul>
</li>
</ul>
<h2>3-1. 데이터 수<strong>집 방식</strong></h2>
<p>U-Hyu 추천 시스템은 다양한 사용자 행동 및 제휴처 메타데이터를 통합하여 <strong>개인화 추천</strong>을 제공합니다. 아래는 해당 데이터를 어떻게 수집하고 추천에 활용하는지에 대한 설명입니다.</p>
<h3><strong>1️⃣ 사용자 정보 수집</strong></h3>

항목 | 수집 방법
-- | --
성별 | 온보딩 페이지에서 직접 입력
나이대 | 사용자가 입력한 성별 기반 외부 추론 로직으로 계산
관심 브랜드 | 온보딩 페이지에서 직접 선택 (최대 14개)
방문 브랜드 | 온보딩에서 직접 선택 (최대 14개) + 매장 내 바코드 스캔을 통한 방문 인증- 매장 상세 페이지 진입 등을 통해 간접 확인
  | 추천 화면에서 “싫어요” 버튼을 통해 수집
즐겨찾기한 매장 | 사용자가 북마크한 매장 정보를 기록
제외 브랜드(싫어요) | 사용자가 추천된 브랜드에 대해 “싫어요”를 누를 경우 해당 브랜드는 향후 추천 대상에서 완전히 제외됩니다. ※ 단순 가중치 감소가 아닌 싫어요를 한 브랜드에 대해 더 이상 노출되지 않도록, 하드 필터링 방식 적용


<pre><code>INSERT INTO recommendation (user_id, brand_id, score, rank, created_at)
VALUES (:user_id, :brand_id, :score, :rank, :created_at)
</code></pre>
<ol>
<li><strong>Spring 서버 → 사용자 응답</strong></li>
</ol>
<ul>
<li>Spring Boot API에서 로그인한 사용자 ID 기반으로 RDS의 recommendation 테이블을 조회</li>
<li>score, rank, brand_id 정보를 응답 DTO로 가공하여 프론트엔드에 전달</li>
</ul>
<pre><code>@GetMapping(&quot;/recommendation&quot;)
public RecommendationRes getRecommendation(@AuthenticatedUser User user) {
    List&lt;Recommendation&gt; recommendations = recommendationRepository.findTopNByUserIdOrderByRank(user.getId());
    return RecommendationRes.from(recommendations);
}
</code></pre>
<h3><strong>✅ 장점</strong></h3>
<ul>
<li>모델 학습과 추천 계산은 Python에서 수행 (배치 or 실시간)</li>
<li>서비스 API는 Spring에서 제공 (FastAPI와 분리된 마이크로서비스 구조)</li>
<li>유저 요청 시 실시간으로 DB에서 결과 조회 → 응답 속도 빠름</li>
<li>추후 평가 지표 계산, A/B 테스트 등을 위해 추천 score 보존 가능</li>
</ul>
<hr>
<h2><strong>✅ 전체 추천 프로세스 요약</strong></h2>
<pre><code>유저 행동 데이터 수집
    ↓
데이터 전처리 및 가중치 적용
    ↓
LightFM 모델 학습
    ↓
모델을 통한 추천 score 계산
    ↓
Top-K 브랜드 추출
    ↓
DB 저장 (user_id, brand_id, score, rank)
    ↓
Spring 서버에서 조회하여 프론트에 전달
</code></pre>
<!-- notionvc: 0576f677-4070-452a-8dd1-e0f8172ff11c -->

<h1>5. 예외 <strong>처리 및 기술적 차별성</strong></h1>
<h3><strong>5-1. 사용자 의견 반영: Exclude 기능</strong></h3>
<ul>
<li>사용자가 추천된 브랜드에 대해 <strong>“싫어요” 버튼을 누르면</strong>, 해당 브랜드는 recommendation_base_data 테이블에 EXCLUDE 상태로 저장됩니다.</li>
<li>이후 해당 유저에 대해 추천 알고리즘이 실행될 때, <strong>해당 브랜드는 학습 및 예측 대상에서 완전히 제외</strong>됩니다.</li>
<li>이는 단순히 가중치를 낮추는 방식이 아닌, <strong>추천 대상 자체에서 제거</strong>하는 방식으로, 사용자에게 더 이상 추천받고 싶지 않은 브랜드가 <strong>다시 추천되는 문제를 원천적으로 차단</strong>합니다.</li>
<li><strong>멘토님의 피드백을 바탕으로 기능을 개선</strong>하였으며, 특히 <strong>사용자의 의견을 실시간으로 반영</strong>하여 브랜드 재추천이 이루어지는 점이 핵심입니다.</li>
<li>복잡한 모델 구조를 수정하지 않고도, 데이터 차원에서 유연하게 제어할 수 있어 <strong>운영 효율성과 시스템 안정성을 동시에 확보</strong>할 수 있습니다.</li>
</ul>
<h3><strong>5-2. 가중치 설정: 행동 기반 중요도 반영</strong></h3>
<ul>
<li>LightFM은 sample_weight 인자를 통해 <strong>사용자 행동의 강도(선호도)를 가중치로 학습</strong>에 반영할 수 있습니다.</li>
<li>이 기능을 적극 활용하여, <strong>명시적 행동은 높은 가중치</strong>, <strong>탐색성 행동은 낮은 가중치</strong>로 구분하여 설계하였습니다.</li>
</ul>

행동 유형 | 설명 | 가중치
-- | -- | --
온보딩 방문 브랜드 | 사용자가 직접 방문했다고 응답한 브랜드 | 3.0
온보딩 관심 브랜드 | 관심 있다고 선택한 브랜드 | 2.0
즐겨찾기 / 바코드 이용 | 앱에서 실질적으로 사용한 브랜드 | 2.5~3.0
지도 마커 클릭 | 단순 탐색 행동 (실제 이용 아님) | 1.0


<ul>
<li>향후에는 <strong>시간 기반 decay 가중치</strong>, <strong>Context-aware 추천(예: 위치, 시간대)</strong> 등 고도화된 방식도 도입 예정</li>
</ul>
<h3><strong>5-3. 실시간 사용자 평가 반영 구조</strong></h3>
<ul>
<li>사용자가 싫어요(제외)를 누르면, 그 즉시 서버에 EXCLUDE 상태로 저장되고,</li>
<li>이후 <strong>동일 요청 내에서 추천 API가 다시 실행</strong>되며, EXCLUDE 브랜드를 제거한 추천 결과가 생성됩니다.</li>
<li>이 추천 리스트는 <strong>지연 없이 프론트엔드에 즉시 반영</strong>되어 사용자가 곧바로 반영된 결과를 확인할 수 있습니다.</li>
<li>기존에는 추천이 배치로 동작하여 사용자의 행동 로그 등에 대한 재추천 및 반영이 배치마다 시간이 걸렸다면, 지금은 <strong>즉각적인 유저 참여 → 즉각적인 개인화 추천</strong>의 흐름이 완성되었습니다.</li>
<li>이는 단순한 배치 추천 시스템을 넘어선 <strong>실시간 반응형 추천 UX 구현</strong>이며, 기술적으로도 시스템 반응성과 유저 만족도를 크게 향상시킨 핵심 기능입니다.</li>
</ul>
<h3><strong>5-4. 배치 vs 실시간 추천 API 충돌 방지</strong></h3>
<ul>
<li>일반적인 추천은 Python 기반의 <strong>LightFM 모델을 활용한 배치 작업</strong>을 통해 주기적으로 계산되며, 추천 결과는 recommendation 테이블에 저장됩니다.</li>
<li>사용자가 <strong>싫어요(Exclude)</strong> 등의 피드백을 남기면, <strong>배치 추천 결과는 무시</strong>되고, 해당 사용자의 상태를 반영한 <strong>실시간 추천 API</strong>가 호출되어 최신화된 결과를 제공합니다.</li>
<li>이때, 추천 시스템의 구현은 Python(FastAPI)로 작성되어 있으나, <strong>실시간 API 호출은 Spring 서버를 통해 중계</strong>되며, 직접적인 Python 추천 API 노출을 방지합니다.
<ul>
<li><strong>보안 및 코드 은닉 목적</strong></li>
<li>추천 호출 로직의 통합 관리</li>
<li>인증/인가, 토큰 처리 등의 부가 처리 일원화</li>
</ul>
</li>
</ul>
<!-- notionvc: be4b1eb8-8554-48e5-89d0-361747201e12 -->