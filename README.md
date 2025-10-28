# thymeleaf-view-demo

> Server-side rendering with Thymeleaf template engine and form-based order management

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-green.svg)](https://www.thymeleaf.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple.svg)](https://getbootstrap.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive demonstration of **Thymeleaf template engine** for server-side rendering, featuring form submission, data binding, @ModelAttribute usage, Bean Validation integration, and modern responsive UI design with Bootstrap 5.

## Features

- Thymeleaf server-side template rendering
- Form-based HTML submission (application/x-www-form-urlencoded)
- @ModelAttribute automatic model population
- BindingResult validation error handling
- Bootstrap 5 responsive UI with gradient design
- Multiple content negotiation (HTML forms + JSON API)
- Money type formatting with custom Formatter
- @Cacheable for performance optimization
- Bean Validation (Jakarta) integration
- Clean MVC architecture separation

## Tech Stack

- Spring Boot 3.4.5
- Spring Web MVC
- Thymeleaf 3.1 (Template Engine)
- Spring Data JPA
- Java 21
- H2 Database 2.3.232
- Joda Money 2.0.2
- Bean Validation (Jakarta)
- Bootstrap 5.3
- Lombok
- Maven 3.8+

## Getting Started

### Prerequisites

- JDK 21 or higher
- Maven 3.8+ (or use included Maven Wrapper)

### Quick Start

**Step 1: Clone and build**

```bash
git clone <repository-url>
cd thymeleaf-view-demo
./mvnw clean compile
```

**Step 2: Run the application**

```bash
./mvnw spring-boot:run
```

**Step 3: Open in browser**

```bash
# Order form page (Thymeleaf template)
http://localhost:8080/order/

# View all coffees (JSON)
http://localhost:8080/coffee/
```

## Configuration

### Application Properties

```properties
# JPA/Hibernate configuration
spring.jpa.hibernate.ddl-auto=none
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true

# Thymeleaf configuration (development)
spring.thymeleaf.cache=false
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html

# Server configuration
server.port=8080
```

**Thymeleaf Settings:**
- `cache=false`: Disable template caching for development (auto-reload)
- `prefix`: Template file location
- `suffix`: Template file extension

**Production Configuration:**

```properties
# Enable cache for production
spring.thymeleaf.cache=true
```

## Usage

### Application Flow

```
1. Spring Boot starts
   ↓
2. H2 database initialized with schema.sql
   - Creates t_coffee and t_order tables
   - Inserts 5 coffee records
   ↓
3. User accesses GET /order/
   ↓
4. CoffeeOrderController executes:
   - @ModelAttribute provides coffeeList to model
   - Returns "create-order-form" view name
   - Thymeleaf renders create-order-form.html
   ↓
5. User submits form (POST /order/)
   ↓
6. Spring MVC processes:
   - Binds form data to NewOrderRequest
   - @Valid triggers Bean Validation
   - BindingResult captures validation errors
   ↓
7. Success: Redirect to /order/{id}
   Failure: Re-render form with error messages
```

### API Endpoints

#### Coffee Management

| Method | Endpoint | Description | Content-Type |
|--------|----------|-------------|--------------|
| GET | `/coffee/` | Get all coffees | application/json |
| GET | `/coffee/{id}` | Get coffee by ID | application/json |
| GET | `/coffee/?name={name}` | Get coffee by name | application/json |
| POST | `/coffee/` | Create new coffee | application/json |

#### Order Management

| Method | Endpoint | Description | Content-Type |
|--------|----------|-------------|--------------|
| GET | `/order/` | Show order form (Thymeleaf) | text/html |
| POST | `/order/` | Create order (Form) | application/x-www-form-urlencoded |
| POST | `/order/` | Create order (JSON) | application/json |
| GET | `/order/{id}` | Get order by ID | application/json |

### Code Example

#### CoffeeOrderController

```java
@Controller
@RequestMapping("/order")
@Slf4j
public class CoffeeOrderController {
    @Autowired
    private CoffeeOrderService orderService;
    
    @Autowired
    private CoffeeService coffeeService;

    /**
     * @ModelAttribute method
     * Automatically adds coffeeList to model for ALL handler methods
     * Executed BEFORE each request handler
     */
    @ModelAttribute
    public List<Coffee> coffeeList() {
        return coffeeService.getAllCoffee();
    }

    /**
     * Show order creation form
     * GET /order/
     * 
     * @return ModelAndView with view name "create-order-form"
     */
    @GetMapping(path = "/")
    public ModelAndView showCreateForm() {
        return new ModelAndView("create-order-form");
    }

    /**
     * Handle form submission
     * POST /order/
     * Content-Type: application/x-www-form-urlencoded
     * 
     * @param newOrder Form data bound to NewOrderRequest
     * @param result Validation result
     * @param map Model attributes
     * @return View name or redirect URL
     */
    @PostMapping(path = "/", consumes = MediaType.APPLICATION_FORM_URLENCODED_VALUE)
    public String createOrder(@Valid NewOrderRequest newOrder,
                             BindingResult result, 
                             ModelMap map) {
        if (result.hasErrors()) {
            log.warn("Binding Result: {}", result);
            map.addAttribute("message", result.toString());
            return "create-order-form";  // Re-render form with errors
        }

        log.info("Receive new Order {}", newOrder);
        Coffee[] coffeeList = coffeeService.getCoffeeByName(newOrder.getItems())
                .toArray(new Coffee[] {});
        CoffeeOrder order = orderService.createOrder(newOrder.getCustomer(), coffeeList);
        
        return "redirect:/order/" + order.getId();  // Redirect to order detail
    }

    /**
     * Handle JSON submission
     * POST /order/
     * Content-Type: application/json
     */
    @PostMapping(path = "/", consumes = MediaType.APPLICATION_JSON_VALUE,
                produces = MediaType.APPLICATION_JSON_VALUE)
    @ResponseBody
    @ResponseStatus(HttpStatus.CREATED)
    public CoffeeOrder create(@RequestBody NewOrderRequest newOrder) {
        log.info("Receive new Order {}", newOrder);
        Coffee[] coffeeList = coffeeService.getCoffeeByName(newOrder.getItems())
                .toArray(new Coffee[] {});
        return orderService.createOrder(newOrder.getCustomer(), coffeeList);
    }
}
```

#### Thymeleaf Template (create-order-form.html)

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>SpringBucks - 咖啡訂購系統</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" 
          rel="stylesheet">
</head>
<body>
    <!-- Coffee Menu Table -->
    <table class="table">
        <thead>
            <tr>
                <th>咖啡名稱</th>
                <th>價格</th>
            </tr>
        </thead>
        <tbody>
            <!-- Thymeleaf iteration -->
            <tr th:each="coffee : ${coffeeList}">
                <td th:text="${coffee.name}">Espresso</td>
                <td th:text="${coffee.price}">TWD 100.0</td>
            </tr>
        </tbody>
    </table>

    <!-- Order Form -->
    <form action="#" th:action="@{/order/}" method="post">
        <!-- Customer Name -->
        <div class="mb-3">
            <label for="customerName">客戶姓名</label>
            <input type="text" 
                   class="form-control" 
                   id="customerName" 
                   name="customer" 
                   placeholder="請輸入您的姓名" />
        </div>

        <!-- Coffee Selection (checkboxes) -->
        <div class="mb-3">
            <label>選擇咖啡</label>
            <div th:each="coffee : ${coffeeList}">
                <input type="checkbox" 
                       name="items" 
                       th:value="${coffee.name}" 
                       th:id="'coffee-' + ${coffee.name}" />
                <label th:for="'coffee-' + ${coffee.name}" 
                       th:text="${coffee.name}">Espresso</label>
            </div>
        </div>

        <!-- Error Message Display -->
        <div th:if="${message != null and message != ''}" 
             class="alert alert-warning">
            <span th:text="${message}"></span>
        </div>

        <!-- Submit Button -->
        <button type="submit" class="btn btn-primary">送出訂單</button>
    </form>
</body>
</html>
```

### Sample Output

**Browser Output (GET /order/):**

```
┌────────────────────────────────────────┐
│   SpringBucks 咖啡訂購系統                │
├────────────────────────────────────────┤
│ 今日咖啡選單                              │
│ ─────────────────────────────────────  │
│ Espresso        TWD 100.00            │
│ Latte           TWD 125.00            │
│ Capuccino       TWD 125.00            │
│ Mocha           TWD 150.00            │
│ Macchiato       TWD 150.00            │
│                                        │
│ 建立您的訂單                              │
│ ─────────────────────────────────────  │
│ 客戶姓名: [____________]                 │
│                                        │
│ 選擇咖啡:                                │
│ ☐ Espresso                             │
│ ☐ Latte                                │
│ ☐ Mocha                                │
│                                        │
│        [送出訂單]                         │
└────────────────────────────────────────┘
```

**Console Output:**

```
INFO - Receive new Order NewOrderRequest(customer=John Doe, items=[espresso, latte])

Hibernate: 
    insert 
    into
        t_order
        (create_time, customer, state, update_time, id) 
    values
        (?, ?, ?, ?, default)

Order created successfully: Order ID = 1
```

**Redirect After Success:**

```
HTTP/1.1 302 Found
Location: http://localhost:8080/order/1
```

## Key Components

### @ModelAttribute Pattern

**Purpose:** Automatically populate model attributes for all handler methods in a controller

```java
@Controller
@RequestMapping("/order")
public class CoffeeOrderController {
    
    /**
     * This method executes BEFORE every handler method
     * Returns value is automatically added to Model as "coffeeList"
     */
    @ModelAttribute
    public List<Coffee> coffeeList() {
        return coffeeService.getAllCoffee();
    }
    
    /**
     * Can access ${coffeeList} in Thymeleaf template
     * No need to explicitly add to Model
     */
    @GetMapping("/")
    public ModelAndView showCreateForm() {
        // coffeeList automatically available in view
        return new ModelAndView("create-order-form");
    }
}
```

**Benefits:**
- ✅ DRY principle: Define once, use in all handlers
- ✅ Automatic model population
- ✅ Cleaner controller code
- ✅ Consistent data availability

### MoneyFormatter

```java
@Component
public class MoneyFormatter implements Formatter<Money> {
    
    /**
     * Parse String to Money (e.g., "100.00" → TWD 100.00)
     */
    @Override
    public Money parse(String text, Locale locale) throws ParseException {
        if (NumberUtils.isParsable(text)) {
            return Money.of(CurrencyUnit.of("TWD"), new BigDecimal(text));
        }
        throw new ParseException(text, 0);
    }
    
    /**
     * Format Money to String (e.g., TWD 100.00 → "TWD 100.00")
     */
    @Override
    public String print(Money money, Locale locale) {
        if (money != null) {
            return money.getCurrencyUnit().getCode() + " " + money.getAmount();
        }
        return null;
    }
}
```

**Configuration:**

```java
@SpringBootApplication
public class WaiterServiceApplication implements WebMvcConfigurer {
    
    @Autowired
    private MoneyFormatter moneyFormatter;
    
    /**
     * Register custom Formatter
     */
    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addFormatter(moneyFormatter);
    }
}
```

### Database Schema

**schema.sql:**

```sql
-- Coffee table
create table t_coffee (
    id bigint auto_increment,
    create_time timestamp,
    update_time timestamp,
    name varchar(255),
    price bigint,              -- Stored in cents (TWD minor unit)
    primary key (id)
);

