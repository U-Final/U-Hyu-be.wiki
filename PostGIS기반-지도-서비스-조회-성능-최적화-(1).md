<h1>1. 배경</h1>
<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/0cba0756-ce63-4cef-8e83-4586f70ba3ce" />
<ul>
<li><strong>지도 서비스를 출시한 후 지도의 제휴처 조회 API의 응답이 지연되는 현상이 발생하였습니다.</strong>
<ul>
<li>총 28211개의 매장 정보</li>
<li>최대 20km의 반경 조회</li>
</ul>
</li>
</ul>

<br></br>
> <p><strong>⭐ 이번 쿼리 성능 최적화를 실행시간이 4배 감소(22.3ms->4.8ms)하는 경험을 하여서 공유하게 되었습니다.</strong></p>
<br></br>

<br></br>

<h1>2. 기존 방식의 문제점</h1>
<br></br>
<h2>2-1. 최초  <code>ST_DWithin + ST_Transform</code> 방식</h2>
<pre><code class="language-java">private Predicate withinRadius(double lat, double lon, double radius) {
    return Expressions.booleanTemplate(
            &quot;cast(ST_DWithin(&quot; +
                    &quot;ST_Transform({0}, 3857), &quot; +
                    &quot;ST_Transform(ST_SetSRID(ST_MakePoint({1}, {2}), 4326), 3857), &quot; +
                    &quot;{3}) as boolean)&quot;,
            store.geom, lon, lat, radius
    );
}
</code></pre>
<ol>
<li>4326(위도/경도) 좌표계로 저장되어있는 store 정보를 미터(m) 단위로 반경 검색을 실시하고 있음.
<ul>
<li>ST_Transform을 사용한 3857좌표계 변환 오버헤드가 너무 큼.</li>
</ul>
</li>
<li>PostgreSQL은 함수가 적용된 컬럼에 대해서는 인덱스 사용이 불가능.
<ul>
<li>인덱스는 geom에 대해서 생성되었기 때문에 ST_Transform(geom)은 인덱스 사용 불가능.</li>
<li>GiST 인덱스를 사용할 수 없음.</li>
</ul>
</li>
</ol>
<br></br>
<h3>📊 EXPLAIN ANALYZE 결과</h3>
<img width="1106" height="416" alt="image" src="https://github.com/user-attachments/assets/caa3f056-081a-40d1-a4af-17b64e078640" />
<ul>

<li>
<p>Seq Scan → <code>풀 스캔</code>을 시행 중</p>
</li>
<li>
<p>예상 비용 : <code>0.00 .. 707264</code> (예상 비용이 큼)</p>
</li>
<li>
<p>Execution Time : <code>평균 22.3ms</code></p>
</li>
</ul>

<br></br>
> <p><strong>💡 따라서 우선 좌표계 변환(ST_Transform)의 비용이 크기 때문에 좌표계 변환을 하지 않는 방식을 선택하면 성능이 향상될 것으로 예상했습니다.</strong></p>

<br></br>
<h2>2-2. ST_DistanceSphere 방식</h2>
<pre><code class="language-java">private Predicate withinRadius(double lat, double lon, double radius) {
    return Expressions.booleanTemplate(
            &quot;ST_DistanceSphere({0}, ST_SetSRID(ST_MakePoint({1}, {2}), 4326)) &lt;= {3}&quot;,
            store.geom, lon, lat, radius
    );
}
</code></pre>
<ul>
<li>ST_Disphere를 통해서 4325 좌표계 변환은 필요하지 않음</li>
</ul>

<br></br>
<h3>📊 EXPLAIN ANALYZE 결과</h3>
<ul>
<img width="1133" height="427" alt="image" src="https://github.com/user-attachments/assets/7e1cfb62-5ffb-469f-8b2d-c6d0725d2241" />

<li>
<p>Seq Scan → <code>풀 스캔</code>을 시행 중</p>
</li>
<li>
<p>예상 비용 : <code>0.00 .. 354230</code> (예상 비용 감소)</p>
</li>
<li>
<p>Execution Time : <code>평균 34.1ms</code> (실행 시간 증가)</p>
</li>
</ul>
<br></br>
<p>그러나 두번째 방법은 오히려 연산시간이 긴 구면거리(Haversine) 계산을 수행하기 때문에,</p>
<p>ST_Transform을 통해서 단순한 유클리디안 거리 계산은 연산시간이 빨라서 오히려 첫번째 방법이 속도가 빨랐습니다.</p>
  
