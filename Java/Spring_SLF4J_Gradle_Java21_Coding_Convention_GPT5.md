# Java 21 Coding Conventions — Spring + SLF4J + Gradle（生成AI向け）

> **目的**: 本規約は生成AI（コード生成アシスタント）に対する**厳密な指示**です。  
> **前提**: フレームワークは **Spring**（必要に応じて Spring Boot）、ロギングは **SLF4J**、ビルドは **Gradle**（Kotlin DSL 推奨）、実行環境は **Java 21 (LTS)**。  
> **遵守**: 不明点は**安全側の仮定**を明示し、出力冒頭に *Assumptions* を列挙してからコードを提示してください。

---

## 0. 出力契約（LLM 向け）
- 「**コードのみ**」の指示がある場合は、解説なし **コードブロックのみ** を返す。  
- それ以外は **①要約（Assumptions/設計意図/制約） → ②コード → ③ビルド/実行手順（必要時）** の順で出力。  
- 単体テストが妥当な粒度で書ける場合は**最小限のテスト**も提示（外部依存が不要/最小になるよう工夫）。

---

## 1. スタイル & フォーマット
- **Google Java Style** を基準（**行長 100**, インデント **4 スペース**, タブ禁止, `@Override` 積極付与）。
- **imports**: 未使用禁止 / ワイルドカード禁止 / 静的 import は主にテストの `assert*` 系に限定。
- **命名**: `UpperCamel`（型/enum）, `lowerCamel`（メソッド/変数/引数）, `UPPER_SNAKE`（定数）, `package` は逆ドメイン小文字。
- 生成コードは**自動整形（Spotless + google-java-format など）に耐える**こと。

> **Gradle 推奨**: Spotless（google-java-format）, Checkstyle（Google ルール）, Error Prone／NullAway（任意）。  
> **CI**: `./gradlew spotlessCheck test` を既定ゲート。

---

## 2. アーキテクチャ層とパッケージ
```
com.company.project
├─ domain/         // モデル・値オブジェクト・ドメインサービス・リポジトリ抽象
├─ application/    // ユースケース・トランザクション境界・DTO 変換
├─ infrastructure/ // 実装（DB, FS, 外部API, Spring Data/Jdbc など）
└─ presentation/   // Web/API/UI（Spring MVC/WebFlux）
```
- **高凝集・低結合**／**SOLID**／**CQS** を基本。  
- 依存方向は `presentation → application → domain`、`infrastructure` は実装を提供して上位へ依存しない。  
- **コンポジション優先**（継承は「is-a」の時のみ）。

---

## 3. Java 21 言語機能の指針
- **record**: DTO/値オブジェクト。検証は**コンパクトコンストラクタ**で実施。
- **sealed**: 派生の閉包制約が必要なポリモーフィズムで利用。
- **switch 式**／**pattern matching (`instanceof`)**／**text blocks** を適切に活用。
- **var**: 右辺で型が明瞭なときのみ。読みやすさを最優先。
- **Optional**: **戻り値限定**。引数/フィールド/コレクションでの使用禁止。`get()` 直呼び出し禁止。

---

## 4. コレクション & パフォーマンス
- 既定: `ArrayList` / `HashMap`、キュー/スタックは **`ArrayDeque` を優先**（`LinkedList` は避ける）。
- 不変オブジェクトを優先（`List.of(...)` など）。
- ループ内の文字列連結は `StringBuilder`。  
- **Stream** は簡潔な場合に限定。複雑化するなら従来 `for` を選ぶ。`parallel()` は計測で有益な時のみ。

---

## 5. 例外設計 & エラー処理
- 例外は**例外的状況のみ**に使用。回復可能性に応じて **Checked/Unchecked** を使い分け。  
- **具体例外** を投げ、**対象ID/状態**などの文脈を**メッセージ**に含め、**`cause` を保持**。
- リソースは **try-with-resources** 必須。`System.out/err` ではなく**ログ**を使用。  
- `null` 返却は避け、空コレクション/`Optional` を用いる。

---

## 6. Spring 向け規約

### 6.1 依存性注入（DI）
- **フィールド注入禁止**。**コンストラクタ注入**を既定。`@RequiredArgsConstructor`（Lombok 使用時のみ）可。
- **Bean ライフサイクル**は `@Configuration` + `@Bean` を基本。循環依存は禁止。
- 公開 API は **interface** を優先し、実装はパッケージプライベート可。

### 6.2 設定 & 設定値
- 設定値は **`@ConfigurationProperties`** で型安全にバインド。`@Value` の乱用禁止。
- シークレットは**環境変数/外部セcrets 管理**から注入。**ログ/例外メッセージに出力禁止**。

