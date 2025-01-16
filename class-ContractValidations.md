# Documentação: Classe `ContractValidations`

A classe `ContractValidations` é uma implementação que fornece validações encadeáveis para diferentes cenários. Ela ajuda a estruturar e validar propriedades de objetos de maneira flexível e reutilizável. Ao detectar violações de validação, notificações específicas são adicionadas à lista de notificações.

## Métodos Disponíveis

### Validações Gerais
- **`isFalse(bool value, String property, String message): ContractValidations`**  
  Verifica se o valor é `false`.

- **`isTrue(bool value, String property, String message): ContractValidations`**  
  Verifica se o valor é `true`.

- **`isNullOrEmpty(String val, String property, String message): ContractValidations`**  
  Verifica se a string é nula ou vazia.

- **`isNotNullOrEmpty(dynamic val, String property, String message): ContractValidations`**  
  Verifica se o valor não é nulo e não está vazio.

- **`hasMinLen(String val, int min, String property, String message): ContractValidations`**  
  Verifica se a string possui pelo menos o número mínimo de caracteres especificado.

- **`hasMaxLen(String val, int max, String property, String message): ContractValidations`**  
  Verifica se a string possui no máximo o número de caracteres especificado.

- **`hasLen(String val, int len, String property, String message): ContractValidations`**  
  Verifica se a string possui exatamente o número de caracteres especificado.

- **`contains(String val, String text, String property, String message): ContractValidations`**  
  Verifica se a string contém o texto especificado.

- **`isDigit(String text, String property, String message): ContractValidations`**  
  Verifica se a string contém apenas dígitos.

### Validações de Senhas
- **`isStrongPassword(String password, String property, String message): ContractValidations`**  
  Verifica se a senha é forte, contendo caracteres maiúsculos, minúsculos, números e símbolos.

### Validações de Formato
- **`isURL(String url, String property, String message): ContractValidations`**  
  Verifica se a string é uma URL válida.

- **`isUUID(String value, String property, String message): ContractValidations`**  
  Verifica se a string é um UUID válido.

- **`isEmail(String email, String property, String message): ContractValidations`**  
  Verifica se a string é um e-mail válido.

- **`isValidCPF(String cpf, String property, String message): ContractValidations`**  
  Verifica se o CPF é válido.

- **`isValidCNPJ(String cnpj, String property, String message): ContractValidations`**  
  Verifica se o CNPJ é válido.

### Validações de Data
- **`isBefore(DateTime startDate, DateTime endDate, String property, String message): ContractValidations`**  
  Verifica se a data inicial é anterior à data final.

- **`isBetween(dynamic value, dynamic from, dynamic into, String property, String message): ContractValidations`**  
  Verifica se o valor está entre dois limites.

### Validações Personalizadas
- **`customValidation(bool Function() validator, String property, String message): ContractValidations`**  
  Permite implementar uma validação personalizada usando uma função booleana.

### Validações de Enum
- **`isEnum(dynamic value, List<T> enumValues, String property, String message): ContractValidations`**  
  Verifica se o valor está contido em uma lista de valores enumerados.

### Validações de Propriedades
- **`isPalindrome(String value, String property, String message): ContractValidations`**  
  Verifica se a string é um palíndromo.

- **`isGreaterThan(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é maior que o comparador.

- **`isGreaterOrEqualsThan(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é maior ou igual ao comparador.

- **`isLowerThan(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é menor que o comparador.

- **`isLowerOrEqualsThan(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é menor ou igual ao comparador.

- **`areEquals(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é igual ao comparador.

- **`areNotEquals(dynamic value, dynamic comparer, String property, String message): ContractValidations`**  
  Verifica se o valor é diferente do comparador.

- **`isUnique(dynamic value, List<dynamic> list, String property, String message): ContractValidations`**  
  Verifica se o valor é único na lista.

- **`isNullOrNullable(dynamic value, String property, String message): ContractValidations`**  
  Verifica se o valor é nulo ou vazio, tratando diversos tipos.

---

A classe `ContractValidations` é uma ferramenta poderosa para validações encadeáveis e centralizadas. Cada método é projetado para verificar condições específicas e adicionar notificações detalhadas em caso de violações. 
