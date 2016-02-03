-module(conv).

-export([string/0,
         string/1,
         function_code/1,
         mtid/1,
         maybe_duplicate_payment_to_mtid/2,
         eq_const/1,
         date/0,
         list/0,
         list/1,
         processing_code/1,
         utcdatetime/0,
         number/0,
         message_types_mapping/0,
         datetime/0,
         message_type/1,
         action_code/0,
         const/1,
         signon_signoff_enum_to_actcode/0,
         netmgt_enum_to_actcode/0]).

string() -> fmt("string()").
string(P) -> fmt("string(~p)", [P]).
function_code(P) -> fmt("function_code(~p)", [P]).
mtid(P) -> fmt("mtid(~p)", [P]).
maybe_duplicate_payment_to_mtid(P1, P2) -> fmt("maybe_duplicate_payment_to_mtid(~p, ~p)", [P1, P2]).
eq_const(P) -> fmt("eq_const(~p)", [P]).
date() -> fmt("date()").
list() -> fmt("list()").
list(P) -> fmt("list(~p)", [P]).
processing_code(P) -> fmt("processing_code(~p)", [P]).
utcdatetime() -> fmt("utcdatetime()").
number() -> fmt("number()").
message_types_mapping() -> fmt("message_types_mapping()").
datetime() -> fmt("datetime()").
message_type(P) -> fmt("message_type(~p)", [P]).
action_code() -> fmt("action_code()").
const(P) -> fmt("const(~p)", [P]).
signon_signoff_enum_to_actcode() -> fmt("signon_signoff_enum_to_actcode()").
netmgt_enum_to_actcode() -> fmt("netmgt_enum_to_actcode()").

fmt(Fmt) ->
    lists:flatten(io_lib:format(atom_to_list(?MODULE) ++ ":" ++ Fmt, [])).

fmt(Fmt, Args) ->
    lists:flatten(io_lib:format(atom_to_list(?MODULE) ++ ":" ++ Fmt, Args)).