# Guia de Estudos Python 42 — Fundamentos e OOP

## Objetivo
Este documento organiza os principais conceitos estudados até agora nas listas iniciais de Python da 42, com foco especial em orientação a objetos.

---

## Visão geral das listas estudadas

### Lista 00 — Fundamentos
Principais conceitos:
- variáveis
- tipos básicos (`str`, `int`, `float`, `bool`)
- `print()`
- `input()`
- funções
- parâmetros
- `if / else`
- `for`
- `range()`
- recursão
- type hints básicos

### Lista 01 — Orientação a Objetos
Principais conceitos:
- estrutura de programa com `if __name__ == "__main__":`
- classe
- objeto
- atributo
- método
- `self`
- `__init__`
- encapsulamento
- getters e setters
- herança
- `super()`
- override de método
- `@staticmethod`
- `@classmethod`
- classe aninhada
- função externa que trabalha com objetos

---

# Fase 1 — Base conceitual

## Aula 1 — Classe, objeto, atributo, método, `self` e `__init__`

### 1. Classe
Classe é um **molde**.

Exemplo:
```python
class Plant:
    pass
```

A classe define a estrutura do que um objeto daquele tipo pode ter e fazer.

---

### 2. Objeto
Objeto é uma **instância concreta** criada a partir da classe.

Exemplo:
```python
rose = Plant()
```

Aqui:
- `Plant` é a classe
- `rose` é o objeto

---

### 3. Atributo
Atributo é um **dado guardado dentro do objeto**.

Exemplo:
```python
rose.name = "Rose"
rose.height = 25.0
rose.age_days = 30
```

Aqui os atributos são:
- `name`
- `height`
- `age_days`

---

### 4. Método
Método é uma **função dentro da classe**.

Exemplo:
```python
class Plant:
    def show(self):
        print("hello")
```

`show()` é um método.

---

### 5. `self`
`self` representa o **objeto atual**.

Exemplo:
```python
class Plant:
    def show(self):
        print(self.name)
```

Se fizer:
```python
rose = Plant()
rose.name = "Rose"
rose.show()
```

A saída será:
```python
Rose
```

Porque dentro do método `show()`, o `self` é a `rose`.

---

### 6. `__init__`
`__init__` é o método que roda quando o objeto nasce.

Exemplo:
```python
class Plant:
    def __init__(self, name, height, age_days):
        self.name = name
        self.height = height
        self.age_days = age_days
```

Uso:
```python
rose = Plant("Rose", 25.0, 30)
```

Agora o objeto já nasce pronto.

---

## Resumo da Aula 1
- **classe** = molde
- **objeto** = instância concreta
- **atributo** = dado guardado no objeto
- **método** = função da classe
- **self** = objeto atual
- **__init__** = inicializa o objeto quando ele é criado

---

## Respostas refinadas do mini quiz da Aula 1

### 1. Qual a diferença entre classe e objeto?
- **classe** = molde/estrutura
- **objeto** = instância concreta criada a partir desse molde

### 2. O que é um atributo?
É um **dado guardado dentro do objeto**.

### 3. O que o `self` representa?
Representa o **objeto atual**.

### 4. Para que serve o `__init__`?
Serve para **inicializar o objeto quando ele é criado**.

### 5. Quando eu faço `rose.show()`, quem é o `self`?
O `self` é a **rose**.

---
