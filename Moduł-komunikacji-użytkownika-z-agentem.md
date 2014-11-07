# Moduł komunikacji użytkownika z agentem

## Działanie
Rozkazy dla agenta wprowadzane są głosowo, w języku angielskim, przy pomocy Web Speech API. Dalej korzystając z taggera w bibliotece Node.js, zdanie rozbijane jest na mniejsze, a te z kolei są precyzowane do wzorca przy pomocy słownika synonimów korzystając z Thesaurus API. Jeśli rozkaz nie pasuje do wzorca zwracany jest komunikat błedu. Jeśli jest jednak zgodny z wzorcem, dodawany jest do kolejki rozkazów, które dalej są wykonywane przez moduł kontrolera agenta.
