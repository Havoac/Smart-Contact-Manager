# Smart Contact Manager (SCM 2.0)

Smart Contact Manager is a Spring Boot web application for managing personal contacts. It provides account registration and authentication, Google sign-in, contact image uploads, and a paginated contact view through a Thymeleaf-based interface.

This README describes the `V2.0` branch.

## Features

- **User registration and validation** with server-side form validation.
- **Secure login** using Spring Security, database-backed user authentication, and BCrypt password hashing.
- **Google OAuth2 login** through a custom authentication success handler.
- **Contact management** with contacts associated with their owning user.
- **Contact image uploads** using Cloudinary.
- **Paginated contact listing** with configurable page size, page number, sorting field, and sort direction.
- **One-time feedback messages** for actions such as registration, stored in the session and removed after display.
- **Reusable Thymeleaf layouts and fragments** for shared page elements.
- **UI styling and components** using Tailwind CSS, Flowbite, and Font Awesome.
- **Dark-mode styling** configured through Tailwind's selector-based dark mode.

## Tech Stack

| Area | Technologies |
|---|---|
| Backend | Java, Spring Boot, Spring MVC |
| Security | Spring Security, OAuth2 Client, BCrypt |
| Persistence | Spring Data JPA, Hibernate |
| Server-side UI | Thymeleaf |
| Frontend | HTML, CSS, JavaScript, Tailwind CSS 3, Flowbite 3 |
| Contact image storage | Cloudinary |
| Build tools | Maven, Node.js, npm |

The application uses Spring Data JPA and Hibernate to persist application data. Configure the database connection for your local environment using the datasource settings in the application configuration.

## Getting Started

### Prerequisites

- A JDK version compatible with the project configuration in `pom.xml`.
- Node.js and npm (required when installing frontend dependencies or rebuilding Tailwind CSS).
- Git.

The repository includes the Maven Wrapper (`mvnw` / `mvnw.cmd`), so a separate Maven installation is not required.

### 1. Clone the repository

```bash
git clone --branch V2.0 https://github.com/Havoac/Smart-Contact-Manager.git
cd Smart-Contact-Manager
```

### 2. Configure application credentials

Before starting the application, configure the values required by your local environment.

- **Database:** Set the datasource URL, username, and password in `src/main/resources/application.properties` (or in the external configuration file used by your setup).
- **Google OAuth2:** Create OAuth client credentials in the [Google Cloud Console](https://console.cloud.google.com/) and configure the client ID and client secret using the property names expected by the application.
- **Cloudinary:** Create a Cloudinary account and configure the following properties:
  - `cloudinary.cloud.name`
  - `cloudinary.api.key`
  - `cloudinary.api.secret`

Keep credentials and API secrets outside version control. The project notes use a local `secret.properties` file for sensitive values; make sure your local configuration loads that file and that it is excluded from Git. Do not commit real credentials to the repository.

### 3. Install frontend dependencies and build CSS

From the project root, install the Node.js dependencies:

```bash
npm install
```

To generate the Tailwind CSS file, run:

```bash
npx tailwindcss -i ./src/main/resources/static/css/input.css -o ./src/main/resources/static/css/output.css --watch
```

Keep this command running while developing the UI so that Tailwind can rebuild the generated `output.css` when source templates or JavaScript files change. For a one-time build, remove `--watch`.

Flowbite styles and scripts are included in the Thymeleaf templates through the Flowbite CDN. The generated Tailwind stylesheet is served from the application's static resources.

### 4. Run the application

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

On Windows:

```bat
mvnw.cmd spring-boot:run
```

When the application starts successfully, open [http://localhost:8080](http://localhost:8080) in your browser (unless a different port is configured).

## Application Flow

### Registration and persistence

1. The registration form submits to the registration endpoint handled by the page controller.
2. The controller passes the submitted user data to the `UserService` layer.
3. `UserServiceImpl` applies password encoding and uses `UserRepo` to persist the user.
4. `UserRepo`, through Spring Data JPA and Hibernate, performs the database operations.

### Authentication and authorization

Spring Security uses a custom `UserDetailsService` and `DaoAuthenticationProvider` to authenticate users stored in the database. Passwords are hashed with BCrypt. The application also supports Google OAuth2 login and resolves the signed-in user's email for application-level user lookup.

The `/user/**` area is intended for authenticated users, while registration and static resources are publicly accessible. CSRF protection is retained; forms that submit protected POST requests must include the appropriate CSRF token.

### Contact images and pagination

When a contact form includes an image, the uploaded file is received as a `MultipartFile` and sent to Cloudinary. The resulting image URL is then associated with the contact. Cloudinary transformations are used to generate contact-image URLs at the configured dimensions and crop mode.

The contact listing uses Spring Data's `Pageable` / `PageRequest` support to apply page number, page size, sorting field, and sort direction.

## Project Structure

```text
Smart-Contact-Manager/
├── .mvn/                         # Maven Wrapper configuration
├── src/
│   ├── main/
│   │   ├── java/                  # Controllers, services, repositories, entities, security
│   │   └── resources/
│   │       ├── static/             # CSS, JavaScript, and other static assets
│   │       ├── templates/          # Thymeleaf templates and fragments
│   │       └── application.properties
│   └── test/                      # Tests
├── mvnw                           # Maven Wrapper (macOS/Linux)
├── mvnw.cmd                       # Maven Wrapper (Windows)
├── package.json                   # Node.js dependencies and scripts
├── pom.xml                        # Maven dependencies and build configuration
└── tailwind.config.js              # Tailwind CSS configuration
```

## Useful References

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/index.html)
- [Spring Security Documentation](https://docs.spring.io/spring-security/reference/)
- [Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)
- [Tailwind CSS v3 Installation](https://v3.tailwindcss.com/docs/installation)
- [Flowbite Documentation](https://flowbite.com/docs/getting-started/introduction/)
- [Cloudinary Documentation](https://cloudinary.com/documentation)

## Support

For bugs or questions about this repository, open an [issue](https://github.com/Havoac/Smart-Contact-Manager/issues).