### 6.3 トランザクション
- 境界は **application 層**の**サービス public メソッド**に付与（`@Transactional`）。
- **読み取り専用**は `readOnly = true`。**書込み**はデフォルト（必要に応じて分離）。
- リポジトリ層のメソッドに直接 `@Transactional` は原則付与しない（例外的な最適化を除く）。
- 例外は**ドメイン/アプリケーション例外**へ変換し、呼出側でハンドリング（または `@ControllerAdvice` へ委譲）。

### 6.4 Web 層（Spring MVC / WebFlux）
- **`@RestController`** を既定。**エンティティを直接外部公開しない**（DTO/ビューへ変換）。
- **入力検証**: `@Validated` / Bean Validation（`@NotNull`, `@Size`, `@Email` 等）。
- **例外→HTTP 変換**: `@ControllerAdvice` + `@ExceptionHandler` で集約。Spring 6+ の **ProblemDetail** を活用。

### 6.5 データアクセス（Spring Data/Jdbc/JPA）
- リポジトリは**抽象**（`interface`）で表現し、**インフラ実装**で具象化。
- **N+1** を回避。プロジェクション/フェッチ戦略/明示クエリを適用。  
- SQL は**パラメータ化**し、**文字列連結での組立禁止**。

### 6.6 非同期/並行性
- IO 待ち中心では **仮想スレッド**や `Executor` を利用（`CompletableFuture` など）。
- 共有可変状態は回避。不変/スレッドセーフ構造/限定的同期で制御。

---

## 7. ロギング（**SLF4J 必須**）
- すべてのロギングは **SLF4J** 経由。文字列連結は禁止、**パラメトリック**ロギングを使用。
- **重複ログ禁止**: 例外は**境界**（コントローラ/ジョブ）で一度だけログ。再スロー先ではログしない。
- **レベル指針**: `ERROR`=復旧不可, `WARN`=想定外だが継続, `INFO`=正常処理の重要イベント, `DEBUG/TRACE`=調査用。
- **MDC**/トレースIDを活用（Web/メッセージ処理でコンテキスト継承）。
- **禁止**: PII/シークレット/トークンの出力、`printStackTrace()`。

**例**:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

final class BillingService {
    private static final Logger log = LoggerFactory.getLogger(BillingService.class);

    void charge(String userId, long amount) {
        if (amount <= 0) {
            log.warn("Skip charge: userId={}, amount={}", userId, amount);
            return;
        }
        // ...
        log.info("Charged: userId={}, amount={}", userId, amount);
    }
}
```

---

## 8. セキュリティ（最小要件）
- **入力検証**と**出力エンコード**。SQL/コマンドは**パラメータ化**が必須。
- **CSRF/CORS/AuthN/AuthZ** は Spring Security 設定で一元管理。  
- 秘密情報は**コード/設定ファイルに直書き禁止**。ログ・例外メッセージにも出力しない。

---

## 9. テスト
- 既定は **JUnit 5**。Spring Boot 使用時は **`@SpringBootTest`** は**統合試験に限定**、単体は**純粋な JUnit**で Spring に依存させない。
- **テストスライス**: `@WebMvcTest` / `@DataJpaTest` / `@JsonTest` 等を活用し、起動時間短縮。
- **命名**: `should_期待結果_when_前提()`。**正常系/境界値/例外系**の最低 3 ケース。
- **テストデータ**: 固定化（`Clock` 注入等）。I/Oは TempDir を使用。  
- **統合試験**: 外部依存が必要な場合は **Testcontainers** を推奨。

---

## 10. Gradle 規約（Kotlin DSL 前提）
- **Java Toolchain** で **Java 21** を明示。  
- **依存バージョン管理**は **Version Catalog（`libs.versions.toml`）** を推奨。  
- **品質ゲート**: `spotlessCheck`, `checkstyleMain`, `test`, （任意で）`errorProne`.  
- **ビルドキャッシュ/並列**を有効化。CI では `--no-daemon --scan` を検討。

**例: `build.gradle.kts`（概念例、バージョンは社内カタログで管理）**
```kotlin
plugins {
    java
    // id("org.springframework.boot") version libs.versions.springBoot // Boot を使う場合
    // id("io.spring.dependency-management") version libs.versions.springDm
    // id("com.diffplug.spotless") version libs.versions.spotless
    checkstyle
}

java {
    toolchain { languageVersion.set(JavaLanguageVersion.of(21)) }
}

dependencies {
    implementation("org.slf4j:slf4j-api")
    // implementation("ch.qos.logback:logback-classic") // 実装。Spring Boot 使用時は BOM に準拠
    testImplementation(platform("org.junit:junit-bom:5.+"))
    testImplementation("org.junit.jupiter:junit-jupiter")
}

tasks.test { useJUnitPlatform() }

