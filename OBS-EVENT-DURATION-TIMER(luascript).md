this is obs timer plugin for event duration to display EVENT imfomations.

https://github.com/sokudon/deresute/blob/master/OBSdere.lua
<pre>
//usage all out sample
OS time: %N %n elapsed time %K %t Japan time: %JST %n Remaining time: %L %t%t Start time: %SJ%n Event time: %I %t%t End time %EJ% T%P%%n%Q
</pre>
<img src="https://github.com/sokudon/deresute/blob/master/OBSdere.lua%20duration.png">
support START/END time description format ISO8601/unix/local(depends on your OS clock settting).
recommanded ISO8601/unix format becasuse local time is defferent...
CAUTION!! local time depends on urOS setting,if u donot use !!recommanded ISO8601/unix!!,maybe incorrect timer..
<img src="https://github.com/sokudon/deresute/blob/master/obs_duration_iso8601.png">
<img src="https://github.com/sokudon/deresute/blob/master/obs_duration_unix.png">
<img src="https://github.com/sokudon/deresute/blob/master/obs_duration_loca%20time.png">
localtime+"U"chara datetime force UTC offset to avoid inncorrect time setting."U" value OBS-UI worldtime UTC setting
force UTC offset applyed, YYYY/MM/DD HH:mmU   try to change ISO8601 format=> YYYY/MM/DDTHH:mm:00+(UTC- OFFSET)<br>
<a href="#JST"></a>standart some TIMEstring support.eX: 2020/06/22  01:44JST  parsered as JST(^^)
<pre>
NZDT	+1300
FJST	+1300
NZST	+1200
FJT	+1200
AEDT	+1100
ACDT	+1030
ChST	+1000
AEST	+1000
ACST	+0930
WIT	+0900
PWT	+0900
KST	+0900
JST	+0900
AWDT	+0900
WITA	+0800
PHT	+0800
MYT	+0800
HKT	+0800
CST	+0800
BNT	+0800
AWST	+0800
WIB	+0700
ICT	+0700
MMT	+0630
CCT	+0630
BTT	+0600
BDT	+0600
NPT	+0545
IST	+0530
PKT	+0500
IRDT	+0430
AFT	+0430
GST	+0400
IRST	+0330
IDT	+0300
EEST	+0300
EAT	+0300
IST	+0200
EET	+0200
CEST	+0200
CAT	+0200
WEST	+0100
WAT	+0100
CET	+0100
BST	+0100
WET	+0000
UTC	+0000
GMT	+0000
SST	-1100
HST	-1000
AKST	-0900
PST	-0800
AKDT	-0800
PDT	-0700
MST	-0700
MDT	-0600
CST	-0600
PET	-0500
EST	-0500
ECT	-0500
CST	-0500
COT	-0500
CDT	-0500
EDT	-0400
CLT	-0400
CDT	-0400
BOT	-0400
UYT	-0300
CLST	-0300
BRT	-0300
ART	-0300
</pre>
<img src="https://github.com/sokudon/deresute/blob/master/obs_force_utc.png">
<img src="https://github.com/sokudon/deresute/blob/master/obs.timestring.png">
korean millionlive endtime setting for oversea games.<br>
LOCAL+TIMEST;  2020/06/27 21:00KST<br>
ISO8601     ;  2020-06-27T21:00:00+09:00<br>
<img src="https://github.com/sokudon/deresute/blob/master/obs_timer1.png">
chinese millionlive endtime setting for oversea games.<br>
LOCAL+TIMEST;  2020/06/27 21:00HKT<br>
ISO8601     ;  2020-06-27T21:00:00+08:00<br>
<img src="https://github.com/sokudon/deresute/blob/master/mirion_cn.png">
<img src="https://github.com/sokudon/deresute/blob/master/obs_timer2.png">

OBS multi clock  sample::OS(this UTC0),OBS UTC setting +10.00,JPtime +0900<br>
<img src="https://github.com/sokudon/deresute/blob/master/obs_multi-clock.png">
<pre>
%T Event name/Title
%N Current time !!!!!OS dependent!!!!!, time format possible
%JST Japan time, time format available
%UTC UTC ffset time OBS setting, time format available
%I event period, remaining format support
%T title name
Supports %K elapsed time and remaining format
%L Remaining time, remaining format support
%P progress%
%Q progress bar
%SJ event start Japan time
%SU event start UTC offset time OBS setting
%S event start time !!!!!OS dependent!!!!!
%EJ event end Japan time
%EU event end UTC offset time OBS setting
%E event end time !!!!!OS dependent!!!!!

