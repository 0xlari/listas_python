
## Aula 4 — Herança, `super()` e override de método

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


## Correção das respostas do mini quiz 4

### 1. O que é herança?
Sua resposta:
> herança são atributos e metodos que uma filha herda

Está certa na ideia. Forma mais precisa:
- herança é quando uma classe filha **reaproveita atributos e métodos** de uma classe mãe

### 2. Qual a diferença entre classe mãe e classe filha?
Sua resposta:
> o Mae é o modelo e a filha herda atributos e metodos desse modelo

Boa ideia. Forma mais precisa:
- **classe mãe** = base com características comuns
- **classe filha** = classe especializada que herda da mãe e pode acrescentar comportamentos próprios

### 3. Para que serve `super()`?
Resposta correta:
- `super()` serve para chamar comportamento da classe mãe dentro da classe filha

### 4. O que é override?
Resposta correta:
- override é quando a classe filha sobrescreve um método que já existe na classe mãe

### 5. Por que `Flower.show()` pode usar `super().show()`?
Sua resposta:
> pq super.show mostra o show com os atributos determinados na mae

Correto. Forma mais precisa:
- porque `super().show()` reaproveita a parte comum do método `show()` da classe mãe
- assim a filha não precisa reescrever nome, altura e idade do zero

---