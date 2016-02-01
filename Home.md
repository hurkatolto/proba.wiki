Welcome to the proba wiki!

%%------------------------------------------------------------------------------
%% Dir :: in | out
%% Req :: [direct_debit] | ["direct_debit"]
%% Current :: 'FinInstnId'
%% Path :: ['FIId', 'Fr', 'ns2:AppHdr'] if direction:in |
%%         ['head:FIId', 'head:Fr', 'AppHdr'] if direction:out
%% Res :: ['FIId', 'Fr', 'ns2:AppHdr'] if direction:in |
%%        ['head:FIId', 'head:Fr', 'AppHdr'] if direction:out
-spec get_path_ns(Dir, [Req], Current, Path) -> Res when
    Dir :: in | out,
    Req :: atom(), string(),
    Current :: atom(),
    Path :: list(atom()),
    Res :: list(atom()).
get_path_ns(Dir, [Req], Current, Path) when is_list(Req) ->
    get_path_ns(Dir, [list_to_atom(Req)], Current, Path);
get_path_ns(Dir, [Req], Current, Path) when is_atom(Req) ->
    NsFun = ns_fun(Dir),
    Nss = NsFun([Req]),
    io:format("~p ~p Nss: '~p' ~n", [?MODULE, ?LINE, Nss]),
    OutNss = get_out_nss([Req]),
    get_path(Current, Nss, OutNss, Path).

%% ReqName :: [direct_debit] | ["direct_debit"]
%% Out :: ["ne", "head"]
-spec get_out_nss([ReqName]) -> Res when
    ReqName :: atom() | string(),
    Res :: list(string()).
get_out_nss([ReqName]) when is_atom(ReqName) ->
    {_, _, Ns, _} = lists:keyfind(ReqName, 1, namespaces()),
    [Ns, "head"];
get_out_nss([ReqName]) when is_list(ReqName) ->
    get_out_nss([list_to_atom(ReqName)]).

%% ReqName :: [direct_debit] | ["direct_debit"]
%% Out :: ["ns9", "ns2"]
-spec get_in_nss([ReqName]) -> Res when
    ReqName :: atom() | string(),
    Res :: list(string()).
get_in_nss([ReqName]) when is_atom(ReqName) ->
    {_, _, _, Ns} = lists:keyfind(ReqName, 1, namespaces()),
    [Ns, "ns2"];
get_in_nss([ReqName]) when is_list(ReqName) ->
    get_in_nss([list_to_atom(ReqName)]).

-spec namespaces() ->
    list({atom(), string(), string(), string()}).
namespaces() ->
    [{signOnReq,             "admn.001.001.01", "sr", "ns13"},
     {signOnResp,            "admn.002.001.01", "rs", "ns14"},
     {signOffReq,            "admn.003.001.01", "fr", "ns11"},
     {signOffResp,           "admn.004.001.01", "rf", "ns12"},
     {echoReq,               "admn.005.001.01", "er", "ns9"},
     {echoResp,              "admn.006.001.01", "re", "ns10"},
     {credit_transfer,       "pacs.008.001.02", "ct", "ns3"},
     {direct_debit,          "pacs.003.001.02", "dd", "ns4"},
     {direct_debit_reversal, "pacs.007.001.02", "pr", "ns7"},
     {psr,                   "pacs.002.001.03", "ps", "ns5"},
     {rv,                    "camt.056.001.01", "pc", "ns6"},
     {rvr,                   "camt.029.001.03", "ri", "ns8"},
     {snm,                   "admi.004.001.01", "ne", "ns15"},
     {mac_mismatch,          "admi.002.001.01", "mr", "ns16"},
     {statement_request,     "stmt.001.001.01", "br", "ns17"},
     {statement_response,    "stmt.002.001.01", "bp", "ns18"}].

%% Dir :: in | out
%% NsFun :: get_in_nss | get_out_nss
ns_fun(Dir) -> Res when
    Dir :: in | out,
    Res :: get_in_nss | get_out_nss.
ns_fun(in) ->
    get_out_nss;
ns_fun(out) ->
    get_out_nss.

%% Current :: 'FinInstnId'
%% Nss :: ["ns9", "ns2"] | ["fr", "head"]
%% OutNss :: ["fr", "head"]
%% Path :: ['head:Fr', 'AppHdr', 'Message']
%% Result :: ['head:FinInstnId', 'head:FIId','head:Fr', 'AppHdr', 'Message']
-spec get_path(Current, Nss, OutNss, Path) -> Result when
    Current :: atom(),
    Nss :: list(string()),
    OutNss :: list(string()),
    Path :: list(atom()),
    Result :: list(atom()).
get_path(Current, Nss, OutNss, Path) ->
    [Goal | _] = get_path_goal(Path),
    CurrentTypes = [get_current_types(C, bcsis_convert:types()) 
                    || C <- tags_for_ns(Current, Nss)].
    PathTo = get_path_to(CurrentTypes, Nss, OutNss, Goal, [], ?PATH_JUMP_LNG),
    %% PathTo [{'head:Fr', Type1}, ...],
    %% let's merge it to the head of Path, and give back the result.
    [Tag || {Tag, Type} <- PathTo] ++ Path).

-spec get_current_types(CurrentTag, Model) -> Res when
    CurrentTag :: atom(),
    Model :: term(),
    Result :: list(atom().
get_current_types(CurrentTag, [HM | T]) ->


tags_for_ns(Tag, Nss) ->
    [tag_for_ns(Tag, N) || N <- Nss)].

tag_for_ns(Tag, Ns) ->
    list_to_atom(atom_to_list(Tag) ++ atom_to_list(Ns)).

%% CurrentType :: 'head:Party9Choice'
%% Nss :: ["dd", "head"]
%% OutNss :: ["dd", "head"]
%% Goal :: '_document' | 'head:MmbId' | ...
%% Acc, Res :: [{'head:MmbId', TypeName}, ...]
%% MaxLength :: int
-spec get_path_to(CurrentType, Nss, OutNss, Goal, Acc, MaxLength) -> Res when
    CurrentType :: atom(),
    Nss :: list(string()),
    OutNss :: list(string()),
    Goal :: atom(),
    Acc :: list({atom(), atom()}),
    MaxLength :: integer(),
    Res :: list({atom(), atom()}).
get_path_to(Current, _Nss, _OutNss, _Goal, _Res, MaxLength = -1) ->
    throw({error, {no_path_found, Current}});
get_path_to(Current, Nss, OutNss, Goal, Res, MaxLength) ->
    Paths = get_paths_from(Current)



%% Path = ['head:Fr', ...]
%% Result :: '_document' if the list is empty
%%           otherwise : 'AppHdr'
-spec get_
get_path_goal(Path) -> Result when
    Path :: list(atom()),
    Result :: atom().
get_path_goal([]) -> '_document';
get_path_goal([H | _T]) -> H.