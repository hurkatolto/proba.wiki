%%-------------------------------------------------------------------
%%% @copyright (C) 2010, Vocalink
%%% @doc
%%% Workflow functions for incoming and outgoing messages.
%%% @end
%%%-------------------------------------------------------------------
-module(message_handler).

-export([incoming_message/5]).
-export([incoming_iso20022/6]).
-export([outgoing_message/2,
            outgoing_snm_message/2,
            return_message/2,
            message_to_list/1]).

-export([conv_out/3]).

-include_lib("fps/include/fps.hrl").
-include_lib("fpsutils/include/fpscodes.hrl").
-include_lib("fpsutils/include/dbrecords.hrl").
-include_lib("counting/include/global_counters.hrl").
-include_lib("saf/include/saf.hrl").
-include_lib("raw_log/include/raw_log.hrl").
-include("/home/tothlac/bin/flog.hrl").

-define(MAC_THRESOLD, 1000).
-define(TRACE(X,Y),error_logger:info_msg(X,Y)).

%-define(TRACE(X,Y),ok).

-define(LOG_DEBUG(Module, Line, TxId, Format, Args), ips_log:log(message_handler_debug,
                 [?MODULE, ?LINE, TxId, lists:flatten(io_lib:format(Format, Args))])).

%%--------------------------------------------------------------------
%% @doc
%% Handles the incoming binary message.
%% @end
%%--------------------------------------------------------------------
-spec(incoming_message(binary(), string(), pid(), term(),
              [{atom(),term()}]) ->  ok).
incoming_message(Bin, If, Pid, Time, MsgProp) ->
    Format = ifport:get_format(If),
    incoming_message(Format,Bin,If, Pid, Time, MsgProp).
-spec(incoming_message(atom(), binary(), string(), pid(), term(),
               [{atom(),term()}]) ->  ok).
incoming_message(iso8583, Bin, If, Pid, Time, MsgProp) ->
    {Fin, _} = fpscache:get_convfns({iso8583,ci,1}),
    try Fin(Bin) of
    {Msg, Type} ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, Type}, {raw_status, ?RAW_VALID},
               {raw_txid, proplists:get_value(txid, Msg)},
               {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
               {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
               {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
               {raw_createdtimestamp, proplists:get_value(transmissionDateAndTime, Msg)},
               {raw_format, iso8583}, {raw_binary, Bin} | MsgProp]),
        case check_mac(fpsutils:is_macneeded(Msg), Bin, If) of
        {ok,Bin} ->
            incoming_proplist(Msg, If, Pid, Time, MsgProp);
        {error, Error} ->
            ips_log:log(Error,[If]),
                    counter:increment({?MESSAGES_RECEIVED_INVALID_MAC, If}),
                    %% Jim S confirmed that we should use the same
                    %% function code for bad MAC and HSM unavailable.
            admin_to_submitter(Bin, If, Pid, ?FNC_MACFAIL, MsgProp)
        end
    catch
        E:R ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, ""},
               {raw_status, ?RAW_CANT_PARSE}, {raw_txid, ""},
               {raw_msgid, ""}, {raw_format, iso8583},
               {raw_nm_txns, ""},
               {raw_orig_msgnm, ""},
               {raw_orig_msgid, ""},
               {raw_binary, Bin} | MsgProp]),
        ips_log:log(unparsable_message,[If]),
        Stacktrace = erlang:get_stacktrace(),
        error_logger:error_report(
          [{iso8583_incoming_conversion, Bin},
           {class, E},
           {reason, R},
           {stacktrace, Stacktrace},
           {interface, If}]),
        counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
        admin_to_submitter(Bin, If, Pid, ?FNC_CANTPARSE, MsgProp)
    end;
incoming_message(iso20022_bcsis_XXX,  Bin, If, Pid, Time, MsgProp) ->
    {Fin, _} = fpscache:get_convfns({iso20022_bcsis,1}),
    try Fin(Bin) of
    {Msg, Type} ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, Type}, {raw_status, ?RAW_VALID},
               {raw_txid, proplists:get_value(txid, Msg)},
               {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
               {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
               {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
               {raw_createdtimestamp, proplists:get_value(transmissionDateAndTime, Msg)},
               {raw_format, iso20022_bcsis}, {raw_binary, Bin} | MsgProp]),
        ok = custom_handler(Msg, Type, If),
        IPSPList = msg_transformer_signature_lib:decode_additional_fields(Msg),
        case msg_transformer_signature_lib:verify_signature(Bin, IPSPList, If) of
            {ok, _} ->
                incoming_proplist(Msg, If, Pid, Time, MsgProp);
            {error, _Code, _Original} = Error ->
                throw(Error)
        end
    catch
        E:R ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, ""},
               {raw_status, ?RAW_CANT_PARSE}, {raw_txid, ""},
               {raw_msgid, ""}, {raw_format, iso20022_bcsis},
               {raw_nm_txns, ""},
               {raw_orig_msgnm, ""},
               {raw_orig_msgid, ""},
               {raw_binary, Bin} | MsgProp]),
        ips_log:log(unparsable_message,[If]),
        Stacktrace = erlang:get_stacktrace(),
        error_logger:error_report(
          [{transformer_incoming_conversion, Bin},
           {class, E},
           {reason, R},
           {stacktrace, Stacktrace},
           {interface, If}]),
        counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
        admin_to_submitter(Bin, If, Pid, ?FNC_CANTPARSE, MsgProp)
    end;

