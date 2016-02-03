Szia

Rootkent be tudsz lepni a gepemre, vagy a legegyszerubb ha at-scpzed:

scp -r root@ipap671:/home/horvand/iso20022/ .

az xmlmsgs-nons nevu fileban mar nincsenek ott a nevterek.

/Andras




Szia,

A teszt script, ahol most tartok:


$ cat ~/bin/check_mapping.es
#!/usr/bin/env escript
%% -*- erlang -*- vim:set ft=erlang:
%%!
-mode(compile).
-export([main/1]).

-include_lib("xmerl/include/xmerl.hrl").

main([PathsFile, XMLFile]) ->
    {ok, Paths} = file:consult(PathsFile),
    {XML, _Rest} = xmerl_scan:file(XMLFile),
    Canon = make_addinfo(go(Paths, XML)),
    io:format("~p.\n", [Canon]).

go(Ps, XML) ->
    lists:map(fun({Field, XPath}) ->
        Value = xpath(XPath, XML),
        {Field, Value}
    end, Ps).

make_addinfo(In) ->
    NormalFs = [{F, V} || {F, V} <- In, is_atom(F)],
    AddInfoFs = [{F, V} || {{'$additionalInfo', F}, V} <- In],
    NormalFs ++ [{additionalInfo, AddInfoFs}].

xpath(P, Doc) ->
    case xmerl_xpath:string(P, Doc) of
        #xmlObj{value = Value} -> Value;
        [#xmlAttribute{value = AValue}] -> AValue;
        [#xmlText{value = T}] -> T;
        [#xmlElement{content=[#xmlText{value = TT}]}] -> TT;
        X -> {not_found, P, X}
    end.


$ cat 1.map
% vim:se ft=erlang:
{{'$additionalInfo', 'Fr.MmbId'}, "/Message/AppHdr/Fr/FIId/FinInstnId/ClrSysMmbId/MmbId"}.
{{'$additionalInfo', 'To.MmbId'}, "/Message/AppHdr/To/FIId/FinInstnId/ClrSysMmbId/MmbId"}.
{msgid, "/Message/CreditTransfer/FIToFICstmrCdtTrf/GrpHdr/MsgId"}.
{dateLocalTransaction, "/Message/CreditTransfer/FIToFICstmrCdtTrf/GrpHdr/CreDtTm"}.
{dateLocalTransaction2, "//FIToFICstmrCdtTrf/GrpHdr/CreDtTm"}.

$ check_mapping.es 1.map 1nons.xml # elso sor nevterek nelkul
[{msgid,"2012033019223800204471D4K1XFX7FL"},
{dateLocalTransaction,"2012-03-30T19:22:38Z"},
{dateLocalTransaction2,"2012-03-30T19:22:38Z"},
{additionalInfo,[{'Fr.MmbId',"ABCDSGSG"},{'To.MmbId',"SACHSGSG"}]}].



$
