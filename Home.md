# DAX formulas

## DATES
**Current date time**  
   DateTime.LocalNow()<br />  
**Hours between dates**  
   Duration.TotalHours([Date_A]-[Date_B])<br />  
**Check which day of the week it is**  
   Date.DayOfWeek([Date_A]) = 5<br />  


## CONDITIONS
**if else**  
   if a=0 then 1 else 0 

##  TEXT
Extract day number from date
Date.Day([date])
Text.From(number)
Text.From(date)


