# HTTP-метод **Monthlybalance**
<адрес базы>/hs/MonthlyBalances/list?begin=20150101&end=20190101

***

предназначен для получения остатков по месяцам в рамках подразделения и статьи движения
[модуль](https://github.com/sk-business-set/balance/blob/master/balance/src/HTTPServices/MonthlyBalances/Module.bsl)
 Параметры:
* _begin_ - начало запрашиваемого периода
* _end_ - конец запрашиваемого периода
* _movement_ -  статья движения 
* _subdivision_ - подразделение

Возвращаемое значение:
 HTTPСервисОтвет - возвращает суммы остатков и оборотов на конец месяца