-- Order table
create table t_order (
    id bigint auto_increment,
    create_time timestamp,
    update_time timestamp,
    customer varchar(255),
    state integer not null,    -- 0=INIT, 1=PAID, 2=BREWING, 3=BREWED, 4=TAKEN, 5=CANCELLED
    primary key (id)
);

-- Order-Coffee relationship (many-to-many)
create table t_order_coffee (
    coffee_order_id bigint not null,
    items_id bigint not null
);
```

**data.sql:**

```sql
-- Initial coffee data (5 items)
insert into t_coffee (name, price, create_time, update_time) 
    values ('espresso', 10000, now(), now());
insert into t_coffee (name, price, create_time, update_time) 
    values ('latte', 12500, now(), now());
insert into t_coffee (name, price, create_time, update_time) 
    values ('capuccino', 12500, now(), now());
insert into t_coffee (name, price, create_time, update_time) 
    values ('mocha', 15000, now(), now());
insert into t_coffee (name, price, create_time, update_time) 
    values ('macchiato', 15000, now(), now());
```

## Thymeleaf Features

### Template Syntax

#### Variable Expression

```html
<!-- Output: Espresso -->
<span th:text="${coffee.name}">Coffee Name</span>

<!-- Equivalent to: coffee.getName() -->
```

#### URL Expression

```html
<!-- Output: /order/ -->
<form th:action="@{/order/}" method="post">

