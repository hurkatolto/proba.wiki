%%%-------------------------------------------------------------------
%%% @copyright (C) 2016, Vocalink
%%% @doc
%%% Implement formatting options for logging as described for the
%%% format string of linux's date command.
%%%
%%% Additionally the %LOCAL/ && %UNIVERSAL/ modifiers can be used
%%% (e.g.: %UNIVERSAL/Y: The year of the current universal time).
%%% By default local time is used.
%%% @end
%%%-------------------------------------------------------------------
-module(elogger_format_dt).

-include("elogger_format_dt.hrl").

-export([get_format_tokens/1,
         format/2,
         format/3]).

-export([abbreviated_weekday_name/1,
         abbreviated_month_name/1,
         full_weekday_name/1,
         full_month_name/1,
         date_and_time/1,
         century/1,
         day_of_month/1,
         date_uk_fmt/1,
         day_of_month_space_padded/1,
         full_date/1,
         years_last_two_digits/1,
         year_of_week_number/1,
         hour_24/1,
         hour_12/1,
         day_of_year/1,
         month/1,
         minute/1,
         new_line/1,
         nanoseconds/1,
         am_or_pm/1,
         am_or_pm_lower/1,
         clock_time/1,
         hour_and_minute/1,
         seconds_since_1970/1,
         seconds/1,
         tab/1,
         simple_time/1,
         week_number_of_year_sunday/1,
         week_number_of_year_monday/1,
         day_of_week_7/1,
         day_of_week_6/1,
         date_repr/1,
         time_repr/1,
         year/1,
         numeric_timezone/1,
         numeric_timezone_colon_separated/1,
         numeric_timezone_strict/1,
         numeric_timezone_no_necessary/1,
         timezone_abbreviation/1,
         log_entry/1,
         do_nothing/1]).

%%%=============================================================================
%%% Exported functions
%%%=============================================================================

%%-------------------------------------------------------------------
%% @doc
%% Calling the lex module generates the tokens representing the
%% format string.
%% @end
%%-------------------------------------------------------------------
-spec get_format_tokens(string()) ->
    list(fmt_token()).
get_format_tokens(Format) ->
    {ok, Tokens, _} = elogger_format_dt_lexer:string(Format),
    Tokens.

%%-------------------------------------------------------------------
%% @doc
%% Format message with the given format string. By default the
%% message is empty
%% @end
%%-------------------------------------------------------------------
-spec format(erlang:now(), list(fmt_token())) ->
    binary().
format(Now, Fmt) ->
    format(Now, Fmt, []).

%%-------------------------------------------------------------------
%% @doc
%% Format message with the given format string.
%% @end
%%-------------------------------------------------------------------
-spec format(erlang:now(), list(fmt_token()), string()) ->
    binary().
format(Now, Tokens, Message) ->
    list_to_binary(format_timestamp(Tokens, current_date_info(Message, Now))).

