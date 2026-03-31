# Spring Autowiring - Skill 5: @Autowired Annotation

## Overview
This project demonstrates Spring Autowiring using the `@Autowired` annotation
by injecting a `Course` object into a `Student` object using annotation-based configuration.

## Technologies
- Java 11
- Spring Framework 5.3.30
- Maven

## Project Structure
```
Spring-Autowiring/
├── pom.xml
├── .gitignore
├── README.md
└── src/main/
    ├── java/com/klu/
    │   ├── Course.java      ← @Component bean
    │   ├── Student.java     ← @Component with @Autowired Course
    │   └── App.java         ← Loads context, calls display()
    └── resources/
        └── applicationContext.xml  ← component-scan config
```

## How to Run
1. Import into Spring Tool Suite: **File → Import → Maven → Existing Maven Projects**
2. Right-click `App.java` → **Run As → Java Application**

## Expected Output
```
Student ID   : 10
Student Name : Divya
Gender       : Female
Course       : Course [id=301, course=Spring Core, dateOfCompletion=25-Jan-2026]
```

## Author
[Your Name]