<!-- With path variable: /order/123 -->
<a th:href="@{/order/{id}(id=${order.id})}">View Order</a>

<!-- With query parameter: /coffee/?name=espresso -->
<a th:href="@{/coffee/(name=${name})}">Search</a>
```

#### Iteration

```html
<!-- Iterate over list -->
<tr th:each="coffee : ${coffeeList}">
    <td th:text="${coffee.name}">Espresso</td>
    <td th:text="${coffee.price}">TWD 100.0</td>
</tr>

<!-- With iteration status -->
<div th:each="coffee, stat : ${coffeeList}">
    <span th:text="${stat.index}">0</span>.
    <span th:text="${coffee.name}">Espresso</span>
    <span th:if="${stat.last}">(Last)</span>
</div>
```

#### Conditional

```html
<!-- th:if -->
<div th:if="${message != null}" class="alert">
    <span th:text="${message}">Error message</span>
</div>

<!-- th:unless (opposite of th:if) -->
<div th:unless="${message == null}">
    <span th:text="${message}">Error message</span>
</div>

<!-- th:switch -->
<div th:switch="${order.state}">
    <span th:case="'INIT'">初始化</span>
    <span th:case="'PAID'">已付款</span>
    <span th:case="'BREWING'">製作中</span>
    <span th:case="*">未知狀態</span>
