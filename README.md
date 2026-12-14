<p align="center">
  <img src=".github/logo.svg" width="480" alt="Animais">
</p>

# Animais

Estudo de orientação a objetos em Java modelando animais: classe abstrata `Animal` e as filhas `Dog` e `Cat`, com sobrescrita, sobrecarga, enums e validações.

## Stack

- Java

## Arquitetura

- `model/`: `Animal`, `Dog` e `Cat`
- `enums/`: cor do pelo, habitat e nível de treino
- `util/Validations.java`: validações
- `app/Main.java`: execução dos exemplos

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `javac -d out app/*.java model/*.java enums/*.java util/*.java` | compila o projeto |
| `java -cp out app.Main` | roda os exemplos |
