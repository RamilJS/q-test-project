
// Отчет для банка: LEARNING (custom_report 0x601023D073AB7E8D), код отчёта (custom_x).
// 21.12.2026: на проде SQL возвращает строки, но отчёт пустой (на тесте работает).
// Причина: getPersonCostForHour падала на мероприятиях без фактической длительности (duration_fact пустая,
// деление на ноль), исключение обнуляло весь отчёт. Добавлена проверка длительности и числа участников.
// Теперь строки обрабатываются в try: если стоимость не посчиталась, берётся значение из SQL,
// строка остаётся в отчёте, а мероприятие пишется в лог.
// Из кода убраны закомментированные куски, логика SQL не менялась.

EnableLog('Ramil', true);
function alert(_string)
{
    LogEvent('Ramil', _string);
    return _string;
}
alert('start_bank_report');

var eventPersonCost = [];
function getPersonCostForHour(_event_id, def_cost)
{
    var returnObject = ArrayOptFind(eventPersonCost, "This.id == _event_id");
    var personCount = 1;
    if (returnObject == undefined)
    {
        returnObject = new Object();
        returnObject.id = Int(_event_id);
        returnObject.cost = def_cost;
        var eventRow = ArrayOptFirstElem(XQuery("for $elem in events where $elem/id=" + Int(_event_id) + " return $elem"));
        if (eventRow != undefined)
        {
            iDuration = OptReal(eventRow.duration_fact, 0.0);
            if (iDuration <= 0)
            {
                // Длительность не заполнена: делить не на что, оставляем стоимость из SQL
                alert('Мероприятие ' + returnObject.id + ': не заполнена фактическая длительность, стоимость часа = значение из SQL');
            }
            else if (eventRow.cost_type == 'person')
            {
                returnObject.cost = (Math.round(((eventRow.cost + 0.0) / iDuration ) * 100) + 0.0) / 100.0;
            }
            else
            {
                if (StrContains(tools.open_doc(returnObject.id).TopElem.custom_elems.ObtainChildByKey('f_education_format').value, 'внешнее'))
                {
                    personCount = ArrayCount(XQuery("for $elem in event_results where $elem/event_id=" + Int(_event_id) + " return $elem")) + 0.0;
                }
                else
                {
                    personCount = ArrayCount(XQuery("for $elem in event_results where $elem/not_participate=false() and $elem/event_id=" + Int(_event_id) + " return $elem")) + 0.0;
                }
                if (personCount > 0)
                    returnObject.cost = (Math.round(((eventRow.cost + 0.0) / ( personCount * iDuration )) * 100) + 0.0) / 100.0;
            }
        }
        eventPersonCost.push(returnObject);
    }
    return returnObject.cost;
}

