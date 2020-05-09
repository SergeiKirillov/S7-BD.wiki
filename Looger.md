using LoggerInSystem;

LogSystem.Write("StanStart", Direction.ERROR, "Error connection!. Error - " + stan.Error(res));

где: 
public static void Write(string _className, Direction _clasMessage, string _MessageText)
* string _className - Класс/Метод откуда пришло сообщение
* Direction _clasMessage - в зависимости от перечисления {Ok, ERROR, WARNING, OkStanMessage, OkStanMessageNull, OkStan1s, OkStanPassportRulona, OkStanPerevalki} сообщение может быть записано
eventToConsole - вывод на консоль
eventToFile - вывод в файл
eventToSystem - вывод в журнал сообщений
eventToDebug - вывод в диагностическое окно
ELET:EventLogEntryType.Error - класс ошибки при выводе в журнал сообщений.