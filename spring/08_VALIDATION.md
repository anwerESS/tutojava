
## [**..**](./00_index.md)

## Validation - Points Clés

### **Concept général**
La validation permet de vérifier que les données reçues (dans les requests HTTP) respectent certaines **contraintes** avant de les traiter. Spring Boot utilise **Bean Validation API (JSR-380)** avec l'implémentation **Hibernate Validator**.

### **Comment ça fonctionne**

**Flow de validation :**
1. Client envoie une request avec des données (JSON, form data)
2. **@Valid** ou **@Validated** déclenche la validation sur l'objet
3. Les **constraints annotations** (@NotNull, @Size, etc.) sont vérifiées
4. Si validation échoue → **MethodArgumentNotValidException** est levée
5. Sinon, les données sont traitées normalement

### **Annotations principales**

**@Valid :**
- Déclenche la validation sur un objet
- Utilisé sur les paramètres de méthode controller
- Vérifie toutes les constraints définies dans la classe

```java
@PostMapping("/users")
public ResponseEntity<User> create(@Valid @RequestBody User user) {
    // Si validation échoue, exception automatique
    return ResponseEntity.ok(userService.save(user));
}
```

**Constraints courantes :**

| Annotation | Description |
|------------|-------------|
| `@NotNull` | La valeur ne doit pas être null |
| `@NotEmpty` | String/Collection ne doit pas être vide (null ou empty) |
| `@NotBlank` | String ne doit pas être vide ou whitespace uniquement |
| `@Size(min, max)` | Taille d'une String ou Collection |
| `@Min(value)` | Valeur minimale pour un nombre |
| `@Max(value)` | Valeur maximale pour un nombre |
| `@Email` | Valide un format email |
| `@Pattern(regex)` | Valide avec une regex |
| `@Positive` | Nombre positif (> 0) |
| `@PositiveOrZero` | Nombre positif ou zéro (>= 0) |
| `@Past` | Date dans le passé |
| `@Future` | Date dans le futur |

### **Exemple complet**

**Entity avec constraints :**
```java
public class User {
    
    @NotNull(message = "ID cannot be null")
    private Long id;
    
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;
    
    @NotEmpty(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;
    
    @Min(value = 18, message = "Must be at least 18 years old")
    @Max(value = 100, message = "Age cannot exceed 100")
    private Integer age;
    
    @Pattern(regexp = "^\\+?[0-9]{10,15}$", message = "Invalid phone number")
    private String phone;
}
```

**Controller :**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }
}
```

### **Gestion des erreurs de validation**

**Sans handler personnalisé :**
- Spring retourne automatiquement un **400 Bad Request** avec les détails des erreurs

**Avec @ControllerAdvice (recommandé) :**
```java
@ControllerAdvice
public class ValidationExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        
        Map<String, String> errors = new HashMap<>();
        
        ex.getBindingResult().getFieldErrors().forEach(error -> {
            errors.put(error.getField(), error.getDefaultMessage());
        });
        
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
    }
}
```

**Réponse d'erreur formatée :**
```json
{
  "name": "Name is required",
  "email": "Invalid email format",
  "age": "Must be at least 18 years old"
}
```

### **Validation imbriquée (nested objects)**

Pour valider des objets imbriqués, utiliser **@Valid** sur le champ :

```java
public class Order {
    
    @NotNull
    private Long id;
    
    @Valid  // Déclenche la validation sur l'objet Address
    @NotNull
    private Address address;
    
    @Valid
    @NotEmpty(message = "Order must have at least one item")
    private List<OrderItem> items;
}

public class Address {
    @NotBlank
    private String street;
    
    @NotBlank
    private String city;
}
```

### **Validation de groupe (Group Validation)**

Permet d'appliquer différentes validations selon le contexte :

```java
public class User {
    
    @NotNull(groups = UpdateValidation.class)
    private Long id;
    
    @NotBlank(groups = {CreateValidation.class, UpdateValidation.class})
    private String name;
    
    // Interfaces marqueur pour les groupes
    public interface CreateValidation {}
    public interface UpdateValidation {}
}

// Controller
@PostMapping
public ResponseEntity<User> create(
    @Validated(CreateValidation.class) @RequestBody User user) {
    // Validation pour création
}

