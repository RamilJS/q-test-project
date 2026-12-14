EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

iUserId = 7040244491156684789;          // сотрудник без clo_admin и без роли admin
teUser = OpenDoc(UrlFromDocID(iUserId)).TopElem;
aDocs = [7202929331210693784, 6833633749365773905];   // CourseLab OnLine, Администрирование УЭД
for (iDocId in aDocs) {
    try {
        teDoc = OpenDoc(UrlFromDocID(iDocId)).TopElem;
        alert(iDocId + " check_access: " + tools_web.check_access(teDoc, iUserId, teUser, null));
    } catch (_ex) {
        alert(iDocId + " ошибка: " + ExtractUserError(_ex));
    }
}
