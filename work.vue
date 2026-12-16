// Серверный агент: включает в настройках электронных курсов открытие модуля сразу,
// без стартовой страницы нового плеера cplayer2.
// 16.12.2026: после обновления курсы из ЛК открываются в cplayer2 со стартовой страницей и картой курса.
// Курсы, где эти флаги включены (например, "Вебинар Зеркала лидера"), открываются сразу в модуле.
//
// Включаются флаги в блоке settings курса:
//   open_single_module - если модуль один, открывать его сразу
//   open_first_module  - открывать первый модуль
//   open_last_visited  - открывать последний посещённый модуль
//
// bDryRun = true  - только пишет в лог, какие курсы будут изменены, ничего не сохраняет.
// bDryRun = false - сохраняет изменения.
// iOnlyCourseId   - если не 0, обрабатывается только этот курс (для проверки на одном курсе).

bDryRun = true;
iOnlyCourseId = 0;   // например 6802917663793945750 ("Этапы сделки. Углубленный курс")

EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

alert("----- СТАРТ. Пробный режим: " + bDryRun + ", курс: " + iOnlyCourseId);

if (iOnlyCourseId != 0)
    aCourses = XQuery("for $elem in courses where $elem/id = " + iOnlyCourseId + " return $elem");
else
    aCourses = XQuery("for $elem in courses return $elem");

iChanged = 0;
iSkipped = 0;
iErrors = 0;
for (oCourse in aCourses)
{
    try
    {
        docCourse = tools.open_doc(oCourse.id);
        teCourse = docCourse.TopElem;
        if (tools_web.is_true(teCourse.settings.open_single_module) &&
            tools_web.is_true(teCourse.settings.open_first_module) &&
            tools_web.is_true(teCourse.settings.open_last_visited))
        {
            iSkipped++;
            continue;
        }
        alert("Курс " + oCourse.id + " [" + teCourse.name + "]: single=" + teCourse.settings.open_single_module + ", first=" + teCourse.settings.open_first_module + ", last=" + teCourse.settings.open_last_visited);
        if (!bDryRun)
        {
            teCourse.settings.open_single_module = true;
            teCourse.settings.open_first_module = true;
            teCourse.settings.open_last_visited = true;
            docCourse.Save();
        }
        iChanged++;
    }
    catch (_ex)
    {
        iErrors++;
        alert("Курс " + oCourse.id + ": ОШИБКА " + ExtractUserError(_ex));
    }
}

alert("----- КОНЕЦ. К изменению/изменено: " + iChanged + ", уже настроены: " + iSkipped + ", ошибок: " + iErrors);
