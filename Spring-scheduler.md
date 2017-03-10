
every min
>cornjob=0 * * * * *

every 2 min 
>cornjob=0 0/2 * * * *

every 5 min 
>cornjob=0 0/5 * * * *

every 15 min 
>cornjob=0 0/15 * * * *

every 30 min 
>cornjob=0 0/30 * * * *

every 30 min  (from 9:00 AM to 18:00 and from MON to FRI)
>cornjob=0 0/30 9-17 ? * MON-FRI

every 2 min  (from 9:00 AM to 18:00 and from MON to FRI)
>cornjob=0 0/2 9-17 ? * MON-FRI

every 5 min  (from 9:00 AM to 18:00 and from MON to FRI)
>cornjob=0 0/5 9-17 ? * MON-FRI

every 30 min  (from 9:00 AM to 18:00 and from MON to FRI)
>cornjob=0 0/30 9-17 ? * MON-FRI

a task to be executed at 10:15 AM on the 15th day of every month
> cron=0 15 10 15 * ?

at 2:10 PM and at 2:44 PM every Wednesday in the month of March
> 0 10,44 14 ? 3 WED 

at 10:15 AM on the last Friday of every month
> 0 15 10 ? * 6L

every November 11 at 11:11 AM
> 0 11 11 11 11 ?


the top of every hour of every day.
> 0 0 * * * * 

every ten seconds.
> */10 * * * * *

8, 9 and 10 o'clock of every day.
> 0 0 8-10 * * * 

8:00, 8:30, 9:00, 9:30 and 10 o'clock every day.
> 0 0/30 8-10 * * *

on the hour nine-to-five weekdays
> 0 0 9-17 * * MON-FRI

every Christmas Day at midnight
> 0 0 0 25 12 ?

fire at 6 am every day 
> 0 0 6 * * * 

Fire at 10:15 AM every day during the year 2016
> @Scheduled(cron = "0 15 10 * * ? 2016")   