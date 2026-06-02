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

---

# Organização recomendada no GitHub

## Estrutura de pastas sugerida
```text
python-42/
├── README.md
├── lista00/
│   ├── ex0/
│   ├── ex1/
│   ├── ex2/
│   ├── ex3/
│   ├── ex4/
│   ├── ex5/
│   ├── ex6/
│   └── ex7/
├── lista01/
│   ├── ex0/
│   ├── ex1/
│   ├── ex2/
│   ├── ex3/
│   ├── ex4/
│   ├── ex5/
│   └── ex6/
└── docs/
    └── guia-estudos-python-42.md
```

---

## Sugestão de README.md
Você pode colocar algo assim:

```markdown
# Python 42

Repositório com exercícios e estudos de Python desenvolvidos durante minha formação na 42.

## Estrutura
- `lista00/`: fundamentos de Python
- `lista01/`: orientação a objetos

## Apoio de estudo
Na pasta `docs/` estão meus resumos e guias de revisão dos conceitos.
```

---

# Como estudar daqui para frente

## Próxima ordem sugerida
1. Encapsulamento
2. Getters e setters
3. Atributos protegidos (`_atributo`)
4. Herança
5. `super()`
6. Override de método
7. `@staticmethod`
8. `@classmethod`
9. Classe aninhada
10. Revisão oral

---

# Dicas práticas de estudo

## 1. Sempre responda estas perguntas ao olhar um exercício
- O que entra?
- O que sai?
- Precisa de conta?
- Precisa de condição?
- Precisa de repetição?
- Precisa criar classe?
- Precisa retornar ou imprimir?

## 2. Ao olhar um código OOP, pergunte:
- Qual é a classe?
- Quais são os objetos?
- Quais são os atributos?
- Quais são os métodos?
- Quem é o `self`?
- O que o `__init__` faz?

## 3. Ao revisar seu próprio código
- o nome dos atributos está coerente?
- o método imprime ou retorna?
- o type hint bate com o que a função faz?
- estou acessando o objeto certo?
- a lógica bate com o subject?

---

# Próximo conteúdo do guia
Próxima aula a adicionar:
- Encapsulamento
- Getters e setters
- Protected `_atributo`


---

## Aula 3 — Encapsulamento, getters, setters e `_atributo`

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

### 1. O que é encapsulamento
Encapsulamento é **proteger os dados do objeto** e controlar como eles são acessados ou alterados.

Em vez de deixar qualquer parte do programa mexer direto em tudo, você cria caminhos controlados.

#### Sem encapsulamento
```python
plant.height = -10
```

#### Com encapsulamento
```python
plant.set_height(-10)
```

Agora o método decide:
- aceita?
- rejeita?
- mostra erro?

---

### 2. O que `_atributo` quer dizer
Quando você escreve:

```python
self._height
self._age
```

o `_` indica:

**“esse atributo é interno/protegido e o ideal é não mexer nele diretamente fora da classe”**

Isso é uma convenção de Python. Não é uma trava absoluta, mas é uma regra de organização importante.

---

### 3. Getter
Getter é um método que **devolve** o valor de um atributo protegido.

Exemplo:
```python
def get_height(self) -> float:
    return self._height
```

Uso:
```python
print(plant.get_height())
```

---

### 4. Setter
Setter é um método que **tenta alterar** o valor de um atributo protegido, aplicando regra ou validação.

Exemplo:
```python
def set_height(self, height: float) -> None:
    if height < 0:
        print("Height can't be negative")
    else:
        self._height = height
```

Uso:
```python
plant.set_height(20.0)
```

---

### 5. Por que usar getter e setter?
Porque eles permitem:
- validar dados
- impedir valores inválidos
- proteger o objeto
- controlar o comportamento da classe

---

### 6. Exemplo completo simples
```python
class Plant:
    def __init__(self, height: float) -> None:
        self._height = height

    def get_height(self) -> float:
        return self._height

    def set_height(self, height: float) -> None:
        if height < 0:
            print("Height can't be negative")
        else:
            self._height = height
```

