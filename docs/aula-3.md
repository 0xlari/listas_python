
## Aula 3 — Encapsulamento, getters, setters e `_atributo`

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