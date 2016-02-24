-module(check_verify_signature).
-export([start/0]).

-include("/home/tothlac/bin/flog.hrl").
-include_lib("fpsutils/include/dbrecords.hrl").
-include_lib("fpsutils/include/fpscodes.hrl").
-include_lib("eunit/include/eunit.hrl").
-include_lib("ifport/include/ifport.hrl").
-include_lib("misctab/include/misc.hrl").

-define(ECHO_FILE, "xml_echo_request_with_sign.xml").
-define(FORMAT, {iso20022_tch, 1}).


-define(LIB, msg_transformer_signature_lib).

start() ->
    start_apps([sasl, elogger, ips_log, counting, msg_transformer, mnesia, ifport]),
    timer:sleep(1000),
    verify_signature().

verify_signature() ->
    {ok, Bin} = file:read_file(?ECHO_FILE),
    {ok, Res, _} =  mt:to_ipsmsg_proplist(?FORMAT, Bin),
    PropList = ?LIB:decode_additional_fields(Res),
    io:format("~p ~p PropList: '~p' ~n", [?MODULE, ?LINE, PropList]),
    create_table(),
    check_key(),
    case msg_transformer_signature_lib:verify_signature(Bin, PropList, "0012") of
        {ok, _} ->
            IpsMsg = dbutils:'#set-ipsmsg'(PropList, #ipsmsg{}),
            io:format("~p ~p IpsMsg: '~p' ~n", [?MODULE, ?LINE, IpsMsg]),
            IpsMsg;
        {error, _ErrorCode, _Original} = Error ->
            io:format("~p ~p Error: '~p' ~n", [?MODULE, ?LINE, Error])
    end.

start_apps([]) -> ok;
start_apps([App | Rest]) ->
    application:start(App),
    start_apps(Rest).

create_table() ->
    mnesia:create_table(ifport, [{attributes, record_info(fields, ifport)}]),
    mnesia:create_table(misc, [{attributes, record_info(fields, misc)}]),
    mnesia:wait_for_tables([ifport, misc], timer:minutes(1)),
    IPort =
        #ifport{bank = "0012",
                vclock = [{'4n1@ipap628',{1,509477369}}],
                name = "Bank 12",
                transport = sock_act,
                params = [{port,15007},
                          {incoming_key,{2, "CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk"}}],
                fmt = iso20022},
    Res = mnesia:transaction(fun() -> mnesia:write(IPort) end),
    io:format("~p ~p Res: '~p' ~n", [?MODULE, ?LINE, Res]),
    CSKey = #misc{key = currentsessionkey,
                  vclock = [{tnode@ipap628,{1,509477402}}],
                  data = {0,"0"}},
    Res2 = mnesia:transaction(fun() -> mnesia:write(CSKey) end),
    io:format("~p ~p Res2: '~p' ~n", [?MODULE, ?LINE, Res2]).


check_key() ->
    Res1 = ifport:incoming_interface_key("0012"),
    io:format("~p ~p Res1: '~p' ~n", [?MODULE, ?LINE, Res1]),
    try
        Res2 = ifport:outgoing_interface_key("0012"),
        io:format("~p ~p Res2: '~p' ~n", [?MODULE, ?LINE, Res2])
    catch Error:Reason ->
        Stack = erlang:get_stacktrace(),
        io:format("~p ~p {Error, Reason, Stack}: '~p' ~n", [?MODULE, ?LINE, {Error, Reason, Stack}])
    end.





-module(check_ensure_signature).
-export([start/0]).

-include("/home/tothlac/bin/flog.hrl").
-include_lib("fpsutils/include/dbrecords.hrl").
-include_lib("eunit/include/eunit.hrl").
-include_lib("ifport/include/ifport.hrl").
-include_lib("misctab/include/misc.hrl").

-define(ECHO_FILE, "xml_171.txt").
-define(FORMAT, {iso20022_tch, 1}).
-define(LIB, msg_transformer_signature_lib).

