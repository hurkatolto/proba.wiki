<?xml version="1.0"?>
<Message xmlns="urn:bcsis">
  <AppHdr>
    <head:Fr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>DNTMATCH001</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:Fr>
    <head:To xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>SACHSGSGXXX</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:To>
    <head:BizMsgIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">B20120518BNPASGSGHAA0008708</head:BizMsgIdr>
    <head:MsgDefIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">stmt.001.001.01</head:MsgDefIdr>
    <head:CreDt xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">2013-05-02T09:21:02Z</head:CreDt>
    <head:Sgntr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
        <SignedInfo>
          <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments"/>
          <SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/>
          <Reference URI="">
            <Transforms>
              <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
            </Transforms>
            <DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
            <DigestValue>W4cSmRn02zepszcCyiOrTReMrvg=</DigestValue>
          </Reference>
        </SignedInfo>
        <SignatureValue>jg3T4TLzJcude3UOasZN+o9qqeXvKaQjbomRqyw+rMkr70J9/Aovsn5EDdk8BtRBtlzjiSAIv+Ms+0/ubOrQHY/5vjMLqvT2ZaFfrocY+gRP6zHeCKc+2/DlLVhf0rQTxdJlMcR6hyuLRQrJNKDXOYudSsLZNi7uZsA6QV8AyNs=</SignatureValue>
        <KeyInfo>
          <X509Data>
            <X509SubjectName>CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk</X509SubjectName>
          </X509Data>
        </KeyInfo>
      </Signature>
    </head:Sgntr>
  </AppHdr>
  <BankStatementRequest>
    <br:BankStmtReq xmlns:br="urn:iso:std:iso:20022:tech:xsd:stmt.001.001.01">
      <br:GrpHdr>
        <br:MsgId>20120518092102BNPASGSGD61M8HEGZL</br:MsgId>
        <br:CreDtTm>2012-05-18T09:21:02.000</br:CreDtTm>
      </br:GrpHdr>
      <br:StmtReq>
        <br:Ccy>GBP</br:Ccy>
        <br:InstrId>20120518BNPASGSGHRT0000263</br:InstrId>
        <br:FrToDt>
          <br:FrDtTm>2012-05-17T10:21:02Z</br:FrDtTm>
          <br:ToDtTm>2012-05-18T10:21:02Z</br:ToDtTm>
        </br:FrToDt>
        <br:InstgAgt>
          <br:FinInstnId>
            <br:ClrSysMmbId>
              <br:MmbId>BNPASGSG001</br:MmbId>
            </br:ClrSysMmbId>
          </br:FinInstnId>
        </br:InstgAgt>
        <br:InstdAgt>
          <br:FinInstnId>
            <br:ClrSysMmbId>
              <br:MmbId>SACHSGSG001</br:MmbId>
            </br:ClrSysMmbId>
          </br:FinInstnId>
        </br:InstdAgt>
      </br:StmtReq>
    </br:BankStmtReq>
  </BankStatementRequest>
</Message>


