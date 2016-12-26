Definitions.

TZSPEC      = (LOCAL/|UNIVERSAL/)

Rules.

[%]{TZSPEC}?(:+z|[a-zA-Z])       :
        {token, {function, TokenLine, to_function(TokenChars)}}.
.                  : {token, {string, TokenLine, TokenChars}}.
(%%)               : {token, {string, TokenLine, "%"}}.

Erlang code.

-include("elogger_format_dt.hrl").

-spec to_function(Chars :: string()) -> {atom(), local_or_universal()} .
to_function("%LOCAL/" ++ Cs) -> to_function(Cs, local);
to_function("%UNIVERSAL/" ++ Cs) -> to_function(Cs, universal);
to_function([$% | Cs])     -> to_function(Cs, local).

-spec to_function(Chars :: string(), TZ :: local_or_universal()) ->
    {atom(), local_or_universal()}.
%% %a: locale's abbreviated weekday name (e.g., Sun)
to_function("a", TZ) -> to_func(abbreviated_weekday_name, TZ);
%% %A: locale's full weekday name (e.g., Sunday)
to_function("A", TZ) -> to_func(full_weekday_name, TZ);
%% %b: locale's abbreviated month name (e.g., Jan)
to_function("b", TZ) -> to_func(abbreviated_month_name, TZ);
%% %B: locale's full month name (e.g., January)
to_function("B", TZ) -> to_func(full_month_name, TZ);
%% %c: locale's date and time (e.g., Thu Mar 3 23:05:25 2005)
to_function("c", TZ) -> to_func(date_and_time, TZ);
%C : century; like %Y, except omit last two digits (e.g., 20)
to_function("C", TZ) -> to_func(century, TZ);
%% %d: day of month (e.g, 01)
to_function("d", TZ) -> to_func(day_of_month, TZ);
%% %D: date; same as %m/%d/%y
to_function("D", TZ) -> to_func(date_uk_fmt, TZ);
%% %e: day of month, space padded; same as %_d
to_function("e", TZ) -> to_func(day_of_month_space_padded, TZ);
%% %F: full date; same as %Y-%m-%d
to_function("F", TZ) -> to_func(full_date, TZ);
%% %g: last two digits of year of ISO week number (see %G)
to_function("g", TZ) -> to_func(years_last_two_digits, TZ);
%% %G: year of ISO week number (see %V); normally useful only with %V
to_function("G", TZ) -> to_func(year_of_week_number, TZ);
%% %h: same as %b
to_function("h", TZ) -> to_func(abbreviated_month_name, TZ);
%% %H: hour (00..23y)
to_function("H", TZ) -> to_func(hour_24, TZ);
%% %I: hour (01..12)
to_function("I", TZ) -> to_func(hour_12, TZ);
%% %j: day of year (001..366)
to_function("j", TZ) -> to_func(day_of_year, TZ);
%% %k: hour ( 0..23)
to_function("k", TZ) -> to_func(hour_24, TZ);
%% %l: hour ( 1..12)
to_function("l", TZ) -> to_func(hour_12, TZ);
%% %m: month (01..12)
to_function("m", TZ) -> to_func(month, TZ);
%% %M: minute (00..59)
to_function("M", TZ) -> to_func(minute, TZ);
%% %n: a newline
to_function("n", TZ) -> to_func(new_line, TZ);
%% %N: nanoseconds (000000000..999999999)
to_function("N", TZ) -> to_func(nanoseconds, TZ);
%% %p: locale's equivalent of either AM or PM; blank if not known
to_function("p", TZ) -> to_func(am_or_pm, TZ);
%% %P: like %p, but lower case
to_function("P", TZ) -> to_func(am_or_pm_lower, TZ);
%% %r: locale's 12-houry clock time (e.g., 11:11:04 PM)
to_function("r", TZ) -> to_func(clock_time, TZ);
%% %R: 24-hour hour and minute; same as %H:%M
to_function("R", TZ) -> to_func(hour_and_minute, TZ);
%% %s: seconds since 1970-01-01 00:00:00 UTC
to_function("s", TZ) -> to_func(seconds_since_1970, TZ);
%% %S: second (00..60)
to_function("S", TZ) -> to_func(seconds, TZ);
%% %t: a tab
to_function("t", TZ) -> to_func(tab, TZ);
%% %T: time; same as %H:%M:%S
to_function("T", TZ) -> to_func(simple_time, TZ);
%% %u: day of week (1..7); 1 is Monday
to_function("u", TZ) -> to_func(day_of_week_7, TZ);
%% %U: week number of year, with Sunday as first day of week (00..53)
to_function("U", TZ) -> to_func(week_number_of_year_sunday, TZ);
%% %V: ISO week number, with Monday as first day of week (01..53)
to_function("V", TZ) -> to_func(week_number_of_year_monday, TZ);
%% %w: day of week (0..6); 0 is Sunday
to_function("w", TZ) -> to_func(day_of_week_6, TZ);
%% %W: week number of year, with Monday as first day of week (00..53)
to_function("W", TZ) -> to_func(week_number_of_year_monday, TZ);
%% %x: locale's date representation (e.g., 12/31/99)
to_function("x", TZ) -> to_func(date_repr, TZ);
%% %X: locale's time representation (e.g., 23:13:48)
to_function("X", TZ) -> to_func(time_repr, TZ);
%% %y: last two digits of year (00..99)
to_function("y", TZ) -> to_func(years_last_two_digits, TZ);
%% %Y: year
to_function("Y", TZ) -> to_func(year, TZ);
%% %z: +hhmm numeric timezone (e.g., -0400)
to_function("z", TZ) -> to_func(numeric_timezone, TZ);
%% %:z: +hh:mm numeric timezone (e.g., -04:00)
to_function(":z", TZ) -> to_func(numeric_timezone_colon_separated, TZ);
%% %::z: +hh:mm:ss numeric time zone (e.g., -04:00:00)
to_function("::z", TZ) -> to_func(numeric_timezone_strict, TZ);
%% %:::z: numeric time zone with : to necessary precision (e.g., -04, +05:30)
to_function(":::z", TZ) -> to_func(numeric_timezone_no_necessary, TZ);
%% %Z:    alphabetic time zone abbreviation (e.g., EDT)
to_function("Z", TZ) -> to_func(timezone_abbreviation, TZ);
to_function("log", TZ) -> to_func(log_entry, TZ);
to_function([], TZ) -> to_func(do_nothing, TZ).

to_func(Name, TZ) ->
    {Name, TZ}.




%%%=============================================================================
%%% Copyright (C) 2016, Vocalink
%%% Header for timestamp formatting related modules
%%%=============================================================================
-type local_or_universal() :: local | universal.
-type fmt_token()          :: {function, integer(), {atom(), local_or_universal()}} |
                              {string, integer(), string()}.

-define(DEF_TIMESTAMP_FMT, "%d %b %Y-%H:%M:%S.%N,").

-record(date_info, {
          local_time     :: calendar:datetime(),
          timezone_diff  :: number(),
          universal_time :: calendar:datetime(),
          microsecs      :: non_neg_integer(),
          log_entry      :: binary()
         }).

%% the parser will put the required datetime into format_dt_info.date_time
%% from #date_info.local_time or #date_info.universal_time depending on
%% format specified, so functions in format_dt don't have to check...
-record(format_dt_info, {
          date_time      :: calendar:datetime(),
          timezone_diff  :: number(),
          universal_time :: calendar:datetime(),
          microsecs      :: non_neg_integer(),
          log_entry      :: binary()
         }).
elogger_format