# 🏥 Hospital Appointment System – Java RMI

A distributed hospital appointment management system built using **Java RMI**, **JDBC**, and **PostgreSQL/MySQL**.
This project demonstrates distributed system concepts such as remote method invocation, centralized services, concurrency control, and multi-client architecture.

---

## 📌 Features

* **Distributed Architecture with RMI**

    * Remote services for appointments, patients, and doctors
    * Shared serializable DTO objects
    * Multiple clients: receptionist, patient interface, admin

* **Appointment Management**

    * Book, cancel, and retrieve appointments
    * Prevent double-booking with database constraints
    * Retrieve appointments by doctor or patient

* **Database Backed**

    * PostgreSQL / MySQL compatible
    * Transaction-safe DAO layer
    * Concurrency handled via DB transactions or exclusion constraints

* **Clean Architecture**

    * DAO layer (AppointmentDao, DoctorDao, PatientDao)
    * Service layer via RMI
    * Client applications can be console or GUI (JavaFX)
    * Easily extensible to REST/gRPC

---

## 📁 Project Structure

```
hospital-rmi-system/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── dto/               # Serializable objects
│   │   │   ├── rmi/               # Remote interfaces
│   │   │   ├── server/            # DAO + service implementation + ServerMain
│   │   │   ├── client/            # Receptionist/Patient clients
│   │   │   └── util/              # Utilities
│   │   ├── resources/             # DB schema + configs
│   │   └── uml/                   # PlantUML diagrams
│   └── test/java/                 # Unit and integration tests
└── README.md
```

---

## 🛠 Technologies Used

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| Java RMI           | Remote method invocation      |
| Java 17+           | Language & JVM                |
| JDBC               | Database access               |
| PostgreSQL / MySQL | Persistent storage            |
| HikariCP           | Connection pooling            |
| JUnit 5            | Testing                       |
| PlantUML           | UML diagrams                  |
| Maven              | Build & dependency management |

---

## 🗄 Database Schema Overview

### Patients Table

```
id, first_name, last_name, email, phone, created_at
```

### Doctors Table

```
id, first_name, last_name, specialty, created_at
```

### Appointments Table

```
id, patient_id, doctor_id, start_ts, end_ts, status, notes, created_at
```

* **Conflict prevention:** PostgreSQL `EXCLUDE` constraint or application-level locking to prevent overlapping appointments.

---

## 🚀 Running the Server

1. Start the database (PostgreSQL example):

```bash
sudo service postgresql start
```

2. Run the schema:

```bash
psql -U postgres -f src/main/resources/db/schema.sql
```

3. Start the RMI server:

```bash
mvn clean package
java -cp target/hospital-rmi-system.jar server.ServerMain
```

You should see:

```
RMI Services bound. Server ready.
```

---

## 🧑‍💻 Running a Client

### Receptionist Client

```bash
java -cp target/hospital-rmi-system.jar client.receptionist.ReceptionistClient
```

### Patient Client

```bash
java -cp target/hospital-rmi-system.jar client.patient.PatientClient
```

---

## 📡 RMI Services

* `AppointmentService`
* `DoctorService`
* `PatientService`

Example usage in Java client:

```java
Registry reg = LocateRegistry.getRegistry("localhost", 1099);
AppointmentService service = (AppointmentService) reg.lookup("AppointmentService");
```

---

## 🧩 UML Diagrams

* Class Diagram: `src/main/uml/class-diagram.puml`
* Booking Appointment Sequence: `src/main/uml/sequence-book-appointment.puml`

Render using [PlantUML](https://plantuml.com/).

---

## 🔐 Concurrency & Data Integrity

* Appointment booking uses **DB-level locks** or PostgreSQL exclusion constraints.
* DAO methods wrapped in **transactions**.
* RMI service methods can use `synchronized` for added safety.

---

## 📈 Future Improvements

* Replace RMI with **REST** or **gRPC** for better scalability
* Add caching layer (Redis)
* Add authentication / JWT tokens
* JavaFX GUI clients
* Deploy with Docker Compose (DB + Server + Client)
* Logging & monitoring

---

## 👨‍💻 Authors

* Omar Belfeki / Aziz Mazghouni
* University of Sfax

---

## 📄 License

MIT License