</div>
```

#### Form Binding

```html
<!-- Simple input binding -->
<input type="text" name="customer" th:value="${order.customer}" />

<!-- Checkbox binding -->
<input type="checkbox" 
       name="items" 
       th:value="${coffee.name}" 
       th:id="'coffee-' + ${coffee.name}" />
<label th:for="'coffee-' + ${coffee.name}" 
       th:text="${coffee.name}">Espresso</label>

<!-- Select binding -->
<select name="state">
    <option th:each="state : ${states}" 
            th:value="${state}" 
            th:text="${state}">INIT</option>
</select>
```

### Thymeleaf Namespace

```html
<html xmlns:th="http://www.thymeleaf.org" lang="zh-TW">
```

**Purpose:**
- Enable IDE auto-completion
- XML validation
- Required for `th:*` attributes

## Form Submission vs JSON API

### Form Submission (Thymeleaf)

```java
// Controller
@PostMapping(path = "/", consumes = MediaType.APPLICATION_FORM_URLENCODED_VALUE)
public String createOrder(@Valid NewOrderRequest newOrder,
                         BindingResult result,
                         ModelMap map) {
    if (result.hasErrors()) {
        return "create-order-form";  // Re-render with errors
    }
    // Process order...
    return "redirect:/order/" + order.getId();
}
```

**Request:**
```http
POST /order/ HTTP/1.1
Content-Type: application/x-www-form-urlencoded

customer=John+Doe&items=espresso&items=latte
```

**Response:** HTML redirect
```http
HTTP/1.1 302 Found
Location: http://localhost:8080/order/1
```

### JSON API

```java
// Controller
@PostMapping(path = "/", consumes = MediaType.APPLICATION_JSON_VALUE)
@ResponseBody
@ResponseStatus(HttpStatus.CREATED)
public CoffeeOrder create(@RequestBody NewOrderRequest newOrder) {
    // Process order...
    return order;
}
```

**Request:**
```http
POST /order/ HTTP/1.1
Content-Type: application/json

