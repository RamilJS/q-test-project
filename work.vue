// Диагностика: почему uni_catalog_list по одним курсам возвращает пустой результат, а по другим нет.
// 18.12.2026. Серверный агент, ничего не меняет, только пишет в лог Ramil.
// Повторяет тот же вызов, что делает диалог "Выбрать курс" -> "Добавить" (array_selected с одним курсом).

EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

iUserID = OptInt("7311507899656113337"); // Велиев Р.Р. (под кем считать)

aCourses = [
    { name: "Делегирование (НЕ добавляется)", id: "6907626470756061690" },
    { name: "Этапы сделки (НЕ добавляется)", id: "6802917663793945750" },
    { name: "Основы лизинга (НЕ добавляется)", id: "6526866178076460419" },
    { name: "Вводный инструктаж по ОТ (добавляется)", id: "7255345198123081745" },
    { name: "Тайм-менеджмент (добавляется)", id: "6963262365134760112" },
    { name: "Видеокурс Excel 2010 (добавляется)", id: "6137528514477902340" }
];

alert("----- СТАРТ диагностики uni_catalog_list (v2)");

try { teUser = tools.open_doc(iUserID).TopElem; }
catch (_exUser) { teUser = null; alert("Не открылся сотрудник: " + ExtractUserError(_exUser)); }

for (oCourse in aCourses)
{
    alert("=== " + oCourse.name + " id=" + oCourse.id);

    // Шаг 1. Есть ли курс в каталоге courses и что в ключевых полях
    try
    {
        aFound = XQuery("for $elem in courses where $elem/id = " + oCourse.id + " return $elem");
        oFound = ArrayOptFirstElem(aFound);
        if (oFound == undefined)
            alert("  Шаг 1: в каталоге courses НЕ найден");
        else
            alert("  Шаг 1: в каталоге найден. code=[" + oFound.code + "] name=[" + oFound.name + "] status=[" + oFound.status + "]");
    }
    catch (_ex1) { alert("  Шаг 1: ОШИБКА " + ExtractUserError(_ex1)); }

    // Шаг 2. Тот же вызов, что делает выборка uni_catalog_list
    try
    {
        oParam = new Object();
        oParam.SetProperty("catalog_name", "course");
        oParam.SetProperty("check_access", false);
        oParam.SetProperty("open_doc", false);
        oParam.SetProperty("is_data_grid", true);
        oParam.SetProperty("disp_array", true);
        oParam.SetProperty("array", "[]");
        oParam.SetProperty("array_link_field", "id");
        oParam.SetProperty("array_selected", '[{"disp":"x","id":"' + oCourse.id + '"}]');
        oParam.SetProperty("ids_str", '[{"disp":"x","id":"' + oCourse.id + '"}]');
        oParam.SetProperty("show_all", true);
        oParam.SetProperty("disp_sort", true);
        oParam.SetProperty("sort_direct", "+");
        oParam.SetProperty("link_object_field", "PrimaryKey");
        oParam.SetProperty("paging_size", 100);
        oParam.SetProperty("disp_paging", false);
        oParam.SetProperty("xquery_qual", "");
        oParam.SetProperty("search", "");

        oEnv = new Object();
        oEnv.SetProperty("curUserID", iUserID);
        oEnv.SetProperty("curUser", teUser);

        oLng = new Object();
        oRes = tools_web.get_catalog_list_arrays(oParam, oEnv, oLng, null);
        alert("  Шаг 2: найдено " + ArrayCount(oRes.arrData));
        alert("  Шаг 2: запрос sQuery = " + oRes.GetOptProperty("sQuery", "[нет]"));
    }
    catch (_ex2) { alert("  Шаг 2: ОШИБКА " + ExtractUserError(_ex2)); }
}

alert("----- КОНЕЦ");
