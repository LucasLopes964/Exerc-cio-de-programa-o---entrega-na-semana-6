
### Questão 1

**Resposta: a) A saída será `undefined` seguido de erro**

**Justificativa:**

```javascript
console.log(x); // undefined — var é hoisted (declarada no topo), mas sem valor
var x = 5;
console.log(y); // ReferenceError — let não sofre hoisting da mesma forma
let y = 10;
```

Variáveis declaradas com `var` passam por **hoisting**: a declaração é movida para o topo do escopo, mas a atribuição não. Por isso `x` existe (como `undefined`) antes da linha `var x = 5`.

Variáveis declaradas com `let` ficam na chamada **"temporal dead zone" (TDZ)** — elas existem no escopo, mas acessá-las antes da declaração lança um `ReferenceError`. Por isso a segunda chamada gera erro.

---

### Questão 2

**Resposta: a) Substituir `if (a || b === 0)` por `if (a === 0 || b === 0)`**

**Justificativa:**

```javascript
// Código original com bug:
if (a || b === 0)

// Código corrigido:
if (a === 0 || b === 0)
// Verifica corretamente se a OU b é zero
```

O operador `||` tem precedência menor que `===`. Então `a || b === 0` é avaliado como `(a) || (b === 0)`. Como `a = 2` é *truthy*, a condição sempre seria verdadeira quando `a` for qualquer valor diferente de zero/falsy, retornando `"Erro: número inválido"` mesmo para entradas válidas. A correção é comparar cada variável explicitamente com `=== 0`.

---

### Questão 3

**Resposta: b) O código imprime `200`**

**Justificativa:**

```javascript
case "eletrônico":
    preco = 1000;
    // FALTA o break aqui! Ocorre "fall-through"
case "vestuário":
    preco = 200;
    break;
```

No `switch`, quando um `case` é satisfeito mas **não possui `break`**, a execução continua ("cai") no próximo `case` automaticamente — isso é chamado de *fall-through*. O `case "eletrônico"` define `preco = 1000`, mas como não há `break`, continua para `case "vestuário"`, sobrescrevendo com `preco = 200`, e então encontra o `break`. O retorno é `200`.

---

### Questão 4

**Resposta: d) 24**

**Justificativa:**

```javascript
let numeros = [1, 2, 3, 4, 5];

console.log(resultado); // 24
```

A cadeia de métodos é: `map` dobra os valores → `filter` descarta os ≤ 5 → `reduce` soma os restantes (6 + 8 + 10 = **24**).

---

### Questão 5

**Resposta: c) `["banana", "abacaxi", "manga", "laranja"]`**

**Justificativa:**

```javascript
let lista = ["banana", "maçã", "uva", "laranja"];
lista.splice(1, 2, "abacaxi", "manga");


console.log(lista); 
```

O método `splice(1, 2, "abacaxi", "manga")` remove 2 elementos a partir do índice 1 (`"maçã"` e `"uva"`) e insere `"abacaxi"` e `"manga"` nessa posição. `"banana"` (índice 0) e `"laranja"` (antes no índice 3) permanecem.

---

### Questão 6

**Resposta: a) As duas afirmações são verdadeiras, e a segunda justifica a primeira**

**Justificativa:**

A afirmação I está correta, herança permite reutilizar métodos e propriedades entre classes, evitando repetição de código.

A afirmação II também está correta em JavaScript, herança entre classes é feita com a palavra-chave `extends`.

```javascript
class Animal {
  falar() { console.log("Som genérico"); }
}

class Cachorro extends Animal { // <- "extends" implementa a herança
  falar() { console.log("Au au"); }
}
```

A segunda justifica a primeira porque é exatamente o mecanismo (`extends`) que viabiliza o compartilhamento de comportamento descrito na primeira afirmação.

---

### Questão 7

**Resposta: a) I e II são verdadeiras**

**Justificativa:**

- **Afirmação I — Verdadeira:** `Funcionario extends Pessoa` faz com que `Funcionario` herde `nome` e `idade` via `super(nome, idade)` no construtor, podendo acessá-los diretamente com `this.nome` e `this.idade`.

- **Afirmação II — Verdadeira:** O método `apresentar()` em `Funcionario` sobrepõe (*override*) o de `Pessoa`, mas usa `super.apresentar()` para chamar o método original antes de acrescentar a linha do salário.