<?xml version="1.0"?>
<Message xmlns="urn:bcsis">
  <AppHdr>
    <head:Fr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>BNPASGSG001</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:Fr>
    <head:To xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>SACHSGSG</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:To>
    <head:BizMsgIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">B20120518BNPASGSGHAA0008708</head:BizMsgIdr>
    <head:MsgDefIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">stmt.001.001.01</head:MsgDefIdr>
    <head:CreDt xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">2013-05-02T09:21:02Z</head:CreDt>
    <head:Sgntr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
        <SignedInfo>
          <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments"/>
          <SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/>
          <Reference URI="">
            <Transforms>
              <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
            </Transforms>
            <DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
            <DigestValue>W4cSmRn02zepszcCyiOrTReMrvg=</DigestValue>
          </Reference>
        </SignedInfo>
        <SignatureValue>jg3T4TLzJcude3UOasZN+o9qqeXvKaQjbomRqyw+rMkr70J9/Aovsn5EDdk8BtRBtlzjiSAIv+Ms+0/ubOrQHY/5vjMLqvT2ZaFfrocY+gRP6zHeCKc+2/DlLVhf0rQTxdJlMcR6hyuLRQrJNKDXOYudSsLZNi7uZsA6QV8AyNs=</SignatureValue>
        <KeyInfo>
          <X509Data>
            <X509SubjectName>CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk</X509SubjectName>
          </X509Data>
        </KeyInfo>
      </Signature>
    </head:Sgntr>
  </AppHdr>
  <BankStatementRequest>
    <br:BankStmtReq xmlns:br="urn:iso:std:iso:20022:tech:xsd:stmt.001.001.01">
      <br:GrpHdr>
        <br:MsgId>20120518092102BNPASGSGD61M8HEGZL</br:MsgId>
        <br:CreDtTm>2012-05-18T09:21:02.000</br:CreDtTm>
      </br:GrpHdr>
      <br:StmtReq>
        <br:Ccy>GBP</br:Ccy>
        <br:InstrId>20120518BNPASGSGHRT0000263</br:InstrId>
        <br:FrToDt>
          <br:FrDtTm>2012-05-17T10:21:02Z</br:FrDtTm>
          <br:ToDtTm>2012-05-18T10:21:02Z</br:ToDtTm>
        </br:FrToDt>
        <br:InstgAgt>
          <br:FinInstnId>
            <br:ClrSysMmbId>
              <br:MmbId>BNPASGSG001</br:MmbId>
            </br:ClrSysMmbId>
          </br:FinInstnId>
        </br:InstgAgt>
        <br:InstdAgt>
          <br:FinInstnId>
            <br:ClrSysMmbId>
              <br:MmbId>SACHSGSG001</br:MmbId>
            </br:ClrSysMmbId>
          </br:FinInstnId>
        </br:InstdAgt>
      </br:StmtReq>
    </br:BankStmtReq>
  </BankStatementRequest>
</Message>

<?xml version="1.0"?>
<Message xmlns="urn:bcsis">
  <AppHdr>
    <head:Fr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>BOFASGSGXXX</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:Fr>
    <head:To xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>SACHSGSGXXX</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:To>
    <head:BizMsgIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">B20120518BNPASGSGHAA0002609</head:BizMsgIdr>
    <head:MsgDefIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">admn.003.001.01</head:MsgDefIdr>
    <head:CreDt xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">2012-05-18T13:57:44Z</head:CreDt>
    <head:Sgntr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
        <SignedInfo>
          <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments"/>
          <SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/>
          <Reference URI="">
            <Transforms>
              <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
            </Transforms>
            <DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
            <DigestValue>W4cSmRn02zepszcCyiOrTReMrvg=</DigestValue>
          </Reference>
        </SignedInfo>
        <SignatureValue>jg3T4TLzJcude3UOasZN+o9qqeXvKaQjbomRqyw+rMkr70J9/Aovsn5EDdk8BtRBtlzjiSAIv+Ms+0/ubOrQHY/5vjMLqvT2ZaFfrocY+gRP6zHeCKc+2/DlLVhf0rQTxdJlMcR6hyuLRQrJNKDXOYudSsLZNi7uZsA6QV8AyNs=</SignatureValue>
        <KeyInfo>
          <X509Data>
            <X509SubjectName>CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk</X509SubjectName>
          </X509Data>
        </KeyInfo>
      </Signature>
    </head:Sgntr>
  </AppHdr>
  <SignOffRequest>
    <fr:AdmnSignOffReq xmlns:fr="urn:iso:std:iso:20022:tech:xsd:admn.003.001.01">
      <fr:GrpHdr>
        <fr:MsgId>20120518135744BNPASGSGD61TV20TNI</fr:MsgId>
        <fr:CreDtTm>2012-05-18T13:57:44.000</fr:CreDtTm>
      </fr:GrpHdr>
      <fr:SignOffReq>
        <fr:InstrId>20120518BNPASGSGHAD0000113</fr:InstrId>
        <fr:InstgAgt>
          <fr:FinInstnId>
            <fr:ClrSysMmbId>
              <fr:MmbId>BNPASGSGXXX</fr:MmbId>
            </fr:ClrSysMmbId>
          </fr:FinInstnId>
        </fr:InstgAgt>
        <fr:InstdAgt>
          <fr:FinInstnId>
            <fr:ClrSysMmbId>
              <fr:MmbId>SACHSGSGXXX</fr:MmbId>
            </fr:ClrSysMmbId>
          </fr:FinInstnId>
        </fr:InstdAgt>
      </fr:SignOffReq>
    </fr:AdmnSignOffReq>
  </SignOffRequest>
