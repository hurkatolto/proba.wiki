Welcome to the proba wiki!

%#!/usr/bin/env escript -c

%%==============================================================================
%% Automate converting .tpl files into csv files describing the different fields
%%
%% Output format:
%%
%% fields   xml-path-pacs-008                           conv-pacs-008 ...
%% msgid    /choice/FIToFICstmrCdtTrf/GrpHdr/MsgId      conv:string(5)
%%
%% Usage:
%% bcsis.escript input_file output_file
%%==============================================================================

-module(bcsis_convert).

-include("erlsom_parse.hrl").

%% csv file
-define(INTERNAL_OUT, "internals.csv").
-define(EXTERNAL_OUT, "externals.csv").

%% txt format
-define(INTERNAL_TXT, "internals.txt").
-define(EXTERNAL_TXT, "externals.txt").

%% erlang format
-define(INTERNAL_ERL, "internals_erl.txt").
-define(EXTERNAL_ERL, "externals_erl.txt").

-define(EXTERNAL_TEMPLATES, ["msg_format_bcsis.tpl"]).
-define(PATH_JUMP_LNG, 2).

-export([main/1,
         get_path_ns/4,
         get_in_nss/1,
         get_tag_types/2,
         get_out_nss/1,
         write_internals/0,
         write_externals/0]).

%-type req_descriptor() :: {atom(), string()}.
-type request()        :: {Field :: atom(), Path :: list(term()),
                           Conv :: string(), RequestName :: string()}.

main([]) ->
    _Model = bcsis_templates:model(),
    write_internals(),
    write_externals().

write_internals() ->
    Internals = lists:flatten(parse_convs(bcsis_templates:internal_conversions())),
    write_logs(Internals, ?INTERNAL_TXT, ?INTERNAL_ERL),
    Converted = conv_internals(Internals, []),
    write_csv(Converted, ?INTERNAL_OUT).

write_externals() ->
    Externals = lists:flatten(parse_convs(bcsis_templates:external_conversions())),
    write_logs(Externals, ?EXTERNAL_TXT, ?EXTERNAL_ERL),
    Converted = conv_internals(Externals, []),
    write_csv(Converted, ?EXTERNAL_OUT).

conv_internals([], Res) ->
    lists:flatten(Res);
conv_internals([{FieldID, _, _, _} | _] = L, Res) ->
    Matching = lists:filter(fun({F, _, _, _}) -> F =:= FieldID end, L),
    Remaining = L -- Matching,
    New = {FieldID, [{Path, Conv, name_to_xml_id(Name)} || {_, Path, Conv, Name} <- Matching]},
    conv_internals(Remaining, [New | Res]).

-spec parse_convs(Conversions) -> Result when
    Conversions :: list(term()),
    Result :: {ok, Requests :: list(request())} | {error, Reason :: term()}.
parse_convs(Conversions) ->
    [read_conv_info(ConvId, Info) ||
        {ConvId, Info} <- Conversions].

-spec read_conv_info(ConvId, Info) -> Result when
    ConvId :: string(),
    Info :: term(),
    Result :: list(request()).
read_conv_info(ConvId, Info) ->
    [{Field, Path, ConvertMethod, ConvId} ||
        {Field,  Path, ConvertMethod} <- lists:flatten(read_info(Info, [], [], ConvId))].

-spec read_info(Info, Path, Mappings, ConvId) -> Res when
    Info :: term(),
    Path :: list(string()),
    Mappings :: list(),
    ConvId :: list(string()) | list(atom()),
    Res :: list(request()).
read_info({extra, Extras}, Path, Mappings, ConvId) ->
    [read_info({"", Mapping, Conv}, ['extra' | Path], Mappings, ConvId)
        || {Mapping, Conv} <- Extras];
read_info(Info, Path, Mappings, ConvId) when is_list(Info) ->
    [read_info(I, Path, Mappings, ConvId) || I <- Info];