---

### 7. Ligando com a lista 01
No ex4 da lista 01, o subject pede exatamente:
- proteger os dados
- usar `_height` e `_age`
- criar `set_height()`, `set_age()`
- criar `get_height()`, `get_age()`
- impedir valores negativos

Então essa aula é a teoria por trás daquele exercício.

---

### 8. Diferença entre atributo normal e protegido

#### Atributo normal
```python
self.height = 20.0
```

#### Atributo protegido
```python
self._height = 20.0
```

No segundo caso, a mensagem é:
- “isso é interno da classe”
- “o ideal é acessar ou alterar por método”

---

### 9. Erros comuns

#### Erro 1 — misturar nomes
Exemplo:
- no `__init__` usar `self._height`
- no `show()` tentar usar `self.height`

Se você escolheu atributo protegido, precisa manter consistência.

#### Erro 2 — setter sem validação
Exemplo ruim:
```python
def set_height(self, height: float) -> None:
    self._height = height
```

Assim ele deixa passar valor inválido.

#### Erro 3 — mexer direto no atributo protegido fora da classe
```python
plant._height = -5
```

Funciona em Python, mas vai contra a organização da classe.

---

### Resumo da Aula 3
- **encapsulamento** = proteger dados
- **`_atributo`** = convenção de atributo protegido
- **getter** = devolve valor
- **setter** = altera valor com controle
- isso evita dados inválidos

---

### Mini quiz 3

1. O que é encapsulamento?  
2. O que o `_` em `_height` quer indicar?  
3. Para que serve um getter?  
4. Para que serve um setter?  
5. Por que `set_height(-10)` é melhor do que mexer direto em `_height`?  

---

## Próximo conteúdo do guia
Próxima aula a adicionar:
- Herança
- `super()`
- Override de método


---

## Aula 4 — Herança, `super()` e override de método

### Correção das respostas do mini quiz da Aula 3

#### 1. O que é encapsulamento?
Sua resposta:
> Serve para proteger informações

Está certa na ideia. Forma mais precisa:
- encapsulamento é **proteger os dados do objeto e controlar como eles são acessados ou alterados**

#### 2. O que o `_` em `_height` quer indicar?
Sua resposta:
> Indica que esse atributo esta protegido que so deve ser alterado direto na class

A ideia principal está boa. Forma mais precisa:
- indica que o atributo é **protegido/interno**
- o ideal é **não mexer direto fora da classe**
- o correto costuma ser acessar por métodos como getter e setter

#### 3. Para que serve um getter?
Sua resposta:
> Para retornar de forma protefida

Boa ideia. Forma mais precisa:
- getter serve para **devolver o valor de um atributo protegido de forma controlada**

#### 4. Para que serve um setter?
Sua resposta:
> Serve para alterar de forma segura

Certo.

#### 5. Por que `set_height(-10)` é melhor do que mexer direto em `_height`?
Sua resposta:
> Pq ele altera somente o que esta pedindo entao nao corre risco de alterar mais nada

A ideia de segurança está certa, mas a resposta mais precisa é:
- porque o setter pode **validar o valor antes de alterar**
- assim ele pode impedir valores inválidos, como altura negativa

---

### 1. O que é herança
Herança é quando uma classe nova **reaproveita** atributos e métodos de uma classe já existente.

Exemplo:
```python
class Plant:
    pass

class Flower(Plant):
    pass
```

Aqui:
- `Plant` é a classe mãe
- `Flower` é a classe filha

A `Flower` herda o que existe em `Plant`.

---

### 2. Por que usar herança
Porque evita repetir código.

Sem herança, você teria que reescrever em cada classe:
- `name`
- `height`
- `age_days`
- `show()`

Com herança, você coloca isso em `Plant` e as classes filhas reutilizam.

---

### 3. Classe mãe e classe filha

#### Classe mãe
É a classe base, com o que é comum.