<br></br>
> <p><strong>💡 따라서 다음과 같은 결론을 도출했습니다.</strong></p>
> <ol>
> <li><strong>구면거리 계산을 하지 않고 유클리디안 연산을 수행하는 ST_DWithin을 사용해야한다.</strong></li>
> <li><strong>가능하다면 좌표계 변환을 하지 않고 GiST 인덱스를 탄다면 성능이 비약적으로 빨라질 것이다.</strong></li>
> </ol>

<br></br>
<h1>3. 성능 최적화</h1>
<br></br>
<h3>방법 1. 반경 조회 방식 수정</h3>
<pre><code class="language-java">private Predicate withinRadius(double lat, double lon, double radiusInMeters) {
        
        // 미터(m) 단위의 radiusMeters를 degree(각도) 단위로 변환
        double radiusInDegrees = radiusInMeters / (111_320.0 * Math.cos(Math.toRadians(lat)));
        
        return Expressions.booleanTemplate(
                &quot;CAST(ST_DWithin({0}, ST_SetSRID(ST_MakePoint({1}, {2}), 4326), {3}) AS boolean)&quot;,
                store.geom, lon, lat, radiusInDegrees
        );
    }
</code></pre>
<ul>
<li>기존의 미터(m) 단위인 radius에 맞추기 위해서 ST_Transform 사용이 아닌 radius를 4326 좌표게로 변환.
<ul>
<li><strong>이에 따라 유클리디안 거리 계산으로 처리 가능</strong></li>
</ul>
</li>
</ul>

<br></br>

<h3>방법 2. GiST 인덱스 사용</h3>
<pre><code class="language-sql">CREATE INDEX idx_store_geom ON store USING GIST (geom);
</code></pre>
<ul>
<li>방법1과 같이 쿼리를 수정하게 되면 <code>ST_DWithin(geon, …)</code> 구조가 인덱스 사용이 가능한 형태임.
<ul>
<li><code>ST_Transform</code>이 없고,</li>
<li><code>geom</code>이 그대로 쓰이고,</li>
<li><code>geometry</code> 타입을 유지</li>
</ul>
</li>
</ul>

<br></br>
<h3>📊 최적화 적용 후 EXPLAIN ANALYZE 결과</h3>
<img width="1162" height="534" alt="image" src="https://github.com/user-attachments/assets/1ebf00d8-b860-44e0-9a81-c0b1fb4c65d6" />

<ul>
<p>Bitmap Heap Scan on store → <code>인덱스</code> 타는 중</p>
</li>
<li>
<p>예상 비용 : <code>222.32 .. 97456.54</code></p>
</li>
<li>
<p>Execution Time : <code>평균 4.81ms</code></p>
</li>
</ul>

<br></br>
<h1>마무리</h1>
<p>이번 1단계 최적화를 통해서, <strong>PostGIS 기반의 거리 계산 쿼리에서 &quot;좌표계 변환 비용&quot;과 &quot;인덱스 사용 가능 여부&quot;가 쿼리 성능에 얼마나 큰 영향을 미치는지</strong> 직접 확인할 수 있었습니다.</p>

방식 | 인덱스 사용 | 평균 실행 시간 | 비고
-- | -- | -- | --
ST_DWithin + ST_Transform | ❌ Seq Scan | 22.3ms | 좌표계 변환 오버헤드
ST_DistanceSphere | ❌ Seq Scan | 33.8ms | 구면 거리 계산 오버헤드
ST_DWithin + degree 변환 | ✅ GiST 인덱스 | 4.8ms | 최종 선택

<br></br>
<br></br>
<p>다음 포스팅에서는 <strong>조인으로 인해 발생한 카디널리티 폭발 문제를 해결하기 위해</strong>, <strong>혜택(benefit) 정보를 서브쿼리로 분리한 구조 개편</strong>과, 그로 인한 <strong>추가적인 성능 개선</strong>에 대해 공유하겠습니다.</p>
