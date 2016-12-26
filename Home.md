%%%=============================================================================
%%% @doc
%%% Eunit tests for the timestamp formatting functionality.
%%% @end
%%%=============================================================================
-module(elogger_format_dt_tests).

-include_lib("eunit/include/eunit.hrl").

%%==============================================================================
%% Tests
%%==============================================================================
dt_format_test_() ->
    [
     {timeout, 15, fun test_crashing/0},
     {timeout, 15, fun compare_outputs/0}
    ].

%% Test whether there are crashing functions
test_crashing() ->
    ?assertEqual([], test_crashing(fmt_strings(), [])).

%% Compare with date's output
compare_outputs() ->
    Diff = compare_outputs(tokens(), []),
    io:format(user, "~p ~p Diff: '~p' ~n", [?MODULE, ?LINE, Diff]),
    ?assertEqual([], Diff).

%%==============================================================================
%% Internal functions
%%==============================================================================

test_crashing([], Res) ->
    Res;
test_crashing([Fmt | T], Res) ->
    case catch format_message(Fmt, "Eliyachu Hannavi, bimherach jawo elenu", erlang:now()) of
        {'EXIT', Reason} -> test_crashing(T, [{Fmt, Reason} | Res]);
        _ -> test_crashing(T, Res)
    end.

compare_outputs([], R) ->
    R;
compare_outputs([Token | T], R) ->
    case catch compare_output(Token) of
        {'EXIT', Reason} ->
            io:format(user, "Different outputs: ~p\n", [Reason]),
            compare_outputs(T, [{Token, Reason} | R]);
        _ ->
            compare_outputs(T, R)
    end.

fmt_strings() ->
    ["%%\t\t: % - a literal % %n",
     "%a\t\t: a - locale's abbreviated weekday name (e.g., Sun)%n",
     "%A\t\t: A - locale's full weekday name (e.g., Sunday) %n",
     "%b\t\t: b - locale's abbreviated month name (e.g., Jan) %n",
     "%B\t\t: B - locale's full month name (e.g., January) %n",
     "%c\t\t: c - locale's date and time (e.g., Thu Mar 3 23:05:25 2005) %n",
     "%C\t\t: C - century; like %Y, except omit last two digits (e.g., 20) %n",
     "%d\t\t: d - day of month (e.g, 01) %n",
     "%D\t\t: D - date; same as %m/%d/%y %n",
     "%e\t\t: e - day of month, space padded; same as %_d %n",
     "%F\t\t: F - full date; same as %Y-%m-%d %n",
     "%g\t\t: g - last two digits of year of ISO week number (see %G) %n",
     "%G\t\t: G - year of ISO week number (see %V); normally useful only with %V %n",
     "%h\t\t: h - same as %b %n",
     "%H\t\t: H - hour (00..23) %n",
     "%I\t\t: I - hour (01..12) %n",
     "%j\t\t: j - day of year (001..366) %n",
     "%k\t\t: k - hour ( 0..23) %n",
     "%l\t\t: l - hour ( 1..12) %n",
     "%m\t\t: m - month (01..12) %n",
     "%M\t\t: M - minute (00..59) %n",
     "%n\t\t: n - a newline %n",
     "%N\t\t: N - nanoseconds (000000000..999999999) %n",
     "%p\t\t: p - locale's equivalent of either AM or PM; blank if not known %n",
     "%P\t\t: P - like %p, but lower case %n",
     "%r\t\t: r - locale's 12-hour clock time (e.g., 11:11:04 PM) %n",
     "%R\t\t: R - 24-hour hour and minute; same as %H:%M %n",
     "%s\t\t: s - seconds since 1970-01-01 00:00:00 UTC %n",
     "%S\t\t: S - second (00..60) %n",
     "%t\t\t: t - a tab %n",
     "%T\t\t: T - time; same as %H:%M:%S %n",
     "%u\t\t: u - day of week (1..7); 1 is Monday %n",
     "%U\t\t: U - week number of year, with Sunday as first day of week (00..53) %n",
     "%V\t\t: V - ISO week number, with Monday as first day of week (01..53) %n",
     "%w\t\t: w - day of week (0..6); 0 is Sunday %n",
     "%W\t\t: W - week number of year, with Monday as first day of week (00..53) %n",
     "%x\t\t: x - locale's date representation (e.g., 12/31/99) %n",
     "%X\t\t: X - locale's time representation (e.g., 23:13:48) %n",
     "%y\t\t: y - last two digits of year (00..99) %n",
     "%Y\t\t: Y - year %n",
     "%z\t\t: z - +hhmm numeric timezone (e.g., -0400) %n",
     "%:z\t\t: :z - +hh:mm numeric timezone (e.g., -04:00) %n",
     "%::z\t\t: ::z - +hh:mm:ss numeric time zone (e.g., -04:00:00) %n",
     "%:::z\t\: :::z -  numeric time zone with : to necessary precision (e.g., -04, +05:30) %n",
     "%Z\t\t: Z - alphabetic time zone abbreviation (e.g., EDT) %n",
     "%log\t\t: log - the log_entry itself"].

tokens() ->
    ["%%", "%a", "%A", "%b", "%B", "%C", "%d", "%D", "%e", "%F",
     "%g", "%G", "%h", "%H", "%I", "%j", "%k", "%m", "%M",
     "%P", "%R", "%s", "%S", "%t", "%T", "%u", "%U", "%V", "%w",
     "%W",  "%X", "%y", "%Y", "%z", "%:z", "%::z", "%:::z"].

%%
%% Compare the output against the one given back by: date --date "..." +"$FMT"
compare_output(Token) ->
    Now = erlang:now(),
    {_, {H, M, S}} = calendar:now_to_local_time(Now),
    DateRes = get_date_result(Token, H, M, S),
    FormatDtRes =  format_message(Token, [], Now),
    case DateRes =:= FormatDtRes of
        true -> ok;
        false ->
            io:format(user, "Not equal: ~p\n", [{Token, DateRes, FormatDtRes}]),
            exit({not_equal, Token, DateRes, FormatDtRes})
    end.


get_date_result(Token, Hour, Min, Sec) ->
    Cmd = lists:flatten(io_lib:format("date --date \"~p:~p:~p\" +\"~s\"",
                                      [Hour, Min, Sec, Token])),
    Res0 = os:cmd(Cmd),
    [Res] = string:tokens(Res0, "\n"),
    list_to_binary(Res).

format_message(Fmt, Msg, Now) ->
    Tokens = elogger_format_dt:get_format_tokens(Fmt),
    elogger_format_dt:format(Now, Tokens, Msg).