incoming_message(iso20022_bcsis,  Bin, If, Pid, Time, MsgProp) ->
    incoming_iso20022_bcsis(parseMessage_bcsis(Bin, If), If, Pid, Time, MsgProp, Bin);

incoming_message(iso20022,  Bin, If, Pid, Time, MsgProp) ->
    incoming_iso20022(parseMessage(Bin, If), If, Pid, Time, MsgProp, Bin).


parseMessage(Bin, Bank) ->
    try iso20022conv:scan(Bin) of
        {ok, Parse, _} ->
            Start = os:timestamp(),
            Ret = verify_signature({ok, Parse}, Bin, Bank),
            Diff = timer:now_diff(os:timestamp(), Start),
            ?LOG_DEBUG(?MODULE, ?LINE, undefined, "verify_signature took ~p", [Diff]),
            Ret;
        {error, _Reason} ->
            counter:increment({?MESSAGES_RECEIVED_INVALID, Bank}),
        ips_log:log(unparsable_message,[Bank, Bin]),
            {error, ?FNC_CANTPARSE, Bin}
    catch
        E:R ->
        error_logger:error_report(
          [{amqp_fault_from_interface, Bin},
           {class, E},
           {reason, R},
           {stacktrace, erlang:get_stacktrace()},
           {interface, Bank}]),
        ips_log:log(unparsable_message,[Bank, Bin]),
        counter:increment({?MESSAGES_RECEIVED_INVALID, Bank}),
        {error, ?FNC_CANTPARSE, Bin}
    end.

parseMessage_bcsis(Bin, Bank) ->
    {Fin, _} = fpscache:get_convfns({iso20022_bcsis,1}),
    try Fin(Bin) of
        {Msg, Type} ->
            Start = os:timestamp(),
            Ret = msg_transformer_signature_lib:verify_signature(Bin, Msg, Bank),
            Diff = timer:now_diff(os:timestamp(), Start),
            ?LOG_DEBUG(?MODULE, ?LINE, undefined, "verify_signature took ~p", [Diff]),
            case Ret of
                {ok, _MsgAgain} ->
                    {ok, Msg, Type};
                _Error ->
                    Ret
            end
        %;{error, _Reason} ->
        %    counter:increment({?MESSAGES_RECEIVED_INVALID, Bank}),
        %    ips_log:log(unparsable_message,[Bank, Bin]),
        %    {error, ?FNC_CANTPARSE, Bin}
    catch
        E:R ->
            error_logger:error_report(
              [{amqp_fault_from_interface, Bin},
               {class, E},
               {reason, R},
               {stacktrace, erlang:get_stacktrace()},
               {interface, Bank}]),
            ips_log:log(unparsable_message,[Bank, Bin]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, Bank}),
            {error, ?FNC_CANTPARSE, Bin}
    end.

verify_signature({ok, ErlsomRecord} = ParseResult, Bin, Bank) ->
    Keys = {ifport:incoming_interface_key(Bank),
        ifport:outgoing_interface_key(Bank)} ,
    VerifyOkFun = fun(_) -> ParseResult end,
    VerifyErrorFun = fun(_, _ErrorMsg) ->
                 ips_log:log(bad_signature,[Bank, Bin]),
                             counter:increment({?MESSAGES_RECEIVED_INVALID_MAC, Bank}),
                             {error, ?FNC_MACFAIL, Bin}
                     end,
    case iso20022conv:should_be_signed(ErlsomRecord) of
    true ->
        fps_signature:check_key(undefined, unicode:characters_to_list(Bin), Keys, "//",
                    VerifyOkFun, VerifyErrorFun);
    false ->
        ParseResult
    end.


check_mac(false, Bin, _If) ->
    {ok,Bin};
check_mac(true, Bin, If) ->
    cipher:verify(Bin, ifport:encryption_key(If)).


