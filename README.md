# Restful-API-ishlatilish-Jakarta-EE-vs-Spring--Spring-Boot
1️⃣ REST NIMA? (Nazariy qism)

REST (Representational State Transfer) — bu web xizmatlar qurish uchun arxitektura uslubi.

REST prinsiplari

Client–Server – frontend va backend ajratilgan

Stateless – har bir request mustaqil

Cacheable – javob cache qilinishi mumkin

Uniform Interface – standart HTTP metodlardan foydalanish

Layered System – ko‘p qatlamli arxitektura

HTTP metodlari
Method	Maqsad	CRUD
GET	Ma'lumot olish	Read
POST	Yangi ma'lumot qo‘shish	Create
PUT	To‘liq yangilash	Update
PATCH	Qisman yangilash	Update
DELETE	O‘chirish	Delete
REST URL dizayni

❌ Noto‘g‘ri:

/getUsers
/deleteUser

✅ To‘g‘ri:

GET    /users
GET    /users/{id}
POST   /users
PUT    /users/{id}
DELETE /users/{id}
2️⃣ Jakarta EE (JAX-RS) bilan REST API

Jakarta EE’da REST yozish uchun JAX-RS ishlatiladi.

Asosiy annotationlar:

@Path

@GET

@POST

@PUT

@DELETE

@Produces

@Consumes

Misol (Jakarta REST API)
@Path("/users")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class UserResource {

    @GET
    public List<User> getUsers() {
        return List.of(new User(1, "Ali"));
    }

    @GET
    @Path("/{id}")
    public User getUser(@PathParam("id") int id) {
        return new User(id, "Vali");
    }

    @POST
    public Response createUser(User user) {
        return Response.status(Response.Status.CREATED)
                .entity(user)
                .build();
    }
}
Xususiyatlari:

Server kerak (Tomcat, WildFly)

Ko‘proq konfiguratsiya talab qiladi

Enterprise loyihalar uchun

3️⃣ Spring Framework bilan REST

Spring Framework — dependency injection va web ilovalar uchun kuchli framework.

Asosiy annotationlar

@RestController

@RequestMapping

@GetMapping

@PostMapping

@PathVariable

@RequestBody

@ResponseStatus

Misol (Spring REST)
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping
    public List<User> getUsers() {
        return List.of(new User(1, "Ali"));
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable int id) {
        return new User(id, "Vali");
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User createUser(@RequestBody User user) {
        return user;
    }
}
4️⃣ Spring Boot bilan REST API

Spring Boot — Spring’ning soddalashtirilgan versiyasi.

Afzalliklari:

Embedded Tomcat

Auto-configuration

Starter dependency

Kam konfiguratsiya

1️⃣ Dependency (pom.xml)
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
2️⃣ Minimal REST API (Spring Boot)
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}

Controller:

@RestController
@RequestMapping("/api/products")
public class ProductController {

    @GetMapping
    public List<String> getProducts() {
        return List.of("Laptop", "Phone");
    }
}

Ishga tushurilganda:

http://localhost:8080/api/products
5️⃣ To‘liq Amaliy CRUD (Spring Boot + JPA)
Entity
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
}
Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
}
Service
@Service
@RequiredArgsConstructor
public class StudentService {

    private final StudentRepository repository;

    public List<Student> getAll() {
        return repository.findAll();
    }

    public Student create(Student student) {
        return repository.save(student);
    }
}
Controller
@RestController
@RequestMapping("/students")
@RequiredArgsConstructor
public class StudentController {

    private final StudentService service;

    @GetMapping
    public List<Student> getAll() {
        return service.getAll();
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Student create(@RequestBody Student student) {
        return service.create(student);
    }
}
6️⃣ Jakarta vs Spring vs Spring Boot
Xususiyat	Jakarta EE	Spring	Spring Boot
Konfiguratsiya	Ko‘p	O‘rtacha	Juda kam
Embedded server	Yo‘q	Yo‘q	Bor
Microservice	Qiyin	Mumkin	Juda qulay
O‘rganish osonligi	O‘rtacha	O‘rtacha	Eng oson
7️⃣ REST API’da Muhim Tushunchalar
1️⃣ Status kodlar

200 OK

201 CREATED

400 BAD REQUEST

404 NOT FOUND

500 INTERNAL SERVER ERROR

2️⃣ Exception Handling
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<String> handle(RuntimeException e) {
        return ResponseEntity.badRequest().body(e.getMessage());
    }
}
3️⃣ Validation
public class UserDto {

    @NotBlank
    private String name;

    @Email
    private String email;
}

Controller:

public ResponseEntity<?> create(@Valid @RequestBody UserDto dto)
8️⃣ REST API Arxitekturasi (Professional loyiha)
controller
service
repository
entity
dto
exception
config
9️⃣ Production darajadagi qo‘shimchalar

Swagger (OpenAPI)

Security (JWT)

Logging

Pagination

Filtering

Docker

CI/CD

🔟 Xulosa

Agar maqsad:

Enterprise → Jakarta EE

Katta tizim → Spring

Tez, zamonaviy API → Spring Boot (eng mashhur)

Hozirgi kunda 90% Java REST API loyihalari Spring Boot bilan qilinadi.