// Time format list
%Y-%m-%dT%H:%M:%S%z (%a) => 2020-06-02T01:52:00+0900 (Tue day)
--%a Locale's abbreviated weekday name (Sun..Sat)
--%A Locale's full weekday name, variable length (Sunday..Saturday)
--%b Locale abbreviated month name (Jan..Dec)
--%B Locale full month name, variable length (January..December)
--%c locale date and time (Sat Nov 4 12:02:33 EST
--%d Day of month (01..31)
--%D Date (mm/dd/yy)
--%H hour, using a 24-hour clock (23) [00-23] hours
--Same as %h %b
--%I hour, using a 12-hour clock (11) [01-12] Set with time ampm %p
--%j Day of year (001..366)
--%k hour (0..23)
--%l hour (1..12)
--%M minute (48) [00-59] minutes
--%m month (09) [01-12] month
--%n newline
--%p AM or PM locale
--%r time, 12 hours (hh:mm:ss [AP]M)
--%S second (10) [00-61] seconds
--%s number of seconds since 1970-01-01 0:00:00 UTC (nonstandard extension)
--%T time, 24 hours (hh:mm:ss)
--%t horizontal tab
--%U Week of the year with Sunday as the first day of the week (00..53)
--%V week number

--%w weekday (3) [0-6 = Sunday-Saturday] Weekday number
--%w day of week (0..6) (0 is Sunday)
--%W Week of year (00..53) with Monday as the first day of the week
--%x date (e.g., 09/16/98) date
--%X time (e.g., 23:48:10) Hour Minute Second
--%X Locale time representation (%H:%M:%S)
--%x locale date representation (mm/dd/yy)
--%Y full year (1998) year
--%y two-digit year (98) [00-99] Two digit year
--%y last two digits of year (00..99)
--%Y year (1970...)
--%Z time zone (eg EDT), or none if time zone cannot be determined
--Summer time of %z timezone,osdate

// List of remaining formats,added DMSserial compare original ver
%d %hh:%mm:%ss (%hs hour, %ds day) => day hour:minute:second (hour serial, day series)
%HH Infinite time, round down
%MM Infinity, round down
%SS infinite seconds, rounded down
%hh Time within 24 hours, rounded down to the nearest whole number
%mm Rounded down to the nearest 60 minutes
%ss Seconds within 60 seconds, rounded down to the nearest whole number
%ds infinite time, decimal 3 digits
%hs infinity, decimal 3 digits
%ms infinite seconds, decimal 3 digits
%H tostring(hours_infinite)) infinite 1-digit version
%M tostring(minutes_infinite))
%S tostring(seconds_infinite))
%d to string(days)) Number of days, rounded down to 1 digit
%h tostring(hours)) 24 hours to the rest 1 digit version
%m tostring(minutes))
%s tostring(seconds))
%t to string(tenths)) miri seconds
</pre>

------------------------------------------------------------------------------------
added IMS@S birthday database version(game&idolbirthday).YES im im@s fun(^^)
https://github.com/sokudon/deresute/blob/master/date-and-time_imasbirth.lua

WEB-JSver(i think WEBverhtml-obsweb-source is greatful but takes a long time to complete than luascript version.)<br>
imasgame  https://script.google.com/macros/s/AKfycbxnHzSLqLXRRX4FbsbcZaPW1_l5gXKrAqfyzoSjyWhJKAm_XNs/exec<br>
deresute  https://script.google.com/macros/s/AKfycbxppgaC0MqqXLeIiDdv9T_K_6KtnLqYr5BGnyEK_Q/exec<br>
mirisita  https://script.google.com/macros/s/AKfycbyvyGftWiIHOyIGpn9cW01uHQHiHe3t7WYCCax4LuL4PYw4L5M/exec<br>
//game event timers<br>
mirisita event  http://sokudon.s17.xrea.com/ibetimer.html<br>
deresute event  http://sokudon.s17.xrea.com/cgss_ibetimer.html<br>
mirisita(JP,KR,CN)/deresute https://script.google.com/macros/s/AKfycbwe4_OCeT_uZtug_R4XWnGFORRPr6Dwzbal2n-B8z90Fgk5bTR7/exec<br>

<pre>
--All out sample
--%UTC%n%c%DST%n%x%X%z%n%s%n%ISO%n%ISOZ%n%VR%m month %d day (%Vw)%H hour %M minute %S seconds
</pre>
<img src="https://github.com/sokudon/deresute/blob/master/date-and-time_imasbirth.lua%20birthday.png">
<pre>
--Multiple time zones
--%JST%nUTC+?? %UTC%nUTC Coordinated time %ISOZ%nISO8601 %ISO%n

--Provide information on imass
--%JST%n%i%n%J%is%n%K%it%n%E%ie%n

--birthday
--%JST%n%in%n%ib%n%ic

--Independent expansion 2020/04/17
--%EM I have a birthday

--%E debug character 1 service end date
--%J Debug character 2 Service start date
--%K debug character 3 year anniversary
--$i name of the game, freeze prevention
--%is elapsed time from the anniversary time
--Time until the anniversary of Aimas
--%ie Elapsed time from the service end time of Aimas (no display if there is no data)
--%ib Idol name birthday
--%ic Time until idol name birthday
--%in Idol name
--%UTC worldtime set UTC setting, display UI setting time from UTC standard time, daylight saving time not supported
--%JST ISO 8601 display Japan time
--%ISO ISO8601 display local time
--%ISOZ ISO8601 display UTC time
--%Z Without summer time zone time difference information, Originally it is a time zone string but it cannot be used because it is garbled ()
--%ZZ timezone,HH:mm timezone No summer time zone time difference information
--%zz Daylight saving time + Time difference information HH:mm
--%DST Output whether it is daylight saving time. With the argument "J", daylight saving time
--%s unixtime,but freeze prevention
--%VR--%Vr--%VH--%Vh--%VS--%Vs--%VT--%Vt Japan's Japanese calendar, starting year only
</pre>
THANKS
ORIGINAL-SRC
https://obsproject.com/forum/resources/date-and-time.644/
https://obsproject.com/forum/resources/advanced-timer.637/
PARSE-JSON
https://gist.github.com/zwh8800/9b0442efadc97408ffff248bc8573064
get timezone diff(correctly daylight/summer time)
http://lua-users.org/wiki/TimeZone