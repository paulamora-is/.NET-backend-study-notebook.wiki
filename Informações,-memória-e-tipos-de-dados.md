Quando um programa está sendo executado, ele precisa armazenar temporariamente informações para poder trabalhar com elas.

Por exemplo, uma aplicação bancária pode precisar armazenar:

* o nome de um cliente;
* o saldo de uma conta;
* o número de uma conta;
* a data de uma transação;
* se uma transação foi aprovada;
* uma lista de transações.

Durante a execução do programa, essas informações precisam estar disponíveis na memória RAM para que a CPU possa acessá-las rapidamente.

Podemos imaginar a memória como um grande conjunto de posições identificadas por endereços de memória:

```
Memória

Endereço       Valor
0x0010         42
0x0011         100
0x0012         "Maria"
0x0013         true
...
```

O programa não precisa conhecer fisicamente onde esses dados estão. O runtime e o sistema operacional gerenciam a utilização da memória e fornecem ao programa as abstrações necessárias para trabalhar com esses dados.

## Tipos de Dados

Nem toda informação possui a mesma natureza.

Um número inteiro, por exemplo, precisa ser representado de uma maneira diferente de um texto.

Por isso, o C# possui diferentes tipos de dados, que definem:

1. que tipo de informação pode ser armazenada;
2. como essa informação é representada;
3. quais operações podem ser realizadas sobre ela;
4. quanto espaço de memória, em geral, sua representação ocupa.

Alguns exemplos:
```csharp
int idade = 36;
decimal saldo = 1500.75m;
bool ativo = true;
char inicial = 'M';
string nome = "Maria";
```

Aqui temos diferentes tipos:

Tipo | Exemplo | Representa
-- | -- | --
int | 36 | número inteiro
decimal | 1500.75m | número decimal, comum em valores monetários
bool | true | verdadeiro ou falso
char | 'M' | um caractere
string | "Maria" | sequência de caracteres

Além desses tipos básicos, podemos criar tipos mais complexos, como:
`class`;
`struct`;
`record`;
`enum`;
`arrays`;
`coleções`;
`objetos`.

### Variáveis e constantes

Para trabalhar com essas informações no código, utilizamos variáveis e constantes.

**Uma variável representa um espaço lógico de armazenamento cujo valor pode mudar durante a execução:**
```csharp
int idade = 36;

idade = 37;
```

Já uma **constante possui um valor que não pode ser alterado depois de definido:**
```csharp
const int idadeMinima = 18;
```
No C#, tanto variáveis quanto constantes possuem um **tipo**. Isso está relacionado ao fato de **C# ser uma linguagem fortemente tipada**.

### Tipos de valor e tipos de referência

Uma das distinções mais importantes do C# é entre:

* Value Types (tipos de valor)
* Reference Types (tipos de referência)

Essa diferença está relacionada principalmente à **semântica de armazenamento e cópia dos valores**, e não simplesmente ao local físico onde eles ficam na memória.

**Tipos de valor**

**Exemplos:**

```csharp
int
double
decimal
bool
char
struct
enum
```
Quando uma variável de tipo de valor é atribuída a outra, o **valor é copiado.**
```csharp
int a = 10;
int b = a;

b = 20;
```
Depois disso:
```csharp
a = 10
b = 20
```
`a` e `b` possuem valores independentes.

Podemos representar conceitualmente:
```
a ──> 10

b ──> 20
```

### Tipos de referência
```csharp
class
string
array
interface
delegate
```
Uma variável de referência não contém, conceitualmente, o objeto inteiro dentro dela. Ela contém uma **referência para um objeto.**

**Por exemplo:**

```csharp
Pessoa pessoa1 = new Pessoa();
```

Podemos imaginar:
```
pessoa1
   │
   ▼
┌───────────────┐
│   Pessoa      │
│               │
│ Nome = Maria│
│ Idade = 36    │
└───────────────┘
```
Se fizermos:
```csharp
Pessoa pessoa2 = pessoa1;
```
a referência é copiada:
```
pessoa1 ─────┐
             ▼
        ┌───────────────┐
        │    Pessoa     │
        │ Nome = Maria│
        │ Idade = 36    │
        └───────────────┘
             ▲
             │
pessoa2 ─────┘
```
Agora `pessoa1` e `pessoa2` referenciam o mesmo **objeto.**

