<html>
<body>
<!--StartFragment--><html><head></head><body><p>좋아 👍 완벽하게 이해했네.<br>
그럼 지금 우리가 쓰고 있는 <strong>CSV 기반 의사 DB 구조</strong>(<code inline="">CsvLoader</code>, <code inline="">SongRecord</code>, <code inline="">constraints.csv</code>)를<br>
<strong>PostgreSQL 실제 DB 구조로 전환하는 전체 코드 세트</strong>를 만들어줄게.</p>
<hr>
<h1>🧭 Cloudify — CSV → PostgreSQL 완전 전환 가이드</h1>
<p>이건 <strong>현재 프로젝트(api-spring)</strong> 에 바로 적용 가능한 형태야.<br>
<code inline="">CsvLoader</code>와 <code inline="">SongRecord</code> 기반 추천 시스템을 <strong>DB 엔티티 구조</strong>로 교체할 거야.</p>
<hr>
<h2>🧩 1️⃣ build.gradle 수정</h2>
<p>PostgreSQL + JPA 사용을 위해 의존성 추가 👇</p>
<pre><code class="language-gradle">dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.postgresql:postgresql'
}
</code></pre>
<blockquote>
<p>🔸 <code inline="">implementation 'org.postgresql:postgresql'</code><br>
PostgreSQL JDBC 드라이버</p>
<p>🔸 <code inline="">spring-boot-starter-data-jpa</code><br>
엔티티(Entity) ↔ 테이블 자동 매핑</p>
</blockquote>
<hr>
<h2>⚙️ 2️⃣ application.yml 설정</h2>
<pre><code class="language-yaml">spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/cloudify_db
    username: cloudify_user
    password: your_password
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: update    # 서버 실행 시 자동 테이블 생성
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  sql:
    init:
      mode: always
</code></pre>
<blockquote>
<p>⚠️ 실제 DB 계정(<code inline="">cloudify_user</code>, <code inline="">your_password</code>)은 PostgreSQL에서 직접 만들어야 함.<br>
(다음 단계에서 명령어 제공)</p>
</blockquote>
<hr>
<h2>🧱 3️⃣ PostgreSQL 로컬 DB 생성</h2>
<p>터미널에서 아래 명령 실행 👇<br>
(Windows면 <strong>pgAdmin</strong> or <strong>psql CLI</strong> 사용)</p>
<pre><code class="language-bash">psql -U postgres

CREATE DATABASE cloudify_db;
CREATE USER cloudify_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE cloudify_db TO cloudify_user;
</code></pre>
<hr>
<h2>🎼 4️⃣ SongEntity.java (DB 테이블 대응)</h2>
<pre><code class="language-java">package org.example.apispring.reco.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "songs")
public class SongEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    private String artist;

    private String mood;
    private String genre;
    private String activity;
    private String branch;
    private String tempo;

    // ✅ 기본 생성자
    protected SongEntity() {}

    public SongEntity(String title, String artist, String mood, String genre,
                      String activity, String branch, String tempo) {
        this.title = title;
        this.artist = artist;
        this.mood = mood;
        this.genre = genre;
        this.activity = activity;
        this.branch = branch;
        this.tempo = tempo;
    }

    // ✅ Getter
    public String getTitle() { return title; }
    public String getArtist() { return artist; }
    public String getMood() { return mood; }
    public String getGenre() { return genre; }
    public String getActivity() { return activity; }
    public String getBranch() { return branch; }
    public String getTempo() { return tempo; }
}
</code></pre>
<blockquote>
<p>🔹 이 엔티티는 기존 <code inline="">songs.csv</code> + <code inline="">constraints.csv</code>의 모든 속성을 포함<br>
🔹 <code inline="">@Entity</code>로 선언 → DB 테이블(<code inline="">songs</code>) 자동 생성됨</p>
</blockquote>
<hr>
<h2>🧮 5️⃣ SongRepository.java</h2>
<pre><code class="language-java">package org.example.apispring.reco.repository;

import org.example.apispring.reco.domain.SongEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface SongRepository extends JpaRepository&lt;SongEntity, Long&gt; {

    // 예시: 특정 장르 + 무드로 필터링
    List&lt;SongEntity&gt; findByGenreAndMood(String genre, String mood);
}
</code></pre>
<blockquote>
<p>✅ 이건 “SQL 없이 자동으로” 쿼리 메서드를 만들어주는 JPA 인터페이스야.</p>
</blockquote>
<hr>
<h2>🧠 6️⃣ RecommendationService.java (DB 버전)</h2>
<pre><code class="language-java">package org.example.apispring.reco.service;

import org.example.apispring.reco.domain.SongEntity;
import org.example.apispring.reco.dto.CanonicalTagQuery;
import org.example.apispring.reco.dto.SongResponse;
import org.example.apispring.reco.repository.SongRepository;
import org.example.apispring.youtube.web.YouTubeService;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.stream.Collectors;

