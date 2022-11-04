Состав стандарта:

1. Lexer
2. Parser
3. TokenType
4. Statement и все расширяемые им
5. Expression и все расширяемые им
6. Value и все расширяемые им
7. SPKAPI для использования функций ядра SpecialKey
8. SPKException (собственный обработчик ошибок для ядра SPK)

# Lexer
Файл: Parser.java
Список символов для операторов (математических, логических), расположенных в в одну строку без знаков разделения.
```java
private static final String OPERATOR_CHARS = "...";
```
Словарь операторов String - сам оператор представленный в виде строки (может занимать более 1 символа); TokenType - тип токена из перечисления "TokenType".
```java
private static final Map<String, TokenType> OPERATORS;
```
Словарь ключевых слов String - само ключевое слово представленное в виде строки; TokenType - тип токена из перечисления "TokenType".
```java
private static final Map<String, TokenType> KEYWORDS;
```
Все ключевые слова и операторы задаются внутри .
```java
static {...}
```
Строка поступающая на вход при анализе лексером (изначально не инициализирована).
```java
private final String input;
```
Длинна входной строки (изначально не инициализирована).
```java
private final int length;
```
Буфер данных для фиксации прошлого токена в некоторых случаях (изначально не инициализирован).
```java
private final StringBuilder buffer;
```
Лист из найденных токенов (изначально не инициализирован).
```java
public List<Token> tokens;
```
Позиция анализируемого символа. (изначально не инициализирована)
```java
private int pos;
```
Номер анализируемой строки.
```java
private int line = 0;
```
Проверка на шестнадцатеричное число
```java
private static boolean isHexNumber(char current) {...}
```
Здесь начинается анализ лексером входной строки.
```java
public List<Token> tokenize() {...}
```
Анализ на шестнадцатеричное число.
```java
private void tokenizeHexNumber() {...}
```
Анализ на комментарий
```java
    private void comment() {..}
```
Анализ на текст (тип данных в SPK: str; тип данных в ядре: StringValue).
```java
private void tokenizeText() {...}
```
Анализ на ключевое слово.
```java
private void tokenizeWord() {...}
```
Анализ на число.
```java
private void tokenizeNumber() {...}
```
Анализ на оператор.
```java
private void tokenizeOperator() {...}
```
Проверка на часть идентификатора.
```java
private boolean isIdentifierPart(char current) {...}
```
Проверка на идентификатор.
```java
private boolean isIdentifier(char current) {...}
```
Очистка буфера данных.
```java
private boolean isIdentifier(char current) {...}
```
Узнать абсолютную позицию сивола.
```java
private char peek() {...}
```
Перейти к следующему символу.
```java
private char next() {...}
```
Добавление токена в лист токенов.
```java
    private void addToken(TokenType type) {...}
    private void addToken(TokenType type, String text) {...}
```
# TokenType
Файл: lib/TokenType.java
Перечисление всех токенов в спк.
```java
public enum TokenType {...}
```
# Statement
Файл: ast/Statement.java

```java
public interface Statement {...}
```
Запуск процесса выполнения Statement в ядре SPK.
```java
void execute();
```
# Expression
Файл: ast/Expression.java
```java
public interface Expression {...}
```
Запуск выполнения выражения (Expression), результат возвращается в виде значения Value.
```java
Value eval();
```
# Value
Файл: runtime/Value.java

```java
public interface Value {...}
```
Возвращает "чистый объект" у каждой реализации он свой, подробнее смотрите в самой реализции.
```java
Object raw();
```
Возвращает объект в виде целого числа, подробнее смотрите в самой реализации.
```java
int asInt();
```
Возвращает объект в виде булевого значения, подробнее смотрите в самой реализации.
```java
boolean asBool();
```
Возвращает объект в виде числа, подробнее смотрите в самой реализации.
```java
double asNumber();
```
Возвращает объект в виде строки если это возможно, подробнее смотрите в самой реализации.
```java
String asString();
```
# SPKException
Файл: lib/SPKException.java

```java
public class SPKException extends RuntimeException {...}
```
Конструктор класса SPKException, где **type** это тип ошибки, а **text** это подробное описание.
```java
public SPKException(String type, String text) {...}
```
Возвращает тип ошибки.
```java
public String getType() {...}
```
Возвращает подробное описание ошибки.
```java
public String getText() {...}
```