{
  "customer": "John Doe",
  "items": ["espresso", "latte"]
}
```

**Response:** JSON object
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 1,
  "customer": "John Doe",
  "state": "INIT",
  "items": [...]
}
```

### Comparison

| Feature | Form Submission | JSON API |
|---------|----------------|----------|
| **Content-Type** | application/x-www-form-urlencoded | application/json |
| **View Technology** | Thymeleaf (server-side) | JavaScript (client-side) |
| **Return Type** | View name / Redirect URL | Java object (auto-serialized) |
| **Error Handling** | Re-render form with errors | JSON error response |
| **Use Case** | Traditional web apps | SPA, Mobile apps, API clients |
| **SEO** | ✅ Excellent | ❌ Poor (requires SSR) |
| **JavaScript Required** | ❌ No | ✅ Yes |

## Bean Validation

### NewOrderRequest Validation

```java
@Data
public class NewOrderRequest {
    
    @NotBlank(message = "客戶姓名不可為空")
    private String customer;
    
    @NotEmpty(message = "至少選擇一項咖啡")
    private List<String> items;
}
```

### Validation Annotations

| Annotation | Description | Example |
|------------|-------------|---------|
| `@NotNull` | Value cannot be null | `@NotNull String name` |
| `@NotEmpty` | Collection/String not empty | `@NotEmpty List<String> items` |
| `@NotBlank` | String not blank (trims whitespace) | `@NotBlank String customer` |
| `@Size(min, max)` | Collection/String size | `@Size(min=1, max=10) List` |
| `@Min(value)` | Number minimum | `@Min(0) Integer age` |
| `@Max(value)` | Number maximum | `@Max(100) Integer score` |
| `@Email` | Valid email format | `@Email String email` |
| `@Pattern(regex)` | Regex pattern match | `@Pattern(regexp="[0-9]+")` |

### BindingResult Usage

```java
@PostMapping("/order/")
public String createOrder(@Valid NewOrderRequest newOrder,
                         BindingResult result,
                         ModelMap map) {
    
    // Check for validation errors
    if (result.hasErrors()) {
        log.warn("Validation errors: {}", result.getAllErrors());
        
        // Get specific field error
        FieldError fieldError = result.getFieldError("customer");
        if (fieldError != null) {
            log.warn("Field: {}, Message: {}", 
                    fieldError.getField(), 
                    fieldError.getDefaultMessage());
        }
        
        // Add error message to model
        map.addAttribute("message", "驗證失敗：" + result.getErrorCount() + " 個錯誤");
        
        // Re-render form
        return "create-order-form";
    }
    
    // Validation passed, proceed with order creation
    // ...
}
```

**Error Display in Thymeleaf:**

```html
<!-- Display general error message -->
<div th:if="${message != null}" class="alert alert-warning">
    <span th:text="${message}"></span>
</div>

<!-- Display field-specific errors -->
<div th:if="${#fields.hasErrors('customer')}" class="text-danger">
    <span th:errors="*{customer}">Customer error</span>
</div>
```

## Caching Strategy

### @Cacheable Configuration

```java
@Service
@CacheConfig(cacheNames = "coffee")
public class CoffeeService {
    
    /**
     * Cache result by method parameters
     * Key: coffee name
     * Value: Coffee object
     */
    @Cacheable
    public List<Coffee> getCoffeeByName(List<String> names) {
        return coffeeRepository.findByNameInOrderById(names);
    }
    
    /**
     * Cache entire list
     * Key: "allCoffees" (fixed)
     */
    @Cacheable(key = "'allCoffees'")
    public List<Coffee> getAllCoffee() {
        return coffeeRepository.findAll();
    }
    
    /**
     * Evict cache when updating
     */
    @CacheEvict
    public Coffee updateCoffee(Coffee coffee) {
        return coffeeRepository.save(coffee);
    }
}
```

### Enable Caching

```java
@SpringBootApplication
@EnableCaching  // Enable Spring Cache
public class WaiterServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(WaiterServiceApplication.class, args);
    }
}
```