@PutMapping("/{id}")
public ResponseEntity<User> update(
    @Validated(UpdateValidation.class) @RequestBody User user) {
    // Validation pour mise à jour
}
```

### **Custom Validator**

Créer une constraint personnalisée :

**1. Annotation :**
```java
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = AgeValidator.class)
public @interface ValidAge {
    String message() default "Invalid age";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

**2. Validator :**
```java
public class AgeValidator implements ConstraintValidator<ValidAge, Integer> {
    
    @Override
    public boolean isValid(Integer age, ConstraintValidatorContext context) {
        if (age == null) return true;  // @NotNull gère le null
        return age >= 18 && age <= 100;
    }
}
```

**3. Utilisation :**
```java
public class User {
    @ValidAge(message = "Age must be between 18 and 100")
    private Integer age;
}
```

### **Dépendance Maven**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### **Points clés pour l'entretien**

- **@Valid** déclenche la validation basée sur les constraints annotations
- **Bean Validation API (JSR-380)** avec Hibernate Validator
- **@NotNull** vs **@NotEmpty** vs **@NotBlank** : comprendre les différences
- **MethodArgumentNotValidException** levée en cas d'échec
- **@ControllerAdvice** pour gérer les erreurs globalement
- **Nested validation** avec @Valid sur les objets imbriqués
- **Custom validators** pour des règles métier complexes
- Validation automatique retourne **400 Bad Request**

---


## Questions/Réponses - Validation

### **1. Qu'est-ce que la validation dans Spring Boot et pourquoi est-elle importante ?**

**Réponse :**
La validation permet de vérifier que les données reçues dans une application (via REST API ou forms) respectent certaines **contraintes** avant de les traiter.

**Importance :**
- **Sécurité** : Empêche l'injection de données malveillantes
- **Intégrité des données** : Garantit que seules des données valides sont sauvegardées
- **User experience** : Retourne des messages d'erreur clairs
- **Business rules** : Applique les règles métier (ex: age >= 18)

Spring Boot utilise **Bean Validation API (JSR-380)** avec l'implémentation **Hibernate Validator**.

---

### **2. Comment fonctionne la validation dans Spring Boot ?**

**Réponse :**
**Flow de validation :**

1. Client envoie une request avec des données (JSON)
2. **@Valid** ou **@Validated** sur le paramètre du controller déclenche la validation
3. Spring vérifie toutes les **constraints annotations** (@NotNull, @Size, etc.)
4. Si validation **réussit** : les données sont traitées normalement
5. Si validation **échoue** : **MethodArgumentNotValidException** est levée et Spring retourne **400 Bad Request**

```java
@PostMapping("/users")
public ResponseEntity<User> create(@Valid @RequestBody User user) {
    // Validation automatique avant d'entrer dans la méthode
    return ResponseEntity.ok(userService.save(user));
}
```

---

### **3. Quelle est la différence entre @Valid et @Validated ?**

**Réponse :**

| @Valid | @Validated |
|--------|------------|
| Standard Java (JSR-380) | Spring-specific |
| Pas de support pour les groupes | Support des **validation groups** |
| Utilisé sur les paramètres de méthode | Peut être utilisé au niveau de la classe |
| Validation standard | Validation avancée avec groupes |

**Exemple @Valid :**
```java
@PostMapping("/users")
public User create(@Valid @RequestBody User user) { ... }
```

**Exemple @Validated avec groupes :**
```java
@PostMapping("/users")
public User create(@Validated(CreateGroup.class) @RequestBody User user) { ... }
```

**En pratique :** Utiliser **@Valid** pour la validation simple, **@Validated** pour les validation groups.

---

### **4. Quelles sont les principales annotations de validation ?**

**Réponse :**

**Null checks :**
- **@NotNull** : La valeur ne doit pas être null
- **@NotEmpty** : String/Collection non null ET non vide
- **@NotBlank** : String non null, non vide, et pas que des whitespaces

**Taille :**
- **@Size(min, max)** : Taille d'une String ou Collection
- **@Min(value)** : Valeur minimale (nombres)
- **@Max(value)** : Valeur maximale (nombres)

**Format :**
- **@Email** : Format email valide
- **@Pattern(regex)** : Correspond à une regex

**Nombres :**
- **@Positive** : Nombre > 0
- **@PositiveOrZero** : Nombre >= 0
- **@Negative** : Nombre < 0

**Dates :**
- **@Past** : Date dans le passé
- **@Future** : Date dans le futur
- **@PastOrPresent** : Date passée ou aujourd'hui

---

### **5. Quelle est la différence entre @NotNull, @NotEmpty et @NotBlank ?**

**Réponse :**

| Annotation | null | "" (empty) | "   " (whitespace) |
|------------|------|------------|-------------------|
| @NotNull | ❌ | ✅ | ✅ |
| @NotEmpty | ❌ | ❌ | ✅ |
| @NotBlank | ❌ | ❌ | ❌ |

**Exemples :**
```java
public class User {
    @NotNull
    private String username;  // null = invalid, "" = valid, "  " = valid
    
    @NotEmpty
    private String email;     // null = invalid, "" = invalid, "  " = valid
    
    @NotBlank
    private String name;      // null = invalid, "" = invalid, "  " = invalid
}
```

**Conseil :** Pour les Strings, utiliser **@NotBlank** car c'est la plus stricte.

---

### **6. Comment valider un objet dans un REST Controller ?**

**Réponse :**

**1. Ajouter la dépendance :**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

**2. Définir les constraints dans l'entité :**
```java
public class User {
    
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;
    
    @Email(message = "Invalid email format")
    private String email;
    
    @Min(value = 18, message = "Must be at least 18 years old")
    private Integer age;
}
```

**3. Ajouter @Valid dans le controller :**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public ResponseEntity<User> create(@Valid @RequestBody User user) {
        User saved = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
```

Si validation échoue → **400 Bad Request** automatiquement.

---

### **7. Comment personnaliser les messages d'erreur de validation ?**

**Réponse :**

**Option 1 : Dans l'annotation directement**
```java
@NotBlank(message = "Le nom est obligatoire")
@Size(min = 2, max = 50, message = "Le nom doit contenir entre {min} et {max} caractères")
private String name;
```

**Option 2 : Fichier messages.properties**
```properties
# messages.properties
user.name.notblank=Le nom est obligatoire
user.email.email=Format email invalide
```

```java
@NotBlank(message = "{user.name.notblank}")
private String name;

@Email(message = "{user.email.email}")
private String email;
```

**Option 3 : Messages avec variables**
```java
@Size(min = 2, max = 50, message = "Name must be between {min} and {max} characters")
// {min} et {max} sont remplacés automatiquement
```

---

### **8. Comment gérer les erreurs de validation globalement ?**

**Réponse :**
Utiliser **@ControllerAdvice** avec **@ExceptionHandler** :

```java
@ControllerAdvice
public class ValidationExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        
        Map<String, String> errors = new HashMap<>();
        
        // Récupérer tous les field errors
        ex.getBindingResult().getFieldErrors().forEach(error -> {
            errors.put(error.getField(), error.getDefaultMessage());
        });
        
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
    }
}
```

**Réponse d'erreur formatée :**
```json
{
  "name": "Name is required",
  "email": "Invalid email format",
  "age": "Must be at least 18 years old"
}
```

---

### **9. Comment valider des objets imbriqués (nested objects) ?**

**Réponse :**
Ajouter **@Valid** sur le champ de l'objet imbriqué :

```java
public class Order {
    
    @NotNull(message = "Order ID is required")
    private Long id;
    
    @Valid  // Déclenche la validation sur Address
    @NotNull(message = "Address is required")
    private Address address;
    
