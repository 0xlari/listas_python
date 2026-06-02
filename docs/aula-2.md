## Aula 2 — Método, parâmetro, retorno, `print` vs `return`

### 1. Método
Método é uma função dentro da classe.

Exemplo:
```python
class Plant:
    def show(self):
        print("hello")
```

---

### 2. Parâmetro
Parâmetro é a informação que entra na função ou método.

Exemplo:
```python
def greet(name):
    print(name)
```

Dentro da classe:
```python
class Plant:
    def rename(self, new_name):
        self.name = new_name
```

Aqui:
- `self` = objeto atual
- `new_name` = parâmetro

---

### 3. Diferença entre `print` e `return`

#### `print`
Mostra algo na tela.

#### `return`
Devolve um valor para quem chamou a função.

Exemplo:
```python
def a():
    print("oi")

def b():
    return "oi"
```

- `a()` imprime
- `b()` retorna

---

### 4. Exemplo em OOP

#### Método com `print`
```python
class Plant:
    def show(self) -> None:
        print(f"{self.name}: {self.height}cm")
```

Uso:
```python
plant.show()
```

#### Método com `return`
```python
class Plant:
    def show(self) -> str:
        return f"{self.name}: {self.height}cm"
```

Uso:
```python
print(plant.show())
```

---

### 5. Regra prática
- Se o método **só exibe**, geralmente usa `print` e retorna `None`
- Se o método **devolve texto/valor**, usa `return`

---

### 6. Erros comuns

#### Erro 1
```python
def show(self) -> str:
    print("algo")
```

Aqui a assinatura diz que retorna `str`, mas a função só imprime.

#### Erro 2
```python
print(show())
```

quando `show()` já usa `print` dentro.

Isso pode mostrar o conteúdo e depois `None`.

---

## Respostas corrigidas do mini quiz da Aula 2

### 1. Qual a diferença entre `print` e `return`?
- `print` mostra na tela
- `return` devolve um valor

### 2. Se um método faz `return f"{self.name}"`, o tipo de retorno deve ser qual?
`str`

### 3. Se um método só imprime algo, o retorno ideal costuma ser qual?
`None`

### 4. Em `def grow(self, amount):`, quem é `amount`?
É um **parâmetro**.

### 5. Se `show()` já usa `print` dentro, o que pode acontecer se eu fizer `print(show())`?
Pode imprimir o conteúdo e depois mostrar `None`.

---

# Conceitos de type hints

## O que são type hints?
Type hints são anotações que indicam o tipo esperado de um valor.

Exemplos:
```python
name: str
age: int
height: float
```

Em funções:
```python
def show(self) -> None:
    ...
```

ou

```python
def show(self) -> str:
    ...
```

### Regra prática
- `-> None` = não retorna valor, só executa algo
- `-> str` = retorna texto
- `-> int` = retorna número inteiro
- `-> float` = retorna número decimal

---

# Mypy

## O que é?
`mypy` verifica se seus type hints fazem sentido.

## Instalação
```bash
python3 -m pip install mypy
```

## Uso
```bash
mypy nome_do_arquivo.py
```

Se estiver tudo certo:
```bash
Success: no issues found
```

### Correção das respostas do mini quiz da Aula 2

#### 1. Qual a diferença entre `print` e `return`?
Sua ideia estava certa. Forma mais precisa:
- `print` mostra na tela
- `return` devolve um valor para quem chamou a função

#### 2. Se um método faz `return f"{self.name}"`, o tipo de retorno deve ser qual?
Resposta correta:
- `str`

#### 3. Se um método só imprime algo, o retorno ideal costuma ser qual?
Resposta correta:
- `None`

#### 4. Em `def grow(self, amount):`, quem é `amount`?
Resposta correta:
- é um **parâmetro**

#### 5. Se `show()` já usa `print` dentro, o que pode acontecer se eu fizer `print(show())`?
Resposta correta:
- pode imprimir o conteúdo
- e depois mostrar `None`

---