## Testing

### Run Tests

```bash
# Run all tests
./mvnw test

# Run specific test class
./mvnw test -Dtest=WaiterServiceApplicationTests

# Run with coverage
./mvnw test jacoco:report
```

### Manual Testing

**Test Form Submission:**

```bash
# 1. Open browser
http://localhost:8080/order/

# 2. Fill in form
Customer Name: John Doe
Select Coffees: ☑ Espresso, ☑ Latte

# 3. Submit form
Click "送出訂單"

# 4. Verify redirect
Should redirect to: /order/1
```

**Test JSON API:**

```bash
# Create order via JSON
curl -X POST http://localhost:8080/order/ \
  -H "Content-Type: application/json" \
  -d '{
    "customer": "John Doe",
    "items": ["espresso", "latte"]
  }'

# Expected response:
{
  "id": 1,
  "customer": "John Doe",
  "state": "INIT",
  "items": [
    { "name": "espresso", "price": 100.00 },
    { "name": "latte", "price": 125.00 }
  ]
}
```

## Best Practices Demonstrated

1. **MVC Separation**: Clear Controller → Service → Repository layers
2. **@ModelAttribute Pattern**: Automatic model population
3. **Content Negotiation**: Same endpoint supports Form + JSON
4. **Bean Validation**: Input validation with @Valid
5. **Thymeleaf Template**: Server-side rendering with Bootstrap 5
6. **MoneyFormatter**: Custom type conversion
7. **Cache Strategy**: @Cacheable for performance
8. **Error Handling**: BindingResult for validation errors
9. **Redirect After Post**: Prevent duplicate form submissions

## Thymeleaf vs JSP

| Feature | Thymeleaf | JSP |
|---------|-----------|-----|
| **Natural Templates** | ✅ Valid HTML | ❌ Invalid HTML (JSP tags) |
| **Preview in Browser** | ✅ Yes (with mock data) | ❌ No (requires server) |
| **Spring Boot Default** | ✅ Yes | ❌ No (requires dependencies) |
| **Performance** | Good (caching) | Better (pre-compiled) |
| **Learning Curve** | Low (HTML-like) | Medium (custom tags) |
| **IDE Support** | ✅ Excellent | ✅ Excellent |
| **Template Location** | `resources/templates/` | `webapp/WEB-INF/jsp/` |

## Common Issues

### Issue 1: Template Not Found

**Error:**
```
org.thymeleaf.exceptions.TemplateInputException: 
Error resolving template "create-order-form", 
template might not exist
```

**Causes:**
- Template file not in `resources/templates/`
- Incorrect view name returned
- File extension missing `.html`

**Solutions:**

```java
// ✅ Correct: return view name (no extension)
return new ModelAndView("create-order-form");

// ❌ Wrong: include extension
return new ModelAndView("create-order-form.html");

// Verify file location
src/main/resources/templates/create-order-form.html
```

### Issue 2: Model Attribute Not Available

**Error in Template:**
```
org.thymeleaf.exceptions.TemplateProcessingException:
Exception evaluating SpringEL expression: "coffeeList"
```

**Solution:**

```java
// Option 1: @ModelAttribute (recommended)
@ModelAttribute
public List<Coffee> coffeeList() {
    return coffeeService.getAllCoffee();
}

// Option 2: Explicit model addition
@GetMapping("/")
public ModelAndView showCreateForm() {
    return new ModelAndView("create-order-form")
            .addObject("coffeeList", coffeeService.getAllCoffee());
}

// Option 3: ModelMap parameter
@GetMapping("/")
public String showCreateForm(ModelMap map) {
    map.addAttribute("coffeeList", coffeeService.getAllCoffee());
    return "create-order-form";
}
```

### Issue 3: Form Data Not Binding

**Problem:** Form submission but data is null

**Check List:**

```html
<!-- ✅ Correct: name attribute matches Java field -->
<input type="text" name="customer" />

<!-- ❌ Wrong: missing name attribute -->
<input type="text" />

<!-- ✅ Correct: checkbox array binding -->
<input type="checkbox" name="items" value="espresso" />
<input type="checkbox" name="items" value="latte" />

<!-- ❌ Wrong: single checkbox with array field -->
<input type="checkbox" name="items" value="espresso,latte" />
```

