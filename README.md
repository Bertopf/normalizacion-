# 📚 Sistema de Gestión de Clases

Este proyecto modela un sistema académico donde se gestionan **estudiantes**, **clases** y **cursos**.  

## 🗂️ Tablas


<img width="861" height="530" alt="tablas_excel" src="https://github.com/user-attachments/assets/51b1b807-afb1-4007-9269-d83fa172bbe2" />


### 1. `ESTUDIANTES`
| Columna       | Tipo   | Descripción                       |
|---------------|--------|-----------------------------------|
| `id_student`  | INT (PK) | Identificador único del estudiante |
| `name_student`| STRING | Nombre del estudiante             |
| `class_room`  | STRING (FK) | Código de la clase a la que pertenece |

---

### 2. `CURSOS`
| Columna       | Tipo   | Descripción                       |
|---------------|--------|-----------------------------------|
| `id_course`   | INT (PK) | Identificador único del curso     |
| `course`      | STRING | Nombre del curso                  |
| `class_room`  | STRING (FK) | Clase en la que se imparte el curso |

---

### 3. `CLASES`
| Columna                | Tipo   | Descripción                        |
|-------------------------|--------|------------------------------------|
| `class_room`            | STRING (PK) | Identificador de la clase (ej: A101) |
| `classroom_description` | STRING | Descripción de la clase            |

---

## 🔑 Relaciones

- **`ESTUDIANTES.class_room` → `CLASES.class_room`**  
  Un estudiante pertenece a **una clase** (N:1).  

- **`CURSOS.class_room` → `CLASES.class_room`**  
  Un curso se imparte en **una clase** (N:1).  

- Entre **ESTUDIANTES y CURSOS** existe una relación **N:M**:  
  - Un estudiante puede cursar **varios cursos**.  
  - Un curso puede ser cursado por **varios estudiantes**.  

---

## 📊 Diagramas

### 🔹 Diagrama Entidad-Relación (Chen)

<img width="749" height="586" alt="diagrama_chen" src="https://github.com/user-attachments/assets/d70f6caf-8b65-4009-99c9-6a40709fa567" />

### 🔹 Diagrama Lógico (Patas de Gallo)

<img width="326" height="522" alt="diagrama_patas_de_gallo" src="https://github.com/user-attachments/assets/5ba506a0-011c-4e1e-b3ca-df9aec7b6005" />

---

## 📑 Ejemplo de Datos

### Tabla `ESTUDIANTES`
| id_student | name_student   | class_room |
|------------|----------------|------------|
| 1          | Ana Martínez   | A101       |
| 2          | Luis Fernández | A102       |
| 3          | Carla Gómez    | A101       |

### Tabla `CURSOS`
| id_course | course       | class_room |
|-----------|-------------|------------|
| 1         | HTML        | A101       |
| 2         | CSS         | A101       |
| 3         | JavaScript  | A101       |

### Tabla `CLASES`
| class_room | classroom_description |
|------------|------------------------|
| A101       | Web Frontend           |
| A102       | Web Backend            |
| A103       | Desarrollo Mobile      |

---

## 📌 Notas

- La relación N:M entre estudiantes y cursos podría implementarse con una tabla intermedia `student_course`:
  ```sql
  CREATE TABLE student_course (
      id_student INT,
      id_course INT,
      PRIMARY KEY (id_student, id_course),
      FOREIGN KEY (id_student) REFERENCES estudiantes(id_student),
      FOREIGN KEY (id_course) REFERENCES cursos(id_course)
  );

