# 🎨 ConnectArt CRUD

A desktop CRUD in Java for the user accounts of **ConnectArt**, an imaginary platform that connects students and teachers of artistic subjects. The interface is made of `JOptionPane` dialog boxes and the data lives in a CSV file.

![ConnectArt dialogs](docs/screenshots/dialogs.png)

> The interface is in Portuguese, the original language of the project.

---

## ✨ Features

- **Register** an account as a student (*Aluno*) or teacher (*Professor*), with name, email, password and subject.
- **View** one account by email, or all of them by typing `todos`.
- **Edit** name, email, password and subject.
- **Delete** an account by email.
- **Validation:** minimum lengths, email format (regex) and duplicated emails.
- **Test data generator:** creates 100 random accounts in one command.

## 🛠️ Tech stack

Java · Swing (`JOptionPane`) · file I/O (`FileReader`, `BufferedReader`, `FileWriter`) · regular expressions · CSV storage.

## 🚀 Running it

**Requirement:** JDK 17 or newer.

```bash
git clone https://github.com/kaiquecerri/Connect-Art-CRUD
cd Connect-Art-CRUD
javac *.java
```

The accounts are stored in `accounts.csv`, which is not versioned. To start with sample data, generate it first (this overwrites any existing `accounts.csv`):

```bash
java CsvRandomGenerator
```

Then start the app:

```bash
java Main
```

Run the commands from the project folder, because the CSV is read from the current directory. A graphical desktop is required for the dialogs.

## 📁 Structure

```text
Connect-Art-CRUD/
├── Main.java               # menu and the CRUD operations
├── InputValidator.java     # input and email validation
├── CsvRandomGenerator.java # generates 100 random accounts
└── README.md
```

The `accounts.csv` file has one account per line: `name,email,password,type,subject`.

## 🎓 Academic project

Group project from the 1st semester, built for two courses:

- **Algorithms and Programming Logic**, with Prof. Lobianco.
- **Integrative Project** (*Projeto Integrador*), with Prof. Ana.

**Team:** Andrew, Luisa, Isabeli, Fabricio and Kaique.

It practices CRUD operations, file handling, loops, methods, data validation, object orientation, exception handling and regular expressions. Passwords are stored as plain text for learning purposes, so do not use real data.

## 👤 Author

**Kaique Cerri**: [GitHub](https://github.com/kaiquecerri) · [Portfolio](https://kaiquecerri.github.io/portfolio/)
