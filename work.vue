// Выборка: меню портала (код меню приходит из LPE-параметра sMenuCode, сейчас = "header").
//
// ИСТОРИЯ (02.11.2026, после обновления платформы):
// - Было: в начале проверка try { curSite; } catch -> MESSAGE "Текущий сайт не инициализирован", return false.
//   После обновления выборка вызывается через /pp/Ext5/extjs_json_collection_data.html, и curSite / curSiteID
//   в её контексте НЕ определены. Проверка удалена, оставлен tools_web.get_menu_items(sMenuCode, 2, 1, 10).
//
// ИСТОРИЯ (11.12.2026):
// - Без контекста сайта get_menu_items перестал отсекать пункты без доступа: пункт "Матрицы обучения"
//   видели все, а при входе получали 403.
// - Добавлена своя проверка ролей доступа (access_roles) для каждого пункта:
//   * пункт привязан к разделу портала (document_id) - проверяются роли раздела;
//   * пункт ведёт на тип страницы (link_href с mode=...) - проверяются роли типа страницы (web_mode).
//   Если ролей не задано, пункт виден всем. Условия по категориям здесь не проверяются.

sLogName = 'header_menu_collection';
EnableLog(sLogName, true);
function alert(sInputObj) { LogEvent(sLogName, sInputObj); return sInputObj; }

// Роль текущего пользователя (access_role из карточки сотрудника)
function GetUserRole()
{
    var sRole;
    sRole = "";
    try
    {
        sRole = String(OpenDoc(UrlFromDocID(curUserID)).TopElem.access.access_role);
    }
    catch (_exRole)
    {
        sRole = "";
    }
    return sRole;
}

// Есть ли роль пользователя в списке ролей доступа объекта. Пустой список = доступ всем.
function CheckRoles(teAccess, sRole)
{
    var oAccessRole, iCount;
    iCount = 0;
    for (oAccessRole in teAccess.access_roles)
    {
        iCount++;
        if (String(oAccessRole.access_role_id) == sRole)
            return true;
    }
    return (iCount == 0);
}

// Код типа страницы из ссылки вида /view_doc.html?mode=xxx&...
function GetModeFromHref(sHref)
{
    var aParts;
    if (!StrContains(sHref, "mode="))
        return "";
    aParts = sHref.split("mode=");
    return String(aParts[1]).split("&")[0];
}

// Можно ли показывать пункт меню текущему пользователю
function CanSeeItem(oItem, sRole)
{
    var iDocId, sMode, oMode, teObject;

    iDocId = OptInt(oItem.document_id, 0);
    if (iDocId > 0)
    {
        try
        {
            teObject = OpenDoc(UrlFromDocID(iDocId)).TopElem;
            return CheckRoles(teObject.access, sRole);
        }
        catch (_exDoc)
        {
            return true;
        }
    }

    sMode = GetModeFromHref(String(oItem.link_href));
    if (sMode != "")
    {
        try
        {
            oMode = ArrayOptFirstElem(XQuery("for $elem in web_modes where $elem/code = " + XQueryLiteral(sMode) + " return $elem"));
            if (oMode == undefined)
                return true;
            teObject = OpenDoc(UrlFromDocID(oMode.id)).TopElem;
            return CheckRoles(teObject.access, sRole);
        }
        catch (_exMode)
        {
            alert("Меню: не удалось проверить тип страницы " + sMode + ": " + ExtractUserError(_exMode));
            return true;
        }
    }

    return true;
}

RESULT = [];
ERROR = 0;
MESSAGE = "";
try
{
    Session = Request.Session;
    arrMenuItems = tools_web.get_menu_items(sMenuCode, 2, 1, 10);
    sUserRole = GetUserRole();

    /*---------------------- Первый уровень + дочерние ------------------------*/
    _id = 0;
    for (oMenuItem in arrMenuItems)
    {
        if (!CanSeeItem(oMenuItem, sUserRole))
        {
            alert("Меню: скрыт пункт [" + String(oMenuItem.name) + "] для пользователя " + curUserID + ", роль " + sUserRole);
            continue;
        }
        _id++;
        RESULT.push(
        {
            id: String(_id),
            parent_id: '',
            text: String(oMenuItem.name),
            path: oMenuItem.link_href,
            icon: ""
        });

        _id_child = 0;
        for (oFirstLevelItem in oMenuItem.items)
        {
            if (!CanSeeItem(oFirstLevelItem, sUserRole))
            {
                alert("Меню: скрыт пункт [" + String(oFirstLevelItem.name) + "] для пользователя " + curUserID + ", роль " + sUserRole);
                continue;
            }
            _id_child++;
            RESULT.push(
            {
                id: String(_id + "_" + _id_child),
                parent_id: String(_id),
                text: String(oFirstLevelItem.name),
                path: oFirstLevelItem.link_href,
                icon: ""
            });
        }
    }
    /*-------------------------------------------------------------------------*/
}
catch (_ex)
{
    RESULT = [];
    ERROR = 1;
    MESSAGE = ExtractUserError(_ex);
    try { alert("RemoteCollection: header menu: ОШИБКА: " + MESSAGE); } catch (_exLog) {}
}