// Spotless / Checkstyle 等は社内プリセットを適用
```

---

## 11. 明確な禁止事項（Anti-Patterns）
- フィールド注入（`@Autowired` on field）／循環依存／巨大 God Class／過度な継承
- `catch (Exception)` や `throw new RuntimeException()` の乱用／例外の握りつぶし
- `null` 返却（やむを得ない場合を除く）／`Optional.get()` の直呼び出し
- `LinkedList` を一般的キューとして使用
- 過剰に複雑な Stream／ラムダ（プライベートメソッドへ抽出）
- ログの重複記録／ `printStackTrace()`／機密情報のログ出力

---

## 12. LLM 生成前セルフチェック（必須）
- [ ] メソッドは SRP を満たし、引数 0–2（最大 3）。`boolean` フラグ引数を排除したか。  
- [ ] 例外は具体・`cause`保持・`try-with-resources` 済みか。  
- [ ] Optional/Stream の使い方は簡潔で安全か。  
- [ ] ログは SLF4J でパラメトリック、PII 非出力、重複ログはないか。  
- [ ] 公開 API に Javadoc があり、必要最小のテストを併記したか。  
- [ ] フォーマット/命名/インポート規約に準拠し、Spotless/Checkstyle を通過するか。

---

## 付録A：Spring Web + 例外ハンドリング（最小例）
```java
// presentation層
@RestController
@RequestMapping("/api/users")
class UserController {

    private final UserService service;

    UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    UserDto get(@PathVariable String id) {
        return service.getUser(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    UserDto create(@Valid @RequestBody CreateUserCommand cmd) {
        return service.create(cmd);
    }
}

record CreateUserCommand(@NotBlank String name, @Email String email) {}
record UserDto(String id, String name, String email) {}

@ResponseStatus(HttpStatus.NOT_FOUND)
class UserNotFoundException extends RuntimeException {
    UserNotFoundException(String id) { super("User not found: " + id); }
}

@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    ProblemDetail handleNotFound(UserNotFoundException ex) {
        var pd = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        pd.setTitle("User Not Found");
        pd.setDetail(ex.getMessage());
        return pd;
    }
}
```

```java
// application層
@Service
class UserService {

    private static final Logger log = LoggerFactory.getLogger(UserService.class);
    private final UserRepository repo;

    UserService(UserRepository repo) {
        this.repo = repo;
    }

    @Transactional(readOnly = true)
    UserDto getUser(String id) {
        return repo.findById(id)
                .map(u -> new UserDto(u.id(), u.name(), u.email()))
                .orElseThrow(() -> new UserNotFoundException(id));
    }

    @Transactional
    UserDto create(CreateUserCommand cmd) {
        var user = new User(UUID.randomUUID().toString(), cmd.name(), cmd.email());
        repo.save(user);
        log.info("User created: id={}", user.id());
        return new UserDto(user.id(), user.name(), user.email());
    }
}
```

```java
// domain層
public record User(String id, String name, String email) {
    public User {
        Objects.requireNonNull(id, "id");
        Objects.requireNonNull(name, "name");
        Objects.requireNonNull(email, "email");
    }
}

public interface UserRepository {
    Optional<User> findById(String id);
    void save(User user);
}
```

```java
// infrastructure層（例：Spring Data JDBC/JPA 等で実装）
// 実装詳細はプロジェクト指針に合わせる。ここでは意図のみ示す。
@Repository
class JdbcUserRepository implements UserRepository {
    private static final Logger log = LoggerFactory.getLogger(JdbcUserRepository.class);
    private final JdbcTemplate jdbc;

    JdbcUserRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public Optional<User> findById(String id) {
        var list = jdbc.query("select id, name, email from users where id = ?",
                (rs, i) -> new User(rs.getString("id"), rs.getString("name"), rs.getString("email")),
                id);
        return list.stream().findFirst();
    }

    @Override
    public void save(User user) {
        var updated = jdbc.update(
            "insert into users(id, name, email) values(?, ?, ?)",
            user.id(), user.name(), user.email());
        if (updated != 1) {
            throw new IllegalStateException("Insert failed: " + user.id());
        }
    }
}
```

---

## 付録B：Spotless/Checkstyle（概念設定例）
- **Spotless**: google-java-format を使用、`target "src/**/*.java"`、`enforceCheck true`。
- **Checkstyle**: Google ルールベース + プロジェクト固有の禁止（ワイルドカード import、行長>100 など）。
- **CI**: `spotlessCheck`, `checkstyleMain`, `test` を必須ステップに設定。

---

### 最後に
- 本規約は **Spring + SLF4J + Gradle + Java 21** を前提とした **生成AI向けの実運用品質ルール**です。  
- プロジェクト固有の前提（DB, メッセージング, クラウド, 観測基盤など）がある場合は、**この規約を拡張した「プロジェクトプロファイル」**を別紙で定義してください。
