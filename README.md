# Spring Boot 咖啡訂單服務 ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

這是一個基於 Spring Boot 3.x 的咖啡訂單管理系統，展示了 Spring MVC 與 Thymeleaf 模板引擎的整合應用。專案主要用於學習 Spring Boot 微服務架構中的 Web 層實作，特別是模板引擎的使用方式。

> 💡 **為什麼選擇此專案？**
> - 完整的 Spring Boot 3.x 實作範例
> - 展示 Thymeleaf 模板引擎的實際應用
> - 整合 JPA 與 Hibernate 6.x
> - 使用 Joda Money 處理貨幣計算

### 🎯 專案特色

- **模板引擎整合**：使用 Thymeleaf 作為服務端模板引擎
- **貨幣處理**：使用 Joda Money 精確處理台幣金額
- **快取機制**：整合 Spring Cache 提升查詢效能
- **資料驗證**：使用 Jakarta Bean Validation 進行資料驗證
- **多格式支援**：支援 JSON、表單資料等多種請求格式

## 技術棧

### 核心框架
- **Spring Boot 3.4.5** - 微服務框架
- **Spring MVC** - Web 層處理
- **Spring Data JPA** - 資料存取層
- **Hibernate 6.x** - ORM 框架
- **Thymeleaf** - 模板引擎

### 開發工具與輔助
- **Joda Money 2.0.2** - 貨幣處理
- **H2 Database** - 內嵌資料庫
- **Lombok** - 減少樣板程式碼
- **Apache Commons Lang3** - 工具類別

## 專案結構

```
thymeleaf-view-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/waiter/
│   │   │       ├── controller/          # 控制器層
│   │   │       │   ├── CoffeeController.java
│   │   │       │   ├── CoffeeOrderController.java
│   │   │       │   └── request/         # 請求物件
│   │   │       ├── model/               # 實體類別
│   │   │       │   ├── Coffee.java
│   │   │       │   ├── CoffeeOrder.java
│   │   │       │   ├── BaseEntity.java
│   │   │       │   └── MoneyConverter.java
│   │   │       ├── repository/          # 資料存取層
│   │   │       │   ├── CoffeeRepository.java
│   │   │       │   └── CoffeeOrderRepository.java
│   │   │       ├── service/             # 業務邏輯層
│   │   │       │   ├── CoffeeService.java
│   │   │       │   └── CoffeeOrderService.java
│   │   │       └── WaiterServiceApplication.java
│   │   └── resources/
│   │       ├── application.properties    # 應用程式設定
│   │       ├── schema.sql              # 資料庫結構
│   │       ├── data.sql                # 初始資料
│   │       └── templates/              # Thymeleaf 模板
│   │           └── order/
│   │               └── createOrderForm.html
│   └── test/
├── pom.xml
└── README.md
```

## 快速開始

### 前置需求
- **Java 21** - 開發環境
- **Maven 3.6+** - 建置工具
- **IDE** - IntelliJ IDEA 或 Eclipse

### 安裝與執行

1. **克隆此倉庫：**
```bash
git clone https://github.com/SpringMicroservicesCourse/thymeleaf-view-demo.git
```

2. **進入專案目錄：**
```bash
cd thymeleaf-view-demo
```

3. **編譯專案：**
```bash
mvn clean compile
```

4. **執行應用程式：**
```bash
mvn spring-boot:run
```

5. **測試應用程式：**
```bash
# 開啟瀏覽器訪問
# 開發人員工具
http://localhost:8080/order/
```

## API 端點說明

### 咖啡管理 API

| 方法 | 端點 | 說明 | 請求格式 |
|------|------|------|----------|
| GET | `/coffee/` | 取得所有咖啡 | - |
| GET | `/coffee/{id}` | 取得特定咖啡 | - |
| GET | `/coffee/?name={name}` | 依名稱查詢咖啡 | - |
| POST | `/coffee/` | 新增咖啡 | JSON/Form |

### 訂單管理 API

| 方法 | 端點 | 說明 | 請求格式 |
|------|------|------|----------|
| GET | `/order/{id}` | 取得訂單 | - |
| POST | `/order/` | 建立訂單 | JSON |
| GET | `/order/` | 訂單表單頁面 | - |

## 進階說明

### 環境變數
```properties
# 資料庫設定
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver

# JPA 設定
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.format-sql=true

# Thymeleaf 設定
spring.thymeleaf.cache=false
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html

# 伺服器設定
server.port=8080
```

### 重要程式碼說明

#### 1. Money 轉換器
```java
/**
 * JPA 屬性轉換器
 * 用於在資料庫和 Java 物件之間轉換 Money 類型
 * 將金額儲存為最小貨幣單位（分）以確保精確度
 */
@Converter(autoApply = true)
public class MoneyConverter implements AttributeConverter<Money, Long> {
    // 實作細節...
}
```

#### 2. Thymeleaf 控制器
```java
/**
 * 展示 Thymeleaf 模板的使用方式
 * 返回 ModelAndView 物件，包含資料和視圖名稱
 */
@GetMapping("/")
public ModelAndView showCreateForm() {
    return new ModelAndView("order/createOrderForm")
            .addObject("coffeeList", coffeeService.getAllCoffee());
}
```

#### 3. 表單驗證處理
```java
/**
 * 處理表單提交並進行資料驗證
 * 使用 BindingResult 檢查驗證錯誤
 */
@PostMapping(path = "/", consumes = MediaType.APPLICATION_FORM_URLENCODED_VALUE)
public ModelAndView createOrder(@Valid NewOrderRequest newOrder,
                               BindingResult result) {
    // 驗證邏輯...
}
```

## 參考資源

- [Spring Boot 官方文件](https://spring.io/projects/spring-boot)
- [Thymeleaf 官方文件](https://www.thymeleaf.org/)
- [Spring Data JPA 參考手冊](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Hibernate 6.x 文件](https://hibernate.org/orm/documentation/6.2/)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 貨幣處理 | 避免浮點數計算誤差 | 使用 Joda Money 或 BigDecimal |
| 模板快取 | 開發環境中的模板更新 | 設定 `spring.thymeleaf.cache=false` |
| 資料驗證 | 輸入資料安全性 | 使用 @Valid 和 Bean Validation |
| 快取策略 | 提升查詢效能 | 使用 @Cacheable 註解 |

### 🔒 最佳實踐指南

- **分層架構**：嚴格遵循 Controller → Service → Repository 的分層設計
- **例外處理**：統一處理例外，避免敏感資訊洩露
- **程式碼註解**：在複雜邏輯處添加清楚的中文註解
- **單元測試**：為重要業務邏輯撰寫測試案例
- **模板設計**：使用 Thymeleaf 的語法特性提升開發效率

### 🚀 效能優化建議

- 使用 `@Cacheable` 快取常用查詢結果
- 適當使用 `@Transactional` 管理資料庫交易
- 考慮使用連線池優化資料庫連線
- 實作分頁查詢處理大量資料

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025-07-11**  
**👨‍💻 維護者：風清雲談團隊** 