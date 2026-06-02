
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