    @Valid  // Validation sur chaque élément de la liste
    @NotEmpty(message = "Order must have at least one item")
    private List<OrderItem> items;
}

public class Address {
    @NotBlank(message = "Street is required")
    private String street;
    
    @NotBlank(message = "City is required")
    private String city;
    
    @Pattern(regexp = "^[0-9]{5}$", message = "Invalid postal code")
    private String postalCode;
}

public class OrderItem {
    @NotNull
    private Long productId;
    
    @Positive(message = "Quantity must be positive")
    private Integer quantity;
}
```

**Controller :**
```java
@PostMapping("/orders")
public ResponseEntity<Order> create(@Valid @RequestBody Order order) {
    // Valide Order + Address + tous les OrderItems
    return ResponseEntity.ok(orderService.save(order));
}
```

---

### **10. Qu'est-ce que la validation de groupe (Group Validation) ?**

**Réponse :**
Les **validation groups** permettent d'appliquer différentes validations selon le contexte (création vs mise à jour).

**Définir les groupes :**
```java
public class User {
    
    // ID requis seulement pour update
    @NotNull(groups = UpdateValidation.class)
    private Long id;
    
    // Name requis pour create ET update
    @NotBlank(groups = {CreateValidation.class, UpdateValidation.class})
    private String name;
    
    // Password requis seulement pour create
    @NotBlank(groups = CreateValidation.class)
    @Size(min = 8, groups = CreateValidation.class)
    private String password;
    
    // Interfaces marqueur
    public interface CreateValidation {}
    public interface UpdateValidation {}
}
```

**Controller :**
```java
@PostMapping
public User create(@Validated(CreateValidation.class) @RequestBody User user) {
    // Valide : name + password (pas id)
    return userService.save(user);
}

@PutMapping("/{id}")
public User update(@Validated(UpdateValidation.class) @RequestBody User user) {
    // Valide : id + name (pas password)
    return userService.update(user);
}
```

---

### **11. Comment créer une constraint de validation personnalisée (Custom Validator) ?**

**Réponse :**

**1. Créer l'annotation :**
```java
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PhoneValidator.class)
public @interface ValidPhone {
    String message() default "Invalid phone number";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

**2. Créer le validator :**
```java
public class PhoneValidator implements ConstraintValidator<ValidPhone, String> {
    
    @Override
    public void initialize(ValidPhone constraintAnnotation) {
        // Initialisation si nécessaire
    }
    
    @Override
    public boolean isValid(String phone, ConstraintValidatorContext context) {
        if (phone == null || phone.isEmpty()) {
            return true;  // @NotNull gère le null
        }
        
        // Logique de validation personnalisée
        return phone.matches("^\\+?[0-9]{10,15}$");
    }
}
```

**3. Utiliser l'annotation :**
```java
public class User {
    @ValidPhone(message = "Phone number must be 10-15 digits")
    private String phone;
}
```

---

### **12. Comment valider les @RequestParam et @PathVariable ?**

**Réponse :**
Ajouter **@Validated** au niveau de la classe controller :

```java
@RestController
@RequestMapping("/api/users")
@Validated  // Active la validation des paramètres
public class UserController {
    
    @GetMapping("/{id}")
    public User getById(
            @PathVariable 
            @Min(value = 1, message = "ID must be positive") 
            Long id) {
        return userService.findById(id);
    }
    
    @GetMapping
    public List<User> search(
            @RequestParam 
            @NotBlank(message = "Search query is required")
            @Size(min = 3, message = "Query must be at least 3 characters")
            String query) {
        return userService.search(query);
    }
}
```

**Exception levée :** **ConstraintViolationException** (pas MethodArgumentNotValidException)

**Handler :**
```java
@ExceptionHandler(ConstraintViolationException.class)
public ResponseEntity<Map<String, String>> handleConstraintViolation(
        ConstraintViolationException ex) {
    
    Map<String, String> errors = new HashMap<>();
    ex.getConstraintViolations().forEach(violation -> {
        errors.put(violation.getPropertyPath().toString(), 
                   violation.getMessage());
    });
    
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
}
```

---

### **13. Quelle exception est levée en cas d'échec de validation ?**

**Réponse :**
Dépend du contexte :

**1. @Valid sur @RequestBody :**
- **MethodArgumentNotValidException**
- Contient les field errors dans `BindingResult`

**2. @Validated sur @PathVariable/@RequestParam :**
- **ConstraintViolationException**
- Contient les constraint violations

**3. Validation manuelle (Validator) :**
- Pas d'exception automatique
- Retourne un Set<ConstraintViolation>

```java
@Autowired
private Validator validator;

public void validateManually(User user) {
    Set<ConstraintViolation<User>> violations = validator.validate(user);
    
    if (!violations.isEmpty()) {
        // Gérer les erreurs
        violations.forEach(v -> System.out.println(v.getMessage()));
    }
}
```

---

### **14. Comment valider conditionnellement (validation conditionnelle) ?**

**Réponse :**
Créer un **custom validator** avec logique conditionnelle :

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = AddressValidator.class)
public @interface ValidAddress {
    String message() default "Invalid address";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class AddressValidator implements ConstraintValidator<ValidAddress, User> {
    
    @Override
    public boolean isValid(User user, ConstraintValidatorContext context) {
        // Si le pays est France, le code postal est obligatoire
        if ("France".equals(user.getCountry())) {
            return user.getPostalCode() != null && 
                   user.getPostalCode().matches("^[0-9]{5}$");
        }
        return true;  // Pas de validation pour autres pays
    }
}

@ValidAddress  // Au niveau de la classe
public class User {
    private String country;
    private String postalCode;
}
```

---

### **15. Comment valider une List ou un Collection ?**

**Réponse :**

**Valider la collection elle-même :**
```java
public class Order {
    
