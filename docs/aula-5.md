# Aula 5 — `@staticmethod`, `@classmethod` e classe aninhada

## 1. `@staticmethod`
É um método ligado à classe, mas que **não usa nem `self` nem `cls`**.

Exemplo:
```python
class Plant:
    @staticmethod
    def is_older_than_year(days: int) -> bool:
        return days > 365
```

Uso:
```python
Plant.is_older_than_year(400)
```

### Quando usar
Quando a lógica pertence ao tema da classe, mas não precisa acessar um objeto específico.

---

## 2. `@classmethod`
`@classmethod` é um método que trabalha com a **classe**, não com um objeto específico.

Ele recebe `cls` em vez de `self`.

- `self` = objeto atual
- `cls` = classe atual

### Diferença visual

#### Método normal
```python
class Plant:
    def show(self):
        print(self.name)
```

Aqui o método precisa de um objeto:

```python
rose = Plant()
rose.show()
```

#### Classmethod
```python
class Plant:
    @classmethod
    def create_anonymous(cls):
        return cls("Unknown plant", 0.0, 0)
```

Aqui você chama pela **classe**:

```python
anon = Plant.create_anonymous()
```

### O que significa `cls`
Pensa assim:

```python
return cls("Unknown plant", 0.0, 0)
```

É quase como escrever:

```python
return Plant("Unknown plant", 0.0, 0)
```

Mas com uma vantagem:
- se depois outra classe herdar de `Plant`, o `cls` pode virar essa classe filha

Então `cls` é mais flexível do que escrever o nome fixo da classe.

### Exemplo bem simples
```python
class Plant:
    def __init__(self, name: str) -> None:
        self.name = name

    @classmethod
    def anonymous(cls):
        return cls("Unknown plant")
```

Uso:
```python
p = Plant.anonymous()
print(p.name)
```

Saída:
```python
Unknown plant
```

### O que aconteceu aqui
1. você chamou `Plant.anonymous()`
2. o Python entrou no `@classmethod`
3. `cls` virou `Plant`
4. `return cls("Unknown plant")` virou, na prática, `Plant("Unknown plant")`
5. isso criou um objeto novo

### Então o `@classmethod` serve para quê?
Principalmente para **criar objetos de um jeito alternativo**.

Exemplo:
- jeito normal: `Plant("Rose", 20.0, 8)`
- jeito alternativo: `Plant.create_anonymous()`

Ou seja:
- `__init__` = jeito normal de criar
- `@classmethod` = jeito alternativo de criar

### Comparando `self` e `cls`

#### `self`
Representa o objeto já criado.

Exemplo:
```python
rose.show()
```

Dentro do método, `self` é a `rose`.

#### `cls`
Representa a classe.

Exemplo:
```python
Plant.create_anonymous()
```

Dentro do classmethod, `cls` é `Plant`.

### Regra prática
Use método normal quando você quer trabalhar com **um objeto específico**.

Exemplo:
- `show()`
- `grow()`
- `age()`

Use `@classmethod` quando você quer trabalhar com a **classe** e geralmente **criar objetos**.

Exemplo:
- `create_anonymous()`

### Exemplo com herança
```python
class Plant:
    def __init__(self, name: str) -> None:
        self.name = name

    @classmethod
    def anonymous(cls):
        return cls("Unknown plant")


class Flower(Plant):
    pass
```

Agora:

```python
f = Flower.anonymous()
print(type(f))
print(f.name)
```

A ideia é:
- `cls` vira `Flower`
- então `return cls("Unknown plant")` cria um **Flower**
- não um `Plant`

Isso é o que torna o `@classmethod` melhor do que escrever o nome fixo da classe.

### Frase para decorar
**`@classmethod` é um método da classe que normalmente cria objetos usando `cls` em vez de `self`.**

---

## 3. Classe aninhada
É uma classe criada dentro de outra classe.

Exemplo:
```python
class Plant:
    class Stats:
        def __init__(self) -> None:
            self.grow_calls = 0
            self.age_calls = 0
            self.show_calls = 0
```

Aqui `Stats` existe para organizar uma parte interna da `Plant`.

### Quando isso ajuda
Quando a classe interna só faz sentido como parte da classe principal.

---

## 4. Ligando com o ex6 da lista 01
No ex6, o subject pede:
- um `@staticmethod`
- um `@classmethod`
- uma classe aninhada para estatísticas

Então esses três conceitos aparecem juntos no mesmo exercício.

---

## 5. Diferença entre `self` e `cls`

### `self`
Representa o **objeto atual**.

Exemplo:
```python
rose.show()
```

Dentro do método, `self` é a `rose`.

### `cls`
Representa a **classe atual**.

Exemplo:
```python
Plant.create_anonymous()
```

Dentro do classmethod, `cls` é a classe `Plant`.

---

## 6. Resumo da aula
- **`@staticmethod`** = método da classe sem `self` e sem `cls`
- **`@classmethod`** = método da classe que recebe `cls`
- **classe aninhada** = classe dentro de outra classe
- **`self`** = objeto atual
- **`cls`** = classe atual

---

## Exemplos rápidos

### Exemplo de `@staticmethod`
```python
class MathHelper:
    @staticmethod
    def double(x: int) -> int:
        return x * 2
```

Uso:
```python
print(MathHelper.double(4))
```

### Exemplo de `@classmethod`
```python
class Plant:
    def __init__(self, name: str) -> None:
        self.name = name

    @classmethod
    def anonymous(cls):
        return cls("Unknown plant")
```

Uso:
```python
p = Plant.anonymous()
print(p.name)
```

---

## Erros comuns

### Erro 1 — usar `self` dentro de `@staticmethod`
Se é staticmethod, ele não recebe objeto atual automaticamente.

### Erro 2 — confundir `cls` com `self`
- `self` = objeto
- `cls` = classe

### Erro 3 — criar classe aninhada sem necessidade
Classe aninhada é útil quando aquela classe menor só faz sentido dentro da maior.

### Erro 4 — escrever o nome fixo da classe em vez de `cls`
Exemplo menos flexível:
```python
return Plant("Unknown plant", 0.0, 0)
```

Melhor:
```python
return cls("Unknown plant", 0.0, 0)
```

Assim o método funciona melhor com herança.

---

## Mini quiz 5

1. Qual a diferença entre `self` e `cls`?  
2. Quando faz sentido usar `@staticmethod`?  
3. Para que serve `@classmethod`?  
4. O que é uma classe aninhada?  
5. No ex6, por que a classe `Stats` pode ficar dentro de `Plant`?  