</Message>

<?xml version="1.0"?>
<Message xmlns="urn:bcsis">
  <AppHdr>
    <head:Fr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>SACHSGSGXXX</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:Fr>
    <head:To xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">
      <head:FIId>
        <head:FinInstnId>
          <head:ClrSysMmbId>
            <head:MmbId>BNPASGSGXXX</head:MmbId>
          </head:ClrSysMmbId>
        </head:FinInstnId>
      </head:FIId>
    </head:To>
    <head:BizMsgIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">B20121105SACHSGSGHAA0000521</head:BizMsgIdr>
    <head:MsgDefIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">admi.002.001.1</head:MsgDefIdr>
    <head:CreDt xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">2012-11-05T12:06:45Z</head:CreDt>
  </AppHdr>
  <MessageReject>
    <mr:admi.002.001.01 xmlns:mr="urn:iso:std:iso:20022:tech:xsd:admi.002.001.01">
      <mr:RltdRef>
        <mr:Ref>20121105120645SACHSGSGDBAA2HJH4O</mr:Ref>
      </mr:RltdRef>
      <mr:Rsn>
        <mr:RjctgPtyRsn>650</mr:RjctgPtyRsn>
        <mr:AddtlData><![CDATA[<Message xmlns="urn:bcsis"><AppHdr><head:Fr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01"><head:FIId><head:FinInstnId><head:ClrSysMmbId><head:MmbId>BNPASGSG001</head:MmbId></head:ClrSysMmbId></head:FinInstnId></head:FIId></head:Fr><head:To xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01"><head:FIId><head:FinInstnId><head:ClrSysMmbId><head:MmbId>SACHSGSGXXX</head:MmbId></head:ClrSysMmbId></head:FinInstnId></head:FIId></head:To><head:BizMsgIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">B20120517BNPASGSGHAA0001794</head:BizMsgIdr><head:MsgDefIdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">pacs.007.001.0</head:MsgDefIdr><head:CreDt xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01">2012-05-17T16:11:30Z</head:CreDt><head:CpyDplct xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01"></head:CpyDplct><head:Sgntr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01"><Signature xmlns="http://www.w3.org/2000/09/xmldsig#"><SignedInfo><CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments"/><SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/><Reference URI=""><Transforms><Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/></Transforms><DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/><DigestValue>W4cSmRn02zepszcCyiOrTReMrvg=</DigestValue></Reference></SignedInfo><SignatureValue>jg3T4TLzJcude3UOasZN+o9qqeXvKaQjbomRqyw+rMkr70J9/Aovsn5EDdk8BtRBtlzjiSAIv+Ms+0/ubOrQHY/5vjMLqvT2ZaFfrocY+gRP6zHeCKc+2/DlLVhf0rQTxdJlMcR6hyuLRQrJNKDXOYudSsLZNi7uZsA6QV8AyNs=</SignatureValue><KeyInfo><X509Data><X509SubjectName>CN=rsa2,OU=ips,O=vocalink,L=rickmansworth,ST=Unknown,C=uk</X509SubjectName></X509Data></KeyInfo></Signature></head:Sgntr><head:Sgntr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.01"><Signature xmlns="http://www.w3.org/2000/09/xmldsig#"><SignedInfo><CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments"/><SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/><Reference URI=""><Transforms><Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/></Transforms><DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/><DigestValue>W4cSmRn02zepszcCyiOrTReMrvg=</DigestValue></Reference></SignedInfo><SignatureValue>jg3T4TLzJcude3UOasZN+o9qqeXvKaQjbomRqyw+rMkr70J9/Aovsn5EDdk8BtRBtlzjiSAIv+Ms+0/ubOrQHY/5vjMLqvT2ZaFfrocY+gRP6zHeCKc+2/DlLVhf0rQTxdJlMcR6hyuLRQrJNKDXOYudSsLZNi7uZsA6QV8AyNs=</SignatureValue><KeyInfo><X509Data><X509SubjectName>D</X509SubjectName></X509Data></KeyInfo></Signature></head:Sgntr></AppHdr><PaymentReversal><pr:FIToFIPmtRvsl xmlns:pr="urn:iso:std:iso:20022:tech:xsd:pacs.007.001.02"><pr:GrpHdr><pr:MsgId>20120517161130BNPASGSGD60TUW3V6N</pr:MsgId><pr:CreDtTm>2012-05-17T16:11:30Z</pr:CreDtTm><pr:NbOfTxs>1</pr:NbOfTxs><pr:SttlmInf><pr:SttlmMtd>CLRG</pr:SttlmMtd></pr:SttlmInf></pr:GrpHdr><pr:OrgnlGrpInf><pr:OrgnlMsgId>dummyId</pr:OrgnlMsgId><pr:OrgnlMsgNmId>pacs.003.001.02</pr:OrgnlMsgNmId></pr:OrgnlGrpInf><pr:TxInf><pr:RvslId>20120517BNPASGSGBRT0000197</pr:RvslId><pr:OrgnlInstrId>20120517BNPASGSGBRT0000196</pr:OrgnlInstrId><pr:OrgnlClrSysRef>dummy</pr:OrgnlClrSysRef><pr:RvsdIntrBkSttlmAmt Ccy="GBP" >8912</pr:RvsdIntrBkSttlmAmt><pr:InstgAgt><pr:FinInstnId><pr:ClrSysMmbId><pr:MmbId>BNPASGSG001</pr:MmbId></pr:ClrSysMmbId></pr:FinInstnId></pr:InstgAgt><pr:InstdAgt><pr:FinInstnId><pr:ClrSysMmbId><pr:MmbId>BOFASGSG001</pr:MmbId></pr:ClrSysMmbId></pr:FinInstnId></pr:InstdAgt><pr:RvslRsnInf><pr:Rsn><pr:Prtry>Direct Debit Timeout</pr:Prtry></pr:Rsn></pr:RvslRsnInf></pr:TxInf></pr:FIToFIPmtRvsl></PaymentReversal></Message>]]></mr:AddtlData>
      </mr:Rsn>
    </mr:admi.002.001.01>
  </MessageReject>
</Message>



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
read_info({Name, {if_undef, Mapping, ConvertMethod}}, Path, _Mappings, ConvId) ->
    %% Create a new mapping and give it back in the following format:
    %% {PathToEl, FieldLocation, ConversionMethod}}
    NewPath =
        try
            get_path_ns(in, conv_req_id(ConvId), Name, Path)
        catch _Error:_Reason ->
            get_fb_path(Name, Path)
        end,
    El = create_mapping(Name, NewPath, Mapping, ConvertMethod),
    El;
read_info({Name, Info}, Path, Mappings, ConvId) ->
    try
        NewPath = get_path_ns(in, conv_req_id(ConvId), Name, Path),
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
            get_path_ns(in, conv_req_id(ConvId), Name, Path)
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
get_out_nss(ReqName) ->
    get_out_nss1(conv_req_id(ReqName)).

get_out_nss1([ReqName]) when is_atom(ReqName) ->
    {_, _, Ns, _} = lists:keyfind(ReqName, 1, namespaces()),
    [Ns, "head"];
get_out_nss1([ReqName]) when is_list(ReqName) ->
    get_out_nss1([list_to_atom(ReqName)]).

%% ReqName :: [direct_debit] | ["direct_debit"]
%% Out :: ["ns9", "ns2"]
-spec get_in_nss([ReqName]) -> Res when
    ReqName :: atom() | string(),
    Res :: list(string()).
get_in_nss(ReqName) ->
    get_in_nss1(conv_req_id(ReqName)).

get_in_nss1([ReqName]) when is_atom(ReqName) ->
    {_, _, _, Ns} = lists:keyfind(ReqName, 1, namespaces()),
    [Ns, "ns2"];
get_in_nss1([ReqName]) when is_list(ReqName) ->
    get_in_nss1([list_to_atom(ReqName)]).

name_to_xml_id([Name]) when is_list(Name) ->
    name_to_xml_id([list_to_atom(Name)]);
name_to_xml_id([Name]) when is_atom(Name) ->
    case lists:keyfind(Name, 1, namespaces()) of
        {_, XmlId, _, _} ->
            XmlId;
        _ ->
            Name
    end;
name_to_xml_id([_, _] = Name) ->
    Name.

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

conv_req_id(["MTID_FIN_RESPONSE"]) -> [psr];
conv_req_id(["MTID_REVERSAL", "MTID_REVERSAL_REPEAT"]) -> [rv];
conv_req_id(["MTID_REVERSAL_RESPONSE"]) -> [rvr];
conv_req_id(["MTID_STATEMENT_REQUEST"]) -> [statement_request];
conv_req_id(["MTID_STATEMENT_RESPONSE"]) -> [statement_response];
conv_req_id(['MTID_FIN_RESPONSE']) -> [psr];
conv_req_id(['MTID_REVERSAL', 'MTID_REVERSAL_REPEAT']) -> [rv];
conv_req_id(['MTID_REVERSAL_RESPONSE']) -> [rvr];
conv_req_id(['MTID_STATEMENT_REQUEST']) -> [statement_request];
conv_req_id(['MTID_STATEMENT_RESPONSE']) -> [statement_response];
conv_req_id(Name) -> Name.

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
    case find_path(TagsTypes, GoalPos, [], 0, []) of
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
-spec find_path(TagsTypes, GoalPos, Acc, Depth, Results) -> Result when
    TagsTypes :: list({Tag :: atom(), Type :: atom()}),
    GoalPos :: atom(),
    Acc :: list(atom()),
    Depth :: non_neg_integer(),
    Results :: list(list()),
    Result :: {ok, list(atom())} | {error, no_path}.
find_path([], _GoalPos, _Res, _Depth, Results) ->
    %% having the results return the shortest path
    Sorted = lists:sort(fun(L1, L2) -> length(L1) < length(L2) end, Results),
    case Sorted of
        [] -> {ok, []};
        [H | _] -> {ok, H}
    end;
find_path([{Tag, _Type, ParentType} | Tail], GoalPos, Res, Depth, Results) ->
    case find_path_branch(Tag, ParentType, ParentType, GoalPos, Res, Depth) of
        {ok, []} ->
            find_path(Tail, GoalPos, Res, Depth, Results);
        {ok, TagsFound} ->
            find_path(Tail, GoalPos, Res, Depth, [TagsFound | Results]);
        {error, _}  ->
            find_path(Tail, GoalPos, Res, Depth, Results)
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
                    find_path(TagsTypes, GoalPos, [Tag | Res], Depth + 1, []);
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
goal_condition(GoalTag, Type, Tag) ->
    TagTypes = get_type_tags(Type),
    case lists:keyfind(GoalTag, 1, TagTypes) of
        false ->
            {error, no_path};
        {GoalTag, _, _} ->
            {ok, [Tag]}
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
                        [{maybe_cut_ns(Tag), Type, Parent} | A];
                    (_, A) ->
                        A
                end, [], Alts).