    @NotEmpty(message = "Order must have at least one item")
    @Size(min = 1, max = 100, message = "Order can have 1-100 items")
    private List<OrderItem> items;
}
```

**Valider chaque élément de la collection :**
```java
public class Order {
    
    @Valid  // Valide chaque OrderItem
    @NotEmpty
    private List<OrderItem> items;
}

public class OrderItem {
    @NotNull
    private Long productId;
    
    @Positive
    private Integer quantity;
}
```

---

### **16. Comment tester la validation dans les tests unitaires ?**

**Réponse :**

```java
@SpringBootTest
class UserValidationTest {
    
    @Autowired
    private Validator validator;
    
    @Test
    void testInvalidUser() {
        User user = new User();
        user.setName("");  // Invalid: blank
        user.setEmail("invalid-email");  // Invalid: format
        user.setAge(15);  // Invalid: < 18
        
        Set<ConstraintViolation<User>> violations = validator.validate(user);
        
        assertEquals(3, violations.size());  // 3 erreurs
        
        // Vérifier les messages
        assertTrue(violations.stream()
            .anyMatch(v -> v.getMessage().equals("Name is required")));
    }
    
    @Test
    void testValidUser() {
        User user = new User();
        user.setName("John Doe");
        user.setEmail("john@example.com");
        user.setAge(25);
        
        Set<ConstraintViolation<User>> violations = validator.validate(user);
        
        assertTrue(violations.isEmpty());  // Aucune erreur
    }
}
```

---

### **17. Quelle est la différence entre validation côté client et côté serveur ?**

**Réponse :**

**Validation côté client (Frontend - JavaScript) :**
- **Avantage** : User experience immédiate, réduit les appels serveur
- **Inconvénient** : Peut être contournée (inspect element, Postman)
- **Usage** : Feedback rapide pour l'utilisateur

**Validation côté serveur (Backend - Spring) :**
- **Avantage** : Sécurisée, ne peut pas être contournée
- **Inconvénient** : Nécessite un round-trip serveur
- **Usage** : Validation authoritative, obligatoire

**Best practice :** **TOUJOURS valider côté serveur** (sécurité), et optionnellement côté client (UX).

---

### **18. Comment valider des données JSON complexes ?**

**Réponse :**
Utiliser **nested validation** avec @Valid :

```java
public class ComplexRequest {
    
    @Valid
    @NotNull
    private PersonalInfo personalInfo;
    
    @Valid
    @NotNull
    private Address address;
    
    @Valid
    @NotEmpty
    private List<PaymentMethod> paymentMethods;
}

public class PersonalInfo {
    @NotBlank
    private String firstName;
    
    @NotBlank
    private String lastName;
    
    @Email
    private String email;
}

public class Address {
    @NotBlank
    private String street;
    
    @NotBlank
    private String city;
    
    @Valid
    private Coordinates coordinates;
}

public class Coordinates {
    @NotNull
    @DecimalMin("-90.0")
    @DecimalMax("90.0")
    private Double latitude;
    