Sql_String = new Binary;
Sql_String.AppendStr("SELECT [events].[id] [event_id]\r\n");
Sql_String.AppendStr(" ,[event_results].[id] [eventt_result_id]\r\n");
Sql_String.AppendStr(" ,[event_results].[person_id]\r\n");
Sql_String.AppendStr(" ,[collaborators].[fullname] [person_fullname]\r\n");
Sql_String.AppendStr(" ,coalesce([collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''f_personal_id'']/value)[1]', 'varchar(max)'), [collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''TabNum'']/value)[1]', 'varchar(max)')) [f_tab_num]\r\n");
Sql_String.AppendStr(" ,[collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''f_assignment_id'']/value)[1]', 'varchar(max)') [f_assignment_id]\r\n");
Sql_String.AppendStr(" ,format(dateadd(MM, 0 - 1, getdate()), 'yyyyMM') [period]\r\n");
Sql_String.AppendStr(" ,'Webtutor' [source]\r\n");
Sql_String.AppendStr(" ,[event].[data].value('(event/custom_elems/custom_elem[name=''f_development_goal'']/value)[1]', 'varchar(max)') [f_development_goal]\r\n");
Sql_String.AppendStr(" ,[event].[data].value('(event/custom_elems/custom_elem[name=''f_qualification'']/value)[1]', 'varchar(max)') [f_qualification]\r\n");
Sql_String.AppendStr(" ,year([events].[finish_date]) [budget_period]\r\n");
Sql_String.AppendStr(" ,format([events].[finish_date], 'yyyy-MM-dd') [end_date]\r\n");
Sql_String.AppendStr(" ,[events].[name]\r\n");
Sql_String.AppendStr(" ,CASE [event].[data].value('(event/custom_elems/custom_elem[name=''f_training_category'']/value)[1]', 'varchar(max)')\r\n");
Sql_String.AppendStr(" WHEN 'Лидерство и саморазвитие'\r\n");
Sql_String.AppendStr(" THEN 1\r\n");
Sql_String.AppendStr(" WHEN 'Профессиональные навыки'\r\n");
Sql_String.AppendStr(" THEN 2\r\n");
Sql_String.AppendStr(" WHEN 'Управленческие навыки'\r\n");
Sql_String.AppendStr(" THEN 3\r\n");
Sql_String.AppendStr(" WHEN 'Коучинг'\r\n");
Sql_String.AppendStr(" THEN 4\r\n");
Sql_String.AppendStr(" WHEN 'Сертификация'\r\n");
Sql_String.AppendStr(" THEN 5\r\n");
Sql_String.AppendStr(" WHEN 'Языковое обучение'\r\n");
Sql_String.AppendStr(" THEN 6\r\n");
Sql_String.AppendStr(" WHEN 'Конференция'\r\n");
Sql_String.AppendStr(" THEN 7\r\n");
Sql_String.AppendStr(" WHEN 'Групповая или индивидуальная оценка'\r\n");
Sql_String.AppendStr(" THEN 8\r\n");
Sql_String.AppendStr(" WHEN 'Соответствие регуляторным требованиям'\r\n");
Sql_String.AppendStr(" THEN 9\r\n");
Sql_String.AppendStr(" WHEN 'Адаптация'\r\n");
Sql_String.AppendStr(" THEN 10\r\n");
Sql_String.AppendStr(" END [f_training_category]\r\n");
Sql_String.AppendStr(" ,[competences].[code] [f_competence]\r\n");
Sql_String.AppendStr(" ,CASE\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Очное обучение внешнее' THEN 1\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Дистанционное обучение внешнее' THEN 1\r\n");
Sql_String.AppendStr(" ELSE 2\r\n");
Sql_String.AppendStr(" END [duration_type]\r\n");
Sql_String.AppendStr(" ,COALESCE([event].[data].value('(event/custom_elems/custom_elem[name=''f_time_for_people'']/value)[1]','int'), [events].[duration_fact], 0) [duration_fact]\r\n");
Sql_String.AppendStr(" ,CASE\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Очное обучение внутреннее' THEN 1\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Очное обучение внешнее' THEN 2\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Дистанционное обучение внутренее' THEN 3\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Дистанционное обучение внешнее' THEN 4\r\n");
Sql_String.AppendStr(" ELSE 1\r\n");
Sql_String.AppendStr(" END [event_type]\r\n");
Sql_String.AppendStr(" ,CASE\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Очное обучение внешнее'\r\n");
Sql_String.AppendStr(" THEN round([events].[cost] / [events].[duration_fact], 2)\r\n");
Sql_String.AppendStr(" WHEN [event].[data].value('(event/custom_elems/custom_elem[name=''f_education_format'']/value)[1]', 'varchar(max)') = 'Дистанционное обучение внешнее'\r\n");
Sql_String.AppendStr(" THEN round([events].[cost] / [events].[duration_fact], 2)\r\n");
Sql_String.AppendStr(" ELSE 0\r\n");
Sql_String.AppendStr(" END [cost]\r\n");
Sql_String.AppendStr(" ,CASE [events].[currency]\r\n");
Sql_String.AppendStr(" WHEN 'RUR'\r\n");
Sql_String.AppendStr(" THEN 'RUB'\r\n");
Sql_String.AppendStr(" ELSE [events].[currency]\r\n");
Sql_String.AppendStr(" END [currency]\r\n");
Sql_String.AppendStr(" ,coalesce([places].[code], '1') [place]\r\n");
Sql_String.AppendStr(" ,[events].[education_org_name]\r\n");
Sql_String.AppendStr(" ,[orgs].[name] [org_name]\r\n");
Sql_String.AppendStr("FROM [event_results]\r\n");
Sql_String.AppendStr("INNER JOIN [events]\r\n");
Sql_String.AppendStr(" ON [events].[id] = [event_results].[event_id]\r\n");
Sql_String.AppendStr(" AND format([events].[finish_date], 'MMyyyy') = format(dateadd(MM, 0 - 1, getdate()), 'MMyyyy')\r\n");
Sql_String.AppendStr(" AND (\r\n");
Sql_String.AppendStr(" cast([events].[role_id] AS VARCHAR(max)) NOT LIKE '%6922422469347395006%'\r\n");
Sql_String.AppendStr(" OR [events].[role_id] IS NULL\r\n");
Sql_String.AppendStr(" )\r\n");
Sql_String.AppendStr("LEFT JOIN [event]\r\n");
Sql_String.AppendStr(" ON [event].[id] = [events].[id]\r\n");
Sql_String.AppendStr("LEFT JOIN [competences]\r\n");
Sql_String.AppendStr(" ON [competences].[id] = TRY_CONVERT(bigint, [event].[data].value('(event/custom_elems/custom_elem[name=''f_competention'']/value)[1]', 'varchar(max)'))\r\n");
Sql_String.AppendStr("LEFT JOIN [places]\r\n");
Sql_String.AppendStr(" ON [places].[id] = [events].[place_id]\r\n");
Sql_String.AppendStr("LEFT JOIN [collaborators]\r\n");
Sql_String.AppendStr(" ON [collaborators].[id] = [event_results].[person_id]\r\n");
Sql_String.AppendStr("LEFT JOIN [collaborator]\r\n");
Sql_String.AppendStr(" ON [collaborator].[id] = [event_results].[person_id]\r\n");
Sql_String.AppendStr("LEFT JOIN [orgs]\r\n");
Sql_String.AppendStr(" ON [orgs].[id] = [collaborators].[org_id]\r\n");
Sql_String.AppendStr("WHERE [event_results].[is_assist] = 1\r\n");
Sql_String.AppendStr(" AND [event_results].[status_id] != 'missed'\r\n");
Sql_String.AppendStr(" AND [event_results].[status_id] != 'cancel'\r\n");
Sql_String.AppendStr("UNION\r\n");
Sql_String.AppendStr("SELECT [courses].[id] [event_id]\r\n");
Sql_String.AppendStr(" ,[learnings].[id] [eventt_result_id]\r\n");
Sql_String.AppendStr(" ,[learnings].[person_id]\r\n");
Sql_String.AppendStr(" ,[collaborators].[fullname] [person_fullname]\r\n");
Sql_String.AppendStr(" ,coalesce([collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''f_personal_id'']/value)[1]', 'varchar(max)'), [collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''TabNum'']/value)[1]', 'varchar(max)')) [f_tab_num]\r\n");
Sql_String.AppendStr(" ,[collaborator].[data].value('(collaborator/custom_elems/custom_elem[name=''f_assignment_id'']/value)[1]', 'varchar(max)') [f_assignment_id]\r\n");
Sql_String.AppendStr(" ,format(dateadd(MM, 0 - 1, getdate()), 'yyyyMM') [period]\r\n");
Sql_String.AppendStr(" ,'Webtutor' [source]\r\n");
Sql_String.AppendStr(" ,[course].[data].value('(course/custom_elems/custom_elem[name=''f_development_goal'']/value)[1]', 'varchar(max)') [f_development_goal]\r\n");
Sql_String.AppendStr(" ,'' [f_qualification]\r\n");
Sql_String.AppendStr(" ,year([learnings].[last_usage_date]) [budget_period]\r\n");
Sql_String.AppendStr(" ,format([learnings].[last_usage_date], 'yyyy-MM-dd') [end_date]\r\n");
Sql_String.AppendStr(" ,[courses].[name]\r\n");
Sql_String.AppendStr(" ,CASE [course].[data].value('(course/custom_elems/custom_elem[name=''f_training_category'']/value)[1]', 'varchar(max)')\r\n");
Sql_String.AppendStr(" WHEN 'Лидерство и саморазвитие'\r\n");
Sql_String.AppendStr(" THEN 1\r\n");
Sql_String.AppendStr(" WHEN 'Профессиональные навыки'\r\n");
Sql_String.AppendStr(" THEN 2\r\n");
Sql_String.AppendStr(" WHEN 'Управленческие навыки'\r\n");
Sql_String.AppendStr(" THEN 3\r\n");
Sql_String.AppendStr(" WHEN 'Коучинг'\r\n");
Sql_String.AppendStr(" THEN 4\r\n");
Sql_String.AppendStr(" WHEN 'Сертификация'\r\n");
Sql_String.AppendStr(" THEN 5\r\n");
Sql_String.AppendStr(" WHEN 'Языковое обучение'\r\n");
Sql_String.AppendStr(" THEN 6\r\n");
Sql_String.AppendStr(" WHEN 'Конференция'\r\n");
Sql_String.AppendStr(" THEN 7\r\n");
Sql_String.AppendStr(" WHEN 'Групповая или индивидуальная оценка'\r\n");
Sql_String.AppendStr(" THEN 8\r\n");
Sql_String.AppendStr(" WHEN 'Соответствие регуляторным требованиям'\r\n");
Sql_String.AppendStr(" THEN 9\r\n");
Sql_String.AppendStr(" WHEN 'Адаптация'\r\n");
Sql_String.AppendStr(" THEN 10\r\n");
Sql_String.AppendStr(" END [f_training_category]\r\n");
Sql_String.AppendStr(" ,[competences].[code] [f_competence]\r\n");
Sql_String.AppendStr(" ,2 [duration_type]\r\n");
Sql_String.AppendStr(" ,round(cast(replace([course].[data].value('(course/custom_elems/custom_elem[name=''f_plan_duration'']/value)[1]', 'varchar(max)'), ',', '.') as real), 0) [duration_fact]\r\n");
Sql_String.AppendStr(" ,3 [event_type]\r\n");
Sql_String.AppendStr(" ,0 [cost]\r\n");
Sql_String.AppendStr(" ,'RUB' [currency]\r\n");
Sql_String.AppendStr(" ,'1' [place]\r\n");
Sql_String.AppendStr(" ,'Управление обучения, развития и адаптации персонала' [education_org_name]\r\n");
Sql_String.AppendStr(" ,[orgs].[name] [org_name]\r\n");
Sql_String.AppendStr("FROM [learnings]\r\n");
Sql_String.AppendStr("INNER JOIN [courses]\r\n");
Sql_String.AppendStr(" ON [courses].[id] = [learnings].[course_id]\r\n");
Sql_String.AppendStr(" AND (\r\n");
Sql_String.AppendStr(" cast([courses].[role_id] AS VARCHAR(max)) NOT LIKE '%6921828509128268777%'\r\n");
Sql_String.AppendStr(" OR [courses].[role_id] IS NULL\r\n");
Sql_String.AppendStr(" )\r\n");
Sql_String.AppendStr(" AND format([learnings].[last_usage_date], 'MMyyyy') = format(dateadd(MM, 0 - 1, getdate()), 'MMyyyy')\r\n");
Sql_String.AppendStr("LEFT JOIN [course]\r\n");
Sql_String.AppendStr(" ON [course].[id] = [courses].[id]\r\n");
Sql_String.AppendStr("LEFT JOIN [competences]\r\n");
Sql_String.AppendStr(" ON [competences].[id] = TRY_CONVERT(bigint, [course].[data].value('(course/custom_elems/custom_elem[name=''f_competention'']/value)[1]', 'varchar(max)'))\r\n");
Sql_String.AppendStr("LEFT JOIN [collaborators]\r\n");
Sql_String.AppendStr(" ON [collaborators].[id] = [learnings].[person_id]\r\n");
Sql_String.AppendStr("LEFT JOIN [collaborator]\r\n");
Sql_String.AppendStr(" ON [collaborator].[id] = [learnings].[person_id]\r\n");
Sql_String.AppendStr("LEFT JOIN [orgs]\r\n");
Sql_String.AppendStr(" ON [orgs].[id] = [collaborators].[org_id]\r\n");
Sql_String.AppendStr("WHERE [learnings].[state_id] = 4\r\n");