%% 'head:AppHdr' -> 'AppHdr', other tags won't be changed
maybe_cut_ns(Tag) ->
    Tag1 = atom_to_list(Tag),
    case string:tokens(Tag1, ":") of
        [_, TagNoNs] ->
            case lists:member(list_to_atom(TagNoNs), no_ns_tags()) of
                true ->
                    list_to_atom(TagNoNs);
                false ->
                    Tag
            end;
        _ ->
            Tag
    end.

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
            [write_erl_req(D, Fd, FileName) || D <- Descriptions];
        {error, Reason} ->
            io:format("~p ~p Reason: '~p' ~n", [?MODULE, ?LINE, Reason]),
            {error, Reason}
    end.

write_erl_req({Id, Descs}, Fd, FileName) ->
    log(Fd, "%% -- ~p --\n", [Id]),
    log(Fd, "{~p, [\n", [Id]),
    write_erl_lns(Descs, Fd),
    %% write the tuples into the different req files
    {ok, Fd1} = file:open(FileName ++ "." ++ to_string(Id), [write]),
    write_erl_lns_file(Descs, Fd1),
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

write_erl_lns_file([], _Fd) ->
    ok;
write_erl_lns_file([{_, Field, Path, Conv}], Fd) ->
    write_erl_ln_file(Field, Path, Conv, Fd, ".");
