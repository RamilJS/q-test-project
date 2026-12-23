// ВТБЛ. Личный кабинет / Заявки (сотрудник) - remote_collection GetPersonRequestsVTBL (0x6686B61E46F63093)
// 23.12.2026: после обновления у libStaff.GetPersonRequests появился новый 4-й параметр aTypeCodes,
// oCollectionParams сдвинулся на 5-е место. Выборка передавала его 4-м, библиотека падала
// (staff_library.js, строка 919), блок "Мои заявки" в ЛК был пустым. 4-м передаётся пустой aTypeCodes.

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

if ( tools_web.check_collection_access( curUser, iPersonID, SCOPE_WVARS.GetOptProperty( "sPersonAccessType" ) ) )
{
    oLibRes = tools.call_code_library_method( "libStaff", "GetPersonRequests", [ iPersonID, iRequestTypeID, sStatus, [], oCollectionParams ] );
    ERROR = oLibRes.error;
    MESSAGE = tools.get_code_library_error_message( oLibRes, Env );
    RESULT = oLibRes.requests;
    PAGING = oLibRes.paging;
    DATA = oLibRes.data;

    if ( SORT.FIELD != null && SORT.FIELD != undefined && SORT.FIELD != "" )
    {
        RESULT = ArraySort( RESULT, SORT.FIELD, ( SORT.DIRECTION == "DESC" ? "-" : "+" ) );
    }
}
else
{
    ERROR = 403;
    MESSAGE = tools_web.get_web_const( 'nedostatochnopr', Env.GetOptProperty( "curLngWeb", [] ) );
}