%%-------------------------------------------------------------------
%% @doc
%% %a: locale's abbreviated weekday name (e.g., Sun)
%% @end
%%-------------------------------------------------------------------
-spec abbreviated_weekday_name(#format_dt_info{}) ->
    binary().
abbreviated_weekday_name(#format_dt_info{date_time = DT} = _Info) ->
    DayOfWeek = day_of_week(DT),
    lists:nth(DayOfWeek, day_abbreviations()).

%%-------------------------------------------------------------------
%% @doc
%% %b: locale's abbreviated month name (e.g., Jan)   (&&!)
%% %h: same as %b
%% @end
%%-------------------------------------------------------------------
-spec abbreviated_month_name(#format_dt_info{}) ->
    string().
abbreviated_month_name(#format_dt_info{date_time = DT}) ->
    {{_, M, _}, _} = DT,
    lists:nth(M, abbreviated_month_names()).

%%-------------------------------------------------------------------
%% @doc
%% %A: locale's full weekday name (e.g., Sunday)
%% @end
%%-------------------------------------------------------------------
-spec full_weekday_name(#format_dt_info{}) ->
    string().
full_weekday_name(#format_dt_info{date_time = DT}) ->
    DayOfWeek = day_of_week(DT),
    lists:nth(DayOfWeek, day_names()).

%%-------------------------------------------------------------------
%% @doc
%% %B: locale's full month name (e.g., January)
%% @end
%%-------------------------------------------------------------------
-spec full_month_name(#format_dt_info{}) ->
    string().
full_month_name(#format_dt_info{date_time = DT}) ->
    {{_, M, _}, _} = DT,
    lists:nth(M, full_month_names()).

%%-------------------------------------------------------------------
%% @doc
%% %c: locale's date and time (e.g., Thu Mar 3 23:05:25 2005)
%% @end
%%-------------------------------------------------------------------
-spec date_and_time(#format_dt_info{}) ->
    string().
date_and_time(#format_dt_info{date_time = DT}) ->
    {{Y, M, D}, {H, Min, S}} = DT,
    DayOfWeek = day_of_week(DT),
    DayName = lists:nth(DayOfWeek, day_abbreviations()),
    MonthName = lists:nth(M, abbreviated_month_names()),
    fmt("~s ~s ~p ~2..0B:~2..0B:~2..0B ~4..0B",
        [DayName, MonthName, D, H, Min, S, Y]).

%%-------------------------------------------------------------------
%% @doc
%% %C : century; like %Y, except omit last two digits (e.g., 20)
%% @end
%%-------------------------------------------------------------------
-spec century(#format_dt_info{}) ->
    string().
century(#format_dt_info{date_time = DT}) ->
    {{Y, _, _}, _} = DT,
    C = Y div 100,
    fmt("~p", [C]).

%%-------------------------------------------------------------------
%% @doc
%% %d: day of month (e.g, 01)
%% @end
%%-------------------------------------------------------------------
-spec day_of_month(#format_dt_info{}) ->
    string().
day_of_month(#format_dt_info{date_time = DT}) ->
    {{_, _, M}, _} = DT,
    fmt("~2..0B", [M]).

%%-------------------------------------------------------------------
%% @doc
%% %D: date; same as %m/%d/%y
%% @end
%%-------------------------------------------------------------------
-spec date_uk_fmt(#format_dt_info{}) ->
    string().
date_uk_fmt(#format_dt_info{date_time = DT}) ->
    {{Y, M, D}, _} = DT,
    Year = Y rem 100,
    fmt("~2..0B/~2..0B/~2..0B", [M, D, Year]).

%%-------------------------------------------------------------------
%% @doc
%% %e: day of month, space padded; same as %_d
%% @end
%%-------------------------------------------------------------------
-spec day_of_month_space_padded(#format_dt_info{}) ->
    string().
day_of_month_space_padded(#format_dt_info{date_time = DT}) ->
    {{_, _, D}, _} = DT,
    fmt("~2b", [D]).

%%-------------------------------------------------------------------
%% @doc
%% %F: full date; same as %Y-%m-%d
-spec full_date(#format_dt_info{}) ->
    string().
full_date(#format_dt_info{date_time = DT}) ->
    {{Y, M, D}, _} = DT,
    fmt("~4..0B-~2..0B-~2..0B", [Y, M, D]).

%%-------------------------------------------------------------------
%% @doc
%% %g: last two digits of year of ISO week number (see %G)
%% @end
%%-------------------------------------------------------------------
-spec years_last_two_digits(#format_dt_info{}) ->
    string().
years_last_two_digits(#format_dt_info{date_time = DT}) ->
    {{Y, _, _}, _} = DT,
    Year = Y rem 100,
    fmt("~p", [Year]).

%%-------------------------------------------------------------------
%% @doc
%% %G: year of ISO week number (see %V); normally useful only with %V
%% @end
%%-------------------------------------------------------------------
-spec year_of_week_number(#format_dt_info{}) ->
    string().
year_of_week_number(#format_dt_info{date_time = DT}) ->
    {{Y, _, _}, _} = DT,
    fmt("~p", [Y]).


%%-------------------------------------------------------------------
%% @doc
%% %H: hour (00..23y)
%% @end
%%-------------------------------------------------------------------
-spec hour_24(#format_dt_info{}) ->
    string().
hour_24(#format_dt_info{date_time = DT}) ->
    {_, {H, _, _}} = DT,
    fmt("~2..0B", [H]).

%%-------------------------------------------------------------------
%% @doc
%% %I: hour (01..12)
%% @end
%%-------------------------------------------------------------------
-spec hour_12(#format_dt_info{}) ->
    string().
hour_12(#format_dt_info{date_time = DT}) ->
    {_, {H, _, _}} = DT,
    Hour = case H rem 12 of
               0 -> 12;
               _ -> H rem 12
           end,
    fmt("~2..0B", [Hour]).

%%-------------------------------------------------------------------
%% @doc
%% %j: day of year (001..366)
%% @end
%%-------------------------------------------------------------------
-spec day_of_year(#format_dt_info{}) ->
    string().
day_of_year(#format_dt_info{date_time = DT}) ->
    {{Y, M, D}, _} = DT,
    DayOf = day_of_the_year(Y, M, D),
    fmt("~3..0B", [DayOf]).

%%-------------------------------------------------------------------
%% @doc
%% %m: month (01..12)
%% @end
%%-------------------------------------------------------------------
-spec month(#format_dt_info{}) ->
    string().
month(#format_dt_info{date_time = DT}) ->
    {{_, M, _}, _} = DT,
    fmt("~2..0B", [M]).

%%-------------------------------------------------------------------
%% @doc
%% %M: minute (00..59)
%% @end
%%-------------------------------------------------------------------
-spec minute(#format_dt_info{}) ->
    string().
minute(#format_dt_info{date_time = DT}) ->
    {_, {_, M, _}} = DT,
    fmt("~2..0B", [M]).


%% %n: a newline
-spec new_line(#format_dt_info{}) ->
    string().
new_line(#format_dt_info{date_time = _DT}) ->
    "\n".

%%-------------------------------------------------------------------
%% @doc
%% %N: nanoseconds (000000000..999999999)
%% @end
%%-------------------------------------------------------------------
-spec nanoseconds(#format_dt_info{}) ->
    string().
nanoseconds(#format_dt_info{microsecs = Micros}) ->
    fmt("~6..0B", [Micros]).

%%-------------------------------------------------------------------
%% @doc
%% %p: locale's equivalent of either AM or PM; blank if not known
%% @end
%%-------------------------------------------------------------------
-spec am_or_pm(#format_dt_info{}) ->
    string().
am_or_pm(#format_dt_info{date_time = DT}) ->
    {_, {H, _, _}} = DT,
    case H < 12 of
        true -> fmt("AM", []);
        false -> fmt("PM", [])
    end.

%%-------------------------------------------------------------------
%% @doc
%% %P: like %p, but lower case
%% @end
%%-------------------------------------------------------------------
-spec am_or_pm_lower(#format_dt_info{}) ->
    string().
am_or_pm_lower(#format_dt_info{date_time = DT}) ->
    {_, {H, _, _}} = DT,
    case H < 12 of
        true -> fmt("am", []);
        false -> fmt("pm", [])
    end.

%%-------------------------------------------------------------------
%% @doc
%% %r: locale's 12-houry clock time (e.g., 11:11:04 PM)
%% @end
%%-------------------------------------------------------------------
-spec clock_time(#format_dt_info{}) ->
    string().
clock_time(#format_dt_info{date_time = DT}) ->
    {_, {H0, M, S}} = DT,
    H = case H0 of
            0 -> 12;
            _ -> H0 rem 12
        end,
    AmOrPm =
        case H0 < 12 of
            true -> "AM";
            false -> "PM"
        end,
    fmt("~2..0B:~2..0B:~2..0B ~s", [H, M, S, AmOrPm]).

%%-------------------------------------------------------------------
%% @doc
%% %R: 24-hour hour and minute; same as %H:%M
%% @end
%%-------------------------------------------------------------------
-spec hour_and_minute(#format_dt_info{}) ->
    string().
hour_and_minute(#format_dt_info{date_time = DT}) ->
    {_, {H, M, _S}} = DT,
    fmt("~2..0B:~2..0B", [H, M]).

%%-------------------------------------------------------------------
%% @doc
%% %s: seconds since 1970-01-01 00:00:00 UTC
%% @end
%%-------------------------------------------------------------------
-spec seconds_since_1970(#format_dt_info{}) ->
    string().
seconds_since_1970(#format_dt_info{date_time = DT}) ->
    Secs1 = calendar:datetime_to_gregorian_seconds({{1970, 1, 1}, {0, 0, 0}}),
    Secs2 = calendar:datetime_to_gregorian_seconds(DT),
    fmt("~p", [Secs2 - Secs1]).

%%-------------------------------------------------------------------
%% @doc
%% %S: second (00..60)
%% @end
%%-------------------------------------------------------------------
-spec seconds(#format_dt_info{}) ->
    string().
seconds(#format_dt_info{date_time = DT}) ->
    {_, {_, _, S}} = DT,
    fmt("~2..0B", [S]).


%%-------------------------------------------------------------------
%% @doc
%% %t: a tab
%% @end
%%-------------------------------------------------------------------
-spec tab(#format_dt_info{}) ->
    string().
tab(#format_dt_info{date_time = _DT}) ->
    "\t".

%%-------------------------------------------------------------------
%% @doc
%% %T: time; same as %H:%M:%S
%% @end
%%-------------------------------------------------------------------
-spec simple_time(#format_dt_info{}) ->
    string().
simple_time(#format_dt_info{date_time = DT}) ->
    {_, {H, M, S}} = DT,
    fmt("~2..0B:~2..0B:~2..0B", [H, M, S]).

%%-------------------------------------------------------------------
%% @doc
%% %u: day of week (1..7); 1 is Monday
%% @end
%%-------------------------------------------------------------------
-spec day_of_week_7(#format_dt_info{}) ->
    string().
day_of_week_7(#format_dt_info{date_time = DT}) ->
    fmt("~p", [day_of_week(DT)]).

%%-------------------------------------------------------------------
%% @doc
%% %w: day of week (0..6); 0 is Sunday
-spec day_of_week_6(#format_dt_info{}) ->
    string().
day_of_week_6(#format_dt_info{date_time = DT}) ->
    fmt("~p", [day_of_week(DT) rem 7]).

%%-------------------------------------------------------------------
%% @doc
%% %U: week number of year, with Sunday as first day of week (00..53)
%% @end
%%-------------------------------------------------------------------
-spec week_number_of_year_sunday(#format_dt_info{}) ->
    string().
week_number_of_year_sunday(#format_dt_info{date_time = DT}) ->
    {Date, _} = DT,
    {_, WeekNum0} = calendar:iso_week_number(Date),
    WeekNum =
        case day_of_week(DT) =:= 7 of
            true ->
                %% SUN -> WeekNum--
                WeekNum0 - 1;
            false ->
                WeekNum0
        end,
    fmt("~p", [WeekNum]).

%%-------------------------------------------------------------------
%% @doc
%% %V: ISO week number, with Monday as first day of week (01..53)
%% @end
%%-------------------------------------------------------------------
-spec week_number_of_year_monday(#format_dt_info{}) ->
    string().
week_number_of_year_monday(#format_dt_info{date_time = DT}) ->
    {Date, _} = DT,
    {_, WeekNum} = calendar:iso_week_number(Date),
    fmt("~p", [WeekNum]).

%%-------------------------------------------------------------------
%% @doc
%% %x: locale's date representation (e.g., 12/31/99)
%% @end
%%-------------------------------------------------------------------
-spec date_repr(#format_dt_info{}) ->
    string().
date_repr(#format_dt_info{date_time = DT}) ->
    {{Y, M, D}, _} = DT,
    Year = Y rem 100,
    fmt("~2..0B/~2..0B/~2..0B", [M, D, Year]).

%%-------------------------------------------------------------------
%% @doc
%% %X: locale's time representation (e.g., 23:13:48)
%% @end
%%-------------------------------------------------------------------
-spec time_repr(#format_dt_info{}) ->
    string().
time_repr(#format_dt_info{date_time = DT}) ->
    {_, {H, M, S}} = DT,
    fmt("~2..0B:~2..0B:~2..0B", [H, M, S]).

%%-------------------------------------------------------------------
%% @doc
%% %Y: year
%% @end
%%-------------------------------------------------------------------
-spec year(#format_dt_info{}) ->
    string().
year(#format_dt_info{date_time = DT}) ->
    {{Y, _, _}, _} = DT,
    fmt("~p", [Y]).

%%-------------------------------------------------------------------
%% @doc
%% %z: +hhmm numeric timezone (e.g., -0400)
%% @end
%%-------------------------------------------------------------------
-spec numeric_timezone(#format_dt_info{}) ->
    string().
numeric_timezone(#format_dt_info{timezone_diff = TZ}) ->
    {TZSign, TZHours, TZMins} = get_tz_data(TZ),
    fmt("~s~2..0B~2..0B", [TZSign, TZHours, TZMins]).

%%-------------------------------------------------------------------
%% @doc
%% %:z: +hh:mm numeric timezone (e.g., -04:00)
%% @end
%%-------------------------------------------------------------------
-spec numeric_timezone_colon_separated(#format_dt_info{}) ->
    string().
numeric_timezone_colon_separated(#format_dt_info{timezone_diff = TZ}) ->
    {TZSign, TZHours, TZMins} = get_tz_data(TZ),
    fmt("~s~2..0B:~2..0B", [TZSign, TZHours, TZMins]).

%%-------------------------------------------------------------------
%% @doc
%% %::z: +hh:mm:ss numeric time zone (e.g., -04:00:00)
%% @end
%%-------------------------------------------------------------------
-spec numeric_timezone_strict(#format_dt_info{}) ->
    string().
numeric_timezone_strict(#format_dt_info{timezone_diff = TZ}) ->
    {TZSign, TZHours, TZMins} = get_tz_data(TZ),
    fmt("~s~2..0B:~2..0B:00", [TZSign, TZHours, TZMins]).

%%-------------------------------------------------------------------
%% @doc
%% %:::z: numeric time zone with : to necessary precision (e.g., -04, +05:30)
%% @end
%%-------------------------------------------------------------------
-spec numeric_timezone_no_necessary(#format_dt_info{}) ->
    string().
numeric_timezone_no_necessary(#format_dt_info{timezone_diff = TZ}) ->
    {TZSign, TZHours, TZMins} = get_tz_data(TZ),
    case TZMins =:= 0 of
        true ->  fmt("~s~2..0B", [TZSign, TZHours]);
        false -> fmt("~s~2..0B:~2..0B", [TZSign, TZHours, TZMins])
    end.

%%-------------------------------------------------------------------
%% @doc
%% %Z:    alphabetic time zone abbreviation (e.g., EDT)
%% @end
%%-------------------------------------------------------------------
-spec timezone_abbreviation(#format_dt_info{}) ->
    string().
timezone_abbreviation(#format_dt_info{date_time = _DT}) ->
    "".

%%-------------------------------------------------------------------
%% @doc
%% %log:    finally the log entry itself
%% @end
%%-------------------------------------------------------------------
-spec log_entry(#format_dt_info{}) ->
    string().
log_entry(#format_dt_info{log_entry = Msg}) ->
    binary_to_list(Msg).

%%-------------------------------------------------------------------
%% @doc
%% %:    skip
%% @end
%%-------------------------------------------------------------------
-spec do_nothing(#format_dt_info{}) ->
    string().
do_nothing(#format_dt_info{date_time = _DT}) ->
    [].

%%%=============================================================================
%%% Internal functions
%%%=============================================================================

-spec current_date_info(string(), erlang:now()) ->
    #date_info{}.
current_date_info(Message, Now) ->
    {_, _, Micros} = Now,
    #date_info{local_time = calendar:now_to_local_time(Now),
               timezone_diff = calc_timezone(),
               universal_time = calendar:now_to_universal_time(Now),
               microsecs = Micros,
               log_entry = Message}.

-spec format_timestamp(list(fmt_token()), #date_info{}) ->
    string().
format_timestamp(Tokens, DateInfo) ->
    format_timestamp(Tokens, DateInfo, []).

-spec format_timestamp(list(fmt_token()), #date_info{}, list()) ->
    string().
format_timestamp([] = _Tokens, _DateInfo, Res) ->
    lists:flatten(lists:reverse(Res));
format_timestamp([{string, _, S} | T], DateInfo, Res) ->
    format_timestamp(T, DateInfo, [S | Res]);
format_timestamp([{function, _, F} | T], DateInfo, Res) ->
    format_timestamp(T, DateInfo,
                     [call(F, DateInfo) | Res]).

-spec call({atom(), local_or_universal()}, #date_info{}) ->
    string().
call({Function, Type}, DateInfo) ->
    DateTime =
        case Type of
            local -> DateInfo#date_info.local_time;
            universal -> DateInfo#date_info.universal_time
        end,
    FormatDTInfo =
        #format_dt_info{date_time = DateTime,
                        timezone_diff = DateInfo#date_info.timezone_diff,
                        universal_time = DateInfo#date_info.universal_time,
                        microsecs = DateInfo#date_info.microsecs,
                        log_entry = DateInfo#date_info.log_entry},
    ?MODULE:Function(FormatDTInfo).

day_of_week({{Y, M, D}, _}) ->
    calendar:day_of_the_week(Y, M, D).

day_abbreviations() ->
    ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"].

day_names() ->
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday",
     "Saturday", "Sunday"].

abbreviated_month_names() ->
    ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep",
     "Oct", "Nov", "Dec"].

full_month_names() ->
    ["January", "February", "March", "April", "May", "June", "July", "August",
     "September", "October", "November", "December"].

fmt(Format, Args) ->
    lists:flatten(io_lib:format(Format, Args)).

day_of_the_year(Year, Month, Day) ->
    day_of_the_year(Year, Month, Day, 1, 0, month_lengths()).

day_of_the_year(_Year, Month, Day, ActMonth, Res, _Lengths)
  when Month =:= ActMonth ->
    Res + Day;
day_of_the_year(Year, Month, Day, ActMonth, Res, [L | T]) ->
    DaysInMonth = case ActMonth =:= 2 andalso calendar:is_leap_year(Year) of
                      true -> 29;
                      false -> L
                  end,
    day_of_the_year(Year, Month, Day, ActMonth + 1, Res + DaysInMonth, T).

month_lengths() ->
    [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31].

calc_timezone() ->
    UniversalSecs = calendar:datetime_to_gregorian_seconds(calendar:universal_time()),
    LocalSecs = calendar:datetime_to_gregorian_seconds(calendar:local_time()),
    round((LocalSecs - UniversalSecs) / 1800) * 2.

get_tz_data(TZ) ->
    TZSign  = case TZ < 0 of
                  true -> "-";
                  false -> "+"
              end,
    TZHours = trunc(abs(TZ)),
    TZMins  = 60 * (TZ - TZHours),
    {TZSign, TZHours, TZMins}.