**Java Field:**
```java
@Data
public class NewOrderRequest {
    private String customer;      // Binds to: name="customer"
    private List<String> items;   // Binds to: name="items" (multiple)
}
```

### Issue 4: Validation Not Working

**Problem:** @Valid not triggering validation

**Solutions:**

```java
// ✅ Correct: @Valid + BindingResult + check hasErrors()
@PostMapping("/order/")
public String createOrder(@Valid NewOrderRequest newOrder,
                         BindingResult result) {
    if (result.hasErrors()) {
        return "create-order-form";
    }
    // ...
}

// ❌ Wrong: Missing @Valid
@PostMapping("/order/")
public String createOrder(NewOrderRequest newOrder) {
    // Validation never executes!
}

// ❌ Wrong: @Valid but no BindingResult
@PostMapping("/order/")
public String createOrder(@Valid NewOrderRequest newOrder) {
    // Throws exception instead of populating BindingResult
}
```

## Performance Optimization

### Template Caching

**Development:**
```properties
# Disable cache for hot reload
spring.thymeleaf.cache=false
```

**Production:**
```properties
# Enable cache for performance
spring.thymeleaf.cache=true
```

### Database Query Optimization

```java
@Service
public class CoffeeService {
    
    // ✅ Use cache for frequently accessed data
    @Cacheable("coffee")
    public List<Coffee> getAllCoffee() {
        return coffeeRepository.findAll();
    }
    
    // ✅ Use specific queries instead of findAll()
    public List<Coffee> getCoffeeByName(List<String> names) {
        return coffeeRepository.findByNameInOrderById(names);
    }
    
    // ✅ Use pagination for large datasets
    public Page<Coffee> getCoffeePage(Pageable pageable) {
        return coffeeRepository.findAll(pageable);
    }
}
```

### Static Resources

```properties
# Enable static resource caching
spring.web.resources.cache.cachecontrol.max-age=365d
spring.web.resources.cache.cachecontrol.cache-public=true
```

## Security Considerations

### CSRF Protection

Spring Security CSRF is enabled by default. Include CSRF token in forms:

```html
<form th:action="@{/order/}" method="post">
    <!-- Thymeleaf automatically includes CSRF token -->
    <input type="text" name="customer" />
    <button type="submit">Submit</button>
</form>
```

### XSS Prevention

Thymeleaf escapes HTML by default:

```html
<!-- Escaped (safe) - default behavior -->
<span th:text="${userInput}">User input</span>

<!-- Unescaped (dangerous) - only use for trusted content -->
<span th:utext="${trustedHtml}">HTML content</span>
```

### Input Validation

```java
// Always validate user input
@PostMapping("/order/")
public String createOrder(@Valid NewOrderRequest newOrder,
                         BindingResult result) {
    if (result.hasErrors()) {
        return "create-order-form";
    }
    // Proceed with validated data
}
```

## References

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)
- [Thymeleaf + Spring Integration](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html)
- [Spring MVC Form Handling](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/modelattrib-method-args.html)
- [Bean Validation Specification](https://beanvalidation.org/2.0/spec/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)

## License

MIT License - see [LICENSE](LICENSE) file for details.

## About Us

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。近來也積極結合 AI 技術，推動自動化工作流，讓開發與運維更有效率、更智慧。持續學習與分享，希望能一起推動軟體開發的創新和進步。

## Contact

**風清雲談** - 專注於敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。

- 🌐 官方網站：[風清雲談部落格](https://blog.fengqing.tw/)
- 📘 Facebook：[風清雲談粉絲頁](https://www.facebook.com/profile.php?id=61576838896062)
- 💼 LinkedIn：[Chu Kuo-Lung](https://www.linkedin.com/in/chu-kuo-lung)
- 📺 YouTube：[雲談風清頻道](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- 📧 Email：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**⭐ 如果這個專案對您有幫助，歡迎給個 Star！**