incoming_iso20022({ok, ErlsomRec},
                  If, Pid, Time, MsgProp, Bin) ->
    {Fin, _} = fpscache:get_convfns({iso20022,1}),
    try msg_conv(ErlsomRec,Fin,If) of
        {Msg, Type, Txid} ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, Type}, {raw_status, ?RAW_VALID},
               {raw_txid, Txid},
               {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
               {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
               {raw_orig_msgnm, fpsutils:get_original_message_name_id(Msg)},
               {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
               {raw_format, iso20022},
                           {raw_createdtimestamp, proplists:get_value('CreDt', fpsutils:get_additional_info(Msg))},
               {raw_binary, Bin} | MsgProp]),
            incoming_proplist(Msg, If, Pid, Time, MsgProp)
    catch
    {invalid_message_validation, Txid,
         {reply_with_reason_code, RC, Error}, Msg} when is_list(Error)->
            ips_log:log(invalid_message, [Txid, If, Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            ErrorTupleWMsg = {reply_with_reason_code, RC, Msg},
            incoming_iso20022({error,ErrorTupleWMsg,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid,
         {reply_and_raise_snmp, Error}} when is_list(Error) ->
            ips_log:log(invalid_message,[Txid,If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            mq_alarm_handler:send_event(
              {invalid_message_ignored,
               case Txid of undefined -> "undefined"; _ -> Txid end,
               If}),
            incoming_iso20022({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid, {noreply, Error}} when is_list(Error) ->
            ips_log:log(invalid_message,[Txid,If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            incoming_iso20022({error,noreply,Txid,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid, Error} when is_list(Error) ->
         ips_log:log(invalid_message,[Txid,If,Error]),
        counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
        incoming_iso20022({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
        {error, iso20022_incoming_conversion};

        {invalid_message_validation_while_parsing, Error} when is_list(Error) ->
            ips_log:log(unparsable_message,[If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            incoming_iso20022({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        E:R ->
        %% RAWLOG
            ips_log:log(unparsable_message,[If,R]),
            error_logger:error_report(
              [{iso20022_incoming_conversion, ErlsomRec},
               {class, E},
               {reason, R},
               {stacktrace, erlang:get_stacktrace()},
               {interface, If}]),
       counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
       incoming_iso20022({error,?FNC_CANTPARSE,Bin},
                             If, Pid, Time, MsgProp, Bin),
       {error, iso20022_incoming_conversion}
   end;

incoming_iso20022({error, {reply_with_reason_code, ReasonCode, OMsg}, _Original},
          If, Pid, _Time, MsgProp, Bin) ->
    %% Reject with proper response message type and action/reason code
    raw_log:write([{raw_direction, in}, {raw_bankcode, If},
           {raw_status, ReasonCode},
           {raw_type, ""}, {raw_txid, ""},
           {raw_msgid, ""}, {raw_format, iso20022},
           {raw_nm_txns, ""},
           {raw_orig_msgnm, ""},
           {raw_orig_msgid, ""},
           {raw_binary, Bin} | MsgProp]),
    AC = ips_codes:to_external(reason_code, ReasonCode),
    Response = [{rejection, response_with_code},
                {send_pid, Pid},
                {msg_properties, MsgProp}
                %% The only types of messages answered with a response
                %% in ifc_management, and not a reject, are
                %% signon/signoff requests.
                | fpsutils:make_netmgt_response_message(OMsg, AC)],
    return_message(Response, If);

incoming_iso20022({error, noreply, Txid, _Original},
                  If, _Pid, _Time, MsgProp, Bin) ->
      raw_log:write([{raw_direction, in}, {raw_bankcode, If},
             {raw_status, ?RAW_CANT_PARSE},
             {raw_type, ""}, {raw_txid, Txid},
             {raw_msgid, ""}, {raw_format, iso20022},
             {raw_nm_txns, ""},
             {raw_orig_msgnm, ""},
             {raw_orig_msgid, ""},
             {raw_binary, Bin} | MsgProp]),
    mq_alarm_handler:send_event({invalid_message_ignored, Txid, If}),
    %% Do not reset echo timer
    %% Do not return a message
    ok;

incoming_iso20022({error, ReasonCode, Original},
                  If, Pid, _Time, MsgProp, Bin) ->
    Type = case ReasonCode of
           ?FNC_MACFAIL ->
           ?RAW_INVALID_SIGNATURE;
           ?FNC_CANTPARSE ->
           ?RAW_CANT_PARSE
       end,
    raw_log:write([{raw_direction, in}, {raw_bankcode, If},
           {raw_status, Type},
           {raw_type, ""}, {raw_txid, ""},
           {raw_msgid, ""}, {raw_format, iso20022},
           {raw_nm_txns, ""},
           {raw_orig_msgnm, ""},
           {raw_orig_msgid, ""},
           {raw_binary, Bin} | MsgProp]),
    Id = fpsutils:switch_bic(),
    AdditionalData = make_error_blob(Original),
    Msg = [{rejection, ReasonCode},
       {reference, fpsutils:unique_20022_refno(Id)},
       {send_pid, Pid},
       {additionalData, AdditionalData},
       {msg_properties,MsgProp}],
    return_message(fpsutils:make_outgoing_message(Msg, If), If).

msg_conv(ErlsomRec,Fin,If) ->
    {Msg,Type} = Fin(ErlsomRec),
    custom_handler(Msg,Type,If),
    Txid = proplists:get_value(txid, Msg),
    {Msg, Type, Txid}.

msg_conv_bcsis(Msg, Type, If) ->
    custom_handler(Msg,Type,If),
    Txid = proplists:get_value(txid, Msg),
    {Msg, Type, Txid}.

incoming_iso20022_bcsis({ok, Msg, Type},
                  If, Pid, Time, MsgProp, Bin) ->
    try msg_conv_bcsis(Msg, Type, If) of
        {Msg, Type, Txid} ->
        %% RAWLOG
        raw_log:write([{raw_direction, in}, {raw_bankcode, If},
               {raw_type, Type}, {raw_status, ?RAW_VALID},
               {raw_txid, Txid},
               {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
               {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
               {raw_orig_msgnm, fpsutils:get_original_message_name_id(Msg)},
               {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
               {raw_format, iso20022},
                           {raw_createdtimestamp, proplists:get_value('CreDt', fpsutils:get_additional_info(Msg))},
               {raw_binary, Bin} | MsgProp]),
            incoming_proplist(Msg, If, Pid, Time, MsgProp)
    catch
    {invalid_message_validation, Txid,
         {reply_with_reason_code, RC, Error}, Msg} when is_list(Error)->
            ips_log:log(invalid_message, [Txid, If, Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            ErrorTupleWMsg = {reply_with_reason_code, RC, Msg},
            incoming_iso20022_bcsis({error,ErrorTupleWMsg,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid,
         {reply_and_raise_snmp, Error}} when is_list(Error) ->
            ips_log:log(invalid_message,[Txid,If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            mq_alarm_handler:send_event(
              {invalid_message_ignored,
               case Txid of undefined -> "undefined"; _ -> Txid end,
               If}),
            incoming_iso20022_bcsis({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid, {noreply, Error}} when is_list(Error) ->
            ips_log:log(invalid_message,[Txid,If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            incoming_iso20022_bcsis({error,noreply,Txid,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        {invalid_message_validation, Txid, Error} when is_list(Error) ->
         ips_log:log(invalid_message,[Txid,If,Error]),
        counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
        incoming_iso20022_bcsis({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
        {error, iso20022_incoming_conversion};

        {invalid_message_validation_while_parsing, Error} when is_list(Error) ->
            ips_log:log(unparsable_message,[If,Error]),
            counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
            incoming_iso20022_bcsis({error,?FNC_CANTPARSE,Bin},
                              If, Pid, Time, MsgProp, Bin),
            {error, iso20022_incoming_conversion};

        E:R ->
        %% RAWLOG
            ips_log:log(unparsable_message,[If,R]),
            error_logger:error_report(
              [{iso20022_incoming_conversion, Msg},
               {class, E},
               {reason, R},
               {stacktrace, erlang:get_stacktrace()},
               {interface, If}]),
       counter:increment({?MESSAGES_RECEIVED_INVALID, If}),
       incoming_iso20022_bcsis({error,?FNC_CANTPARSE,Bin},
                             If, Pid, Time, MsgProp, Bin),
       {error, iso20022_incoming_conversion}
   end;

incoming_iso20022_bcsis({error, {reply_with_reason_code, ReasonCode, OMsg}, _Original},
          If, Pid, _Time, MsgProp, Bin) ->
    %% Reject with proper response message type and action/reason code
    raw_log:write([{raw_direction, in}, {raw_bankcode, If},
           {raw_status, ReasonCode},
           {raw_type, ""}, {raw_txid, ""},
           {raw_msgid, ""}, {raw_format, iso20022},
           {raw_nm_txns, ""},
           {raw_orig_msgnm, ""},
           {raw_orig_msgid, ""},
           {raw_binary, Bin} | MsgProp]),
    AC = ips_codes:to_external(reason_code, ReasonCode),
    Response = [{rejection, response_with_code},
                {send_pid, Pid},
                {msg_properties, MsgProp}
                %% The only types of messages answered with a response
                %% in ifc_management, and not a reject, are
                %% signon/signoff requests.
                | fpsutils:make_netmgt_response_message(OMsg, AC)],
    return_message(Response, If);

incoming_iso20022_bcsis({error, noreply, Txid, _Original},
                  If, _Pid, _Time, MsgProp, Bin) ->
      raw_log:write([{raw_direction, in}, {raw_bankcode, If},
             {raw_status, ?RAW_CANT_PARSE},
             {raw_type, ""}, {raw_txid, Txid},
             {raw_msgid, ""}, {raw_format, iso20022},
             {raw_nm_txns, ""},
             {raw_orig_msgnm, ""},
             {raw_orig_msgid, ""},
             {raw_binary, Bin} | MsgProp]),
    mq_alarm_handler:send_event({invalid_message_ignored, Txid, If}),
    %% Do not reset echo timer
    %% Do not return a message
    ok;

incoming_iso20022_bcsis({error, ReasonCode, Original},
                  If, Pid, _Time, MsgProp, Bin) ->
    Type = case ReasonCode of
           ?FNC_MACFAIL ->
           ?RAW_INVALID_SIGNATURE;
           ?FNC_CANTPARSE ->
           ?RAW_CANT_PARSE
       end,
    raw_log:write([{raw_direction, in}, {raw_bankcode, If},
           {raw_status, Type},
           {raw_type, ""}, {raw_txid, ""},
           {raw_msgid, ""}, {raw_format, iso20022},
           {raw_nm_txns, ""},
           {raw_orig_msgnm, ""},
           {raw_orig_msgid, ""},
           {raw_binary, Bin} | MsgProp]),
    Id = fpsutils:switch_bic(),
    AdditionalData = make_error_blob(Original),
    Msg = [{rejection, ReasonCode},
       {reference, fpsutils:unique_20022_refno(Id)},
       {send_pid, Pid},
       {additionalData, AdditionalData},
       {msg_properties,MsgProp}],
    return_message(fpsutils:make_outgoing_message(Msg, If), If).

custom_handler(Msg,Type,If) ->
    case application:get_env(ifc_management, enable_custom_checks) of
    {ok, true} ->
        case application:get_env(ifc_management,custom_ifc_handler) of
        {ok,Handler} ->
                    Checks = Handler:checks(list_to_atom(Type)),
                    ifc_common_handler:check(Checks, Msg, If);
        _ ->
            ok
        end;
    _ ->
        ok
    end.

-spec make_error_blob(binary()) -> binary().
make_error_blob(Original) ->
    OriginalWoUtf8Issues =
        mochiutf8:valid_utf8_bytes(binary:replace(Original,
                                                  <<"]]>">>,
                                                  <<"]]]]><![CDATA[>">>,
                                                  [global])),
    <<
      <<"<![CDATA[">>/binary,
      OriginalWoUtf8Issues/binary,
      <<"]]>">>/binary
    >>.

%%--------------------------------------------------------------------
%% @doc
%% Convert an ipsmsg record to property list
%% @end
%%--------------------------------------------------------------------
-spec(message_to_list(#ipsmsg{} | #snmmsg{}) -> list()).
message_to_list(#ipsmsg{} = Message) ->
    lists:foldl(
      fun(Field, Acc) ->
          Value = dbutils:'#get-ipsmsg'(Field, Message),
          [{Field, Value}] ++ Acc
      end,
      [], dbutils:'#info-ipsmsg'(fields));

message_to_list(#snmmsg{} = Message) ->
    lists:foldl(
      fun(Field, Acc) ->
          Value = dbutils:'#get-snmmsg'(Field, Message),
          [{Field, Value}] ++ Acc
      end,
      [], dbutils:'#info-snmmsg'(fields)).

%%--------------------------------------------------------------------
%% @doc
%% Sends a request to the receiver bank.
%% @end
%%--------------------------------------------------------------------
-spec(outgoing_message(#ipsmsg{}|[{atom(),term()}], string()) -> {'send_snm' | 'send', {'ok', binary()} | {'error', any()}, list()}).
outgoing_message(Message, Bank) when is_record(Message, ipsmsg) ->
    Msg = fpsutils:make_outgoing_message(message_to_list(Message), Bank),
    outgoing_message(Msg, Bank);

outgoing_message(Message, Bank) when is_list(Message) ->
    Msg =
    case proplists:get_value(mtid, Message) of
        R when (R == ?MTID_REVERSAL); (R == ?MTID_REVERSAL_REPEAT) ->
        Message;
        _ ->
        fpsutils:make_outgoing_message(Message, Bank)
    end,
  Fmt = get_format(Bank),
  {BinMessage, Properties} = conv_out(Fmt,Msg,Bank),
  publish_outgoing_message(Message, Bank, {BinMessage, Properties}).

-spec(outgoing_snm_message(#snmmsg{} | ms() | [{atom(), term()}],
                           {undefined | bank(), pid(), {undefined | string(), atom(), saf_key(), txid()} })
                          -> {'send_snm' | 'send', {'ok', binary()} | {'error', any()}, list()}).
outgoing_snm_message(Message, {Bank, SafPid, SafKey}) when is_record(Message, snmmsg) ->
    Msg = message_to_list(Message),
    outgoing_snm_message(Msg, {Bank, SafPid, SafKey});
outgoing_snm_message(Message, {Bank, SafPid, SafKey}) when is_list(Message) ->
    Msg =  fpsutils:make_outgoing_message(Message, Bank),
    Fmt = get_format(Bank),
    {BinMessage, Properties} = conv_out(Fmt,Msg,Bank),
    SafPropsList = [{saf_pid_key, {SafPid, SafKey}}],
    publish_outgoing_message(Message, Bank, {BinMessage, Properties++SafPropsList}).

publish_outgoing_message(Message, Bank, {BinMessage, Properties} ) ->
  Ifc_name = ifc_manager:ifc_name(Bank),
  Pid = whereis(Ifc_name),
  case proplists:get_value(mtid, Message) of
    ?MTID_UNSOL_MESSAGE ->                  %SNM
      Pid ! {send_snm, BinMessage, Properties};
    _ ->
      Pid ! {send, BinMessage, Properties}
  end.

%%--------------------------------------------------------------------
%% @doc
%% Return the final response to the originating bank
%% @end
%%--------------------------------------------------------------------
-spec(return_message(#ipsmsg{}|[{atom(),term()}], string()) -> _).
return_message(Message, undefined) ->
    %% A transaction is timeout but the blackboard doesn't contain the sending bank
    %% That's due to fps_flows:do_check crashing and the set_routing not done.
    %% #ipsmsg.send_bank_pid can have died since the transaction was inserted in
    %% blackboard so we drop the message.
    %% If the bank sends a repeat, switch returns the expected rejection code
    case fpsutils:get_send_bank_code(Message) of
        undefined ->
            ok;
        BankCode ->
            return_message(Message, BankCode)
    end;
return_message(Message, Bank) when is_record(Message, ipsmsg) ->
    return_message(message_to_list(Message), Bank);
return_message(Message, Bank) when is_list(Message) ->
    %% TODO use a cached version of get_port
    Fmt = get_format(Bank),
    {BinMessage, Properties} = conv_out(Fmt,Message,Bank),
    Pid = fpsutils:get_send_pid(Message),
    %%    ?TRACE("About to return message to PID ~p~n",[Pid]),
    MsgProp = case proplists:lookup(msg_properties,Message) of
          none ->
              Properties;
          {msg_properties, undefined} ->
              Properties;
          {msg_properties, Value} ->
              lists:append(Properties, Value)
          end,
    send_to_interface(Pid, BinMessage, MsgProp).



%%--------------------------------------------------------------------
%% @doc
%% Handles the incoming proplist.
%% @end
%%--------------------------------------------------------------------
incoming_proplist(Msg0, If, Pid, Time, MsgProp) ->
    counter:increment({?MESSAGES_RECEIVED_VALID, If}),
    ActionCode = proplists:get_value(actionCode,Msg0),
    Msg = [{internalActionCode, ips_codes:to_internal(ActionCode)} | Msg0],
    case fpsutils:is_message_reject(Msg) of
        false ->
            M0 = possibly_remove_mac2(Msg),
            M1 = fpsutils:set_time_in(Time, M0),
            M1a = fpsutils:set_send_pid(Pid, M1),
            M2 = fpsutils:set_send_bank_code(If, M1a),
            M3 = fpsutils:set_msg_properties(MsgProp,M2),
            FPid = fpsutils:get_txid(M3),
            MTid = fpsutils:get_mtid(M3),
            M4 = dbutils:'#set-ipsmsg'(M3, #ipsmsg{}),
            Start = os:timestamp(),
            ?LOG_DEBUG(?MODULE, ?LINE, FPid, "distribute_message started", []),
            Ret = distribute_message(MTid, FPid, M4, MsgProp),
            Diff = timer:now_diff(os:timestamp(), Start),
            ?LOG_DEBUG(?MODULE, ?LINE, FPid, "distribute_message took: ~p", [Diff]),
            Ret;
        true ->
        counter:increment({?MESSAGES_RECEIVED_ISO20022_REJECTION, If}),

        ips_log:log(rejection_message_received,[If, Msg]),

            %TODO: Here we could send an BANK_REJECT_MESSAGE event to the backoffice, which
            %reportedly can process it. However, we don't as it's not needed for the current
            %release.
            ok
    end.

get_format("mgw") -> iso8583;
get_format("smsgw") -> iso8583;
get_format(Bank) -> ifport:get_format(Bank).

send_to_interface(Pid, BinMessage, MsgProp) ->
    Pid ! {send, BinMessage, MsgProp},
    ok.

distribute_message(?MTID_NETMGT_REQUEST, _, #ipsmsg{send_bank_code=Bank,
                            functionCode= FunctionCode} = Message, _)
  when FunctionCode =:= ?FNC_SONSND; FunctionCode =:= ?FNC_SOFFSND ->
    AC = case member_status:update(Bank, FunctionCode) of
         ok ->
         ips_codes:to_external(accept_code, ?ACCEPT_OK);
         _ ->
         ips_codes:to_external(reason_code, ?REJ_OTHER)
     end,
    Response = fpsutils:make_netmgt_response_message(Message, AC),
    return_message(Response,Bank);
distribute_message(?MTID_NETMGT_REQUEST, _,
                   #ipsmsg{functionCode = ?FNC_ECHOTEST,
                           send_bank_code = Bank,
                           send_pid = Pid} = Message, _) ->
    %% An echo request is a valid reason to reset the echo timer.
    Pid ! echo_reset,
    Response = fpsutils:make_netmgt_response_message(Message, ?NETMGT_OK),
    return_message(Response, Bank);
distribute_message(?MTID_NETMGT_RESPONSE, Txid, #ipsmsg{functionCode = ?FNC_ECHOTEST,
                                                        send_pid = Pid,
                                                        actionCode = ActionCode}, _) ->
    %% Special case for echo responses: just notify the session
    %% process.
    Pid ! {echo_response, Txid, ActionCode},
    ok;
distribute_message(?MTID_REVERSAL_RESPONSE, Txid, Message, _) ->
    OrderedNodes = transaction_distributor:txid_to_nodes(Txid),
    queue_saf_response(OrderedNodes, Txid, Message, []);
distribute_message(Mtid, Txid, Message, _) ->
    %% If it's a payment request or a payment response, we need to
    %% notify the session process, so it can reset its echo timer (see
    %% story 160).
    case lists:member(Mtid, [?MTID_FIN_REQUEST, ?MTID_FIN_REQUEST_REPEAT, ?MTID_FIN_RESPONSE]) of
        true ->
            Message#ipsmsg.send_pid ! echo_reset;
        false ->
            ok
    end,
    OrderedNodes = transaction_distributor:txid_to_nodes(Txid),
    case {Mtid, fpsutils:is_dd_reversal_response(Message)} of
        {?MTID_FIN_RESPONSE, true} ->
            ?LOG_DEBUG(?MODULE, ?LINE, Txid, "queue_saf_response", []),
            queue_saf_response(OrderedNodes, Txid, Message, []);
    {?MTID_FIN_RESPONSE, _} ->
        Fun = fun(N) ->
              case rpc:call(N, ifc_manager, is_ok_to_distribute, []) of
                  Result when is_boolean(Result) ->
                  Result;
                  _ ->
                  %% In case of timeout or any error related to the rpc
                  %% call, we should not hash anything to this node.
                  false
              end
          end,
            %% check local BB, if there is a transaction there then there is no point of checking the other site
            {OrderedLocalNodes, OrderedRemoteNodes} = partition_by_sites(OrderedNodes),
            case fpsutils:check_in_blackboard(Txid) of
                true ->
                    queue_message_on_node(OrderedLocalNodes, Txid, Message, Fun);
                _ ->
                    queue_message_on_node(OrderedRemoteNodes, Txid, Message, Fun)
            end;
        _ ->
        Fun = fun(N) -> status:node_ready(N) end,
            queue_message_on_node(OrderedNodes, Txid, Message, Fun)
    end.

partition_by_sites(OrderedNodes) ->
    MySite = transaction_distributor:nodes_in_my_site(),
    RemoteNodes = OrderedNodes -- MySite,
    LocalNodes = OrderedNodes -- RemoteNodes,
    {LocalNodes, RemoteNodes}.

queue_saf_response([], Txid, Message, Errors) ->
    %% If none of the nodes wants the reversal response, let's report
    %% what all of them said.
    ips_log:log(unable_to_queue_reversal_response,[Message#ipsmsg.send_bank_code, Txid, Errors]),

    {error,{no_node_available,Txid,Message}};
queue_saf_response([N|Tail], Txid, Message, Errors) ->
    case lists:member(N, [node()|nodes()]) of
    true ->
        case catch saf_handler:pid(N, Message#ipsmsg.send_bank_code, Txid, ?TXN) of
        {ok, Pid} when is_pid(Pid) ->
            Pid ! Message,
                    ok;
        X ->
                    %% This might be normal; maybe the reversal is
                    %% being handled by some other node than the first
                    %% in priority order.  Let's hold on to that error
                    %% message just in case, though...
            %% In BCSIS reversals don't use txid, so we don't know the node...
                    queue_saf_response(Tail, Txid, Message, [N, X|Errors])
        end;
    false ->
        queue_saf_response(Tail, Txid, Message, Errors)
    end.

queue_message_on_node([], Txid, Message, _Fun) ->
    ips_log:log(no_node_available,[Txid,Message]),
    {error,{no_node_available,Txid,Message}};
queue_message_on_node([N|Tail], Txid, Message, Fun) ->
            Start = os:timestamp(),
            ?LOG_DEBUG(?MODULE, ?LINE, Txid, "queue_message_on_node started: ~p", [N]),
    case lists:member(N, [node()|nodes()]) andalso
    Fun(N) of
    true ->
            %% XXX: added catch here to figure out soak test crash.  need
            %% to reevaluate or at least log.
            ?LOG_DEBUG(?MODULE, ?LINE, Txid, "rpc queue_message:add_request started on: ~p", [N]),
        case catch queue_manager:add_request(N,{Txid, Message}) of
        Bool when is_boolean(Bool) ->
                Diff = timer:now_diff(os:timestamp(), Start),
                ?LOG_DEBUG(?MODULE, ?LINE, Txid, "queue_message_on_node ~p took: ~p", [N, Diff]),
            ok;
        Other ->
            ips_log:log(add_queue_manager_failed,[N, Txid, Other, Message]),
            ok
        end;
    false ->
        queue_message_on_node(Tail, Txid, Message, Fun)
    end.


%% @doc Return an admin message to the submitter
admin_to_submitter(Bin, If, Pid, Fnc, MsgProp) ->
    Size = size(Bin),
    if
        Size > 255 ->
            <<Info:255/bytes,_/binary>> = Bin;
        true ->
            Info = Bin
    end,
    Msg = [
           {mtid, ?MTID_ADMIN_ADVICE},
           {functionCode, Fnc},
           {infotext, binary_to_list(Info)}
      ],
    {Bin2, Properties} = conv_out(get_format(If), Msg,If),
    %% NB this needs to go back on exactly the same session
    %% it arrived on, so return to exact same socket_session
    send_to_interface(Pid, Bin2, lists:append(MsgProp, Properties)).

-spec conv_out(Type :: iso8583 | iso20022 | iso20022_bcsis,
               Msg :: proplists:proplist({atom(), term()}),
               If :: string()) ->
            {{ok, binary()}, proplists:proplist()}.
conv_out(iso8583,Msg,If) ->
    {_, Fout} = fpscache:get_convfns({iso8583,ci,1}),
    case fpsutils:is_macneeded(Msg) of
    true ->
        Faked = lists:keystore(mac2,1,Msg,{mac2,"0000000000000000"}),
        {MOut, _} = Fout(Faked),
        BinMessage = list_to_binary(MOut),
        ToSign = binary:part(BinMessage,{0,byte_size(BinMessage)-16}),
        %% Generated signature from DSP is 20 bytes, while our sp_sim generates 16 bytes
        {ok,Signature} = cipher:sign(ToSign,ifport:encryption_key(If)),
        MAC2 = case erlang:byte_size(Signature) > 16 of
               true -> binary:part(Signature,0,16);
               false -> Signature
           end,
        NewMsg = lists:keystore(mac2,1,Msg,{mac2,binary_to_list(MAC2)});
    false ->
        NewMsg = Msg
    end,
    {NMOut, Type} = Fout(NewMsg),
    Properties = [{raw_type, Type}, {raw_status, ?RAW_VALID}, {raw_txid, get_txid(Msg)},
          {raw_msgid, ""}, {raw_orig_msgid, ""}, {raw_orig_msgnm, ""},
          {raw_createdtimestamp, proplists:get_value(transmissionDateAndTime, Msg)},
          {raw_nm_txns, ""}, {raw_format, iso8583}],
    {{ok, list_to_binary(NMOut)}, Properties};
conv_out(iso20022_bcsis ,MsgIn, If) ->
    {_, Fout} = fpscache:get_convfns({iso20022_bcsis,1}),
    Msg = fpsutils:add_credt(MsgIn),
    {Tmp, Type} = Fout(Msg),
    Properties = [{raw_type, Type}, {raw_status, ?RAW_VALID}, {raw_txid, get_txid(Msg)},
          {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
          {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
          {raw_orig_msgnm, fpsutils:get_original_message_name_id(Msg)},
          {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
                  {raw_createdtimestamp, proplists:get_value('CreDt', fpsutils:get_additional_info(Msg))},
          {raw_format, iso20022_bcsis}],
    ?flog("~p ~p Tmp: '~p' ~n", [?MODULE, ?LINE, Tmp]),
    Tmp1 = erlang:iolist_to_binary(re:replace(Tmp, <<"\r\n *">>, <<>>, [global])),
    Tmp2 = erlang:iolist_to_binary(re:replace(Tmp1, <<"\n *">>, <<>>, [global])),
    Tmp3 = erlang:iolist_to_binary(
             re:replace(Tmp2, <<"<\\?xml version=\"1.0\"\\?>">>, 
                        <<"<?xml version=\"1.0\" encoding=\"UTF-8\"?>">>, [global])),

    Signed = msg_transformer_signature_lib:ensure_signed(Tmp3, MsgIn, If),
    ?flog("~p ~p {Tmp3, Signed}: '~p' ~n", [?MODULE, ?LINE, {Tmp3, Signed}]),
    {Signed, Properties}; %%% FIXME signature!
conv_out(iso20022,MsgIn,If) ->
    {_, Fout} = fpscache:get_convfns({iso20022,1}),
    Msg = fpsutils:add_credt(MsgIn),
    {Tmp, Type} = Fout(Msg),
    Properties = [{raw_type, Type}, {raw_status, ?RAW_VALID}, {raw_txid, get_txid(Msg)},
          {raw_msgid, fpsutils:get_outgoing_message_id(Msg)},
          {raw_nm_txns, fpsutils:get_number_of_transactions(Msg)},
          {raw_orig_msgnm, fpsutils:get_original_message_name_id(Msg)},
          {raw_orig_msgid, fpsutils:get_original_message_id(Msg)},
                  {raw_createdtimestamp, proplists:get_value('CreDt', fpsutils:get_additional_info(Msg))},
          {raw_format, iso20022}],
    {iso20022conv:ensure_message_signed(Tmp, If), Properties}.

possibly_remove_mac2(Msg) ->
    lists:keydelete(mac2,1,Msg).

get_txid(Msg) ->
    case proplists:get_value(txid, Msg) of
    undefined ->
        proplists:get_value(msgid, Msg);
    V ->
        V
    end.