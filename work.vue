
// Диагностика ППО: какие мероприятия есть у учебной программы, из которых сотрудник выбирает дату.
// 25.12.2026. Серверный агент, ничего не меняет, только пишет в лог Ramil.

EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

iEducationMethodID = OptInt("7528061254573444209"); // "Непревзойденная презентация" (0x68790BD35E3B4C71)
iRequestID = OptInt("7365398647539493580");          // заявка 51308 (0x6637270BDFBBEACC)

alert("----- СТАРТ диагностики мероприятий ППО, сейчас " + Date());

try
{
    teMethod = tools.open_doc(iEducationMethodID).TopElem;
    alert("Учебная программа: " + teMethod.name);
    sDates = "";
    try { sDates = teMethod.custom_elems.ObtainChildByKey("f_vtbl_dates").value; } catch (_exD) { sDates = "[ошибка чтения]"; }
    alert("  f_vtbl_dates в программе: " + sDates);
}
catch (_exM)
{
    alert("Учебная программа не открылась: " + ExtractUserError(_exM));
}

try
{
    aAll = XQuery("for $elem in events where $elem/education_method_id = " + iEducationMethodID + " return $elem");
    alert("Всего мероприятий по программе: " + ArrayCount(aAll));
    for (oEv in aAll)
        alert("  " + oEv.id + " [" + oEv.name + "] статус=" + oEv.status_id + ", начало=" + oEv.start_date + ", конец=" + oEv.finish_date);

    aOpen = XQuery("for $elem in events where $elem/education_method_id = " + iEducationMethodID + " and $elem/status_id != 'cancel' and $elem/status_id != 'close' return $elem");
    alert("Из них не отменённых и не закрытых: " + ArrayCount(aOpen));
}
catch (_exE)
{
    alert("Поиск мероприятий: ОШИБКА " + ExtractUserError(_exE));
}

try
{
    teReq = tools.open_doc(iRequestID).TopElem;
    alert("Заявка " + teReq.code + ": этап=" + teReq.workflow_state + ", статус=" + teReq.status_id);
    for (oCE in teReq.custom_elems)
        if (oCE.name == "f_vtbl_dates" || oCE.name == "f_dates" || oCE.name == "f_name")
            alert("  в заявке " + oCE.name + " = " + oCE.value);
}
catch (_exR)
{
    alert("Заявка не открылась: " + ExtractUserError(_exR));
}

alert("----- КОНЕЦ");
