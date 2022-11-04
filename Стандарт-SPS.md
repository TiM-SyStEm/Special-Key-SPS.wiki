Состав стандарта:

1. Lexer
2. Parser
3. TokenType
4. Statement и все унаследованные
5. Expression и все унаследованные
6. Value и все унаследованные
7. SPKAPI для использования функций ядра SpecialKey
8. SPKException (собственный обработчик ошибок для ядра SPK)

# Lexer
Список символов для операторов (математических, логических)
```java
private static final String OPERATOR_CHARS
```
private static final Map<String, TokenType> OPERATORS;