- **Afirmação III — Falsa:** JavaScript suporta herança de classes com `extends` desde o ES6 (2015). O código funciona corretamente.

```javascript
const f = new Funcionario("Ana", 30, 5000);
f.apresentar();

```

---

### Questão 8

**Resposta: b) A asserção é verdadeira e a razão é falsa**

**Justificativa:**

A **asserção é verdadeira**: polimorfismo permite que objetos de tipos diferentes respondam à mesma mensagem (chamada de método) de formas distintas — é um dos pilares da POO.

A **razão é falsa**: JavaScript **não suporta sobrecarga de métodos** (*method overloading*) como Java ou C++. Não é possível definir dois métodos com o mesmo nome e assinaturas diferentes na mesma classe. O polimorfismo em JavaScript é implementado por meio de **sobrescrita de métodos** (*method overriding*) via herança com `extends`, não por sobrecarga.

```javascript
class Animal { falar() { return "..."; } }
class Gato extends Animal { falar() { return "Miau"; } }
class Cachorro extends Animal { falar() { return "Au"; } }

const animais = [new Gato(), new Cachorro()];
animais.forEach(a => console.log(a.falar())); // Miau / Au
```

---

## Questões Dissertativas

---

### Questão 9 — Corrigindo `somaArray`

O código original possui **três erros**. Abaixo o código corrigido e comentado:

```javascript
function somaArray(numeros) {

    // ERRO 1 CORRIGIDO: soma precisa ser declarada e inicializada com 0.
    let soma = 0;

    // ERRO 2 CORRIGIDO: Arrays em JS usam ".length", não ".size".
    for (let i = 0; i < numeros.length; i++) {

        // ERRO 4 CORRIGIDO: o valor calculado precisa ser ACUMULADO em soma.
        soma += 2 * numeros[i];
    }

    return soma;
}

console.log(somaArray([1, 2, 3, 4]));
```


---

### Questão 10 — Herança com `Produto` e `Livro`

```javascript
class Produto {
    constructor(nome, preco) {
        this.nome = nome;
        this.preco = preco;
    }

    calcularDesconto() {
        const desconto = 0.10;
        const precoFinal = this.preco * (1 - desconto);
        return `${this.nome}: R$ ${precoFinal.toFixed(2)} (desconto de 10%)`;
    }
}

class Livro extends Produto {
    constructor(nome, preco, autor) {
        
        super(nome, preco);
        this.autor = autor; // 
    }

    
    calcularDesconto() {
        const desconto = 0.20;
        const precoFinal = this.preco * (1 - desconto);
        return `${this.nome} (por ${this.autor}): R$ ${precoFinal.toFixed(2)} (desconto de 20%)`;
    }
}


const camiseta = new Produto("Camiseta", 100);
console.log(camiseta.calcularDesconto());
// Camiseta: R$ 90.00 (desconto de 10%)

const livro = new Livro("Dom Casmurro", 50, "Machado de Assis");
console.log(livro.calcularDesconto());

```

**Como funciona a herança nesse contexto:**

A palavra-chave `extends` faz com que `Livro` herde todos os atributos e métodos de `Produto`. Isso quer dizer que `Livro` já nasce com `nome`, `preco` e o método `calcularDesconto()` — sem precisar escrever tudo denovo do zero.

Dentro do construtor de `Livro`, `super(nome, preco)` é obrigatório: ele chama o construtor da classe pai, garantindo que `this.nome` e `this.preco` seja inicializados corretamente antes de qualquer outra coisa.

**Como funciona a sobrescrita do método:**

Quando a gente define `calcularDesconto()` denovo em `Livro`, estamos fazendo *method overriding* (sobrescrita). Quando o método é chamado em uma instância de `Livro`, o JavaScript usa a versão da classe filha. Quando é chamado em uma instância de `Produto`, usa a versão da classe pai.

Isso é o polimorfismo, que basicamente quer dizer que o mesmo nome de método pode se comportar de forma diferente dependendo do tipo do objeto.

```
Produto
 └── calcularDesconto() → 10% de desconto
      ↑ herdado e sobrescrito por:
Livro
 └── calcularDesconto() → 20% de desconto
```

Se `Livro` precisasse aproveitar parte da lógica do pai, poderia chamar `super.calcularDesconto()` dentro do método sobrescrito — mas nesse caso a lógica é completamente substituído.