    @NotNull
    @DecimalMin("-180.0")
    @DecimalMax("180.0")
    private Double longitude;
}
```

Toute la hiérarchie sera validée automatiquement avec un seul `@Valid` dans le controller.

---

### **19. Comment désactiver la validation pour certains endpoints ?**

**Réponse :**
Simplement ne pas utiliser `@Valid` ou `@Validated` :

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @PostMapping
    public User create(@Valid @RequestBody User user) {
        // Validation activée
        return userService.save(user);
    }
    
    @PostMapping("/import")
    public List<User> importUsers(@RequestBody List<User> users) {
        // Pas de validation (pour import en masse)
        return userService.saveAll(users);
    }
}
```

---

### **20. Quelles sont les best practices pour la validation ?**

**Réponse :**

**1. Toujours valider côté serveur**
```java
@PostMapping
public User create(@Valid @RequestBody User user) { ... }
```

**2. Utiliser des messages clairs et explicites**
```java
@NotBlank(message = "Name is required and cannot be empty")
```

**3. Valider les nested objects**
```java
@Valid
private Address address;
```

**4. Gérer les erreurs globalement**
```java
@ControllerAdvice
public class ValidationExceptionHandler { ... }
```

**5. Utiliser @NotBlank pour les Strings (plus strict)**
```java
@NotBlank  // Préférer à @NotEmpty ou @NotNull
private String name;
```

**6. Grouper les validations par contexte**
```java
@Validated(CreateValidation.class)
```

**7. Créer des custom validators pour les règles métier complexes**
```java
@ValidBusinessRule
private BusinessData data;
```

**8. Tester la validation dans les tests unitaires**
```java
Set<ConstraintViolation<User>> violations = validator.validate(user);
```

**9. Ne jamais faire confiance aux données entrantes**
- Même si validation frontend existe

**10. Logger les erreurs de validation pour analyse**
```java
log.warn("Validation failed for user: {}", errors);
```

---

# Questions/Réponses - Chapter 7: Beyond Classes

## Questions sur les Interfaces

**Q1: Ce code compile-t-il?**
```java
public interface Example {
    void method();
}
```

**R:** Oui, compile.

Les méthodes d'interface sont **public abstract** par défaut. C'est équivalent à:
```java
public interface Example {
    public abstract void method();
}
```

---

**Q2: Ce code compile-t-il?**
```java
public interface Example {
    private void method() {
        System.out.println("Hello");
    }
}
```

**R:** Oui, compile (Java 9+).

Les **private methods** sont autorisées dans les interfaces depuis Java 9 (comme helpers pour les default methods).

---

**Q3: Ce code compile-t-il?**
```java
public interface Example {
    int x;
}
```

**R:** Non, **erreur de compilation**: "variable x might not have been initialized".

Les variables d'interface doivent être **initialisées** (elles sont `public static final` par défaut).

**Correct**:
```java
public interface Example {
    int x = 10;  // OK
}
```

---

**Q4: Que sont ces variables?**
```java
public interface Config {
    int MAX = 100;
    String NAME = "App";
}
```

**R:** Ce sont des **constantes** (`public static final` implicites).

Équivalent à:
```java
public interface Config {
    public static final int MAX = 100;
    public static final String NAME = "App";
}

// Utilisation
System.out.println(Config.MAX);   // 100
System.out.println(Config.NAME);  // "App"
```

---

**Q5: Ce code compile-t-il?**
```java
public interface A { }
public interface B { }
public interface C extends A, B { }
```

**R:** Oui, compile.

Une **interface** peut étendre **plusieurs interfaces** (héritage multiple).

---

**Q6: Ce code compile-t-il?**
```java
public class A { }
public class B { }
public class C extends A, B { }
```

**R:** Non, **erreur de compilation**: "'{' expected".

Une **classe** ne peut étendre qu'**une seule classe** (héritage simple).

---

**Q7: Ce code compile-t-il?**
```java
public interface Volant {
    void voler();
}

public class Oiseau implements Volant {
    // Pas d'implémentation
}
```

**R:** Non, **erreur de compilation**: "Oiseau is not abstract and does not override abstract method voler() in Volant".

Une classe **concrète** doit implémenter **toutes** les méthodes abstraites de l'interface.

**Correct**:
```java
public class Oiseau implements Volant {
    @Override
    public void voler() {
        System.out.println("Vole");
    }
}
```

---

**Q8: Quelle est la différence entre ces deux?**
```java
// Version 1
public interface A {
    void method();
}

// Version 2
public interface B {
    default void method() {
        System.out.println("Default");
    }
}
```

**R:**
- **Interface A**: méthode **abstraite** (pas d'implémentation), les classes doivent l'implémenter
- **Interface B**: **default method** (avec implémentation), les classes peuvent l'utiliser ou l'override

```java
class Test1 implements A {
    @Override
    public void method() { }  // Obligatoire
}

class Test2 implements B {
    // Pas besoin d'override, hérite de la default method
}
```

---

**Q9: Comment résoudre ce conflit?**
```java
public interface A {
    default void method() {
        System.out.println("A");
    }
}

public interface B {
    default void method() {
        System.out.println("B");
    }
}

public class C implements A, B {
    // ?
}
```

**R:** **Erreur de compilation** si on ne résout pas le conflit.

**Solutions**:
```java
public class C implements A, B {
    @Override
    public void method() {
        A.super.method();  // Appelle la version de A
        // OU
        B.super.method();  // Appelle la version de B
        // OU
        System.out.println("C");  // Propre implémentation
    }
}
```

---

**Q10: Les static methods d'interface sont-elles héritées?**
```java
public interface Calculateur {
    static int additionner(int a, int b) {
        return a + b;
    }
}

public class MaClasse implements Calculateur {
    public void test() {
        int result = additionner(5, 3);  // ?
    }
}
```

**R:** Non, **erreur de compilation**: "cannot find symbol: method additionner".

Les **static methods** d'interface ne sont **pas héritées**. Elles doivent être appelées via le nom de l'interface:

```java
int result = Calculateur.additionner(5, 3);  // OK
```

---

## Questions sur les Enums

**Q11: Que retourne cette méthode?**
```java
public enum Jour {
    LUNDI, MARDI, MERCREDI
}

Jour jour = Jour.MARDI;
System.out.println(jour.ordinal());
```

**R:** `1`

`ordinal()` retourne la **position** (0-based):
- LUNDI = 0
- MARDI = 1
- MERCREDI = 2

---

**Q12: Ce code compile-t-il?**
```java
public enum Couleur {
    ROUGE, VERT, BLEU;
    
    private int code;
}
```

**R:** Non, **erreur de compilation**: "missing method body, or declare abstract".

Si on déclare un field, on doit fournir un **constructor**.

**Correct**:
```java
public enum Couleur {
    ROUGE(1), VERT(2), BLEU(3);
    
    private int code;
    
    Couleur(int code) {
        this.code = code;
    }
    
    public int getCode() {
        return code;
    }
}
```

---

**Q13: Ce code compile-t-il?**
```java
public enum Jour {
    LUNDI, MARDI;
    
    public Jour() {
        System.out.println("Constructor");
    }
}
```

**R:** Non, **erreur de compilation**: "modifier public not allowed here".

Le constructor d'un enum doit être **private** (ou package-private par défaut).

**Correct**:
```java
private Jour() {  // ou sans modifier
    System.out.println("Constructor");
}
```

---

**Q14: Que s'affiche-t-il?**
```java
public enum Jour {
    LUNDI, MARDI, MERCREDI
}

for (Jour j : Jour.values()) {
    System.out.println(j);
}
```

**R:**
```
LUNDI
MARDI
MERCREDI
```

`values()` retourne un **array** de toutes les constantes enum.

---

**Q15: Que se passe-t-il?**
```java
Jour jour = Jour.valueOf("LUNDI");    // ?
Jour jour2 = Jour.valueOf("lundi");   // ?
```

**R:**
```java
jour   // OK: LUNDI
jour2  // IllegalArgumentException (case-sensitive)
```

`valueOf()` est **case-sensitive** et lance une exception si la valeur n'existe pas.

---

**Q16: Ce code compile-t-il?**
```java
public enum Operation {
    ADDITION {
        public int calculer(int a, int b) {
            return a + b;
        }
    };
    
    public abstract int calculer(int a, int b);
}
```

**R:** Non, **erreur de compilation**: "enum types cannot have abstract methods".

Si un enum a une **méthode abstraite**, **toutes** les constantes doivent l'implémenter.

**Correct**:
```java
public enum Operation {
    ADDITION {
        public int calculer(int a, int b) {
            return a + b;
        }
    },
    SOUSTRACTION {
        public int calculer(int a, int b) {
            return a - b;
        }
    };
    
    public abstract int calculer(int a, int b);
}
```

---

**Q17: Peut-on créer un enum avec new?**
```java
Jour jour = new Jour();
```

**R:** Non, **erreur de compilation**: "enum types may not be instantiated".

Les enums **ne peuvent pas** être instantiés avec `new`. On utilise les constantes prédéfinies.

---

**Q18: Quelle est la différence?**
```java
Jour jour = Jour.LUNDI;
System.out.println(jour.name());
System.out.println(jour.toString());
```

**R:** Par défaut, **aucune différence**. Les deux affichent `"LUNDI"`.

Mais `toString()` peut être **overridden**, pas `name()`:
```java
public enum Jour {
    LUNDI, MARDI;
    
    @Override
    public String toString() {
        return "Jour: " + name();
    }
}

Jour j = Jour.LUNDI;
System.out.println(j.name());      // "LUNDI"
System.out.println(j.toString());  // "Jour: LUNDI"
```

---

## Questions sur les Sealed Classes

**Q19: Ce code compile-t-il? (Java 17+)**
```java
public sealed class Animal permits Chien, Chat {
}

public class Chien extends Animal { }
public class Chat extends Animal { }
```

**R:** Non, **erreur de compilation**: "class Chien must be declared either final, sealed, or non-sealed".

Les sous-classes d'une sealed class doivent être **final**, **sealed**, ou **non-sealed**.

**Correct**:
```java
public final class Chien extends Animal { }
public final class Chat extends Animal { }
```

---

**Q20: Quelle est la différence entre ces trois?**
```java
public sealed class A permits B, C, D { }

public final class B extends A { }
public sealed class C extends A permits E { }
public non-sealed class D extends A { }
```

**R:**
- **B (final)**: ne peut **pas** être étendue
- **C (sealed)**: contrôle ses propres sous-classes (doit spécifier `permits`)
- **D (non-sealed)**: **ouvre** l'héritage (n'importe qui peut l'étendre)

```java
// public class F extends B { }  // ERREUR: B est final
public class E extends C { }     // OK si permis par C
public class F extends D { }     // OK: D est non-sealed
```

---

**Q21: Pourquoi utiliser sealed classes?**

**R:** **Avantages**:
1. **Contrôle de la hiérarchie**: limite les sous-types possibles
2. **Pattern matching exhaustif**: le compiler sait tous les types possibles
3. **Documentation**: les sous-types permis sont explicites
4. **Sécurité**: empêche l'extension non désirée

**Exemple**:
```java
public sealed interface Resultat permits Succes, Erreur { }

public record Succes(String data) implements Resultat { }
public record Erreur(String message) implements Resultat { }

// Pattern matching exhaustif (pas besoin de default)
public static void traiter(Resultat r) {
    switch (r) {
        case Succes s -> System.out.println(s.data());
        case Erreur e -> System.out.println(e.message());
    }
}
```

---

## Questions sur les Records

**Q22: Que génère automatiquement ce record?**
```java
public record Point(int x, int y) { }
```

**R:** Génère automatiquement:
1. **Constructor**: `public Point(int x, int y)`
2. **Getters**: `x()` et `y()` (pas `getX()`)
3. **equals()**: comparaison par valeur
4. **hashCode()**: basé sur les valeurs
5. **toString()**: format `Point[x=3, y=4]`
6. Tous les fields sont **private final**

---

**Q23: Ce code compile-t-il?**
```java
public record Point(int x, int y) {
    private int z;
}
```

**R:** Non, **erreur de compilation**: "record cannot declare instance fields".

Un record ne peut **pas** déclarer d'**instance variables** en dehors du header.

**Autorisé** (static variables):
```java
public record Point(int x, int y) {
    private static int compteur;  // OK: static
}
```

---

**Q24: Comment valider les données dans un record?**
```java
public record Point(int x, int y) {
    // ?
}
```

**R:** Utiliser un **compact constructor**:
```java
public record Point(int x, int y) {
    public Point {  // Compact constructor
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("Coordonnées négatives");
        }
    }
}
```

---

**Q25: Ce record est-il immuable?**
```java
public record Personne(String nom, List<String> emails) { }

List<String> liste = new ArrayList<>();
liste.add("a@mail.com");
Personne p = new Personne("Alice", liste);
liste.add("b@mail.com");  // ?
```

**R:** Non, **pas complètement immuable**.

Le problème: la liste externe peut être modifiée après création.

**Solution** (copie défensive):
```java
public record Personne(String nom, List<String> emails) {
    public Personne {
        emails = List.copyOf(emails);  // Copie immuable
    }
}
```

---

**Q26: Ce code compile-t-il?**
```java
public record Point(int x, int y) {
    public void setX(int x) {
        this.x = x;
    }
}
```

**R:** Non, **erreur de compilation**: "cannot assign a value to final variable x".

Les fields d'un record sont **final** (immuables). On ne peut pas créer de setters.

---

**Q27: Peut-on étendre un record?**
```java
public record Point(int x, int y) { }
public record Point3D(int x, int y, int z) extends Point { }
```

**R:** Non, **erreur de compilation**: "no extends clause allowed for record".

Les records sont **implicitly final** et ne peuvent **pas** être étendus (ni étendre d'autres classes).

Mais ils peuvent **implémenter des interfaces**:
```java
public record Point(int x, int y) implements Comparable<Point> {
    @Override
    public int compareTo(Point other) {
        return Integer.compare(this.x, other.x);
    }
}
```

---

**Q28: Quelle est la différence entre ces getters?**
```java
public record Personne(String nom) {
    public String nom() {       // ?
        return nom;
    }
    
    public String getNom() {    // ?
        return nom;
    }
}
```

**R:**
- `nom()`: **Getter généré** automatiquement par le record
- `getNom()`: **Méthode custom** additionnelle

Les records génèrent des getters **sans préfixe** "get" (style moderne).

---

## Questions sur les Nested Classes

**Q29: Quelle est la différence entre inner class et static nested class?**
```java
public class Exterieure {
    private int x = 10;
    
    // Inner class
    public class Inner {
        public void method() {
            System.out.println(x);  // ?
        }
    }
    
    // Static nested class
    public static class Nested {
        public void method() {
            // System.out.println(x);  // ?
        }
    }
}
```

**R:**
- **Inner class**: peut accéder à `x` (membres d'instance de la classe externe)
- **Static nested class**: **ne peut pas** accéder à `x` (seulement aux membres static)

---

**Q30: Comment créer une inner class depuis l'extérieur?**
```java
public class Exterieure {
    public class Inner { }
}

// Création ?
```

**R:** Nécessite une **instance** de la classe extérieure:
```java
Exterieure ext = new Exterieure();
Exterieure.Inner inner = ext.new Inner();  // Syntaxe spéciale
```

Pour une **static nested class**:
```java
Exterieure.Nested nested = new Exterieure.Nested();  // Pas besoin d'instance
```

---

**Q31: Ce code compile-t-il?**
```java
public class Exterieure {
    public class Inner {
        public static void method() {
            System.out.println("Hello");
        }
    }
}
```

**R:** Non, **erreur de compilation**: "illegal static declaration in inner class".

Une **inner class** (non-static) ne peut **pas** avoir de membres **static** (sauf constantes).

**Correct** (avec static nested):
```java
public static class Nested {
    public static void method() {  // OK
        System.out.println("Hello");
    }
}
```

---

**Q32: À quoi peuvent accéder les local classes?**
```java
public class Example {
    private int x = 10;
    
    public void method() {
        int y = 20;
        final int z = 30;
        
        class Local {
            public void afficher() {
                System.out.println(x);  // ?
                System.out.println(y);  // ?
                System.out.println(z);  // ?
            }
        }
    }
}
```

**R:** Une **local class** peut accéder à:
- ✅ `x`: membres de la classe extérieure
- ✅ `y`: variables locales **effectively final** (jamais modifiées)
- ✅ `z`: variables locales **final**

Si `y` était modifié après sa déclaration, erreur de compilation.

---

**Q33: Quelle est la syntaxe d'une anonymous class?**
```java
public interface Calculateur {
    int calculer(int a, int b);
}

// Création ?
```

**R:**
```java
Calculateur calc = new Calculateur() {
    @Override
    public int calculer(int a, int b) {
        return a + b;
    }
};

int result = calc.calculer(5, 3);  // 8
```

Syntaxe: `new TypeOuInterface() { implémentation }`

---

**Q34: Peut-on donner un nom à une anonymous class?**
```java
Runnable r = new Runnable MyRunnable() {
    @Override
    public void run() { }
};
```

**R:** Non, **erreur de compilation**.

Une **anonymous class** n'a **pas de nom** par définition. C'est pour ça qu'elle s'appelle "anonyme".

---

## Questions sur le Polymorphisme

**Q35: Que s'affiche-t-il?**
```java
public class Animal {
    public void manger() {
        System.out.println("Animal mange");
    }
}

public class Chien extends Animal {
    @Override
    public void manger() {
        System.out.println("Chien mange");
    }
    
    public void aboyer() {
        System.out.println("Woof!");
    }
}

Animal a = new Chien();
a.manger();
a.aboyer();
```

**R:**
```java
a.manger();  // "Chien mange" (polymorphisme)
a.aboyer();  // ERREUR de compilation: Animal n'a pas aboyer()
```

La méthode appelée dépend du **object type** (Chien), mais la **compilation** vérifie le **reference type** (Animal).

---

**Q36: Comment appeler aboyer()?**
```java
Animal a = new Chien();
// a.aboyer();  // Erreur

// Solution ?
```

**R:** **Cast** vers le type réel:
```java
((Chien)a).aboyer();  // OK: "Woof!"

// Ou avec vérification
if (a instanceof Chien chien) {  // Pattern matching (Java 16+)
    chien.aboyer();
}
```

---

**Q37: Que se passe-t-il?**
```java
Animal a = new Chat();
Chien c = (Chien)a;
```

**R:** **ClassCastException** à l'exécution.

L'objet réel est un `Chat`, on ne peut pas le caster en `Chien`.

**Solution** (vérifier avant):
```java
if (a instanceof Chien) {
    Chien c = (Chien)a;
} else {
    System.out.println("Pas un chien");
}
```

---

**Q38: Quelle méthode est appelée?**
```java
public class Parent {
    public static void method() {
        System.out.println("Parent");
    }
}

public class Enfant extends Parent {
    public static void method() {
        System.out.println("Enfant");
    }
}

Parent p = new Enfant();
p.method();
```

**R:** `"Parent"`

Les méthodes **static** ne sont **pas polymorphiques**. La méthode appelée dépend du **reference type**, pas de l'object type.

---

**Q39: Ce code compile-t-il?**
```java
Object obj = "Hello";
String s = obj;
```

**R:** Non, **erreur de compilation**: "incompatible types: Object cannot be converted to String".

Même si l'objet est réellement un String, le **reference type** est `Object`. Un **cast** est nécessaire pour le downcasting.

**Correct**:
```java
String s = (String)obj;  // OK
```

---

**Q40: Quelle est la différence?**
```java
// Version 1
Animal a = new Chien();
Chien c = (Chien)a;

// Version 2
Animal a = new Chien();
if (a instanceof Chien c) {
    // Utiliser c
}
```

**R:**
- **Version 1**: Cast sans vérification (risque de ClassCastException)
- **Version 2**: **Pattern matching** (Java 16+) - vérifie et caste en une seule ligne, plus sûr

---

## Questions Pièges

**Q41: Combien de méthodes abstraites cette interface a-t-elle?**
```java
@FunctionalInterface
public interface Calculateur {
    int calculer(int a, int b);
    
    default void afficher() {
        System.out.println("Calculateur");
    }
    
    static void log() {
        System.out.println("Log");
    }
}
```

**R:** **1 seule** méthode abstraite: `calculer()`.

Les **default** et **static** methods ne comptent **pas** pour `@FunctionalInterface` (qui exige exactement 1 méthode abstraite).

---

**Q42: Ce code compile-t-il?**
```java
@FunctionalInterface
public interface Invalid {
    void method1();
    void method2();
}
```

**R:** Non, **erreur de compilation**: "Invalid is not a functional interface".

Une **functional interface** doit avoir **exactement 1** méthode abstraite.

---

**Q43: Que retourne cette expression?**
```java
public enum Jour {
    LUNDI, MARDI, MERCREDI
}

Jour[] jours = Jour.values();
System.out.println(jours.length);
```

**R:** `3`

`values()` retourne un **array** contenant toutes les constantes enum.

---

**Q44: Ce code compile-t-il?**
```java
public interface A {
    default void method() {
        System.out.println("A");
    }
}

public interface B extends A {
    default void method() {
        System.out.println("B");
    }
}
```

**R:** Oui, compile.

Une interface peut **override** une default method héritée d'une autre interface.

---

**Q45: Quelle est la valeur de x après ces lignes?**
```java
public interface Config {
    int MAX = 100;
}

Config.MAX = 200;
```

**R:** **Erreur de compilation**: "cannot assign a value to final variable MAX".

Les variables d'interface sont **implicitly final** (constantes), elles ne peuvent pas être modifiées.

---

**Q46: Ce record peut-il être modifié?**
```java
public record Point(int x, int y) { }

Point p = new Point(3, 4);
```

**R:** Non, les records sont **immuables**.

On ne peut pas modifier `x` ou `y`. Pour "modifier", on doit créer un **nouveau** Point:
```java
Point p2 = new Point(p.x() + 1, p.y());  // Nouveau point (4, 4)
```

---

**Q47: Que s'affiche-t-il?**
```java
public class Exterieure {
    private int x = 10;
    
    public void method() {
        int x = 20;
        
        class Local {
            public void afficher() {
                System.out.println(x);
            }
        }
        
        new Local().afficher();
    }
}

new Exterieure().method();
```

**R:** `20`

La local class accède à la variable **locale** `x` (20), pas à l'instance variable.

Pour accéder à l'instance variable:
```java
System.out.println(Exterieure.this.x);  // 10
```

---

**Q48: Ce code compile-t-il?**
```java
public sealed class Animal { }

public final class Chien extends Animal { }
```

**R:** Non, **erreur de compilation**: "sealed class must have permits clause".

Une sealed class doit spécifier ses sous-classes avec `permits`.

**Correct**:
```java
public sealed class Animal permits Chien { }
public final class Chien extends Animal { }
```

---

**Q49: Combien d'interfaces une classe peut-elle implémenter?**
```java
public class C implements A, B, C, D, E { }
```

**R:** **Illimité** (autant qu'on veut).

Une classe peut implémenter **plusieurs interfaces** (pas de limite), mais ne peut étendre qu'**une seule classe**.

---

**Q50: Que retourne instanceof pour null?**
```java
String s = null;
System.out.println(s instanceof String);
System.out.println(s instanceof Object);
```

**R:**
```java
false
false
```

`null` n'est instance d'**aucun type**, donc `instanceof` retourne toujours `false` pour `null`.

---

**Q51: Ce code compile-t-il?**
```java
public enum Saison {
    PRINTEMPS, ETE, AUTOMNE, HIVER
}

Saison s = Saison.PRINTEMPS;
switch (s) {
    case Saison.PRINTEMPS:
        System.out.println("Printemps");
        break;
}
```

**R:** Non, **erreur de compilation**: "an enum switch case label must be the unqualified name of an enumeration constant".

Dans un `switch` sur enum, utiliser le **nom simple** (sans le type):

**Correct**:
```java
switch (s) {
    case PRINTEMPS:  // Pas Saison.PRINTEMPS
        System.out.println("Printemps");
        break;
}
```

---

**Q52: Quelle est la différence?**
```java
// Version 1
List<String> list = new ArrayList<>();

// Version 2
ArrayList<String> list = new ArrayList<>();
```

**R:**
- **Version 1**: Type de référence = **interface** (`List`) - plus flexible
- **Version 2**: Type de référence = **classe concrète** (`ArrayList`) - moins flexible

**Bonne pratique**: Utiliser l'interface comme type de référence (Version 1) pour le polymorphisme.

```java
List<String> list = new ArrayList<>();
// Plus tard, facile de changer l'implémentation:
list = new LinkedList<>();  // OK avec Version 1
```

---

**Q53: Ce record override-t-il correctement equals()?**
```java
public record Point(int x, int y) {
    @Override
    public boolean equals(Point other) {
        return this.x == other.x && this.y == other.y;
    }
}
```

**R:** Non, ce n'est **pas un override**.

La signature correcte d'`equals()` est `equals(Object)`, pas `equals(Point)`. C'est un **overload**, pas un override.

Le record génère automatiquement le bon `equals(Object)`, donc cette méthode custom crée juste une surcharge inutile.

---

**Q54: Combien de fois le constructor enum est-il appelé?**
```java
public enum Couleur {
    ROUGE, VERT, BLEU;
    
    private Couleur() {
        System.out.println("Constructor");
    }
}

public static void main(String[] args) {
    Couleur c1 = Couleur.ROUGE;
    Couleur c2 = Couleur.ROUGE;
    Couleur c3 = Couleur.VERT;
}
```

**R:** **3 fois** (une fois par constante enum).

Les constructors enum sont appelés **une seule fois** lors du chargement de la classe (quand les constantes sont créées), pas à chaque utilisation.

Output:
```
Constructor
Constructor
Constructor
```

---

**Q55: Ce code est-il valide?**
```java
public interface A {
    private void helper() {
        System.out.println("Helper");
    }
}

public class B implements A {
    public void test() {
        helper();  // ?
    }
}
```

**R:** Non, **erreur de compilation**: "cannot find symbol: method helper()".

Les **private methods** d'interface ne sont **pas héritées** par les classes implémentantes. Elles sont uniquement pour usage interne (par les default methods de l'interface).

---