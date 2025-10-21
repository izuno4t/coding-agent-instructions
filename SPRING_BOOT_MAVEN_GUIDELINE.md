# Spring Boot Maven POM 運用ガイドライン

## 概要
このガイドラインは、Spring Bootプロジェクトにおけるマルチモジュール構成でのMaven POM運用ルールを定めています。
依存関係の管理を明確化し、モジュール間の独立性を保つことを目的としています。

## 目的

1. **依存関係の可視化**：各モジュールの依存関係が明確
2. **モジュール独立性**：単体テスト・ビルドが可能
3. **保守性向上**：依存関係の変更影響範囲が特定しやすい
4. **ビルド高速化**：不要な依存関係を排除
5. **セキュリティ**：使用していない脆弱性のあるライブラリの混入を防止

## 基本原則

### 1. 依存関係の明示性
**全ての依存関係は使用するモジュールで明示的に宣言する**

```xml
<!-- ❌ 悪い例：親から暗黙的に継承 -->
<!-- 子POMに何も書かない -->

<!-- ✅ 良い例：明示的に宣言 -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

### 2. モジュール独立性
**各モジュールは単体でビルド・テスト可能であること**

## POM運用ルール

### 親POM（ルートPOM）

#### dependencies要素
**全モジュール共通で絶対必要な依存関係のみ記述**
※個別モジュールでのビルド・テストが可能な最小限の依存関係に限定

```xml
<dependencies>
    <!-- テストフレームワーク（全モジュールで必要） -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

#### dependencyManagement要素
**プロジェクト内モジュールとSpring Boot管理外ライブラリのバージョン管理**

```xml
<dependencyManagement>
    <dependencies>
        <!-- プロジェクト内モジュール -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
            <version>${project.version}</version>
        </dependency>
        
        <!-- Spring Boot管理外のライブラリ（必要に応じて） -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.11.5</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**注意：Spring Boot BOMは`parent`要素で指定**
**注意：Spring Boot管理下のライブラリ（Jackson、Commons等）はバージョン指定不要**
**注意：scope=testの依存関係はdependencyManagementに記載しない**

#### バージョン番号の外部化ルール

**プロパティで管理するケース：**
- 同一ライブラリ群で複数のartifactIdを使用する場合
- 複数モジュールで異なるartifactIdだが同じバージョンを使用する場合

```xml
<properties>
    <!-- AWS SDK群のバージョン統一 -->
    <aws.sdk.version>2.20.26</aws.sdk.version>
    <!-- JWT関連ライブラリのバージョン統一 -->
    <jjwt.version>0.11.5</jjwt.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- AWS SDK群 -->
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>s3</artifactId>
            <version>${aws.sdk.version}</version>
        </dependency>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>dynamodb</artifactId>
            <version>${aws.sdk.version}</version>
        </dependency>
        
        <!-- JWT関連ライブラリ群 -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**直接記述するケース：**
- 単一のartifactIdのみ使用する場合

```xml
<dependencyManagement>
    <dependencies>
        <!-- 単一ライブラリは直接記述 -->
        <dependency>
            <groupId>org.apache.poi</groupId>
            <artifactId>poi</artifactId>
            <version>5.2.4</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 子POM（各モジュール）

#### 必須記述事項
**使用する依存関係は必ず明示的に宣言**

```xml
<dependencies>
    <!-- Web機能が必要な場合 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- JPA機能が必要な場合 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    
    <!-- 他モジュール参照 -->
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>common</artifactId>
    </dependency>
</dependencies>
```

## モジュール構成例

### ディレクトリ構造
```
project-root/
├── pom.xml                 # 親POM
├── common/                 # 共通ライブラリ
│   └── pom.xml
├── web-api/               # Web API
│   └── pom.xml
├── batch/                 # バッチ処理
│   └── pom.xml
└── admin/                 # 管理画面
    └── pom.xml
