# Evaluator

The evaluator isn't smart. Please explicitly specify the order of operations using parentheses `()` as much as possible. Thanks.

ENUM_NAME("format", priority, INPUT_ONE_TYPE, INPUT_TWO_TYPE [...], RETURN_TYPE) // Further description

priority defaults to 0 if not present.

For the format, $ refers to an input.

All operators:
- Boolean operators
  * NOT("! $", 0.9, BOOLEAN, BOOLEAN)
  * AND("$ && $", 0.5, BOOLEAN, BOOLEAN, BOOLEAN)
  * OR("$ || $", 0.7, BOOLEAN, BOOLEAN, BOOLEAN)
  * XOR("$ ^^ $", 0.7, BOOLEAN, BOOLEAN, BOOLEAN)
  * NOR("$ !| $", 0.7, BOOLEAN, BOOLEAN, BOOLEAN)
  * XNOR("$ !^ $", 0.7, BOOLEAN, BOOLEAN, BOOLEAN)
  * NAND("$ !& $", 0.5, BOOLEAN, BOOLEAN, BOOLEAN)
- Number operators
  * ADD("$ + $", 0.1, NUMBER, NUMBER, NUMBER)
  * SUB("$ - $", 0.1, NUMBER, NUMBER, NUMBER)
  * MULT("$ * $", 0.2, NUMBER, NUMBER, NUMBER)
  * DIV("$ / $", 0.2, NUMBER, NUMBER, NUMBER)
  * MOD("$ % $", 0.2, NUMBER, NUMBER, NUMBER)
  * POW("$ ^ $", 0.3, NUMBER, NUMBER, NUMBER)
  * SQRT("sqrt $", NUMBER, NUMBER)
  * ISQRT("isqrt $", NUMBER, NUMBER) // Inverse square root
  * ROOT("root $ $", NUMBER, NUMBER, NUMBER) // x^(1/y)
  * MAX("max $ $", NUMBER, NUMBER, NUMBER) // Largest of the two numbers
  * MIN("min $ $", NUMBER, NUMBER, NUMBER) // Smallest of the two numbers
  * FLOOR("floor $", NUMBER, NUMBER)
  * CEIL("ceil $", NUMBER, NUMBER)
  * ROUND("round $", NUMBER, NUMBER)
  * RANDOM("random", NUMBER) // Random number from 0 to 1
  * GREATER("$ > $", NUMBER, NUMBER, BOOLEAN)
  * GREATER_E("$ >= $", NUMBER, NUMBER, BOOLEAN) // Greater or equal than
  * LESSER("$ < $", NUMBER, NUMBER, BOOLEAN)
  * LESSER_E("$ <= $", NUMBER, NUMBER, BOOLEAN) // Lesser or equal than
  * STRIP_ZERO("stp-0 $", 0.05, NUMBER, STRING) // Returns a string where the zeros are stripped. For ex: 1.0 -> 1
- String operators
  * CONCAT("$ s+ $", STRING, STRING, STRING) // Concats two strings. For ex: "Hello " s+ "world!" returns "Hello world!"
  * SUB_STRR("$ substrr $ ", STRING, NUMBER, BOOLEAN) // Sub string from x to end of string instead of x to y.
  * SUB_STR("$ substr $ $ ", STRING, NUMBER, NUMBER, BOOLEAN)
  * REPLACE("$ replace $ $ ", STRING, STRING, STRING, BOOLEAN)
  * REPLACE_FIRST("$ replaceFirst $ $ ", STRING, STRING, STRING, BOOLEAN) // First has regex
  * REPLACE_REG("$ replaceReg $ $ ", STRING, STRING, STRING, BOOLEAN) // First has regex
  * STARTS_WITH("$ startsWith $ ", STRING, STRING, BOOLEAN)
  * ENDS_WITH("$ endsWith $ ", STRING, STRING, BOOLEAN)
  * CONTAINS("$ contains $ ", STRING, STRING, BOOLEAN)
  * CONTAINS_IC("$ containsIc $ ", STRING, STRING, BOOLEAN)
  * MATCHES("$ matches $ ", STRING, STRING, BOOLEAN) // Regex
  * INDEX_OF("$ indexOf $ ", STRING, STRING, NUMBER)
  * LENGTH("$ length", STRING, NUMBER)
  * EQUALS_IC("$ equalsIc $ ", STRING, STRING, NUMBER) // Equals ignore case
  * PAPI("papi $ ", 0.99, STRING, STRING, NUMBER) // Returns placeholder api-ified string. For example: "%player_name%" -> Sms_Gamer_3808
  * COLOR("color $ ", 0.99, STRING, NUMBER) // Returns colored version. Basically & -> §
  * COLOR_LTD("colorLtd $ $ ", 0.99, STRING, STRING, NUMBER) // Returns colored version but with limited colors.
  * GET_LAST_COLORS("getLastColors $ ", 0.99, STRING, NUMBER) // Gets last color in string. For ex: §aHello §bworld!  returns §b
- Any operators
  * EQUALS("$ == $", ANY, ANY, BOOLEAN)
  * NOT_EQUALS("$ != $", ANY, ANY, BOOLEAN)
- Player Operators
  * HAS_PERM("hasPerm $", STRING, BOOLEAN) // Does the player have this permission?
  * IS_OP("isOp", BOOLEAN) // Is the player opped?