-define(ECHO_PLIST,
    [
     {mtid,"9804"},
     {functionCode,"831"},
     {txid,"TXID000"},
     {bencredinst,"BANK"},
     {sndfpinst,"SWITCH"},
     {infotext,"Infotext"},
     {msgid,"MsgId"},
     {additionalInfo,[{'BizMsgIdr',"BizId"}]},
     {dateLocalTransaction,{1455,806010,286561}}
%    {additionalInfo_sndInst,"BNPASGSG001"},
%    {sndfpinst,"BNPASGSG"},
%    {additionalInfo_BizMsgIdr, "B20120518BNPASGSGHAA0004786"},
%    {additionalInfo_CreDt,"2012-05-18T14:14:47Z"},
%    {'MsgDefIdr',"admn.005.001.01"},
%    {msgid,"20120518141447BNPASGSGD61UBZ2TKM"},
%    {txid,"20120518BNPASGSGHAD0000116"},
     %    B
%    {bencredinst,"BNPASGSG"},
%    {dateLocalTransaction,"2012-05-18T14:14:47.000"}
    ]).

start() ->
    start_apps([sasl, elogger, ips_log, counting, msg_transformer, mnesia, cipher]),
    timer:sleep(1000),
    set_envs(envs()),
    create_table(),
    io:format("Connections ~p\n", [msg_transformer_manager:started_connections()]),
    ensure_signature().

ensure_signature() ->
    PropList = ?LIB:decode_additional_fields(?ECHO_PLIST),
    io:format("~p ~p PropList: '~p' ~n", [?MODULE, ?LINE, PropList]),
    Xml = user_default:to_xml(PropList),
    io:format("~p ~p Xml: '~p' ~n", [?MODULE, ?LINE, Xml]),

    SignedXml =  msg_transformer_signature_lib:ensure_signed(
                        Xml, ?ECHO_PLIST, "0012"),
    io:format("~p ~p SignedXml: '~p' ~n", [?MODULE, ?LINE, SignedXml]),
    SignedXml.

create_table() ->
    mnesia:create_table(ifport, [{attributes, record_info(fields, ifport)}]),
    mnesia:create_table(misc, [{attributes, record_info(fields, misc)}]),
    mnesia:wait_for_tables([ifport, misc], timer:minutes(1)),
    IPort =
        #ifport{bank = "0012",
                vclock = [{'4n1@ipap628',{1,509477369}}],
                name = "Bank 12",
                transport = sock_act,
                params = [{port,15007},
                          {incoming_key,{2, "CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk"}}],
                fmt = iso20022},
    Res = mnesia:transaction(fun() -> mnesia:write(IPort) end),
    io:format("~p ~p Res: '~p' ~n", [?MODULE, ?LINE, Res]),
    CSKey = #misc{key = currentsessionkey,
                  vclock = [{tnode@ipap628,{1,509477402}}],
                  data = {0,"0"}},
    Res2 = mnesia:transaction(fun() -> mnesia:write(CSKey) end),
    io:format("~p ~p Res2: '~p' ~n", [?MODULE, ?LINE, Res2]).

start_apps([]) -> ok;
start_apps([App | Rest]) ->
    Res = application:start(App),
    io:format("~p ~p {App, Res}: '~p' ~n", [?MODULE, ?LINE, {App, Res}]),
    start_apps(Rest).

set_envs(Envs) ->
    [set_envs(App, AppEnvs) || {App, AppEnvs} <- Envs].

set_envs(App, Envs) ->
    [application:set_env(App, K, V) || {K, V} <- Envs].

envs() ->
    [{ifport, [{key_info_tags, {"<A>", "</A>"}}]},
     {cipher, [{max_queue_size, 2000},
               {request_timeout, 5000},
               {request_attempts, 4},
               {recv_timeout,1800},
               {conn_timeout,2000},
               {dsp_info,
                   [{dsp,dsp1,"localhost",25432,2},
                    {dsp,dsp2,"localhost",25433,2},
                    {dsp,dsp3,"localhost",25434,2}]}]}].


%%-------------------------------------------------------------------
%%% @copyright (C) 2016, Vocalink
%%% @doc
%%% Library functions to validate/generate signatures on incoming/outgoing
%%% messages.
%%% @end
%%%-------------------------------------------------------------------

-module(msg_transformer_signature_lib).

-include_lib("fpsutils/include/fpscodes.hrl").
-include_lib("counting/include/global_counters.hrl").

-export([encode_additional_fields/1,
         decode_additional_fields/1,
         ensure_signed/3,
         verify_signature/3]).

%%==============================================================================
%% API
%%==============================================================================

%%--------------------------------------------------------------------
%% @doc
%% Collect the values of the additionalInfo values, which is returned
%% from Transformer in the following form:
%% [{additionalInfo_mtid, "something"},
%%  {additionalInfo_processingCode, "processing_code"}]
%%
%%  This should be merged into one proplist:
%%  [{additionalInfo, [{mtid, "something"},
%%                     {processingCode, "processing_code"}]}]
%% @end
%%--------------------------------------------------------------------
-spec decode_additional_fields(TransformerPList :: proplists:proplist()) ->
            proplists:proplist().