```

### 親POM例
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.5</version>
        <relativePath/>
    </parent>
    
    <groupId>com.example</groupId>
    <artifactId>spring-boot-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>
    
    <modules>
        <module>common</module>
        <module>web-api</module>
        <module>batch</module>
        <module>admin</module>
    </modules>
    
    <properties>
        <java.version>17</java.version>
    </properties>
    
    <dependencyManagement>
        <dependencies>
            <!-- プロジェクト内モジュール -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>common</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
    
    <dependencies>
        <!-- 全モジュール共通（テストのみ） -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### 子POM例（web-api）
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>com.example</groupId>
        <artifactId>spring-boot-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>
    
    <artifactId>web-api</artifactId>
    <packaging>jar</packaging>
    
    <dependencies>
        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <!-- データアクセス -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        
        <!-- 共通モジュール -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
        </dependency>
        
        <!-- バリデーション -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
    </dependencies>
</project>
```

## チェックリスト

### コードレビュー時の確認事項
- [ ] 子POMで使用する依存関係が明示的に宣言されているか
- [ ] 親POMの`dependencies`には全モジュール共通の依存関係のみ記述されているか
- [ ] バージョン管理は`dependencyManagement`で行われているか
- [ ] 各モジュールが単体でビルド可能か（`mvn clean test-compile`で確認）
- [ ] 不要な依存関係が含まれていないか

### 禁止事項
- ❌ 親POMの`dependencies`に特定モジュールでのみ使用する依存関係を記述
- ❌ 親POMの`dependencies`にSpring Boot starter系の依存関係を記述（個別モジュールビルドに影響）
- ❌ 子POMで依存関係を暗黙的に親から継承（明示しない）
- ❌ `dependencyManagement`を使わずに各子POMで個別にバージョン指定
- ❌ Spring Boot BOMを`dependencyManagement`で指定（`parent`要素で指定する）
- ❌ Spring Boot管理下のライブラリ（Jackson、Commons等）のバージョンを明示的に指定
- ❌ scope=testの依存関係を`dependencyManagement`に記載

### 推奨事項
- ✅ 親POMの`dependencies`はテスト用ライブラリなど最小限に限定
- ✅ 各モジュールが`mvn clean test-compile`で単体ビルド可能であることを確認

このガイドラインに従うことで、保守性が高く、スケーラブルなSpring Bootプロジェクトを構築できます。

## 依存関係の管理・検証ツール

### 不要な依存関係の検出

#### maven-dependency-plugin
未使用の依存関係を検出できます。

```bash
# 未使用の依存関係を検出
mvn dependency:analyze

# より詳細な分析
mvn dependency:analyze-only
```

**出力例:**
```
[WARNING] Used undeclared dependencies found:
[WARNING]    org.springframework:spring-core:jar:5.3.21:compile
[WARNING] Unused declared dependencies found:
[WARNING]    org.apache.commons:commons-lang3:jar:3.12.0:compile
```

#### 対応方法
- **Used undeclared**: 明示的に依存関係を追加
- **Unused declared**: 不要な依存関係を削除

### 依存関係のバージョン検証

#### versions-maven-plugin
依存関係のバージョンが最新かどうかを確認できます。

```bash
# 更新可能な依存関係を表示
mvn versions:display-dependency-updates

# プロパティで管理されているバージョンの更新確認
mvn versions:display-property-updates

# Spring Bootバージョンの更新確認
mvn versions:display-parent-updates
```

**出力例:**
```
[INFO] The following dependencies in Dependencies have newer versions:
[INFO]   com.fasterxml.jackson.core:jackson-core ........ 2.13.3 -> 2.15.2
[INFO]   org.apache.commons:commons-lang3 ............... 3.11.0 -> 3.12.0
```

#### 設定例（pom.xml）
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>versions-maven-plugin</artifactId>
            <version>2.16.0</version>
            <configuration>
                <!-- Spring Boot管理下の依存関係は除外 -->
                <rulesUri>classpath:///versions-rules.xml</rulesUri>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 定期的な実行推奨

#### CI/CDパイプラインでの実行
```yaml
# GitHub Actions例
- name: Check for unused dependencies
  run: mvn dependency:analyze

- name: Check for dependency updates
  run: mvn versions:display-dependency-updates
```

#### 推奨頻度
- **dependency:analyze**: プルリクエスト時
- **versions:display-dependency-updates**: 月次
- **versions:display-parent-updates**: 四半期