@Service
public class RecommendationService {

    private final SongRepository songRepository;
    private final YouTubeService youtubeService;

    private static final Map&lt;String, Double&gt; WEIGHTS = Map.of(
            "MOOD", 0.4,
            "GENRE", 0.3,
            "ACTIVITY", 0.15,
            "BRANCH", 0.1,
            "TEMPO", 0.05
    );

    public RecommendationService(SongRepository songRepository, YouTubeService youtubeService) {
        this.songRepository = songRepository;
        this.youtubeService = youtubeService;
    }

    public List&lt;SongResponse&gt; recommend(CanonicalTagQuery query, int n) {
        List&lt;SongEntity&gt; songs = songRepository.findAll();
        if (songs.isEmpty()) return List.of();

        Map&lt;SongEntity, Double&gt; scored = new HashMap&lt;&gt;();

        for (SongEntity song : songs) {
            double score = 0.0;

            for (var tag : query.getTags()) {
                String id = tag.id();
                String type = id.split("\\.")[0].toUpperCase();

                double weight = WEIGHTS.getOrDefault(type, 0.0);

                if (matches(song, id)) {
                    score += weight;
                }
            }
            scored.put(song, score);
        }

        return scored.entrySet().stream()
                .sorted(Map.Entry.&lt;SongEntity, Double&gt;comparingByValue().reversed())
                .limit(n)
                .map(e -&gt; {
                    SongEntity s = e.getKey();
                    String videoId = youtubeService.fetchVideoIdBySearch(s.getTitle(), s.getArtist());
                    return new SongResponse(
                            s.getTitle(),
                            s.getArtist(),
                            videoId,
                            YouTubeService.watchUrl(videoId),
                            YouTubeService.embedUrl(videoId),
                            YouTubeService.thumbnailUrl(videoId),
                            e.getValue()
                    );
                })
                .collect(Collectors.toList());
    }

    private boolean matches(SongEntity song, String tagId) {
        String[] parts = tagId.split("\\.");
        if (parts.length != 2) return false;

        String category = parts[0].toLowerCase();
        String value = parts[1].toLowerCase();

        return switch (category) {
            case "mood" -&gt; value.equals(song.getMood());
            case "genre" -&gt; value.equals(song.getGenre());
            case "activity" -&gt; value.equals(song.getActivity());
            case "branch" -&gt; value.equals(song.getBranch());
            case "tempo" -&gt; value.equals(song.getTempo());
            default -&gt; false;
        };
    }
}
</code></pre>
<blockquote>
<p>⚙️ 여기서는 <code inline="">CsvLoader</code> 대신 <code inline="">SongRepository</code>에서 DB 데이터를 직접 가져옴.<br>
이제 songs.csv 없이 DB에서 바로 추천이 동작해.</p>
</blockquote>
<hr>
<h2>🧾 7️⃣ 초기 데이터 로드 (선택)</h2>
<p>만약 기존 <code inline="">songs.csv</code> 데이터를 DB에 넣고 싶다면<br>
간단한 초기화용 SQL 파일을 <code inline="">src/main/resources/data.sql</code> 에 넣어두면 돼 👇</p>
<pre><code class="language-sql">INSERT INTO songs (title, artist, mood, genre, activity, branch, tempo)
VALUES ('밤양갱', '비비(BIBI)', 'comfort', 'city_pop', 'unwind', 'calm', 'slow');
</code></pre>
<p>Spring Boot가 자동으로 실행해줌 (<code inline="">sql.init.mode: always</code> 설정 덕분에).</p>
<hr>
<h2>✅ 8️⃣ 정리 — 전환 후 구조 요약</h2>

항목 | 이전 (CSV) | 이후 (DB)
-- | -- | --
데이터 원본 | songs.csv, constraints.csv | PostgreSQL (songs 테이블)
로더 | CsvLoader | JPA (Repository)
데이터 형식 | 파일 기반 | 엔티티 기반
CRUD | 불가능 (조회 전용) | 완전 가능
지속성 | 서버 재시작 시 리셋 | 유지됨


<hr>
<h2>🚀 결과</h2>
<p>이제 Cloudify는</p>
<ul>
<li>
<p><strong>LLM 파서 + 추천 시스템 + YouTube 연동</strong> 에 더해</p>
</li>
<li>
<p><strong>실제 PostgreSQL 데이터베이스 기반 추천 시스템</strong>으로 진화한 거야.</p>
</li>
</ul>
<hr>
<p>원하면 이 DB 버전을 실제로 배포 가능한 형태 (docker-compose.yml 포함, PostgreSQL 자동 세팅) 로도 만들어줄 수 있어.<br>
그거까지 해줄까? (로컬에서 바로 띄워지는 버전으로)</p></body></html><!--EndFragment-->
</body>
</html>