decode_additional_fields(TransformerPList) ->
    lists:foldl(fun merge_additional_fields/2,
                [{additionalInfo, []}], TransformerPList).

%%--------------------------------------------------------------------
%% @doc
%% Write the values stored in additionalInfo into several items using the
%% following logic:
%%
%%  [{additionalInfo, [{mtid, "something"},
%%                     {processingCode, "processing_code"}]}]
%%
%% ->
%% [{additionalInfo_mtid, "something"},
%%  {additionalInfo_processingCode, "processing_code"}]
%%
%% @end
%%--------------------------------------------------------------------
-spec encode_additional_fields(PropList :: proplists:proplist()) ->
            proplists:proplist().
encode_additional_fields(PropList) ->
    case lists:keyfind(additionalInfo, 1, PropList) of
        false ->
            PropList;
        {_, Additionals} = AdditionalTuple ->
            AdditionalFields =
                [{field2additional(K), V} || {K, V} <- Additionals],
            AdditionalFields ++ (PropList -- [AdditionalTuple])
    end.

-spec ensure_signed(binary(), proplists:proplist(), string()) ->
            {ok, binary()} | {error, term()}.
ensure_signed(Xml, PList, If) ->
    case should_be_signed(PList) of
        true ->
            io:format("~p ~p true: '~p' ~n", [?MODULE, ?LINE, true]),
            IncomingKey = ifport:incoming_interface_key(If),
            io:format("~p ~p IncomingKey: '~p' ~n", [?MODULE, ?LINE, IncomingKey]),
            OutgoingKey = ifport:outgoing_interface_key(If),
            io:format("~p ~p OutgoingKey: '~p' ~n", [?MODULE, ?LINE, OutgoingKey]),
            RequestKey = fps_signature:request_signature_key({IncomingKey, OutgoingKey}),
            io:format("~p ~p RequestKey: '~p' ~n", [?MODULE, ?LINE, RequestKey]),
            Result = cipher:sign_xml(Xml, RequestKey),
            io:format("~p ~p Result: '~p' ~n", [?MODULE, ?LINE, Result]),
            {ok, Result};
        false ->
            io:format("~p ~p false: '~p' ~n", [?MODULE, ?LINE, false]),
            {ok, Xml}
    end.

-spec verify_signature(binary(), proplists:proplist(), string()) ->
        {ok, proplists:proplist()} |
        {error, integer(), term()}.
verify_signature(Xml, PList, If) ->
    io:format("~p ~p Xml: '~p' ~n", [?MODULE, ?LINE, Xml]),
    case should_be_signed(PList) of
        true ->
            IncomingKey = ifport:incoming_interface_key(If),
            OutgoingKey = ifport:outgoing_interface_key(If),
            OkFun = fun(_) -> {ok, PList} end,
            ErrorFun =
                fun(Res, ErrorMsg) ->
                    io:format("~p ~p Res: '~p' ~n", [?MODULE, ?LINE, Res]),
                    io:format("~p ~p ErrorMsg: '~p' ~n", [?MODULE, ?LINE, ErrorMsg]),
                    ips_log:log(bad_signature, [If, Xml]),
                    counter:increment({?MESSAGES_RECEIVED_INVALID_MAC, If}),
                    {error, ?FNC_MACFAIL, Xml}
                end,
            fps_signature:check_key(undefined, Xml, {IncomingKey, OutgoingKey},
                                    "//", OkFun, ErrorFun);
        false ->
            {ok, PList}
    end.

%%==============================================================================
%% Internal functions
%%==============================================================================

merge_additional_fields({K, V}, [{additionalInfo, Additionals} = A  | KVs]) ->
    case get_additional_field(K) of
        error -> [A, {K, V} | KVs];
        Key-> [{additionalInfo, [{Key, V} | Additionals]} | KVs]
    end.

get_additional_field(Key0) ->
    Key = a2bin(Key0),
    case binary:split(Key, <<"_">>) of
        [_, Name] ->
            b2atom(Name);
        _ ->
            error
    end.

a2bin(V) ->
    list_to_binary(atom_to_list(V)).

b2atom(V) ->
    list_to_atom(binary_to_list(V)).


field2additional(Name) ->
    list_to_atom("additionalInfo_" ++ atom_to_list(Name)).