read_info({choice, Info}, Path, Mappings, ConvId) ->
    read_info(Info, Path, Mappings, ConvId);
read_info({Name, Info}, Path, Mappings, ConvId) ->
    try
        NewPath = get_path_ns(in, ConvId, Name, Path),
        read_info(Info, NewPath, Mappings, ConvId)
    catch Error:Reason ->
        Stack = erlang:get_stacktrace(),
        io:format("~p ~p {Error, Reason, Name, Path, Stack}: '~p' ~n", [?MODULE,
                ?LINE, {Error, Reason, Name, Path, Stack}]),
        read_info(Info, Path, Mappings, ConvId)
    end;
read_info({Name, Mapping, ConvertMethod}, Path, _Mappings, ConvId) ->
    %% Create a new mapping and give it back in the following format:
    %% {PathToEl, FieldLocation, ConversionMethod}}
    NewPath =
        try
            get_path_ns(in, ConvId, Name, Path)
        catch _Error:_Reason ->
            get_fb_path(Name, Path)
        end,
    El = create_mapping(Name, NewPath, Mapping, ConvertMethod),
    El.

get_fb_path(Name, Path) ->
    case contains_ns(Name) of
        true ->
            [Name | Path];
        false ->
            [ns_name_with_path(Name, Path) | Path]
    end.

ns_name_with_path(Name, []) ->
    Name;
ns_name_with_path(Name, [H | _]) ->
    case string:tokens(atom_to_list(H), ":") of
        [Ns, _] ->
            list_to_atom(Ns ++ ":" ++ atom_to_list(Name));
        _ ->
            Name
    end.

%%
%% Returns :
%% {Field, Path, ConversionMethod}}
%%
create_mapping(_Name, Path, Mapping, ConvertMethod) ->
    Path1 = create_path_description(Path),
    Res = {Mapping, Path1, ConvertMethod},
    Res.

create_path_description(Path0) ->
    Path1 = [to_string(P) || P <- lists:reverse(Path0)],
    "/" ++ string:join(Path1, "/").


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
    Req :: atom() | string(),
    Current :: atom(),
    Path :: list(atom()),
    Res :: list(atom()).
get_path_ns(Dir, [Req], Current, Path) when is_list(Req) ->
    get_path_ns(Dir, [list_to_atom(Req)], Current, Path);
get_path_ns(Dir, [Req], Current, Path) when is_atom(Req) ->
    NsFun = ns_fun(Dir),
    Nss = NsFun([Req]),
    OutNss = get_out_nss([Req]),
    Res = get_path(Current, Nss, OutNss, Path) ++ Path,
    Res.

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

name_to_xml_id([Name]) when is_list(Name) ->
    name_to_xml_id([list_to_atom(Name)]);
name_to_xml_id([Name]) when is_atom(Name) ->
    case lists:keyfind(Name, 1, namespaces()) of
        {_, XmlId, _, _} ->
            XmlId;
        _ ->
            throw({error, {no_xml_id_found, Name}})
    end.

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
-spec ns_fun(Dir) -> Res when
    Dir :: in | out,
    Res :: fun().
ns_fun(in) ->
    fun get_out_nss/1;
ns_fun(out) ->
    fun get_out_nss/1.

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
get_path(Current, Nss, _OutNss, Path) ->
    GoalPos = get_path_goal(Path),
    TagsTypes = get_tag_types(Current, Nss),
    case find_path(TagsTypes, GoalPos, [], 0) of
        {ok, Result} ->
            Result;
        {error, no_path} ->
            throw({error, {no_path, Current, Path}})
    end.

%% Path = ['head:Fr', ...]
%% Result :: '_document' if the list is empty
%%           otherwise : 'AppHdr'
-spec get_path_goal(Path) -> Result when
    Path :: list(atom()),
    Result :: atom().
get_path_goal([]) -> '_document';
get_path_goal([H | _T]) -> H.

