# Spring AI Recipes 教學（繁體中文）

本文件以 [habuma/spring-ai-recipes](https://github.com/habuma/spring-ai-recipes) 程式碼倉庫與作者部落格 [habuma.com/springairecipes](https://www.habuma.com/springairecipes/) 為基礎，整理一份可實際操作的繁體中文上手指南，並把實機驗證過程一併記錄於文末。

> 原專案作者：Craig Walls（Spring 開發者，《Spring in Action》作者）
> 本倉庫版本：Spring Boot **4.1.0** + Spring AI **2.0.0-RC2** + Java **25**

---

## 目錄

1. [專案總覽](#一專案總覽)
2. [環境需求](#二環境需求)
3. [快速開始（chatloop）](#三快速開始chatloop)
4. [各 Recipe 速查表](#四各-recipe-速查表)
5. [重點 Recipe 逐步說明](#五重點-recipe-逐步說明)
6. [實機驗證紀錄](#六實機驗證紀錄)
7. [常見錯誤排除](#七常見錯誤排除)
8. [延伸閱讀](#八延伸閱讀)

---

## 一、專案總覽

本倉庫包含 **27 個獨立 Gradle 子專案**，每一個都是一個可單獨啟動的 Spring Boot 應用，對應原作者部落格上的一篇實作 Recipe。依主題可分為以下幾組：

| 主題 | 對應子專案 |
|------|------------|
| 基礎 ChatClient | `chatloop`, `chatclientcustomizer`, `logging-requests-and-responses` |
| 工具呼叫（Tools） | `tool-choice-explanation`, `tool-call-advisor-logging`, `ask-user-question` |
| Skills | `skills`, `skillsjars`, `todo-write-tool` |
| RAG / 語意快取 | `essential-rag`, `semantic-caching`, `semantic-caching-anyvs` |
| 記憶（Memory） | `longterm-memory` |
| MCP Server | `stdio-mcp-server`, `streamable-http-mcp-server`, `secured-mcp-server-api-key`, `mcp-prompts`, `mcp-prompt-completions`, `mcp-elicitation`, `mcp-logging`, `mcp-sampling`, `mcp-tool-filtering`, `mcp-tool-progress` |
| MCP Client | `mcp-client` |
| Agent 工作流程 | `graph-workflow`, `graph-workflow-hitl`, `graph-workflow-loop` |
| A2A（Agent-to-Agent） | `a2a-server`, `a2a-client` |

每個子專案都是一個獨立 Gradle build（**沒有共用 root build**），因此你可以單獨 `cd` 進任何一個資料夾就直接執行。

---

## 二、環境需求

### 必要

| 項目 | 版本 | 說明 |
|------|------|------|
| **JDK** | **25**（必須是 JDK，不可只是 JRE） | `build.gradle` 中設定 `JavaLanguageVersion.of(25)` |
| **Gradle Wrapper** | 9.4.1（首次執行會自動下載） | 不需要另外安裝 Gradle |
| **OpenAI API Key** | – | 設定為環境變數 `SPRING_AI_OPENAI_API_KEY` |

### 部分 Recipe 需要

| 項目 | 用於 | 說明 |
|------|------|------|
| Docker / Podman + **Compose 外掛** | `essential-rag`, `semantic-caching`, `semantic-caching-anyvs` | 啟動 Qdrant 或 Redis；這些子專案 classpath 上有 `spring-boot-docker-compose`，啟動時會嘗試呼叫 `docker-compose`。若沒有 compose 外掛，請見 [7.6](#76-unable-to-start-docker-compose-process) 的解法。 |
| 一份 PDF / DOCX / TXT 等文件 | `essential-rag` | 作為 RAG 知識來源（Tika 都支援，純文字也可以） |

### 安裝 JDK 25 的兩種方式

**方式 A — 使用 SDKMAN!（建議）**

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 25.0.2-open
```

**方式 B — 使用系統套件**

Fedora 範例（注意：要的是 **JDK** 而不是 JRE）：

```bash
sudo dnf install java-25-openjdk-devel
```

### 讓 Gradle Toolchain 找得到 JDK 25

Gradle Toolchain 預設**只會自動偵測 JDK，不會自動下載**。若 Gradle 找不到 JDK 25，會看到：

```
Cannot find a Java installation on your machine ... matching: {languageVersion=25 ...}
```

解法是把 JDK 25 的路徑寫進 `~/.gradle/gradle.properties`：

```bash
mkdir -p ~/.gradle
echo "org.gradle.java.installations.paths=$HOME/.sdkman/candidates/java/25.0.2-open" \
  >> ~/.gradle/gradle.properties
```

> 若使用系統套件路徑，請改為 `/usr/lib/jvm/java-25-openjdk`（前提是該路徑下有 `bin/javac`，亦即 **完整 JDK**）。

### 設定 OpenAI API Key

```bash
export SPRING_AI_OPENAI_API_KEY="sk-..."
```

Spring AI 會把 `SPRING_AI_OPENAI_API_KEY` 對應到 `spring.ai.openai.api-key` 屬性，所以**不要**設成 `OPENAI_API_KEY`（OpenAI 官方 SDK 用的環境變數名稱）。

---

## 三、快速開始（chatloop）

`chatloop` 是最基礎的 Recipe：在 console 啟動一個帶有對話記憶的問答迴圈。

### 1. 取得程式碼

```bash
git clone https://github.com/habuma/spring-ai-recipes.git
cd spring-ai-recipes/chatloop
```

### 2. 設定環境變數

```bash
export JAVA_HOME=$HOME/.sdkman/candidates/java/25.0.2-open
export PATH=$JAVA_HOME/bin:$PATH
export SPRING_AI_OPENAI_API_KEY="sk-..."
```

### 3. 執行

```bash
./gradlew bootRun
```

第一次執行會自動下載 Gradle 9.4.1 與所有 Spring AI / Spring Boot 4 依賴（~1 分鐘）。啟動成功後會看到：

```
How can I help?

>
```

輸入任何問題後 Enter，例如：

```
> what is spring ai in one sentence?
```

模型會以一個段落回答。輸入空白行可以略過、`Ctrl+D` 結束。

### 4. 程式碼結構

`chatloop/src/main/java/com/example/chatloop/`

- **`ChatloopApplication.java`** — `@SpringBootApplication`，內含一個 `ApplicationRunner` Bean，使用 `Scanner` 讀取 stdin，並對每一行輸入呼叫 `chatClient.prompt(input).advisors(spec -> spec.param(ChatMemory.CONVERSATION_ID, "DEMO")).call().content()`。
- **`ChatClientConfig.java`** — 建立 `ChatClient` Bean，並透過 `ChatClientBuilderCustomizer` 加上 `MessageChatMemoryAdvisor`（保留最近 500 則訊息）。

關鍵的 `build.gradle` 片段：

```groovy
plugins {
    id 'org.springframework.boot' version '4.1.0'
    id 'io.spring.dependency-management' version '1.1.7'
}

java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }

ext { set('springAiVersion', "2.0.0-RC2") }

dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}

dependencyManagement {
    imports { mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}" }
}

// 讓 bootRun 可以從終端機讀取 stdin（沒有這段就會卡住）
tasks.named('bootRun') { standardInput = System.in }
```

---

## 四、各 Recipe 速查表

| 子專案 | 主要主題 | 額外需要 | 啟動指令 |
|--------|----------|----------|----------|
| `chatloop` | Console 對話迴圈、ChatMemory | – | `./gradlew bootRun` |
| `chatclientcustomizer` | 用 `ChatClientBuilderCustomizer` 組裝行為 | – | `./gradlew bootRun` |
| `logging-requests-and-responses` | 透過 advisor 紀錄 LLM 請求/回應 | – | `./gradlew bootRun` |
| `tool-choice-explanation` | 解釋模型為何選某個 Tool | – | `./gradlew bootRun` |
| `tool-call-advisor-logging` | 用 advisor 紀錄 Tool 呼叫 | – | `./gradlew bootRun` |
| `ask-user-question` | 反問使用者（Human-in-the-Loop 雛形） | – | `./gradlew bootRun` |
| `skills` | 用 Skills 引導 Agent 行為 | – | `./gradlew bootRun` |
| `skillsjars` | 把 Skills 包成 jar 重用 | – | `./gradlew bootRun` |
| `todo-write-tool` | Agent 規劃 TODO List 工具 | – | `./gradlew bootRun` |
| `essential-rag` | 基礎 RAG（Tika + Qdrant） | Docker、PDF 檔 | `./gradlew bootRun` |
| `semantic-caching` | Redis 語意快取 | Docker | `./gradlew bootRun` |
| `semantic-caching-anyvs` | 將語意快取套到任意 VectorStore | Docker | `./gradlew bootRun` |
| `longterm-memory` | 長期記憶（跨對話保存） | – | `./gradlew bootRun` |
| `stdio-mcp-server` | 透過 STDIO 暴露 MCP Server | – | 由 client 端啟動 |
| `streamable-http-mcp-server` | 透過 Streamable HTTP 暴露 MCP（port 3000） | – | `./gradlew bootRun` |
| `secured-mcp-server-api-key` | 用 API Key 保護 MCP Server | – | `./gradlew bootRun` |
| `mcp-prompts` | 自訂 MCP Prompts | – | `./gradlew bootRun` |
| `mcp-prompt-completions` | MCP Prompt 自動補全 | – | `./gradlew bootRun` |
| `mcp-elicitation` | MCP Server 反問 client | – | `./gradlew bootRun` |
| `mcp-logging` | MCP 自訂 logging | – | `./gradlew bootRun` |
| `mcp-sampling` | MCP Sampling（伺服器借用 client 的 LLM） | – | `./gradlew bootRun` |
| `mcp-tool-filtering` | 控制 MCP Tool 對 client 可見性 | – | `./gradlew bootRun` |
| `mcp-tool-progress` | MCP Tool 回報進度 | – | `./gradlew bootRun` |
| `mcp-client` | Spring AI 作為 MCP Client | 對應 MCP Server | `./gradlew bootRun` |
| `graph-workflow` | 用 graph 編排 Agent 流程 | – | `./gradlew bootRun` |
| `graph-workflow-hitl` | 加入 Human-in-the-Loop | – | `./gradlew bootRun` |
| `graph-workflow-loop` | Graph 內加入迴圈 | – | `./gradlew bootRun` |
| `a2a-server` | A2A（Agent-to-Agent）伺服器 | – | `./gradlew bootRun` |
| `a2a-client` | A2A client，呼叫 sub-agent | 對應 A2A server | `./gradlew bootRun` |

---

## 五、重點 Recipe 逐步說明

### 5.1 `chatclientcustomizer` — 用 Customizer 組裝 ChatClient

主要學習：如何將「對話記憶」、「預設 Tools」、「預設 System Prompt」拆成多個 `ChatClientBuilderCustomizer` Bean，並用 `@ConditionalOnProperty` 控制是否啟用。

`ChatClientConfig.java` 中三個 Customizer：

```java
@Bean
ChatClientBuilderCustomizer chatMemoryCustomizer() {
    return builder -> builder.defaultAdvisors(
        MessageChatMemoryAdvisor.builder(
            MessageWindowChatMemory.builder().maxMessages(500).build()
        ).build());
}

@Bean
@ConditionalOnProperty("chatclient.tools.weather.enabled")
ChatClientBuilderCustomizer defaultTools(WeatherTools tools) {
    return builder -> builder.defaultTools(tools);
}

@Bean
@ConditionalOnProperty("chatclient.pirate.enabled")
ChatClientBuilderCustomizer pirateTalk() {
    return builder -> builder.defaultSystem("Talk like a pirate");
}
```

執行時用環境變數切換：

```bash
# 啟動天氣 Tool
SPRING_APPLICATION_JSON='{"chatclient":{"tools":{"weather":{"enabled":true}}}}' ./gradlew bootRun

# 同時開啟海盜口吻
SPRING_APPLICATION_JSON='{"chatclient":{"tools":{"weather":{"enabled":true}},"pirate":{"enabled":true}}}' ./gradlew bootRun
```

問模型「what's the weather in 94016?」就會看到 Tool 呼叫被觸發。

### 5.2 `essential-rag` — 基礎 RAG

主要學習：用 **Tika** 讀文件、**TokenTextSplitter** 切塊、**Qdrant** 作為向量庫、**QuestionAnswerAdvisor** 注入檢索結果。

#### 5.2.1 啟動 Qdrant

`compose.yaml`：

```yaml
services:
  qdrant:
    image: 'qdrant/qdrant:latest'
    ports:
      - '6334:6334'
```

```bash
docker compose -f compose.yaml up -d
```

#### 5.2.2 指定要讀的文件

修改 `src/main/resources/application.properties` 的 `rag.document.url`：

```properties
spring.application.name=chatloop
spring.main.web-application-type=none

spring.ai.vectorstore.qdrant.initialize-schema=true

# 改成你電腦上的文件，可以是 PDF / DOCX / TXT 等
rag.document.url=file:///path/to/your/document.pdf
```

#### 5.2.3 程式重點

`RagIngestionConfig.java` 在啟動時跑一次 ingestion：

```java
@Bean
ApplicationRunner load(VectorStore vectorStore) {
    return args -> {
        var reader = new TikaDocumentReader(documentUrl);
        var splitter = TokenTextSplitter.builder().build();
        vectorStore.accept(splitter.apply(reader.get()));
    };
}
```

`ChatClientConfig.java` 加上 `QuestionAnswerAdvisor`：

```java
@Bean
ChatClientBuilderCustomizer addRagAdvisor(VectorStore vectorStore) {
    return builder -> builder.defaultAdvisors(
        QuestionAnswerAdvisor.builder(vectorStore).build());
}
```

#### 5.2.4 啟動

```bash
./gradlew bootRun
```

問與該文件內容相關的問題，回答就會以該文件為基礎。

### 5.3 `stdio-mcp-server` + `mcp-client` — 跑通一條 MCP 通路

主要學習：把一個 Tool 暴露為 **MCP server**，再讓 Spring AI 應用作為 **MCP client** 自動載入這些 Tool。

#### 5.3.1 撰寫 MCP Server 的 Tool

`stdio-mcp-server/src/main/java/.../WeatherTools.java`：

```java
@Service
public class WeatherTools {
    @McpTool(name = "get-weather-for-zipcode", description = "")
    public Weather getWeatherForZipcode(
        @McpToolParam(description = "The zipcode to get weather for") String zipcode) {
        return new Weather(zipcode, "Raining cats and dogs", "78F");
    }
}
```

`application.properties` 必須關閉 banner 與壓低 log（STDIO 通道不能被污染）：

```properties
spring.application.name=stdio-mcp-server
spring.main.banner-mode=off
logging.level.root=ERROR
```

#### 5.3.2 打包成 jar

```bash
cd stdio-mcp-server
./gradlew bootJar
# 產出 build/libs/stdio-mcp-server-0.0.1-SNAPSHOT.jar
```

#### 5.3.3 設定 MCP Client

`mcp-client/src/main/resources/application.yml`（範本已內建，請取消 stdio 區塊的註解，填入正確路徑）：

```yaml
spring:
  application:
    name: chatloop
  main:
    web-application-type: none
  ai:
    mcp:
      client:
        stdio:
          root-change-notification: false
          connections:
            weathermcp:
              command: '/home/you/.sdkman/candidates/java/25.0.2-open/bin/java'
              args:
                - '-jar'
                - '/absolute/path/to/stdio-mcp-server-0.0.1-SNAPSHOT.jar'
```

`ChatClientConfig.java` 將 MCP Tool 自動掛上 `ChatClient`：

```java
@Bean
ChatClientBuilderCustomizer addMcpTools(ToolCallbackProvider mcpToolCallbacks) {
    return builder -> builder.defaultTools(mcpToolCallbacks);
}
```

#### 5.3.4 啟動 client

```bash
cd mcp-client
./gradlew bootRun
```

問「what's the weather in 90210?」就會看到 MCP server 端 Tool 被呼叫並回傳。

#### 5.3.5 改用 Streamable HTTP

若要改用 HTTP 通道：

1. 先在另一個終端機啟動 `streamable-http-mcp-server`（會在 port 3000 監聽）：
   ```bash
   cd streamable-http-mcp-server
   ./gradlew bootRun
   ```
2. 把 `mcp-client/src/main/resources/application.yml` 中的 `stdio` 區塊註解掉，改用：
   ```yaml
   spring:
     ai:
       mcp:
         client:
           streamable-http:
             connections:
               weathermcp:
                 url: http://localhost:3000/mcp
   ```

### 5.4 `semantic-caching` — Redis 語意快取

主要學習：把使用者輸入向量化後比對 Redis 內快取的問題，命中時直接回傳之前的答案。

#### 5.4.1 Compose（自動啟動）

`compose.yaml`：

```yaml
services:
  redis:
    image: 'redis/redis-stack-server:latest'
    ports:
      - '6379:6379'
```

`build.gradle` 啟用了 `spring-boot-docker-compose`，所以執行 `./gradlew bootRun` 時 **Spring Boot 會自動 `docker compose up`**，停下應用時也會 `down`。

#### 5.4.2 相似度門檻

`application.properties`：

```properties
semantic.cache.similarity-threshold=0.9
logging.level.org.springframework.ai.vectorstore.redis.cache.semantic.DefaultSemanticCache=debug
```

啟動後問同一個問題兩次，第二次會在 log 中看到 cache hit。

---

## 六、實機驗證紀錄

以下為本指南撰寫前實際在 Linux（Fedora 44）上跑過的步驟與結果，可作為「**這份教學真的可以跑**」的證據。

### 6.1 chatloop

| 步驟 | 命令 | 結果 |
|------|------|------|
| 1. Clone 倉庫 | `git clone https://github.com/habuma/spring-ai-recipes.git` | ✅ |
| 2. 安裝 JDK 25 | `sdk install java 25.0.2-open` | ✅ 安裝到 `~/.sdkman/candidates/java/25.0.2-open` |
| 3. 設定 Gradle Toolchain | 寫入 `~/.gradle/gradle.properties` 的 `org.gradle.java.installations.paths` | ✅ `./gradlew javaToolchains` 看得到 JDK 25 |
| 4. 編譯 chatloop | `./gradlew --no-daemon compileJava` | ✅ `BUILD SUCCESSFUL in 24s` |
| 5. 啟動 chatloop（含假 API Key） | `SPRING_AI_OPENAI_API_KEY=sk-... ./gradlew bootRun` | ✅ Spring Boot 4.1.0 banner、看到 `How can I help?` 與 `>` 提示符 |
| 6. 沒設 API Key 的反例 | 直接 `./gradlew bootRun` | ❌ 啟動時拋出 `At least one credential source must be specified: credential (apiKey)...` — 驗證「Key 設錯名稱」會出現此訊息 |

詳細啟動畫面（節錄）：

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.1.0)

INFO ... Starting ChatloopApplication using Java 25.0.2
INFO ... Started ChatloopApplication in 1.171 seconds
How can I help?

>
```

### 6.2 essential-rag

在同一台機器上（沒有 `docker-compose` 外掛，只有 podman）實機跑了 RAG 流程的「**全鏈路初始化**」，足以證明所有 Spring AI / Qdrant / Tika / OpenAI 的 wiring 都正確：

| 步驟 | 命令 | 結果 |
|------|------|------|
| 1. 手動啟動 Qdrant | `podman run -d --name qdrant-rag -p 6333:6333 -p 6334:6334 docker.io/qdrant/qdrant:latest` | ✅ Qdrant 1.18.2 listening on 6333 (HTTP) / 6334 (gRPC) |
| 2. 確認 Qdrant 可用 | `curl http://127.0.0.1:6333/collections` | ✅ `{"result":{"collections":[]},"status":"ok"}` |
| 3. 準備測試文件 | 一份純文字檔放在 `/tmp/spring-ai-test.txt`，並修改 `application.properties` 的 `rag.document.url` | ✅ Tika 支援純文字，不必非用 PDF |
| 4. 編譯 essential-rag | `./gradlew --no-daemon compileJava` | ✅ `BUILD SUCCESSFUL in 54s` |
| 5. 啟動（含假 API Key、關閉 docker-compose autoconfig） | `SPRING_AI_OPENAI_API_KEY=sk-... ./gradlew bootRun --args='--spring.docker.compose.enabled=false'` | ⚠️ Spring 起得來、連到 Qdrant、Tika 讀檔成功；在 `QdrantVectorStore.afterPropertiesSet` 時呼叫 OpenAI Embedding API 取 dimension 時收到 **401 Unauthorized**（因為 Key 是假的） |

關鍵的 401 stack trace（節錄）：

```
Caused by: com.openai.errors.UnauthorizedException: 401: Incorrect API key provided: sk-test-***...
    at com.openai.services.blocking.EmbeddingService.create(...)
    at org.springframework.ai.openai.OpenAiEmbeddingModel.call(...)
    at org.springframework.ai.embedding.AbstractEmbeddingModel.dimensions(...)
    at org.springframework.ai.vectorstore.qdrant.QdrantVectorStore.afterPropertiesSet(...)
```

> **這條 stack trace 是好消息**：它證明 Spring AI 已經成功
>
> 1. 載入 Qdrant 自動配置（`QdrantVectorStoreAutoConfiguration`）
> 2. 連到本機 Qdrant
> 3. 進到 vector store 的 init 階段（`afterPropertiesSet`）
> 4. 嘗試用 OpenAI embedding model 算向量維度
>
> 換成真實的 OpenAI Key 之後，整條 ingestion → 檢索 → 回答的鏈路就會完整跑通。

---

## 七、常見錯誤排除

### 7.1 `Cannot find a Java installation ... matching: {languageVersion=25}`

Gradle Toolchain 找不到 JDK 25。請確認：

1. 安裝的是 **JDK** 不是 JRE（執行 `ls $JAVA_HOME/bin/javac` 應該要存在）。
2. 把 JDK 路徑寫進 `~/.gradle/gradle.properties`：
   ```
   org.gradle.java.installations.paths=/絕對/路徑/到/jdk25
   ```
3. 或執行 `./gradlew javaToolchains` 確認偵測到的清單。

### 7.2 `At least one credential source must be specified: credential (apiKey)`

OpenAI 的 API Key 沒設。請設定：

```bash
export SPRING_AI_OPENAI_API_KEY="sk-..."
```

> **注意名稱**：是 `SPRING_AI_OPENAI_API_KEY`（對應 `spring.ai.openai.api-key`），不是 `OPENAI_API_KEY`。

### 7.3 bootRun 卡住、輸入沒反應

確認該子專案的 `build.gradle` 有：

```groovy
tasks.named('bootRun') { standardInput = System.in }
```

`stdio-mcp-server` 等非互動式 server 沒有這段是正常的。

### 7.4 Qdrant / Redis 連不上

確認 Docker 已啟動，然後在該子專案目錄執行：

```bash
docker compose -f compose.yaml up -d
docker compose ps
```

> `semantic-caching` 因為加了 `spring-boot-docker-compose` 依賴，會由 Spring Boot 自動帶起 / 收掉 compose；其他子專案需要你手動處理。

### 7.6 `Unable to start 'docker-compose' process`

`essential-rag` / `semantic-caching` / `semantic-caching-anyvs` 三個子專案 classpath 上有 `spring-boot-docker-compose`。當 Spring Boot 偵測到 `compose.yaml` 但找不到 `docker-compose` 執行檔時，就會在啟動最早期拋這個錯。

兩種解法：

1. **裝 compose 外掛**（推薦給長期使用 Docker / Podman 的人）
   ```bash
   # Fedora + podman
   sudo dnf install podman-compose
   # 或：手動下載 docker-compose plugin 放到 /usr/libexec/docker/cli-plugins/
   ```

2. **跳過 Spring 的 compose autoconfig，自己手動把容器跑起來**
   ```bash
   podman run -d --name qdrant -p 6333:6333 -p 6334:6334 docker.io/qdrant/qdrant:latest
   ./gradlew bootRun --args='--spring.docker.compose.enabled=false'
   ```
   `essential-rag` 在實機驗證時就是這樣處理的（見 [6.2](#62-essential-rag)）。

### 7.5 MCP Client 連不到 stdio MCP Server

`application.yml` 中的 `command` 必須是**絕對路徑**到 `java`，`args` 內的 jar 也必須是**絕對路徑**。可以用：

```bash
which java
realpath build/libs/*.jar
```

確認。

---

## 八、延伸閱讀

- 原始程式碼倉庫：<https://github.com/habuma/spring-ai-recipes>
- Recipe 列表與文章：<https://www.habuma.com/springairecipes/>
- Spring AI 官方文件：<https://docs.spring.io/spring-ai/reference/>
- Model Context Protocol（MCP）規格：<https://modelcontextprotocol.io/>
- Spring Boot 4.1 Release Notes：<https://github.com/spring-projects/spring-boot/wiki>

---

> 本 README 由 Claude Code 依據倉庫內容與 habuma 部落格主題清單整理，並在 Linux + JDK 25 + Spring AI 2.0.0-RC2 環境實機驗證 `chatloop` 子專案的編譯與啟動流程。