Exemplo:
```python
class Plant:
    def __init__(self, name, height, age_days):
        self.name = name
        self.height = height
        self.age_days = age_days
```

#### Classe filha
É a classe especializada.

Exemplo:
```python
class Flower(Plant):
    pass
```

A filha já recebe os comportamentos e dados da mãe.

---

### 4. O que é `super()`
`super()` serve para chamar comportamento da classe mãe dentro da classe filha.

Exemplo:
```python
class Flower(Plant):
    def __init__(self, name, height, age_days, color):
        super().__init__(name, height, age_days)
        self.color = color
```

Aqui:
- `super().__init__(...)` monta a parte comum da planta
- depois a filha acrescenta o que só ela tem (`color`)

---

### 5. Por que `super()` é importante
Porque evita repetir código.

Sem `super()`:
- você teria que reescrever a inicialização de `name`, `height` e `age_days`

Com `super()`:
- você reutiliza a lógica da mãe

---

### 6. O que é override
Override é quando a classe filha **sobrescreve** um método da mãe.

Exemplo:
```python
class Plant:
    def show(self) -> str:
        return "plant"
```

```python
class Flower(Plant):
    def show(self) -> str:
        return "flower"
```

Aqui `Flower.show()` substitui `Plant.show()`.

---

### 7. Override com reaproveitamento
Muitas vezes a filha não quer jogar fora tudo da mãe. Ela quer:
- usar a parte comum
- e acrescentar detalhes próprios

Exemplo:
```python
class Flower(Plant):
    def show(self) -> str:
        return f"{super().show()}\nColor: red"
```

Aqui a filha:
- reaproveita `show()` da mãe com `super().show()`
- acrescenta `Color: red`

Isso é exatamente o padrão usado nas listas de OOP.

---

### 8. Ligando com a lista 01
No ex5 da lista 01, o subject pede:
- `Plant` como base
- `Flower`, `Tree` e `Vegetable` herdando da base
- uso de `super()`
- `show()` sobrescrito nas filhas
- mas reaproveitando a saída padrão da mãe

Então essa aula é a teoria do ex5.

---

### 9. Exemplo completo simples
```python
class Plant:
    def __init__(self, name: str, height: float) -> None:
        self.name = name
        self.height = height

    def show(self) -> str:
        return f"{self.name}: {self.height}cm"


class Flower(Plant):
    def __init__(self, name: str, height: float, color: str) -> None:
        super().__init__(name, height)
        self.color = color

    def show(self) -> str:
        return f"{super().show()}\nColor: {self.color}"
```

Uso:
```python
rose = Flower("Rose", 15.0, "red")
print(rose.show())
```

Saída:
```python
Rose: 15.0cm
Color: red
```

---

### 10. Erros comuns

#### Erro 1 — esquecer `super().__init__()`
Exemplo ruim:
```python
class Flower(Plant):
    def __init__(self, name, height, color):
        self.color = color
```

Aqui a parte de `name` e `height` da mãe não foi inicializada.

#### Erro 2 — reescrever tudo e não reaproveitar nada
Funciona, mas perde a vantagem da herança.

#### Erro 3 — sobrescrever `show()` e esquecer a parte comum
Exemplo ruim:
```python
def show(self) -> str:
    return f"Color: {self.color}"
```

Aí a saída perde nome, altura e idade.

---

### Resumo da Aula 4
- **herança** = reutilizar uma classe base
- **classe mãe** = base comum
- **classe filha** = classe especializada
- **`super()`** = chama comportamento da mãe
- **override** = sobrescrever método da mãe
- muitas vezes a filha sobrescreve **e** reaproveita parte da mãe

---

### Mini quiz 4

1. O que é herança?  
2. Qual a diferença entre classe mãe e classe filha?  
3. Para que serve `super()`?  
4. O que é override?  
5. Por que `Flower.show()` pode usar `super().show()`?  

---

## Próximo conteúdo do guia
Próxima aula a adicionar:
- `@staticmethod`
- `@classmethod`
- classe aninhada
- como isso apareceu no ex6