%% TagsTypes :: [{'head:FinInstnId', 'head:Party9Choice'}, ...]
%% GoalPos :: '_document' : reaching the top of the tree
%%            'head:Fr'   : reaching a possible direct or not direct parent
%% Depth :: int
%% Result :: {ok, ['head:FinInstnId', ' head:FIId']} |
%%           {error, no_path}
-spec find_path(TagsTypes, GoalPos, Acc, Depth) -> Result when
    TagsTypes :: list({Tag :: atom(), Type :: atom()}),
    GoalPos :: atom(),
    Acc :: list(atom()),
    Depth :: non_neg_integer(),
    Result :: {ok, list(atom())} | {error, no_path}.
find_path([], _GoalPos, _Res, _Depth) ->
    {error, no_path};
find_path([{Tag, Type, ParentType} | Tail], GoalPos, Res, Depth) ->
    case find_path_branch(Tag, Type, ParentType, GoalPos, Res, Depth) of
        {ok, TagsFound} ->
            {ok, TagsFound};
        {error, _}  ->
            find_path(Tail, GoalPos, Res, Depth)
    end.

find_path_branch(Tag, Type, ParentType, GoalPos, Res, Depth) ->
    case goal_condition(GoalPos, Type, Tag) of
        {ok, TagsFound} ->
            {ok, lists:reverse(TagsFound ++ Res)};
        {error, no_path} ->
            case Depth < ?PATH_JUMP_LNG of
                true ->
                    %% have not reached the max depth yet
                    TagsTypes = get_type_tags(ParentType),
                    find_path(TagsTypes, GoalPos, [Tag | Res], Depth + 1);
                false ->
                    %% max depth
                    {error, no_path}
            end
    end.

goal_condition('_document' = _Pos, _Type, 'Message') ->
    {ok, ['Message']};
goal_condition('_document' = Pos, Type, Tag) ->
    Parents = get_type_parents(Type),
    case lists:member(Pos, Parents) of
        true ->
            {ok, ['Message', Tag]};
        false ->
            {error, no_path}
    end;
goal_condition(GoalTag, Type, _Tag) ->
    TagTypes = get_type_tags(Type),
    case lists:keyfind(GoalTag, 1, TagTypes) of
        false ->
            {error, no_path};
        {GoalTag, _, _} ->
            {ok, []}
    end.

