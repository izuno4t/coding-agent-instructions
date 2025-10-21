# Claude Code用 指示書作成指示

以下の指示に従って、SpringBoot + Doma2 Webアプリケーション開発用の指示書を作成してください。

## 00_project_overview.md 作成指示

```
SpringBoot + Doma2を使用したWebアプリケーション開発のプロジェクト全体アーキテクチャ指示書を作成してください。

以下の内容を含めてください：
- 技術スタック（SpringBoot、Doma2、Maven/Gradle）
- 4層アーキテクチャの概要（Controller → Service → Repository → Entity）
- 依存関係の方向性（上位層から下位層への依存のみ）
- レイヤー間データフロー
- 例外処理方針（SpringBoot標準）
- トランザクション管理（@Transactional、Service層で管理）

Markdown形式で、開発者が理解しやすい構成で作成してください。
```

## 01_package_structure.md 作成指示

```
SpringBoot + Doma2 Webアプリケーション開発用のパッケージ構成・命名規則指示書を作成してください。

以下の内容を含めてください：
- 基本パッケージ構成（controller, service, repository, entity, dto, form, config, util, helper, constant）
- クラス命名規則（XxxController, XxxService, XxxRepository, XxxEntity, XxxDto, XxxForm）
- メソッド命名規則（CRUD操作、ビジネスロジック）
- パッケージ命名規則（小文字のみ、複数形回避）
- ファイル配置ルール（1クラス1ファイル、テストクラス配置）

具体例を交えてMarkdown形式で作成してください。
```

## 10_controller_layer.md 作成指示

```
SpringBoot REST API Controller層の実装指示書を作成してください。

以下の内容を含めてください：
- 基本方針（REST API特化、ビジネスロジック除外）
- クラス構成（@RestController、@RequestMapping、@RequiredArgsConstructor）
- APIエンドポイント設計原則（RESTful設計）
- URL設計パターン（GET /api/{resource}、POST /api/{resource}等）
- リクエスト処理（@RequestBody、@PathVariable、@RequestParam）
- レスポンス処理（DTOオブジェクト返却、ResponseEntity）
- バリデーション（Bean Validation、@Valid）
- 例外ハンドリング（@ExceptionHandler）
- 自動生成テンプレートの要件（標準CRUD操作、HTTPステータスコード、バリデーション、例外ハンドリング）

実装例を含めてMarkdown形式で作成してください。
```

## 20_service_layer.md 作成指示

```
SpringBoot Service層の実装指示書を作成してください。

以下の内容を含めてください：
- 基本方針（ビジネスロジック中心、トランザクション境界定義）
- クラス構成（@Service、@RequiredArgsConstructor）
- トランザクション管理（@Transactional設定、読み取り専用設定）
- メソッド設計原則（1メソッド1責務、ビジネスルール実装）
- エラーハンドリング（Repository例外の変換、ビジネス例外発生）
- 他Service呼び出しルール（循環参照禁止、最小限の依存）
- データ変換（Entity⇔DTO変換、Mapper/Converter使用）
- 自動生成テンプレート要件（標準CRUD、トランザクション設定、変換処理、ビジネスルール検証、エラーハンドリング）

実装例を含めてMarkdown形式で作成してください。
```

## 30_repository_layer.md 作成指示

```
Doma2を使用したRepository層の実装指示書を作成してください。

以下の内容を含めてください：
- 基本方針（データアクセス特化、Doma2アノテーション、SQLファイル外部管理推奨）
- Doma2設定（SpringBoot統合、DataSource自動設定）
- インターフェース実装（@Repository、@Dao、@Select/@Insert/@Update/@Delete）
- SQL管理方針（外部SQLファイル推奨、配置場所、命名規則）
- クエリ設計指針（単一責務、型安全性、ページング機能）
- エンティティマッピング（@Entity、命名規則変換、楽観排他制御）
- エラーハンドリング（Doma2固有例外、データ不整合エラー、制約違反エラー）
- 自動生成テンプレート要件（標準CRUD、Doma2アノテーション、外部SQLファイル、ページング、条件検索）

実装例を含めてMarkdown形式で作成してください。
```

## 40_entity.md 作成指示

```
Doma2 Entity設計の指示書を作成してください。

以下の内容を含めてください：
- 基本方針（テーブル1:1マッピング、Doma2アノテーション使用、イミュータブル設計推奨、ビジネスロジック除外）
- クラス構成（@Entity(immutable = true)、@Table、@Id、@Column、@Version）
- Doma2アノテーション使用方針（@Entity設定、主キー設定、バージョン管理、カラムマッピング）
- 型使用ルール（LocalDateTime推奨、BigDecimal使用、String/Boolean使用）
- 命名規則（クラス名PascalCase、フィールド名camelCase、テーブル名snake_case）
- 制約とルール（関連マッピング禁止、計算プロパティ禁止、バリデーションアノテーション禁止）
- 自動生成ルール要件（適切なDoma2アノテーション、型安全フィールド定義、イミュータブル設計、コンストラクタ・getter、equals・hashCode）

実装例を含めてMarkdown形式で作成してください。
```