-spec should_be_signed(proplists:proplist()) -> boolean().
should_be_signed(Msg) ->
    not lists:member(type(Msg), not_signed_message_types()).

not_signed_message_types() ->
    [].

type(Msg) ->
    case lists:keyfind(mtid, 1, Msg) of
        {_, MT} ->
            MT;
        _ ->
            throw(not_found)
    end.



-module(msg_transformer_signature_lib_tests).

-include_lib("eunit/include/eunit.hrl").

decode_additional_test() ->
    Input = [{additionalInfo_mtid, v1},
             {field1, v2},
             {additionalInfo_processingCode, v3},
             {field2, v4}],
    Expected = [{additionalInfo, [{processingCode, v3}, {mtid, v1}]},
                {field2, v4},
                {field1, v2}],
    ?assertEqual(Expected,
                 msg_transformer_signature_lib:decode_additional_fields(Input)).

encode_additional_test() ->
    Input = [{additionalInfo, [{mtid, v1}, {processingCode, v3}]},
             {field1, v2},
             {field2, v4}],
    Expected = [{additionalInfo_mtid, v1},
                {additionalInfo_processingCode, v3},
                {field1, v2},
                {field2, v4}],
    ?assertEqual(Expected,
                 msg_transformer_signature_lib:encode_additional_fields(Input)).



-module(cipher_housekeep_tests).

-include_lib("eunit/include/eunit.hrl").
-include_lib("cipher/include/cipher.hrl").

-define(BASE,25500).
-define(PORTS,lists:seq(?BASE,?BASE+2)).

reload_crl_test_() ->
    {foreachx,
      fun(Response) ->
              setup(Response)
      end,
      fun(_, InitEnv) -> cleanup(InitEnv) end,
      [{<<1:8>>,
        fun(_,_) -> {"Successful CRL",
                     {timeout, 10, fun do_successful_crl/0}} end},
       %% Set timeout value to ensure Eunit does not timeout before TCP connection timeout
       {<<1:8>>,
        fun(_,_) -> {"Invalid DSP port",
                     {timeout, 20, fun do_invalid_dsp_port/0}} end},
       {<<2:8,"RLXX","CRL not found">>,
        fun(_,_) -> {"DSP returns error",
                     {timeout, 10, fun do_dsp_error/0}} end},
       {<<2:8,"RLXX">>,
        fun(_,_) -> {"DSP returns error without description",
                     {timeout, 10, fun do_dsp_error_no_desc/0}} end},
       {<<3:8>>,
        fun(_,_) -> {"DSP returns invalid error code",
                     {timeout, 10, fun do_dsp_invalid_error/0}} end}
      ]}.

do_successful_crl() ->
    application:set_env(cipher,dsp_info,[{dsp,dsp_1,"localhost",?BASE,2},
                                         {dsp,dsp_2,"localhost",?BASE+1,2},
                                         {dsp,dsp_3,"localhost",?BASE+2,2}]),
    ?assertMatch([true,true,true],cipher_housekeep:reload_crl()).

do_invalid_dsp_port() ->
    application:set_env(cipher,dsp_info,[{dsp,dsp_1,"localhost",?BASE,1},
                                         {dsp,dsp_2,"localhost",?BASE-1,1},
                                         {dsp,dsp_3,"localhost",?BASE+2,1}]),
    ?assertMatch([true,false,true],cipher_housekeep:reload_crl()),
    meck:unload(ips_log).


do_dsp_error() ->
    application:set_env(cipher,dsp_info,[{dsp,dsp_1,"localhost",?BASE,1},
                                         {dsp,dsp_2,"localhost",?BASE+1,1},
                                         {dsp,dsp_3,"localhost",?BASE+2,1}]),
    ?assertMatch([false,false,false],cipher_housekeep:reload_crl()),
    meck:unload(ips_log).

do_dsp_error_no_desc() ->
    application:set_env(cipher,dsp_info,[{dsp,dsp_1,"localhost",?BASE,1},
                                         {dsp,dsp_2,"localhost",?BASE+1,1},
                                         {dsp,dsp_3,"localhost",?BASE+2,1}]),
    ?assertMatch([false,false,false],cipher_housekeep:reload_crl()),
    meck:unload(ips_log).

do_dsp_invalid_error() ->
    application:set_env(cipher,dsp_info,[{dsp,dsp_1,"localhost",?BASE,1},
                                         {dsp,dsp_2,"localhost",?BASE+1,1},
                                         {dsp,dsp_3,"localhost",?BASE+2,1}]),
    ?assertMatch([false,false,false],cipher_housekeep:reload_crl()),
    meck:unload(ips_log).

