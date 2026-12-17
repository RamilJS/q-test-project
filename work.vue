<!--
    ВТБЛ. Действия от мероприятия (custom_web_template 0x67633FB76A645470)
    Файл: vtbleasing/codebase/custom_code/event_action.html

    17.12.2026: после обновления кнопка "ОК" в окне "Спасибо, Ваше действие учтено" не работала.
    WTLP.ActionResponse перед переходом скрывает контейнер текущего типа страницы:
        this.oModes[this.sCurrentWebModeId].jContainer.fadeOut(250)
    На этой странице типа страницы (web_mode) нет, поэтому oModes[...] = undefined и скрипт падал
    (TypeError: Cannot read properties of undefined (reading 'jContainer')), переход не выполнялся.
    Исправление: перед вызовом ActionResponse регистрируем на странице пустой "тип страницы"
    с контейнером event_action_container.
-->
<script type="text/javascript" src="scripts/jquery.js" language="javascript"></script>
<script type="text/javascript" src="scripts/jquery-ui/jquery-ui.js" language="javascript"></script>
<link href="scripts/jquery-ui/jquery-ui.css" rel="stylesheet" type="text/css">
<script type="text/javascript" language="javascript" src="scripts/wt-lp.js"></script>
<style>
    .wt-lp-dialog-cancel {
        display: none;
    }
    .wt-lp-dialog .wt-lp-dialog-title .ui-dialog-titlebar-close {
        display: none;
    }
    .ui-dialog.wt-lp-dialog{
        box-shadow: 0 0 1rem rgba(0,0,0,0.5);
    }
</style>
<div id="event_action_container"></div>
<script>
<%
var eventID = OptInt(Request.Query.GetOptProperty("event_id", 0), 0);
var methodName = Request.Query.GetOptProperty("method_name", "");
if (eventID > 0 && methodName != "") {
    RESULT = tools.call_code_library_method( "libEducation", "GetEventActions", [ eventID, curUserID] ).array;
    targetAction = ArrayOptFind(RESULT, "This.method == methodName");
    for (elem in targetAction) {
        targetAction[elem] = String(targetAction[elem]);
    }
    targetAction.hex_id = "0x" + StrHexInt( Int(targetAction.id), 16 );
    Response.Write("test_obj=" + tools.object_to_text(RESULT, 'json'))
    secretSid = tools_web.get_secid( Session.sid )
}
else {

}
%>

var sAPIURL = TOOLS.AppendURLParams({ sURL: "lpapi.html", sParams: ("object_id=<%=eventID%>&doc_id=&secid=<%=secretSid%>") });
var oToSend = {
    "action": "eval_action",
    "remote_action_id": "0x6763DD0F63E95038",
    "wvars": [
        {
            "name": "_object_id",
            "value": "<%=eventID%>"
        },
        {
            "name": "_secid",
            "value": "<%=secretSid%>"
        },
        {
            "name": "_ITEM_",
            "value": JSON.stringify(<%=EncodeJson(targetAction)%>)
        }
    ]
}
var oFormData = new FormData()
oFormData.append("action", encodeURIComponent(JSON.stringify(oToSend)));
WTLP.jMask = WTLP._CreateActionMask({ jParent: $("body") });
WTLP.sCurrentActionId = "0x6763DD0F63E95038";
WTLP.sObjectId = "<%=eventID%>";
WTLP.sSecId = "<%=secretSid%>";
WTLP.aWVars = oToSend.wvars;

// Новая версия wt-lp.js: ActionResponse обращается к контейнеру текущего типа страницы.
// Здесь типа страницы нет, поэтому создаём его вручную.
if (WTLP.oModes == null)
{
    WTLP.oModes = {};
}
WTLP.sCurrentWebModeId = "vtbl_event_action";
WTLP.oModes["vtbl_event_action"] = { jContainer: $("#event_action_container") };

$.ajax(
{
    type: "POST",
    url: sAPIURL,
    async: true,
    data: oFormData,
    processData: false,
    contentType: false,
    dataType: "json"
}).done(function (oData, sStatus, jqXHR)
{
    if(typeof oData != "object")
    {
        oData = JSON.parse(oData);
    }
    if(typeof oData != "object")
    {
        WTLP.jMask.hide();
        alert("RA Invalid response");
        return false;
    }
    if(oData.error!=0)
    {
        WTLP.jMask.hide();
        if(oData.error_text!=null)
        {
            alert("RA Error returned: " + oData.error_text);
        }
        else
        {
            alert("RA Unknown error: " + oData.error);
        }
        return false;
    }
    WTLP.ActionResponse({ oData: oData});
    return true;
}).fail(function (jqXHR, sStatus, sError)
{
    alert("RA send error: " + sError);
    WTLP.jMask.hide();
    return false;
}).always(function () {});
</script>

