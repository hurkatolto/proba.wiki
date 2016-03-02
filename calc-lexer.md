calc.erl

```erlang
-module(calc).

-export([f/0,
         c/1,
         perf/2]).

f() ->
    {ok, _} = R1  = leex:file(calc_lexer),
    io:format("~p ~p R1: '~p' ~n", [?MODULE, ?LINE, R1]),
    R2 = c:c(calc_lexer),
    io:format("~p ~p R2: '~p' ~n", [?MODULE, ?LINE, R2]),
    calc_lexer:string("12 + 1").

c(Str) ->
    {ok, _} = R1  = leex:file(calc_lexer),
    io:format("~p ~p R1: '~p' ~n", [?MODULE, ?LINE, R1]),
    R2 = c:c(calc_lexer),
    io:format("~p ~p R2: '~p' ~n", [?MODULE, ?LINE, R2]),
    {ok, Tokens, _} = calc_lexer:string(Str),
    io:format("~p ~p Tokens: '~p' ~n", [?MODULE, ?LINE, Tokens]),
    %%%
    {ok, _} = R3 = yecc:file(calc_parser),
    io:format("~p ~p R3: '~p' ~n", [?MODULE, ?LINE, R3]),
    R4 = c:c(calc_parser),
    io:format("~p ~p R4: '~p' ~n", [?MODULE, ?LINE, R4]),
    calc_parser:parse(Tokens).



perf(0, _Str) ->
    ok;
perf(Count, Str) ->
    {ok, _Val, _} = calc_lexer:string(Str),
    perf(Count - 1, Str).
```

calc_parser.yrl
```erlang
%% =============================================================================
Nonterminals
    expression expr.

%% =============================================================================
Terminals
    integer add sub mul div open close.

%% =============================================================================
Rootsymbol expression.
expression -> expr add expression : '$1' + '$3'.
expression -> expr sub expression : '$1' - '$3'.
expression -> expr mul expression : '$1' * '$3'.
expression -> expr div expression : '$1' / '$3'.
expression -> open expression close : '$2'.
expression -> expr : '$1'.
expr -> integer : val('$1').

%% =============================================================================
Erlang code.

val({_, _, Val}) -> 
    Val.
```

calc_lexer.xrl
```erlang
Definitions.

Add     = (\+)
Sub     = (\-)
Mult    = (\*)
Div     = (\/)
WS  = ([\000-\s]|%.*)
%% WS      = (\020)

Number      = [0-9]
Integer     = [0-9]+

Open        = \(
Close       = \)

Rules.
{Add}           : {token, {add, TokenLine, list_to_atom(TokenChars)}}. 
{Sub}           : {token, {sub, TokenLine, list_to_atom(TokenChars)}}.
{Mult}          : {token, {'mul', TokenLine, list_to_atom(TokenChars)}}.
{Div}           : {token, {'div', TokenLine, list_to_atom(TokenChars)}}.
{Integer}       : {token, {integer, TokenLine, list_to_integer(TokenChars)}}.
{Open}          : {token, {open, TokenLine, list_to_atom(TokenChars)}}.
{Close}         : {token, {close, TokenLine, list_to_atom(TokenChars)}}.
{WS}+       :   skip_token.

Erlang code.
```



