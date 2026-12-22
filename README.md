# Utilities

[![Testes de CI para C# Utilities Library](https://github.com/SteveSilvas/Utilities/actions/workflows/testes-csharp.yml/badge.svg)](https://github.com/SteveSilvas/Utilities/actions/workflows/testes-csharp.yml)

Biblioteca de utilitários para o dia a dia em .NET: validação de documentos brasileiros, formatação de strings e números, conversão de texto e geração de dados. Sem dependências externas, sem estado compartilhado e com tratamento explícito de `null` em toda a API pública.

- **Framework:** .NET 8
- **Testes:** xUnit (120 casos de teste)
- **CI:** GitHub Actions a cada push e pull request na branch `master`

## Conteúdo

| Namespace | Classes | O que resolve |
|---|---|---|
| `Utilities.Validations` | `CpfValidator`, `CnpjValidator`, `EmailValidator`, `StringValidator` | Diz se um valor é válido, sem formatar nem alterar a entrada |
| `Utilities.Validations` | `DigitoVerificador` | Cálculo de dígito verificador por composição (módulo, multiplicadores, substituições) |
| `Utilities.Formatters` | `CpfFormatter`, `CnpjFormatter`, `PhoneFormatter` | Aplica e remove máscaras |
| `Utilities.Formatters` | `StringFormatter` | Limpeza, normalização e conversão de caixa (camel, pascal, snake, kebab) |
| `Utilities.Validations` | `StringConversor` | Extrai números, letras, gera slug e remove acentos |
| `Utilities.Generators` | `AgeGenerator`, `StringGenerator` | Calcula idade e gera textos aleatórios |

A separação é intencional: **validadores não formatam** e **formatadores não validam**. `CpfFormatter.AddMask("123.456.789-00")` devolve `123.456.789-00` mesmo que o CPF não exista; quem decide se presta é o `CpfValidator`.

## Instalação

O projeto não é publicado no NuGet. Use como referência de projeto:

```bash
git clone https://github.com/SteveSilvas/Utilities.git
cd seu-projeto
dotnet add reference ../Utilities/Utilities/Utilities.csproj
```

Depois é só importar o namespace que precisar:

```csharp
using Utilities.Formatters;
using Utilities.Validations;
```

## Uso

### Validações

Todas aceitam entrada com ou sem pontuação e retornam `false` em vez de lançar exceção para `null`, vazio ou formato inesperado.

```csharp
CpfValidator.IsCpf("529.982.247-25");       // true
CpfValidator.IsCpf("111.111.111-11");       // false (dígitos repetidos)
CpfValidator.IsCpf(null);                   // false

CnpjValidator.IsCnpj("11.222.333/0001-81"); // true
CnpjValidator.IsCnpj("11222333000182");     // false (dígito verificador errado)

EmailValidator.IsValid("steve@exemplo.com.br"); // true
EmailValidator.IsValid("steve@exemplo");        // false

StringValidator.IsDigit("2026");  // true
StringValidator.IsDigit("20.26"); // false
```

O `EmailValidator` não é só regex: valida tamanho total (253), parte local (64), ausência de pontos consecutivos, rótulos de domínio vazios, rótulos que começam ou terminam com hífen e rótulos acima de 63 caracteres.

#### Dígito verificador genérico

`DigitoVerificador` é um construtor fluente para cálculos de checksum que fogem do padrão CPF/CNPJ. O padrão é módulo 11 com complemento do módulo e multiplicadores de 2 a 9.

```csharp
var digito = new DigitoVerificador("123456789")
    .ComMultiplicadoresDeAte(2, 9)
    .Modulo(11)
    .CalculaDigito();

// somando os algarismos do produto (padrão usado no cálculo do CPF)
var cpfDv = new DigitoVerificador("123456789")
    .ComMultiplicadoresDeAte(2, 11)
    .SomandoAlgarismos()
    .CalculaDigito();
```

Regras disponíveis: `ComMultiplicadores`, `ComMultiplicadoresDeAte`, `InvertendoMultiplicadores`, `InvertendoNumero`, `Modulo`, `SomandoAlgarismos`, `SemComplementarDoModulo`, `Substituindo`, `HabilitaLimiteModulo`/`DesabilitaLimiteModulo` e `AddDigito`.

### Formatadores

```csharp
CpfFormatter.AddMask("52998224725");            // "529.982.247-25"
CpfFormatter.RemoveMask("529.982.247-25");      // "52998224725"

CnpjFormatter.AddMask("11222333000181");        // "11.222.333/0001-81"
CnpjFormatter.RemoveMask("11.222.333/0001-81"); // "11222333000181"

PhoneFormatter.AddMask("12345678");    // "1234-5678"
PhoneFormatter.AddMask("1133334444");  // "(11) 3333-4444"
PhoneFormatter.AddMask("11933334444"); // "(11) 9 3333-4444"
```

`PhoneFormatter` decide a máscara pela quantidade de dígitos: 8 (fixo sem DDD), 10 (fixo com DDD) e 11 (celular com DDD). Qualquer outro tamanho retorna string vazia.

`StringFormatter` cobre o tratamento de texto que aparece em quase todo formulário:

```csharp
StringFormatter.CleanSpaces("  texto  ");                 // "texto"
StringFormatter.NormalizeSpaces("texto   com   espaços"); // "texto com espaços"
StringFormatter.ToTitleCase("steve ferreira da silva");   // "Steve Ferreira Da Silva"
StringFormatter.ToCamelCase("nome do cliente");           // "nomeDoCliente"
StringFormatter.ToPascalCase("nome do cliente");          // "NomeDoCliente"
StringFormatter.ToSnakeCase("nome do cliente");           // "nome_do_cliente"
StringFormatter.ToKebabCase("nome do cliente");           // "nome-do-cliente"
StringFormatter.CapitalizeFirstLetter("STEVE");           // "Steve"
StringFormatter.RemoveSpecialCharacters("R$ 1.234,56");   // "R123456"
StringFormatter.LimitLength("descrição longa", 10);       // "descrição..."
StringFormatter.SanitizeHtml("<p>Olá <b>mundo</b></p>"); // "Olá mundo"
```

`ReplaceMultiple` troca vários trechos em uma passada única, usando `StringBuilder`:

```csharp
var texto = StringFormatter.ReplaceMultiple(
    "Bom dia, {nome}!",
    new Dictionary<string, string> { ["{nome}"] = "Steve" });

// "Bom dia, Steve!"
```

### Conversão de strings

```csharp
StringConversor.OnlyNumbers("CPF: 529.982.247-25"); // "52998224725"
StringConversor.OnlyLetters("A1B2C3");              // "ABC"
StringConversor.RemoveDiacritics("Ação Ñoño");      // "Acao Nono"
StringConversor.Slugify("Café com Leite");          // "cafe-com-leite"
```

`Slugify` também trata caracteres que não se decompõem em acento (ß → ss, æ → ae, ø → o, å → aa), converte sublinhados em hífens, remove o que sobra de especial e colapsa separadores repetidos.

### Geradores

```csharp
AgeGenerator.Get(new DateTime(1990, 5, 20));                          // idade em anos completos
AgeGenerator.Get(new DateTime(1990, 5, 20), new DateTime(2026, 1, 1)); // idade na data informada

StringGenerator.GenerateRandomLetters(8);    // "kQmZtAbR"
StringGenerator.GenerateRandomAphaNumber(8); // "a7Kd2Qm9"
```

`AgeGenerator.Get` aceita uma data de referência opcional para tornar o teste determinístico e devolve `0` para `DateTime.MinValue`.

## Referência da API

| Método | Retorno |
|---|---|
| `CpfValidator.IsCpf(string?)` | `bool` |
| `CnpjValidator.IsCnpj(string?)` | `bool` |
| `EmailValidator.IsValid(string?)` | `bool` |
| `StringValidator.IsDigit(string?)` | `bool` |
| `DigitoVerificador.CalculaDigito()` | `string` |
| `CpfFormatter.AddMask` / `RemoveMask` | `string` |
| `CnpjFormatter.AddMask` / `RemoveMask` | `string` |
| `PhoneFormatter.AddMask` / `RemoveMask` | `string` |
| `StringFormatter.CleanSpaces`, `NormalizeSpaces`, `ToTitleCase`, `ToCamelCase`, `ToPascalCase`, `ToSnakeCase`, `ToKebabCase`, `CapitalizeFirstLetter`, `RemoveSpecialCharacters`, `LimitLength`, `SanitizeHtml` | `string` |
| `StringFormatter.ReplaceMultiple(string?, Dictionary<string, string>)` | `string` |
| `StringConversor.OnlyNumbers`, `OnlyLetters`, `RemoveDiacritics`, `Slugify` | `string` |
| `AgeGenerator.Get(DateTime, DateTime?)` | `int` |
| `StringGenerator.GenerateRandomLetters(int)` / `GenerateRandomAphaNumber(int)` | `string` |

Convenção: parâmetro `string?` inválido nunca lança exceção — retorna `false` ou `string.Empty`.

## Testes

Os testes ficam em `TestUtilities`, um projeto xUnit separado que referencia a biblioteca. São 120 casos de teste (111 `[Fact]` e 3 `[Theory]` com 9 `[InlineData]`), cobrindo caminho feliz, entradas nulas, vazias, com pontuação e com formato inválido.

```bash
cd Utilities
dotnet test
```

Para rodar com cobertura:

```bash
dotnet test --collect:"XPlat Code Coverage"
```

O workflow `.github/workflows/testes-csharp.yml` executa `restore`, `build --configuration Release` e `test` em `ubuntu-latest` com .NET 8 a cada push e pull request na `master`.

## Estrutura do projeto

```
Utilities/
├── .github/workflows/testes-csharp.yml   # CI: build + testes
├── Utilities/                            # biblioteca (net8.0)
│   ├── Converters/StringConversor.cs
│   ├── Formatters/
│   │   ├── CnpjFormatter.cs
│   │   ├── CpfFormatter.cs
│   │   ├── PhoneFormatter.cs
│   │   └── StringFormatter.cs
│   ├── Generators/
│   │   ├── AgeGenerator.cs
│   │   └── StringGenerator.cs
│   ├── Validations/
│   │   ├── CnpjValidator.cs
│   │   ├── CpfValidator.cs
│   │   ├── DigitoVerificador.cs
│   │   ├── EmailValidator.cs
│   │   └── StringValidator.cs
│   └── Utilities.sln
└── TestUtilities/                        # testes (xUnit)
    ├── Converters/ Formatters/ Generators/ Validations/
    └── TestUtilities.csproj
```

Requisitos: .NET SDK 8.0 ou superior.