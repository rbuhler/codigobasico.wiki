# COMPARAÇÃO

* Uma comparação pode ser feita entre:
  * dois valores : 10 > 9 **[É MAIOR DO QUE?]**
  * dois resultados : (35+16) == (40+11) **[É IGUAL A?]**
  * a mistura de valores e resultados tá valendo também : 34 >= (6*5) ? **[É MAIOR OU IGUAL A?]**

* E o resultado desta expressão é sempre um valor lógido verdadeiro (**TRUE**) ou falso (**FALSE**);
  * 21 > 22 = **FALSE**
  * 33 == (20 + 13) = **TRUE**
  * (3 * 50) >= 105 = **TRUE**

> A comparação é feita lendo-se da esquerda para a direita

| Operação   | Significado                  |
|------------|------------------------------|
| <          | Menor do que...              |
| <=         | Menor **OU** igual...        |
| >          | Maior do que...              |
| >=         | Maior **OU** igual ...       |   
| ==         | Igual a ...                  |
| !=         | Diferente de ...             |
| is         | igualdade de objetos         |
| is not     | negação de igualdade de objetos|

# OPERADORES LÓGICOS
## AND, OR e NOT

> O resultado da expressão é verdadeira (**TRUE**) se ambos os resultados das operações forem verdadeiros (**TRUE**).
> Para qualquer outro resultado a expressão é falsa (**FALSE**);
* operação_X **AND** operação_Y

> O reultado da expressão é **TRUE** se ao menos um dos resultados das operações for **TRUE**.
> Se ambas operações forem **TRUE** o resultado é **TRUE**.
> Se ambas operações forem **FALSE** o resultado é **FALSE**.
* operação_X **OR** operação_y

> A expressão **NOT** inverte o resultado.
> Se o resultado da operação for **TRUE** então o resultado da expressão é **FALSE**
* **NOT** operação_y

# Misturando tudo

| Operação 1      |Operador| Operação 2 |RESULTADO |
|-----------------|--------|------------|----------|
| (10 == 11)      | AND    | (1 < 2)    |          |
| FALSE           | AND    | TRUE       | FALSE    |
| (6\*4) < (5\*5) | OR     | 3 != 6     |          |
| TRUE            | OR     | FALSE      | TRUE     |
|                 | NOT    | 1 == 2     |          |
|                 | NOT    | FALSE      | TRUE     |