%%------------------------------------------------------------------------------
%% Tag :: 'FinInstnId'
%% Nss :: ["head", "ct"]
%% Result :: [{head:FinInstnId', 'head:Branch...Type5'}, ...]
-spec get_tag_types(Tag, Nss) -> Result when
    Tag :: atom(),
    Nss :: list(string()),
    Result :: list({atom(), atom()}).
get_tag_types(Tag, Nss) ->
    lists:foldl(fun(T, A) ->
                    get_tag_types(T) ++ A
                end, [], ns_tags(Tag, Nss)).

get_tag_types(Tag) ->
    lists:foldl(fun(Type, A) ->
                    get_tag_types2(Tag, Type) ++ A
                end, [], bcsis_templates:types()).

get_tag_types2(Tag, #type{els = Els, nm = Parent}) ->
    lists:foldl(fun(El, A) ->
                    get_tag_types_from_el(Tag, El, Parent) ++ A
                end, [], Els).

get_tag_types_from_el(Tag, #el{alts = Alts}, Parent) ->
    lists:foldl(fun(#alt{tag = Tag1, tp = Type}, A) when Tag1 =:= Tag->
                        [{Tag, Type, Parent} | A];
                   (_, A) ->
                        A
                end, [], Alts).

ns_tags(Tag, Nss) ->
    case no_ns_tag(Tag) of
        true ->
            [Tag];
        false ->
            [list_to_atom(N ++ ":" ++ atom_to_list(Tag)) || N <- Nss]
    end.

no_ns_tag(Tag) ->
    lists:member(Tag, no_ns_tags()) orelse contains_ns(Tag).

%% Tag :: 'head:FinInstnId'
%% Res :: boolean()
-spec contains_ns(Tag) -> Res when
    Tag :: atom(),
    Res :: boolean().
contains_ns(Tag) when is_atom(Tag) ->
    lists:member($:, atom_to_list(Tag));
contains_ns(_) ->
    false.

no_ns_tags() ->
    ['AppHdr', 'SystemNotificationEvent', 'SignOnResponse', 'SignOnRequest',
     'SignOffResponse', 'SignOffRequest', 'ResolutionOfInvestigation',
     'PaymentStatus', 'PaymentReversal', 'PaymentCancellation',
     'MessageReject', 'EchoResponse', 'EchoRequest', 'DirectDebit',
     'CreditTransfer', 'BankStatementResponse', 'BankStatementRequest',
     'BankStatement', 'Message'].

%%------------------------------------------------------------------------------
%% Type :: 'head:Party9Choice'
%% Result :: [{'head:Fr', 'head:Party9Choice'},
%%            {'head:To', 'head:Party9Choice'}]
-spec get_type_tags(Type) -> Result when
    Type :: atom(),
    Result :: list(atom()).
get_type_tags(Type) ->
    lists:foldl(fun(T, A) ->
                    get_type_tags2(Type, T) ++ A
                end, [], bcsis_templates:types()).

get_type_tags2(Type, #type{els = Els, nm = Parent}) ->
    lists:foldl(fun(El, A) ->
                    get_type_tags_from_el(Type, El, Parent) ++ A
                end, [], Els).

get_type_tags_from_el(Type, #el{alts = Alts}, Parent) ->
    lists:foldl(fun(#alt{tag = Tag, tp = TypeName}, A) when Type =:= TypeName ->
                        [{Tag, Type, Parent} | A];
                    (_, A) ->
                        A
                end, [], Alts).

%%------------------------------------------------------------------------------
%% Type :: head:Party9Choice
%% Result :: ['head:BusinessApplicationHeader1']
-spec get_type_parents(Type) -> Result when
    Type :: atom(),
    Result :: list(atom()).
get_type_parents(Type) ->
    lists:foldl(fun(T, A) ->
                    get_type_parents2(Type, T) ++ A
                end, [], bcsis_templates:types()).

get_type_parents2(Type, #type{els = Els, nm = Parent}) ->
    lists:usort(lists:foldl(fun(El, A) ->
                                get_type_parents_from_el(Type, El, Parent) ++ A
                        end, [], Els)).

get_type_parents_from_el(Type,  #el{alts = Alts}, Parent) ->
    lists:foldl(fun(#alt{tp = TypeName}, A) when Type =:= TypeName ->
                        [Parent | A];
                    (_, A) ->
                        A
                end, [], Alts).

%%------------------------------------------------------------------------------
%% Writing the contents in erlang tuple and txt formats
%% Template = list({"SDVA", "/Message/CreditTransfer/ct:FIToFICstmrCdtTrf/ct:CdtTrfTxInf/ct:PmtTpInf/ct:SvcLvl/ct:Cd",
%%                  constant, [credit_transfer]})
-spec write_logs(Template, TxtOutput, ErlOutput) -> Result when
    Template :: list({string(), string(), term(), term()}),
    TxtOutput :: file:filename(),
    ErlOutput :: file:filename(),
    Result :: ok | {error, term()}.
write_logs(Template, TxtOutput, ErlOutput) ->
    ReqDescriptions = get_request_descriptions(Template),
    write_txt(ReqDescriptions, TxtOutput),
    write_erl(ReqDescriptions, ErlOutput).

get_request_descriptions(Template) ->
    T2 = lists:sort([{name_to_xml_id(Req), Location, Path, Conv} ||
                       {Location, Path, Conv, Req} <- Template]),
    collect_request_descs(T2, []).

collect_request_descs([], Res) ->
    Res;
collect_request_descs([{Id, _, _, _}  | _] = L, Res) ->
    Matching = lists:filter(fun({I, _, _, _}) when Id =:= I -> true;
                               (_) -> false
                            end, L),
    Remaining = L -- Matching,
    collect_request_descs(Remaining, [{Id, Matching} | Res]).

write_txt(Descriptions, FileName) ->
    case file:open(FileName, [write]) of
        {ok, Fd} ->
            [write_txt_req(D, Fd) || D <- Descriptions],
            ok;
        {error, Reason} ->
            io:format("~p ~p Reason: '~p' ~n", [?MODULE, ?LINE, Reason]),
            {error, Reason}
    end.

write_txt_req({Id, Desc}, Fd) ->
    log(Fd, "\n\n\n\n~s:\n", [Id]),
    [write_txt_ln(D, Fd) || D <- Desc].

write_txt_ln({_, Field, Path, Conv}, Fd) ->
    log(Fd, "~80s; ~80s; ~80p\n",
        [to_string(Field), to_string(Path), Conv]).

write_erl(Descriptions, FileName) ->
    case file:open(FileName, [write]) of
        {ok, Fd} ->
            [write_erl_req(D, Fd) || D <- Descriptions];
        {error, Reason} ->
            io:format("~p ~p Reason: '~p' ~n", [?MODULE, ?LINE, Reason]),
            {error, Reason}
    end.

write_erl_req({Id, Descs}, Fd) ->
    log(Fd, "%% -- ~p --\n", [Id]),
    log(Fd, "{~p, [\n", [Id]),
    write_erl_lns(Descs, Fd),
    log(Fd, "]}.\n\n", []).

write_erl_lns([], _Fd) ->
    ok;
write_erl_lns([{_, Field, Path, Conv}], Fd) ->
    write_erl_ln(Field, Path, Conv, Fd, "");
write_erl_lns([{_, Field, Path, Conv} | T], Fd) ->
    write_erl_ln(Field, Path, Conv, Fd, ","),
    write_erl_lns(T, Fd).

write_erl_ln(Field, Path, Conv, Fd, Nln) ->
    Msg = fmt("{~p, ~p, ~p}~s",
              [to_string(Field), Path, Conv, Nln]),
    log(Fd, "       ~-1340s\n", [Msg]).

write_csv(Internals, File) ->
    case file:open(File, [write]) of
        {ok, Fd} ->
            write_csv2(Fd, Internals);
        {error, Reason} ->
            io:format("~p ~p Reason: '~p' ~n", [?MODULE, ?LINE, Reason])
    end.

write_csv2(Fd, Internals) ->
    [write_csv_internal(Fd, I) || I <- Internals].

write_csv_internal(Fd, {FieldName, Infos}) ->
    write_csv_head(Fd, Infos),
    write_csv_data(Fd, FieldName, Infos),
    log(Fd, "\n").

write_csv_head(Fd, Infos) ->
    log(Fd, "~80s;", ["fields"]),
    write_csv_head_fields(Fd, Infos),
    log(Fd, "\n").

write_csv_head_fields(_, []) ->
    ok;
write_csv_head_fields(Fd, [{_, _, Id} | T]) ->
    Path = fmt("path-~s", [Id]),
    Conv = fmt("conv-~s", [Id]),
    log(Fd, "~80s; ~80s;", [Path, Conv]),
    write_csv_head_fields(Fd, T).

write_csv_data(Fd, FieldName, Infos) ->
    log(Fd, "~80s;", [to_string(FieldName)]),
    write_csv_data_fields(Fd, Infos),
    log(Fd, "\n").

write_csv_data_fields(_Fd, []) ->
    ok;
write_csv_data_fields(Fd, [{Path, Conv, _Id} | T]) ->
    try
        log(Fd, "~80s; ~80s;", [to_string(Path), to_string(Conv)])
    catch _:_ ->
        log(Fd, "~80s; ~80p;", [to_string(Path), to_string(Conv)])
    end,
    write_csv_data_fields(Fd, T).

log(Fd, Msg) ->
    file:write(Fd, Msg).

log(Fd, Msg0, Args) ->
    log(Fd, fmt(Msg0, Args)).

fmt(Msg, Args) ->
    lists:flatten(io_lib:format(Msg, Args)).

-spec to_string(V) -> Res when
    V :: atom() | string(),
    Res :: string().
to_string(V) when is_atom(V) ->
    atom_to_list(V);
to_string(V) when is_list(V) ->
    V;
to_string(V) ->
    fmt("~p", [V]).

%%==============================================================================
%% EUNIT tests
%%==============================================================================
-include_lib("eunit/include/eunit.hrl").

get_tag_types1_test() ->
    Types = get_tag_types('FinInstnId', ["head", "ct"]),
    E = [{'ct:FinInstnId', 'ct:FinancialInstitutionIdentification7', 'ct:BranchAndFinancialInstitutionIdentification4'},
         {'head:FinInstnId', 'head:FinancialInstitutionIdentification8', 'head:BranchAndFinancialInstitutionIdentification5'}],
    ?assertEqual(E, Types).

get_tag_types2_test() ->
    Types = get_tag_types('FIId', ["head"]),
    E = [{'head:FIId', 'head:BranchAndFinancialInstitutionIdentification5', 'head:Party9Choice'}],
    ?assertEqual(E, Types).

get_type_tags1_test() ->
    Tags = lists:usort(get_type_tags('head:Party9Choice')),
    E = lists:usort([{'head:Fr', 'head:Party9Choice', 'head:BusinessApplicationHeader1'},
                     {'head:To', 'head:Party9Choice', 'head:BusinessApplicationHeader1'},
                     {'head:Fr', 'head:Party9Choice', 'head:BusinessApplicationHeaderV01'},
                     {'head:To', 'head:Party9Choice', 'head:BusinessApplicationHeaderV01'}]),
    ?assertEqual(E, Tags).

get_type_tags2_test() ->
    Tags = get_type_tags('head:FinancialInstitutionIdentification8'),
    E = [{'head:FinInstnId', 'head:FinancialInstitutionIdentification8',
          'head:BranchAndFinancialInstitutionIdentification5'}],
    ?assertEqual(E, Tags).

get_type_parents1_test() ->
    Parents = lists:usort(get_type_parents('head:Party9Choice')),
    ?assertEqual(Parents, ['head:BusinessApplicationHeader1',
                           'head:BusinessApplicationHeaderV01']).

get_path_ns1_test() ->
    Path = get_path_ns(in, [direct_debit], 'FinInstnId', ['head:Fr']),
    E = ['head:FinInstnId','head:FIId', 'head:Fr'],
    ?assertEqual(E, Path).

get_path_ns2_test() ->
    Path = get_path_ns(in, [direct_debit], 'AppHdr', []),
    E = ['AppHdr', 'Message'],
    ?assertEqual(E, Path).

get_path_ns3_test() ->
    Path = get_path_ns(out, [direct_debit], 'AppHdr', ['Message']),
    E = ['AppHdr', 'Message'],
    ?assertEqual(E, Path).

get_path_ns4_test() ->
    Path = get_path_ns(out, [direct_debit], 'Message', []),
    E = ['Message'],
    ?assertEqual(E, Path).

get_path_ns5_test() ->
    Path = get_path_ns(out, [credit_transfer], 'Cd',
                       ['ct:ClrSys','ct:SttlmInf','ct:GrpHdr',
                        'ct:FIToFICstmrCdtTrf','CreditTransfer','Message']),
    E = ['ct:Cd', 'ct:ClrSys','ct:SttlmInf','ct:GrpHdr', 'ct:FIToFICstmrCdtTrf',
         'CreditTransfer','Message'],
    ?assertEqual(E, Path).

consult_descs_test() ->
    main([]),
    %% Read the contents of the files
    {ok, _} = file:consult(?INTERNAL_ERL),
    {ok, _} = file:consult(?EXTERNAL_ERL).