setup(Response) ->
    InitEnv = std_application:init_env(),
    meck:new(ips_log, [passthrough]),
    meck:expect(ips_log, start, 0, ok),
    meck:expect(ips_log,log,fun(_,_) ->ok end),
    application:set_env(ips_log, ips_logsettings, []),
    application:set_env(ips_log, active_categories, []),
    start_listeners(?PORTS,Response),
    InitEnv.

cleanup(InitEnv) ->
    application:stop(ips_log),
    meck:unload(),
    stop_listeners(?PORTS),
    std_application:restore_env(InitEnv).

start_listeners(Ports, Response) ->
    Self = self(),
    lists:map(
      fun(Port) ->
	      Ref = make_ref(),
	      spawn(
		fun() ->
			register(listener_name(Port),self()),
			{ok,Sock} = gen_tcp:listen(Port,[{reuseaddr,true},binary]),
			Self ! {started,Ref},
			{ok,AS} = gen_tcp:accept(Sock),
			receive
			    {tcp,AS,_ } ->
				DataLen = erlang:byte_size(Response),
				gen_tcp:send(AS,binary:list_to_bin([<<85:8>>,
								    <<DataLen:32>>,
								    Response])),
				receive
				    {From,DieRef,die} ->
					unregister(listener_name(Port)),
					gen_tcp:close(AS),
					gen_tcp:close(Sock),
					From ! {DieRef,dying}
				end;
			    {From,DieRef,die} ->
				unregister(listener_name(Port)),
				gen_tcp:close(AS),
				gen_tcp:close(Sock),
				From ! {DieRef,dying}
			end
		end),
	      receive
		  {started,Ref} ->
		      ok
	      end
      end,Ports).

stop_listeners(Ports) ->
    lists:map(
      fun(Port) ->
	      Ref = make_ref(),
	      listener_name(Port) ! {self(),Ref,die},
	      receive
		  {Ref,dying} ->
		      ok
	      after 100 ->
		      exit(whereis(listener_name(Port)),kill)
	      end
      end,Ports).


listener_name(Port) ->
    list_to_atom("listener_on_port_"++integer_to_list(Port)).



-module(cipher_housekeep).

-include("cipher.hrl").
-export([reload_crl/0]).

-define(COMMAND_RELOAD_CRL,0).

-spec(reload_crl() -> [true|false]).
reload_crl() ->
    {ok, DSPs} = application:get_env(cipher,dsp_info),
    [reload_crl({Host, Port}) || {dsp, _, Host, Port, _} <- DSPs].

-spec(reload_crl({any(),any()}) -> true | false).
reload_crl(HsmConn={IP,Port}) ->
    case send_reload_crl(HsmConn) of
        ok ->
            true;
        {dsp_error, Code, Desc} ->
            Text = lists:flatten(io_lib:format("DSP returned code ~s (~s)",[Code,Desc])),
            ips_log:log(reload_crl_error,[IP,Port,Text]),
            false;
        {dsp_error, X} ->
            Text = lists:flatten(io_lib:format("DSP returned invalid response ~p",[X])),
            ips_log:log(reload_crl_error,[IP,Port,Text]),
            false;
        {error, Reason} ->
            ips_log:log(reload_crl_error,[IP,Port,Reason]),
            false
    end.

-spec(send_reload_crl({any(),any()}) -> ok | {ok, any()} | {error, any()}).
send_reload_crl({IP,Port}) ->
    Msg = sp_interface:encode(housekeeping,0,<<?COMMAND_RELOAD_CRL>>),
    case gen_tcp:connect(IP,Port,[{active,once},binary]) of
	{ok,Sock} ->
            Res = case cipher_common:send_and_receive(Sock,Msg) of
                      {ok, <<85:8,1:32,1:8>>} ->
                        ok;
                      {ok, <<85:8,_Size:32,2:8,ErrorCode:4/binary,ErrorDesc/binary>>} ->
                          {dsp_error,binary_to_list(ErrorCode),binary_to_list(ErrorDesc)};
                      {ok, <<85:8,_Size:32,2:8,ErrorCode:4/binary>>} ->
                          {dsp_error,binary_to_list(ErrorCode),""};
                      X ->
                          {dsp_error,X}
                  end,
            catch gen_tcp:close(Sock),
            Res;
        {error, Reason}  ->
            {error, Reason}
    end.










