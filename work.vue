// ВТБЛ. Личный кабинет / Заявки (сотрудник) - remote_collection GetPersonRequestsVTBL (0x6686B61E46F63093)
// 23.12.2026: в блоке "Мои заявки" в ЛК не отображались заявки.
// Причина: после обновления у libStaff.GetPersonRequests появился новый 4-й параметр aTypeCodes,
// oCollectionParams сдвинулся на 5-е место. Выборка передавала его 4-м, библиотека падала
// (staff_library.js, строка 919). Исправлено: 4-м передаётся пустой массив aTypeCodes.
// Диагностический лог Ramil (после проверки можно удалить):
//   - с какими параметрами вызвана выборка (сотрудник, тип, статус, фильтры, пейджинг);
//   - сколько заявок вернула стандартная libStaff.GetPersonRequests и с какими статусами;
//   - сколько заявок у сотрудника в базе напрямую (XQuery) и с какими статусами.
// Сравнение двух последних пунктов покажет, кто отсекает старые заявки.

EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

function StatusStat(aRequests)
{
    var oStat = {};
    var aKeys = [];
    for (oReq in aRequests)
    {
        try { sSt = String(oReq.status_id); } catch (_exSt) { sSt = "?"; }
        if (sSt == "")
            sSt = "пусто";
        if (oStat.GetOptProperty(sSt) == undefined)
        {
            oStat.SetProperty(sSt, 0);
            aKeys.push(sSt);
        }
        oStat.SetProperty(sSt, oStat.GetProperty(sSt) + 1);
    }
    sRes = "";
    for (sKey in aKeys)
        sRes += sKey + "=" + oStat.GetProperty(sKey) + "; ";
    return sRes;
}

SORT.FIELD = "create_date";
SORT.DIRECTION = "DESC";
iPersonID = OptInt( SCOPE_WVARS.GetOptProperty( "person_id" ) );
if( iPersonID == undefined )
{
    if( tools_web.check_object(curObject, "collaborator" ))
    {
        iPersonID = curObjectID;
    }
    else
    {
        iPersonID = curUserID;
    }
}

var oCollectionParams = {
    paging: PAGING,
    sort: SORT,
    distincts: [],
    filters: []
}
try
{
    oCollectionParams.distincts = ParseJson( _DISTINCTS );
}
catch ( err )
{
}
try
{
    oCollectionParams.filters = ParseJson( _FILTERS );
}
catch ( err )
{
}

alert("----- GetPersonRequestsVTBL: сотрудник=" + iPersonID + ", curUserID=" + curUserID + ", iRequestTypeID=[" + iRequestTypeID + "], sStatus=[" + sStatus + "]");
try { alert("  _FILTERS=" + _FILTERS); } catch (_exF) { alert("  _FILTERS нет"); }
try { alert("  PAGING на входе: SIZE=" + PAGING.SIZE + ", INDEX=" + PAGING.INDEX); } catch (_exP) { alert("  PAGING на входе: нет"); }

try
{
    aDirect = XQuery("for $elem in requests where $elem/person_id = " + iPersonID + " return $elem");
    alert("  В базе напрямую (XQuery): " + ArrayCount(aDirect) + " заявок. Статусы: " + StatusStat(aDirect));
}
catch (_exDirect)
{
    alert("  XQuery напрямую: ОШИБКА " + ExtractUserError(_exDirect));
}

sStep = "check_collection_access";
try
{
bAccess = tools_web.check_collection_access( curUser, iPersonID, SCOPE_WVARS.GetOptProperty( "sPersonAccessType" ) );
alert("  check_collection_access = " + bAccess);
if ( bAccess )
{
    sStep = "libStaff.GetPersonRequests";
    oLibRes = tools.call_code_library_method( "libStaff", "GetPersonRequests", [ iPersonID, iRequestTypeID, sStatus, [], oCollectionParams ] );
    sStep = "разбор ответа библиотеки";
    alert("  libStaff.GetPersonRequests: error=" + oLibRes.GetOptProperty("error") + ", errorText=" + oLibRes.GetOptProperty("errorText"));
    ERROR = oLibRes.error;
    MESSAGE = tools.get_code_library_error_message( oLibRes, Env );
    RESULT = oLibRes.requests;
    PAGING = oLibRes.paging;
    DATA = oLibRes.data;

    sStep = "подсчёт результата";
    alert("  libStaff.GetPersonRequests вернула " + ArrayCount(RESULT) + " заявок. Статусы: " + StatusStat(RESULT));
    try { alert("  PAGING на выходе: SIZE=" + PAGING.SIZE + ", INDEX=" + PAGING.INDEX + ", TOTAL=" + PAGING.TOTAL); } catch (_exP2) { alert("  PAGING на выходе: нет"); }

    if ( SORT.FIELD != null && SORT.FIELD != undefined && SORT.FIELD != "" )
    {
        RESULT = ArraySort( RESULT, SORT.FIELD, ( SORT.DIRECTION == "DESC" ? "-" : "+" ) );
    }
}
else
{
    alert("  Нет доступа (check_collection_access = false)");
    ERROR = 403;
    MESSAGE = tools_web.get_web_const( 'nedostatochnopr', Env.GetOptProperty( "curLngWeb", [] ) );
}
try { alert("  ГОТОВО, отдано заявок: " + ArrayCount(RESULT)); } catch (_exDone) { alert("  ГОТОВО"); }
}
catch (_exMain)
{
    alert("  ОШИБКА на шаге [" + sStep + "]: " + ExtractUserError(_exMain));
    throw _exMain;
}