## 41_dto.md 作成指示

```
DTO（Data Transfer Object）設計の指示書を作成してください。

以下の内容を含めてください：
- 基本方針（データ転送特化、APIレスポンス用途、表示必要データのみ、Entity独立設計）
- クラス構成（フィールド定義、コンストラクタ・getter）
- 設計原則（必要最小限データ、セキュリティ考慮、表示用途最適化）
- 型設計（Wrapper型使用、適切な型選択、列挙型活用）
- 命名規則（{Entity名}Dto、camelCase、表示適切名称）
- Entityとの関係（疎結合、Service層で変換、部分データ許可）
- ネストしたDTO（関連データ、循環参照回避、パフォーマンス考慮）
- Json変換（Jackson対応、日時フォーマットISO 8601、NULL値制御）
- 自動生成ルール要件（Entityフィールド選択、表示最適化型変換、Json変換アノテーション、コンストラクタ・getter、Entity→DTO変換メソッド）

実装例を含めてMarkdown形式で作成してください。
```

## 42_form.md 作成指示

```
Form（リクエスト受信・バリデーション）設計の指示書を作成してください。

以下の内容を含めてください：
- 基本方針（リクエストデータ受信特化、バリデーション機能含有、画面入力値表現、Entity独立設計）
- クラス構成（バリデーションアノテーション付きフィールド、getter・setter）
- バリデーション設計（Bean Validationアノテーション：@NotNull/@NotBlank/@Size/@Min/@Max/@Email/@Pattern）
- カスタムバリデーション（複雑業務ルール最小限、単項目チェック基本、相関チェックService層）
- エラーメッセージ（日本語メッセージ、統一形式、具体的指示）
- 命名規則（{操作}{Entity名}Form、camelCase、HTMLフォームname属性一致）
- 用途別Form設計（CreateXxxForm、UpdateXxxForm、SearchXxxForm、BulkXxxForm）
- 型設計（文字列受信後変換、選択肢enum・コード値、日時入力文字列）
- Entity・DTOとの関係（独立性、Service層で変換、バリデーション後変換）
- 自動生成ルール要件（適切バリデーションアノテーション、分かりやすいエラーメッセージ、getter・setter、型変換考慮フィールド設計、操作種別フィールド選択）

実装例を含めてMarkdown形式で作成してください。
```

## 50_configuration.md 作成指示

```
SpringBoot Configuration設計の指示書を作成してください。

以下の内容を含めてください：
- 基本方針（SpringBoot設定クラス適切配置、環境別設定管理、Doma2統合設定、外部ライブラリ設定）
- 設定クラス配置（@Configuration、@EnableConfigurationProperties、DataSource設定、DomaConfig設定）
- プロパティ管理（application.yml構成、環境別設定ファイル管理、カスタムプロパティ@ConfigurationProperties）
- Doma2設定（SpringBoot統合設定、データソース設定、SQL方言設定、トランザクション設定）
- セキュリティ設定（Spring Security基本設定、CORS設定、CSRFトークン設定）
- ログ設定（logback-spring.xml設定、環境別ログレベル、ファイル出力設定）
- 外部連携設定（REST Client設定、メール送信設定、ファイルアップロード設定）

実装例を含めてMarkdown形式で作成してください。
```

## 51_utilities.md 作成指示

```
Utility・Helper・定数クラス設計の指示書を作成してください。

以下の内容を含めてください：
- Utilityクラス設計（基本方針：静的メソッドのみ、状態なし、汎用処理提供、テスト可能）
- Utilityクラス構成（インスタンス化防止、静的メソッド実装）
- Utilityクラス分類（StringUtils、DateUtils、NumberUtils、FileUtils、ValidationUtils）
- Helperクラス設計（基本方針：特定業務領域特化、状態可能、DIコンテナ管理、複雑変換処理）
- Helperクラス構成（@Component、EntityDTO変換メソッド、FormEntity変換メソッド）
- Helperクラス分類（XxxHelper、ValidationHelper、CalculationHelper）
- 定数クラス設計（基本方針：public static final定義、意味あるグループ分類、型安全定義、保守性考慮）
- 定数クラス構成（インスタンス化防止、定数定義、列挙型状態管理）
- 定数クラス分類（XxxConstants、CommonConstants、MessageConstants、ValidationConstants）
- 命名規則（{用途}Utils、{Entity名}Helper、{業務}Constants、定数名SCREAMING_SNAKE_CASE）

実装例を含めてMarkdown形式で作成してください。
```