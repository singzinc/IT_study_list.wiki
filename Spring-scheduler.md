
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