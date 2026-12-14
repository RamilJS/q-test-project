// Выборка: меню портала (код меню приходит из LPE-параметра sMenuCode, сейчас = "header").
//
// ИСТОРИЯ (02.11.2026, после обновления платформы):
// - Было: в начале проверка try { curSite; } catch -> MESSAGE "Текущий сайт не инициализирован", return false.
//   После обновления выборка вызывается через /pp/Ext5/extjs_json_collection_data.html, и curSite / curSiteID
//   в её контексте НЕ определены. Проверка удалена, оставлен tools_web.get_menu_items(sMenuCode, 2, 1, 10).
//
// ИСТОРИЯ (11.12.2026 - 14.12.2026):
// - Без контекста сайта get_menu_items перестал проверять права на пункты меню: разделы без доступа
//   видели все, а при входе получали 403.
// - Ручная проверка ролей / групп / категорий оказалась ненадёжной (XQuery-условия по category_id
//   по каталогу collaborators не работают). Используется встроенная проверка платформы
//   tools_web.check_access(объект, id пользователя, карточка пользователя, null) - та же, что даёт 403
//   при входе в раздел. Проверено в агенте 14.12.2026: CourseLab OnLine -> false, Администрирование УЭД -> true.
//   * пункт привязан к разделу портала (document_id) - проверяется раздел;
//   * пункт ведёт на тип страницы (link_href с mode=...) - проверяется тип страницы (web_mode).
//   Если проверку выполнить не удалось, пункт показывается, причина пишется в лог.

sLogName = 'header_menu_collection';
EnableLog(sLogName, true);
function alert(sInputObj) { LogEvent(sLogName, sInputObj); return sInputObj; }

// Встроенная проверка доступа платформы
function CheckObjectAccess(teObject, teUser, sObjName)
{
    try
    {
        return tools_web.is_true(tools_web.check_access(teObject, curUserID, teUser, null));
    }
    catch (_exAccess)
    {
        alert("Меню: не удалось проверить доступ к [" + sObjName + "]: " + ExtractUserError(_exAccess));
        return true;
    }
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
function CanSeeItem(oItem, teUser)
{
    var iDocId, sMode, oMode, teObject, sName;

    sName = String(oItem.name);
    iDocId = OptInt(oItem.document_id, 0);
    if (iDocId > 0)
    {
        try
        {
            teObject = OpenDoc(UrlFromDocID(iDocId)).TopElem;
        }
        catch (_exDoc)
        {
            return true;
        }
        return CheckObjectAccess(teObject, teUser, sName);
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
        }
        catch (_exMode)
        {
            alert("Меню: не удалось открыть тип страницы " + sMode + ": " + ExtractUserError(_exMode));
            return true;
        }
        return CheckObjectAccess(teObject, teUser, sName);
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
    teCurUser = OpenDoc(UrlFromDocID(curUserID)).TopElem;

    /*---------------------- Первый уровень + дочерние ------------------------*/
    _id = 0;
    for (oMenuItem in arrMenuItems)
    {
        if (!CanSeeItem(oMenuItem, teCurUser))
        {
            alert("Меню: скрыт пункт [" + String(oMenuItem.name) + "] для пользователя " + curUserID);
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
            if (!CanSeeItem(oFirstLevelItem, teCurUser))
            {
                alert("Меню: скрыт пункт [" + String(oFirstLevelItem.name) + "] для пользователя " + curUserID);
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
