# Documentação: Classe `AllValidations`

A classe `AllValidations` é um conjunto de métodos utilitários voltados para validações gerais e específicas. Ela pode ser usada para verificar padrões em strings, validar formatos específicos, manipular dados e muito mais. Abaixo está a descrição detalhada de cada método disponível.

## Métodos Disponíveis

### Validações Gerais
- **`hasMatch(String? value, String pattern): bool`**  
  Verifica se um valor corresponde a um padrão regex.

- **`isNull(dynamic value): bool`**  
  Verifica se o valor é `null`.

- **`isNum(String value): bool`**  
  Verifica se uma string é um número válido (int ou double).

- **`isNumericOnly(String s): bool`**  
  Verifica se uma string contém apenas números inteiros.

- **`isNumericFloat(String s): bool`**  
  Verifica se uma string é um número float válido.

- **`isAlphabetOnly(String s): bool`**  
  Verifica se uma string contém apenas letras (sem espaços).

- **`isBool(String value): bool`**  
  Verifica se uma string representa um valor booleano (`true` ou `false`).

### Validações de Arquivos
- **`isVideo(String filePath): bool`**  
  Verifica se o arquivo é um vídeo com base na extensão.

- **`isImage(String filePath): bool`**  
  Verifica se o arquivo é uma imagem com base na extensão.

- **`isAudio(String filePath): bool`**  
  Verifica se o arquivo é um áudio com base na extensão.

### Validações de Formato
- **`isURL(String s): bool`**  
  Verifica se a string é uma URL válida.

- **`isEmail(String s): bool`**  
  Verifica se a string é um e-mail válido.

- **`isBrazilianCellPhone(String s): bool`**  
  Valida números de celulares brasileiros.

- **`isBrazilianLandline(String s): bool`**  
  Valida números de telefones fixos brasileiros.

- **`isValidDDD(String ddd): bool`**  
  Verifica se o DDD é válido.

- **`isDateTime(String s): bool`**  
  Verifica se a string é um formato de data/hora válido (`UTC` ou `ISO8601`).

- **`isValidBRZip(String cep): bool`**  
  Valida o formato de CEP brasileiro.

- **`isRG(String rg): bool`**  
  Valida o formato de RG brasileiro.

- **`isCpf(String cpf): bool`**  
  Verifica se o CPF é válido.

- **`isCnpj(String cnpj): bool`**  
  Verifica se o CNPJ é válido.

- **`isCreditCard(String str): bool`**  
  Verifica se a string é um número de cartão de crédito válido.

- **`isUUID(String? str, [version]): bool`**  
  Verifica se a string é um UUID válido (versão 3, 4 ou 5).

- **`isHexadecimal(String s): bool`**  
  Verifica se a string é uma cor hexadecimal.

### Validações Específicas
- **`isName(String value): bool`**  
  Verifica se o nome não contém caracteres especiais.

- **`isBinary(String s): bool`**  
  Verifica se a string é binária (0 e 1).

- **`isIPv4(String s): bool`**  
  Verifica se a string é um endereço IPv4 válido.

- **`isIPv6(String s): bool`**  
  Verifica se a string é um endereço IPv6 válido.

### Manipulações de Texto
- **`removeCharacters(String valor): String`**  
  Remove caracteres especiais como `/`, `-`, `.`.

- **`removeAccents(String phrase): String`**  
  Remove acentos de uma string.

- **`isPalindrome(String string): bool`**  
  Verifica se a string é um palíndromo.

### Validações de Senhas
- **`isMediumPassword(String password): bool`**  
  Verifica se a senha é considerada média.

- **`isStrongPassword(String password): bool`**  
  Verifica se a senha é considerada forte.

### Validações de Mapas e Frases
- **`isPhraseEqual(String phase1, String phase2): bool`**  
  Verifica se duas frases são iguais.

- **`isMapExists({required List<String> key, required Map map}): bool`**  
  Verifica se as chaves existem no mapa.

### Validações de Placas
- **`isValidBrazilianLicensePlate(String plate): bool`**  
  Valida placas de veículos brasileiros nos modelos antigo e novo.

---

Este é um guia detalhado para ajudar a explorar as funcionalidades da classe `AllValidations`. Cada método foi cuidadosamente desenvolvido para atender a necessidades específicas de validação e manipulação de dados.
