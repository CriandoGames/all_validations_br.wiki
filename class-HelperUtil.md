# Documentação: Classe `HelperUtil`

A classe `HelperUtil` oferece utilitários úteis para manipulação de dados, validações e formatações. É uma coleção versátil de métodos estáticos que abrangem diversas funcionalidades.

---

## Métodos Disponíveis

### **1. Decodificação de JWT**
- **`decodeJWT(String token): Map<String, dynamic>?`**  
  Decodifica um JWT (JSON Web Token) e retorna seu payload.  
  **Parâmetro:**  
  - `token`: O token JWT a ser decodificado.  
  **Retorno:**  
  - `Map<String, dynamic>?`: O payload decodificado ou `null` em caso de falha.

---

### **2. Informações do Dispositivo**
- **`getDeviceInfo(): Map<String, dynamic>`**  
  Retorna informações sobre o sistema operacional, versão e versão do Dart.  
  **Retorno:**  
  - `Map<String, dynamic>`: Dados do dispositivo.

---

### **3. Conversão de Data/Horário**
- **`convertUtcToLocal(DateTime utcDate): DateTime`**  
  Converte uma data/hora UTC para o horário local.  
  **Parâmetro:**  
  - `utcDate`: Data/hora em UTC.  
  **Retorno:**  
  - `DateTime`: Data/hora convertida.

- **`convertLocalToUtc(DateTime localDate): DateTime`**  
  Converte uma data/hora local para UTC.  
  **Parâmetro:**  
  - `localDate`: Data/hora local.  
  **Retorno:**  
  - `DateTime`: Data/hora convertida.

---

### **4. Validação de Chave PIX**
- **`validatePixKey(String key): String?`**  
  Valida e identifica o tipo de chave PIX (CPF, e-mail, celular ou chave aleatória).  
  **Parâmetro:**  
  - `key`: A chave PIX a ser validada.  
  **Retorno:**  
  - `String?`: O tipo de chave (ex.: "CPF") ou `null` se inválida.

---

### **5. Formatação de Texto**
- **`formatText(String input, String type): String?`**  
  Formata um texto com base no tipo especificado (celular, data, CPF, CNPJ, etc.).  
  **Parâmetros:**  
  - `input`: Texto a ser formatado.  
  - `type`: Tipo de formatação (ex.: `"celular"`, `"cpf"`).  
  **Retorno:**  
  - `String?`: Texto formatado ou `null` se o tipo for inválido.

---

### **6. Geração Aleatória**
- **`generateRandomInt(int min, int max): int`**  
  Gera um número inteiro aleatório dentro do intervalo especificado.  
  **Parâmetros:**  
  - `min`: Valor mínimo.  
  - `max`: Valor máximo.  
  **Retorno:**  
  - `int`: Número aleatório gerado.

- **`generateRandomString(int length): String`**  
  Gera uma string aleatória de tamanho especificado.  
  **Parâmetro:**  
  - `length`: Tamanho da string gerada.  
  **Retorno:**  
  - `String`: String gerada.

---

### **7. Cálculos e Conversões**
- **`calculatePercentage(double value, double total): double`**  
  Calcula a porcentagem de um valor com base no total.  
  **Parâmetros:**  
  - `value`: Valor parcial.  
  - `total`: Valor total.  
  **Retorno:**  
  - `double`: Porcentagem calculada.  

- **`calculateAge(DateTime birthDate): int`**  
  Calcula a idade com base na data de nascimento.  
  **Parâmetro:**  
  - `birthDate`: Data de nascimento.  
  **Retorno:**  
  - `int`: Idade calculada.

---

### **8. Formatação de Moeda**
- **`formatCurrency(double value): String`**  
  Formata um valor numérico no padrão de moeda brasileiro.  
  **Parâmetro:**  
  - `value`: Valor a ser formatado.  
  **Retorno:**  
  - `String`: Valor formatado.

---

### **9. Manipulação de Texto**
- **`removeNonNumeric(String input): String`**  
  Remove todos os caracteres não numéricos de uma string.  
  **Parâmetro:**  
  - `input`: Texto de entrada.  
  **Retorno:**  
  - `String`: Texto apenas com números.

- **`capitalizeWords(String input): String`**  
  Converte a primeira letra de cada palavra para maiúscula.  
  **Parâmetro:**  
  - `input`: Texto de entrada.  
  **Retorno:**  
  - `String`: Texto formatado.

---

### **10. Cálculos com Datas**
- **`daysBetween(DateTime start, DateTime end): int`**  
  Calcula a diferença em dias entre duas datas.  
  **Parâmetros:**  
  - `start`: Data inicial.  
  - `end`: Data final.  
  **Retorno:**  
  - `int`: Diferença em dias.

- **`businessDaysBetween(DateTime start, DateTime end): int`**  
  Calcula o número de dias úteis entre duas datas.  
  **Parâmetros:**  
  - `start`: Data inicial.  
  - `end`: Data final.  
  **Retorno:**  
  - `int`: Número de dias úteis.

---

### **11. Validação de Ano Bissexto**
- **`isLeapYear(int year): bool`**  
  Verifica se o ano é bissexto.  
  **Parâmetro:**  
  - `year`: Ano a ser verificado.  
  **Retorno:**  
  - `bool`: `true` se bissexto, caso contrário, `false`.

---

A classe `HelperUtil` é uma ferramenta poderosa e multifuncional que pode ser utilizada em diversos contextos de desenvolvimento. Explore cada método para simplificar tarefas e implementar funcionalidades robustas no seu projeto.
