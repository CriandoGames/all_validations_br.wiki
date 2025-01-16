## **Funcionalidades**

### **Validações Gerais**
- **isNull** | **isNum**
- **isNumericOnly** | **isNumericFloat**
- **isAlphabetOnly** | **isImage**
- **isURL** | **isEmail**
- **isBrazilianCellPhone** | **isDateTime**
- **isIPv4** | **isIPv6**
- **isHexadecimal** | **isJSON**
- **isCreditCard** | **isStrongPassword**
- **isLowercase** | **isUppercase**
- **isPalindrome** | **isName**
- **isUUID** | **isValidBRZip**
- **isValidDDD** | **isBrazilianLandline**

---

### **Validações Específicas**
- **isCnpj** | **isCpf**
- **isRG** | **isSSN**
- **isMD5** | **isSHA1**
- **isSHA256**

---

### **Validações de PIX**
Identifica automaticamente o tipo de chave PIX:
- **CPF:** `12345678909`
- **Celular:** `+5511999999999`
- **E-mail:** `email@domain.com`
- **Chave Aleatória:** `123e4567e89b12d3a456426614174000`

---

### **Validações de Placas de Veículos**
Valida placas de veículos brasileiros nos modelos:
- **Antigo:** `ABC-1234`
- **Novo:** `ABC1D23`

---

### **Manipulações de Texto**
- **removeCaracteres:** Remove caracteres como `/`, `-`, `.`.
- **removeAccents:** Remove acentos de uma string.
- **formatText:** Formata textos para diferentes padrões:
  - **Celular:** `(11) 99999-9999`
  - **CPF:** `123.456.789-09`
  - **CNPJ:** `12.345.678/0001-95`
  - **Dinheiro:** `R$ 1.234,56`
  - **Data:** `01/01/2023`
  - **Hora:** `12:30:45`
  - **E-mail:** Normaliza e-mails.

---

### **Utilidades de Datas**
- **Ano Bissexto:** Verifica se um ano é bissexto.
- **Dias em um Mês:** Retorna o número de dias em um mês/ano.
- **Dias Úteis:** Calcula o número de dias úteis entre duas datas.
- **Conversão UTC ↔ Local:** Converte horários entre UTC e local.
- **Idade:** Calcula a idade com base na data de nascimento.

---

### **Outros Recursos**
- **Decodificação de JWT:** Descodifica o payload de um token JWT.
- **Informações de Dispositivo:** Retorna dados sobre o sistema operacional e a versão do Dart.
- **Geração de Strings Aleatórias:** Cria senhas ou tokens personalizados.
- **CamelCase:** Converte uma string para camelCase.
- **String Reversa:** Reverte o texto.
- **Verificação de Chaves em Mapas JSON:** Confirma se uma chave existe e é válida.
- **Função para Retornar o Estado pelo DDD:** Exemplo: `11 → BrazilianState.SP`.

---

### **Contratos e Notificações**
A biblioteca suporta validações complexas com **contratos** e **notificações**, permitindo validar múltiplos parâmetros e retornar erros detalhados.