write_erl_lns_file([{_, Field, Path, Conv} | T], Fd) ->
    write_erl_ln_file(Field, Path, Conv, Fd, "."),
    write_erl_lns_file(T, Fd).

write_erl_ln_file(Field, Path, Conv, Fd, Nln) ->
    Msg = fmt("{~p, ~p, ~p}~s",
              [convert_atoms_in_id(Field), Path, Conv, Nln]),
    log(Fd, "~-1340s\n", [Msg]).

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

-spec convert_atoms_in_id(V) -> Res when
    V :: term(),
    Res :: string().
convert_atoms_in_id({V1, V2}) ->
    fmt("{'~p', '~p'}", [V1, V2]);
convert_atoms_in_id(V) ->
    fmt("'~p'", [V]).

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

get_path_ns6_test() ->
    Path = get_path_ns(out, [mac_mismatch], 'CreDt', ['AppHdr']),
    E = ['head:CreDt', 'AppHdr'],
    ?assertEqual(E, Path).


consult_descs_test_() ->
    {spawn, {timeout, 20, ?_test(consult_descs())}}.

consult_descs() ->
    io:format(user, "~p ~p consult_descs: '~p' ~n", [?MODULE, ?LINE, consult_descs]),
    main([]),
    %% Read the contents of the files
    {ok, _} = file:consult(?INTERNAL_ERL),
    {ok, _} = file:consult(?EXTERNAL_ERL).


%#!/usr/bin/env escript
%% -*- erlang -*- vim:set ft=erlang:
%%!

-module(check_mapping).

-export([main/1]).

-include_lib("xmerl/include/xmerl.hrl").

main([PathsFile, XMLFile]) ->
    {ok, Paths} = file:consult(PathsFile),
    io:format("~p ~p Paths: '~p' ~n", [?MODULE, ?LINE, Paths]),
    {XML, _Rest} = xmerl_scan:file(XMLFile),
    io:format("~p ~p XML: '~p' ~n", [?MODULE, ?LINE, XML]),
    Canon = make_addinfo(go(Paths, XML)),
    io:format("~p.\n", [Canon]).

go(Ps, XML) ->
    lists:map(fun({Field, XPath, _}) ->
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