alert(Sql_String.GetStr());
alert('before XQuery');
tempArray = XQuery("sql: " + Sql_String.GetStr());
alert('after XQuery');
alert('tempArray = ' + ArrayCount(tempArray));

resArray = new Array;
iRow = 0;
iErr = 0;
for (respElem in tempArray)
{
    iRow++;
    try
    {
        r = new Object();
        r.SetProperty("PrimaryKey", respElem.eventt_result_id);
        for (fldRespElem in respElem)
        {
            if (fldRespElem.Name == "cost")
            {
                try
                {
                    fldRespElemString = getPersonCostForHour(Int(respElem.event_id), String(fldRespElem));
                }
                catch (_exCost)
                {
                    // Стоимость не посчиталась: оставляем значение из SQL, строку не теряем
                    fldRespElemString = String(fldRespElem);
                    alert('Строка ' + iRow + ': не посчитана стоимость, event_id=' + respElem.event_id + ' [' + respElem.name + ']: ' + ExtractUserError(_exCost));
                }
            }
            else
                fldRespElemString = String(fldRespElem);
            r.SetProperty(fldRespElem.Name, fldRespElemString);
        }
        resArray.push(r);
    }
    catch (_exRow)
    {
        iErr++;
        if (iErr <= 5)
            alert('Строка ' + iRow + ': ОШИБКА ' + ExtractUserError(_exRow));
    }
    if (iRow % 200 == 0)
        alert('обработано строк: ' + iRow);
}
alert('resArray = ' + ArrayCount(resArray) + ', ошибок: ' + iErr);
alert('finish_bank_report');
return resArray;
          
