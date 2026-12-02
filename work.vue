// 02.12.2026, после обновления платформы:
// Пустые списки (город, подразделение, должность, программа, мероприятие, курс, оценка) заменялись заглушкой [{id: 0}].
// ArrayMerge(arr, "This", ",") по массиву ОБЪЕКТОВ в новой версии даёт пустую строку, отсюда SQL "in ()" и ошибка.
// Заглушка заменена на [0] (массив чисел, как после ArrayExtract): "in (0)" ничего не находит, смысл прежний.
// В выгрузке (create_report) пустые списки фильтров тоже заменяются на [0], отчёт выгружается пустым.
// Исправлены старые ошибки SQL, которые прежняя версия молча глотала: ORDER BY по [cs].[id] в запросе оценок
// (алиаса cs там нет, нужен [as].[id]); фильтры по датам программ/мероприятий/курсов/оценок дописывались
// в sqlStr0 вместо sqlStr и ломали следующий запрос.
EnableLog("report_log_1", true);
writeLog = 1;
function alertLog(_str) {
               if (writeLog)
                              LogEvent("report_log_1", _str);
               return _str;
}
//----------------------------------------------------------
function getMacroregionArray(_idArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(r.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from regions r\r\n");
               sqlBinary.AppendStr("join regions cr on cr.parent_object_id = r.id\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("where r.id in (" + ArrayMerge(_idArray, "This", ",") + ")");
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getCityArray(_idArray, _parentRegionArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               try {
                              _parentRegionArray = _parentRegionArray;
               }
               catch(_e){
                              _parentRegionArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(r.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from regions r\r\n");
               sqlBinary.AppendStr("where r.parent_object_id is not null\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and r.id in (" + ArrayMerge(_idArray, "This", ",") + ")");
               if (ArrayCount(_parentRegionArray) > 0)
                              sqlBinary.AppendStr("and r.parent_object_id in (" + ArrayMerge(_parentRegionArray, "This", ",") + ")");
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getOrgArray(_idArray){
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(o.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from orgs o\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("where o.id in (" + ArrayMerge(_idArray, "This", ",") + ")");
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getMirCodeArray(_idArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(r.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from cc_mir_codes r\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("where r.id in (" + ArrayMerge(_idArray, "This", ",") + ")");
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getSubdivisionArray(_idArray, _orgArray, _cityArray, _mirCodeArray){
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               try {
                              _orgArray = _orgArray;
               }
               catch(_e){
                              _orgArray = [];
               }
               try {
                              _cityArray = _cityArray;
               }
               catch(_e){
                              _cityArray = [];
               }
               try {
                              _mirCodeArray = _mirCodeArray;
               }
               catch(_e){
                              _mirCodeArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(ss.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from subdivisions ss\r\n");
               if (ArrayCount(_cityArray) > 0)
                              sqlBinary.AppendStr("inner join  vtbl_custom_subdivision_region vcsr on vcsr.subdivision_id = ss.id and vcsr.region_id in (" + ArrayMerge(_cityArray, "This", ",") + ")\r\n");
               if (ArrayCount(_mirCodeArray) > 0)
                              sqlBinary.AppendStr("inner join  vtbl_custom_subdivision_mircode vcsm on vcsm.subdivision_id = ss.id and vcsm.mir_code_id in (" + ArrayMerge(_mirCodeArray, "This", ",") + ")\r\n");
               sqlBinary.AppendStr("where 1=1\r\n");
               if (ArrayCount(_orgArray) > 0)
                              sqlBinary.AppendStr("and ss.org_id in (" + ArrayMerge(_orgArray, "This", ",") + ")\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and ss.id in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               //
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getChildSubdivisionArray(_idArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("with [fcte] as (\r\n");
               sqlBinary.AppendStr("    select [subdivisions].[id]\r\n");
               sqlBinary.AppendStr("    from [subdivisions]\r\n");
               sqlBinary.AppendStr("    where [subdivisions].[id] in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               sqlBinary.AppendStr("    union all\r\n");
               sqlBinary.AppendStr("    select [subdivisions].[id]\r\n");
               sqlBinary.AppendStr("    from [subdivisions]\r\n");
               sqlBinary.AppendStr("    join [fcte] on [subdivisions].[parent_object_id] = [fcte].[id]\r\n");
               sqlBinary.AppendStr(")\r\n");
               sqlBinary.AppendStr("select distinct [id] from [fcte]\r\n");
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getPositionsArray(_idArray, _subdivisionArray, _includeChild, _cityArray, _mirCodeArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               try {
                              _subdivisionArray = _subdivisionArray;
               }
               catch(_e){
                              _subdivisionArray = [];
               }
               try {
                              _includeChild = tools_web.is_true(_includeChild);
               }
               catch(_e){
                              _includeChild = false;
               }
               try {
                              _cityArray = _cityArray;
               }
               catch(_e){
                              _cityArray = [];
               }
               try {
                              _mirCodeArray = _mirCodeArray;
               }
               catch(_e){
                              _mirCodeArray = [];
               }
               var sqlBinary  = new Binary();
               if (ArrayCount(_subdivisionArray) > 0) {
                              sqlBinary.AppendStr("with [fcte] as (\r\n");
                              sqlBinary.AppendStr("    select [subdivisions].[id]\r\n");
                              sqlBinary.AppendStr("    from [subdivisions]\r\n");
                              sqlBinary.AppendStr("    where [subdivisions].[id] in (" + ArrayMerge(_subdivisionArray, "This", ",") + ")\r\n");
                              if (_includeChild) {
                                            sqlBinary.AppendStr("    union all\r\n");
                                            sqlBinary.AppendStr("    select [subdivisions].[id]\r\n");
                                            sqlBinary.AppendStr("    from [subdivisions]\r\n");
                                            sqlBinary.AppendStr("    join [fcte] on [subdivisions].[parent_object_id] = [fcte].[id]\r\n");
                              }
                              sqlBinary.AppendStr(")\r\n");
                             
               }
               sqlBinary.AppendStr("select distinct cast([ops].[id] as varchar(19)) [id], [ops].[name]\r\n");
               sqlBinary.AppendStr("from (select min([id]) [id], [name] from [positions] group by [name]) [ops]\r\n");
               if (ArrayCount(_subdivisionArray) > 0 || ArrayCount(_cityArray) > 0 || ArrayCount(_mirCodeArray) > 0)
                              sqlBinary.AppendStr("inner join [positions] [ps] on [ps].[name] = [ops].[name]\r\n");
               if (ArrayCount(_mirCodeArray) > 0)
                              sqlBinary.AppendStr("inner join [vtbl_custom_subdivision_mircode] [vcsm] on [vcsm].[subdivision_id] = [ps].[parent_object_id] and [vcsm].[mir_code_id] in (" + ArrayMerge(_mirCodeArray, "This", ",") + ")\r\n");
               if (ArrayCount(_cityArray) > 0)
                              sqlBinary.AppendStr("inner join [vtbl_custom_subdivision_region] [vcsr] on [vcsr].[subdivision_id] = [ps].[parent_object_id] and [vcsr].[region_id] in (" + ArrayMerge(_cityArray, "This", ",") + ")\r\n");
               if (ArrayCount(_subdivisionArray) > 0)
                              sqlBinary.AppendStr("inner join [fcte] on [fcte].[id] = [ps].[parent_object_id]\r\n");
               sqlBinary.AppendStr("where 1=1\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and [ops].[id] in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               alertLog(sqlBinary.GetStr());
               //
               return XQuery("sql:" + sqlBinary.GetStr());
}
 
function getGroupArray(_idArray) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(g.id as varchar(max)) id\r\n");
               sqlBinary.AppendStr("from groups g\r\n");
               sqlBinary.AppendStr("where g.name != '' and g.name is not null\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and g.id in (" + ArrayMerge(_idArray, "This", ",") + ")");
               return XQuery("sql:" + sqlBinary.GetStr());
}
 
function getEducationMethodArray(_idArray, _start_date, _end_date) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(ems.id as varchar(19)) id\r\n");
               sqlBinary.AppendStr("from education_methods ems\r\n");
               sqlBinary.AppendStr("inner join events es\r\n");
               sqlBinary.AppendStr("on es.education_method_id = ems.id\r\n");
               sqlBinary.AppendStr("where 1=1\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and ems.id in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               /*if (_start_date != "")
                              sqlBinary.AppendStr("and es.start_date >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_start_date), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
               if (_end_date != "")
                              sqlBinary.AppendStr("and es.start_date <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_end_date), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
               */
               return XQuery("sql:" + sqlBinary.GetStr());
}
 
function getEventArray(_idArray, _start_date, _end_date) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(es.id as varchar(19)) id\r\n");
               sqlBinary.AppendStr("from events es\r\n");
               sqlBinary.AppendStr("where education_method_id is null\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and es.id in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               /*if (_start_date != "")
                              sqlBinary.AppendStr("and es.start_date >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_start_date), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
               if (_end_date != "")
                              sqlBinary.AppendStr("and es.start_date <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_end_date), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
               */
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getCourseArray(_idArray, _start_date, _end_date) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(es.id as varchar(19)) id\r\n");
               sqlBinary.AppendStr("from courses es\r\n");
               sqlBinary.AppendStr("where 1=1\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and es.id in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               /*if (_start_date != "")
                              sqlBinary.AppendStr("and es.start_date >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_start_date), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
               if (_end_date != "")
                              sqlBinary.AppendStr("and es.start_date <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_end_date), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
               */
               return XQuery("sql:" + sqlBinary.GetStr());
}
function getAssessmentArray(_idArray, _start_date, _end_date) {
               try {
                              _idArray = _idArray;
               }
               catch(_e){
                              _idArray = [];
               }
               var sqlBinary  = new Binary();
               sqlBinary.AppendStr("select distinct cast(es.id as varchar(19)) id\r\n");
               sqlBinary.AppendStr("from assessments es\r\n");
               sqlBinary.AppendStr("where 1=1\r\n");
               if (ArrayCount(_idArray) > 0)
                              sqlBinary.AppendStr("and es.id in (" + ArrayMerge(_idArray, "This", ",") + ")\r\n");
               /*if (_start_date != "")
                              sqlBinary.AppendStr("and es.start_date >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_start_date), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
               if (_end_date != "")
                              sqlBinary.AppendStr("and es.start_date <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(_end_date), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
               */
               return XQuery("sql:" + sqlBinary.GetStr());
}
 
//Sleep(10000);
//----------------------------------------------------------
ERROR = 0;
MESSAGE = "";
RESULT = new Object();
RESULT.ResultAction = "HIDE=WaitWindow;";
try {
               CONTEXT = tools.read_object(CONTEXT);
               switch (action_name) {
                              case "macroregion_select": {
                                            //Выбор макрорегионов из списка
                                            //При выборе макрорегиона мы должны проверить и обновить следующие списки и фильтры:
                                            //Город
                                            //Подразделение
                                            RESULT.ResultAction = "";
                                            //Получаем список ранее выбранных макрорегионов
                                            macroregArray = tools.read_object(CONTEXT.GetOptProperty("macroregion_id_name", "[]"));
                                            if (ArrayCount(macroregArray) > 0)
                                                           macroregArray = ArrayExtract(macroregArray, "id");
                                            //Получаем список ранее выбранных городов, если он пуст, то проставляем пустой идентификатор выбранного города
                                            cityArray = tools.read_object(CONTEXT.GetOptProperty("city_id_name", "[{id:0}]"));
                                            if (ArrayCount(cityArray) > 0)
                                                           cityArray = ArrayExtract(cityArray, "id");              
                                            else
                                                           cityArray = [0];
                                            //Получаем список выбранных организаций
                                            orgArray = tools.read_object(CONTEXT.GetOptProperty("org_id_name", "[]"));
                                            if (ArrayCount(orgArray) > 0)
                                                           orgArray = ArrayExtract(orgArray, "id");
                                            //Получаем список выбранных Мир-кодов
                                            mirCodeArray = tools.read_object(CONTEXT.GetOptProperty("mir_code_id_name", "[]"));
                                            if (ArrayCount(mirCodeArray) > 0)
                                                           mirCodeArray = ArrayExtract(mirCodeArray, "id");
                                            //Получаем список выбранных подразделений, если он пуст, то проставляем пустой идентификатор выбранного подразделения
                                            subdivisionArray = tools.read_object(CONTEXT.GetOptProperty("subdivision_id_name", "[]"));
                                            if (ArrayCount(subdivisionArray) > 0)
                                                           subdivisionArray = ArrayExtract(subdivisionArray, "id");
                                            else
                                                           subdivisionArray = [0];
                                            //Получаем значение флага включая дочерние
                                            includeChild = tools_web.is_true(CONTEXT.GetOptProperty("inclide_child", "false"));
                                            //Получаем список выбранных должностей, если он пуст, то проставляем пустой идентификатор выбранной должности
                                            positionArray = tools.read_object(CONTEXT.GetOptProperty("position_id_name", "[]"));
                                            if (ArrayCount(positionArray) > 0)
                                                           positionArray = ArrayExtract(positionArray, "id");
                                            else
                                                           positionArray = [0];
                                           
                                            //обновляем фильтр городов
                                            //Получили список всех доступных городов для выбанных макрорегионов, он нужен чтобы поставить фильтр в диалоге выбора
                                            activeCityArray = getCityArray([], macroregArray);
                                            RESULT.ResultAction += "SET=SelectDialogCity/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeCityArray, "id", ",") + "))") + ";";
                                            //Получили список выбранных городов, которые удовлетворяют условию, если он
                                            selectedCityArray = getCityArray(cityArray, macroregArray);
                                            RESULT.ResultAction += "SET=city_id_name," + UrlEncode(tools.object_to_text(selectedCityArray, "json")) + ";UPDATE=CatalogListDataGridCity;";
                                           
                                           
                                            //обновляем фильтр подразделений
                                            //Если у нас список выбранных городов пустой, то мы берем список доступных городов
                                            cityForSubs = ArrayExtract((ArrayCount(selectedCityArray) > 0 ? selectedCityArray : activeCityArray), "id");
                                            //Получаем список всех доступных подразделений для данных городов, организаций, миркодов.
                                            activeSubdivisionArray = getSubdivisionArray([], orgArray, cityForSubs, mirCodeArray);
                                            RESULT.ResultAction += "SET=SelectDialogSubdivision/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeSubdivisionArray, "id", ",") + "))") + ";"
                                            //Получаем список всех выбранных подразделений из доступных
                                            selectedSubdivisionArray = getSubdivisionArray(subdivisionArray, orgArray, cityForSubs, mirCodeArray);
                                            RESULT.ResultAction += "SET=subdivision_id_name," + UrlEncode(tools.object_to_text(selectedSubdivisionArray, "json")) + ";UPDATE=CatalogListDataGridSubdivision;";
                                           
                                            //Обновляем фильтр должностей
                                            //Если список выбранных подразделений пустой, то мы берем список доступных подразделений
                                            subdivisionForPos = ArrayExtract((ArrayCount(selectedSubdivisionArray) > 0 ? selectedSubdivisionArray : activeSubdivisionArray), "id");
                                            //Получаем список всех доступных должностей
                                            activePositionArray = getPositionsArray([], subdivisionForPos, includeChild, cityForSubs, mirCodeArray);
                                            RESULT.ResultAction += "SET=SelectDialogPositions/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activePositionArray, "id", ",") + "))") + ";"
                                            //Получаем список всех выбранных должностей из доступных
                                            selectedPositionArray = getPositionsArray(positionArray, subdivisionForPos, includeChild, cityForSubs, mirCodeArray);
                                            RESULT.ResultAction += "SET=position_id_name," + UrlEncode(tools.object_to_text(selectedPositionArray, "json")) + ";UPDATE=CatalogListDataGridPosition;";
                                           
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "macroregion_select_all": {
                                            //Выбор сразу всех макрорегионов
                                            //Мы выбираем сразу все макрорегионы и потом запускаем обработчик события выбора макрорегиона.
                                             RESULT.ResultAction = "";
                                            //обновляем список макрорегионов
                                            macroregArray = getMacroregionArray([]);
                                            RESULT.ResultAction += "SET=macroregion_id_name," + UrlEncode(tools.object_to_text(macroregArray, "json")) + ";UPDATE=CatalogListDataGridMacroregion;"
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "macroregion_select_none": {
                                            //Выбор ни одного макрорегиона
                                            //Мы снимаем выбор со всех макрорегионов и потом запускаем обработчик события выбора макрорегиона.
                                            RESULT.ResultAction = "";
                                            //обновляем список макрорегионов
                                            RESULT.ResultAction += "SET=macroregion_id_name,[];UPDATE=CatalogListDataGridMacroregion;";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "city_select":{
                                            //Выбор города
                                            //При выборе города мы должны обновить следующие списки:
                                            //Подразделение
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "city_select_all":{
                                            //Когда выбрали все города, надо взять от макрорегиона данные и найти все доступные города, обновить их список и обновить фильтры.
                                            RESULT.ResultAction = "";
                                            //Получаем макрорегионы
                                            macroregArray = tools.read_object(CONTEXT.GetOptProperty("macroregion_id_name", "[]"));
                                            if (ArrayCount(macroregArray) > 0)
                                                           macroregArray = ArrayExtract(macroregArray, "id");
                                            //Обновляем список городов
                                            activeCityArray = getCityArray([], macroregArray);
                                            RESULT.ResultAction += "SET=city_id_name," + UrlEncode(tools.object_to_text(activeCityArray, "json")) + ";";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "city_select_none":{
                                            //Когда не выбрали ни одного города
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=city_id_name,[];";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "org_select":{
                                            //Выбор организации
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "org_select_all":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=org_id_name," + UrlEncode(tools.object_to_text(getOrgArray([]), "json")) + ";UPDATE=CatalogListDataGridOrganisation;";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "org_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ("SET=org_id_name,[];UPDATE=CatalogListDataGridOrganisation;");
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "mir_code_select":{
                                            //Выбор миркодов
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "mir_code_select_all":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=mir_code_id_name," + UrlEncode(tools.object_to_text(getMirCodeArray([]), "json")) + ";UPDATE=CatalogListDataGridMirCode;";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "mir_code_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ("SET=mir_code_id_name,[];UPDATE=CatalogListDataGridMirCode;");
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "subdivision_select":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "subdivision_select_all":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=subdivision_id_name," + UrlEncode(tools.object_to_text(XQuery("sql: select cast([id] as varchar(19)) [id] from [subdivisions]"), "json")) + ";";
                                            RESULT.ResultAction += "SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "subdivision_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ("SET=subdivision_id_name,[];");
                                            RESULT.ResultAction += "SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "position_select":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "position_select_all":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=position_id_name," + UrlEncode(tools.object_to_text(XQuery("sql: select cast(min([id]) as varchar(19)) [id]from [positions] group by [name]"), "json")) + ";";
                                            RESULT.ResultAction += "SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "position_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=position_id_name,[];";
                                            RESULT.ResultAction += "SET=ReportOptionAction/action_name,macroregion_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "group_select":{
                                            RESULT.ResultAction = "";
                                            break;
                              }
                              case "group_select_all":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=group_id_name," + UrlEncode(tools.object_to_text(XQuery("sql: select cast([id] as varchar(19)) [id] from [groups] where [name] != '' and [name] is not null"), "json")) + ";UPDATE=CatalogListDataGridGroup;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "group_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=group_id_name,[];UPDATE=CatalogListDataGridGroup;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "education_method_select":{
                                            //Получаем список выбранных учебных программ, если он пуст, то проставляем пустой идентификатор выбранной программы
                                            educationMethodArray = tools.read_object(CONTEXT.GetOptProperty("education_method_id_name", "[]"));
                                            if (ArrayCount(educationMethodArray) > 0)
                                                           educationMethodArray = ArrayExtract(educationMethodArray, "id");
                                            else
                                                           educationMethodArray = [0];
                                            date_start = CONTEXT.GetOptProperty("education_method_date_start", "");
                                            date_end = CONTEXT.GetOptProperty("education_method_date_end", "");
                                            activeEducationMethod = getEducationMethodArray([], date_start, date_end);
                                            RESULT.ResultAction += "SET=SelecDialogEducationMethod/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeEducationMethod, "id", ",") + "))") + ";"
                                            selectEducationMethod = getEducationMethodArray(educationMethodArray, date_start, date_end);
                                            RESULT.ResultAction += "SET=education_method_id_name," + UrlEncode(tools.object_to_text(selectEducationMethod, "json")) + ";UPDATE=CatalogListDataGridEducationMethod;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                           
                                            break;
                              }
                              case "education_method_select_all":{
                                            date_start = String(CONTEXT.GetOptProperty("education_method_date_start", ""));
                                            date_end = String(CONTEXT.GetOptProperty("education_method_date_end", ""));
                                            activeEducationMethod = getEducationMethodArray([], date_start, date_end);
                                            RESULT.ResultAction += "SET=education_method_id_name," + UrlEncode(tools.object_to_text(activeEducationMethod, "json")) + ";UPDATE=CatalogListDataGridEducationMethod;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "education_method_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=education_method_id_name,[];UPDATE=CatalogListDataGridEducationMethod;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "education_method_change_date": {
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += ";SET=ReportOptionAction/action_name,education_method_select;ACTION=ReportOptionAction";
                                            break;
                              }
                              case "event_select":{
                                            //Получаем список выбранных учебных программ, если он пуст, то проставляем пустой идентификатор выбранной программы
                                            eventArray = tools.read_object(CONTEXT.GetOptProperty("event_id_name", "[]"));
                                            if (ArrayCount(eventArray) > 0)
                                                           eventArray = ArrayExtract(eventArray, "id");
                                            else
                                                           eventArray = [0];
                                            activeEvent = getEventArray([], "", "");
                                            RESULT.ResultAction += "SET=SelecDialogEvent/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeEvent, "id", ",") + "))") + ";"
                                            selectEvent = getEventArray(eventArray, "", "");
                                            RESULT.ResultAction += "SET=event_id_name," + UrlEncode(tools.object_to_text(selectEvent, "json")) + ";UPDATE=CatalogListDataGridEvent;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                           
                                            break;
                              }
                              case "event_select_all":{
                                            activeEvent = getEventArray([], "", "");
                                            RESULT.ResultAction += "SET=event_id_name," + UrlEncode(tools.object_to_text(activeEvent, "json")) + ";UPDATE=CatalogListDataGridEvent;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "event_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=event_id_name,[];UPDATE=CatalogListDataGridEvent;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "course_select":{
                                            //Получаем список выбранных учебных программ, если он пуст, то проставляем пустой идентификатор выбранной программы
                                            courseArray = tools.read_object(CONTEXT.GetOptProperty("course_id_name", "[]"));
                                            if (ArrayCount(courseArray) > 0)
                                                           courseArray = ArrayExtract(courseArray, "id");
                                            else
                                                           courseArray = [0];
                                            activeCourse = getCourseArray([], "", "");
                                            RESULT.ResultAction += "SET=SelecDialogCourse/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeCourse, "id", ",") + "))") + ";"
                                            selectCourse = getCourseArray(courseArray, "", "");
                                            RESULT.ResultAction += "SET=course_id_name," + UrlEncode(tools.object_to_text(selectCourse, "json")) + ";UPDATE=CatalogListDataGridCourse;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                           
                                            break;
                              }
                              case "course_select_all":{
                                            activeCourse = getCourseArray([], "", "");
                                            RESULT.ResultAction += "SET=course_id_name," + UrlEncode(tools.object_to_text(activeCourse, "json")) + ";UPDATE=CatalogListDataGridCourse;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "course_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=course_id_name,[];UPDATE=CatalogListDataGridCourse;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "assessment_select":{
                                            //Получаем список выбранных учебных программ, если он пуст, то проставляем пустой идентификатор выбранной программы
                                            assessmentArray = tools.read_object(CONTEXT.GetOptProperty("assessment_id_name", "[]"));
                                            if (ArrayCount(assessmentArray) > 0)
                                                           assessmentArray = ArrayExtract(assessmentArray, "id");
                                            else
                                                           assessmentArray = [0];
                                            activeAssessment = getAssessmentArray([], "", "");
                                            RESULT.ResultAction += "SET=SelecDialogAssessment/xquery_qual," + UrlEncode("MatchSome($elem/id, (" + ArrayMerge(activeAssessment, "id", ",") + "))") + ";"
                                            selectAssessment = getAssessmentArray(assessmentArray, "", "");
                                            RESULT.ResultAction += "SET=assessment_id_name," + UrlEncode(tools.object_to_text(selectAssessment, "json")) + ";UPDATE=CatalogListDataGridAssessment;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                           
                                            break;
                              }
                              case "assessment_select_all":{
                                            activeAssessment = getAssessmentArray([], "", "");
                                            RESULT.ResultAction += "SET=assessment_id_name," + UrlEncode(tools.object_to_text(activeAssessment, "json")) + ";UPDATE=CatalogListDataGridAssessment;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "assessment_select_none":{
                                            RESULT.ResultAction = "";
                                            RESULT.ResultAction += "SET=assessment_id_name,[];UPDATE=CatalogListDataGridAssessment;";
                                            RESULT.ResultAction += "HIDE=WaitWindow;";
                                            break;
                              }
                              case "create_report": {
                                            //alertLog("start report");
                                            collaborator_filter_mode = String(CONTEXT.GetOptProperty("collaborator_filter_mode", "0"))
                                            macroregArray = tools.read_object(CONTEXT.GetOptProperty("macroregion_id_name", "[]"));
                                            if (ArrayCount(macroregArray) > 0)
                                                           macroregArray = ArrayExtract(macroregArray, "id");
                                            else
                                                           macroregArray = ArrayExtract(getMacroregionArray([]), "id");
                                           
                                            cityArray = tools.read_object(CONTEXT.GetOptProperty("city_id_name", "[{id:0}]"));
                                            if (ArrayCount(cityArray) > 0)
                                                           cityArray = ArrayExtract(cityArray, "id");              
                                            else
                                                           cityArray = ArrayExtract(getCityArray([], macroregArray), "id"); 
                                           
                                            mirCodeArray = tools.read_object(CONTEXT.GetOptProperty("mir_code_id_name", "[]"));
                                            if (ArrayCount(mirCodeArray) > 0)
                                                           mirCodeArray = ArrayExtract(mirCodeArray, "id");
                                            else
                                                           mirCodeArray = ArrayExtract(getMirCodeArray([]), "id");
                                           
                                            orgArray = tools.read_object(CONTEXT.GetOptProperty("org_id_name", "[]"));
                                            if (ArrayCount(orgArray) > 0)
                                                           orgArray = ArrayExtract(orgArray, "id");
                                            else
                                                           orgArray = ArrayExtract(getOrgArray([]), "id");
                                           
                                            includeChild = tools_web.is_true(CONTEXT.GetOptProperty("inclide_child", "false"));
                                           
                                            subdivisionArray = tools.read_object(CONTEXT.GetOptProperty("subdivision_id_name", "[]"));
                                            if (ArrayCount(subdivisionArray) > 0)
                                                           subdivisionArray = ArrayExtract(subdivisionArray, "id");
                                            else
                                                           subdivisionArray = ArrayExtract(getSubdivisionArray([], orgArray, cityArray, mirCodeArray, includeChild), "id");
                                           
                                            if (includeChild)
                                                           subdivisionArray = ArrayExtract(getChildSubdivisionArray(subdivisionArray), "id");
                                            // 02.12.2026: если под фильтры не нашлось ни одного подразделения, ставим [0], чтобы не было SQL "in ()"
                                            if (ArrayCount(subdivisionArray) == 0)
                                                           subdivisionArray = [0];
                                           
                                            positionArray = tools.read_object(CONTEXT.GetOptProperty("position_id_name", "[]"));
                                            if (ArrayCount(positionArray) > 0)
                                                           positionArray = ArrayExtract(positionArray, "id");
                                            else
                                                           positionArray = ArrayExtract(getPositionsArray([], subdivisionArray, includeChild, cityArray, mirCodeArray), "id");
                                           
                                            collaboratorHireDateStart = String(CONTEXT.GetOptProperty("collaborator_hire_date_start", ""));
                                            collaboratorHireDateEnd = String(CONTEXT.GetOptProperty("collaborator_hire_date_end", ""));
                                           
                                           
                                           
                                            groupArray = tools.read_object(CONTEXT.GetOptProperty("group_id_name", "[]"));
                                            if (ArrayCount(groupArray) > 0)
                                                           groupArray = ArrayExtract(groupArray, "id");
                                            else
                                                           groupArray = ArrayExtract(getGroupArray([]), "id");
                                            // 02.12.2026: пустой список даёт SQL "in ()" и ошибку в новой версии. [0] означает "ничего не найдено", отчёт будет пустым
                                            if (ArrayCount(cityArray) == 0)
                                                           cityArray = [0];
                                            if (ArrayCount(mirCodeArray) == 0)
                                                           mirCodeArray = [0];
                                            if (ArrayCount(positionArray) == 0)
                                                           positionArray = [0];
                                            if (ArrayCount(groupArray) == 0)
                                                           groupArray = [0];
                                           
                                            educationMethodArray = tools.read_object(CONTEXT.GetOptProperty("education_method_id_name", "[]"));
                                            if (ArrayCount(educationMethodArray) > 0)
                                                           educationMethodArray = ArrayExtract(educationMethodArray, "id");
                                            else
                                                           educationMethodArray = [0];
                                            educationMethodDateStart = String(CONTEXT.GetOptProperty("education_method_date_start", ""));
                                            educationMethodDateEnd = String(CONTEXT.GetOptProperty("education_method_date_end", ""));
                                           
                                            eventArray = tools.read_object(CONTEXT.GetOptProperty("event_id_name", "[]"));
                                            if (ArrayCount(eventArray) > 0)
                                                           eventArray = ArrayExtract(eventArray, "id");
                                            else
                                                           eventArray = [0];
                                            eventDateStart = String(CONTEXT.GetOptProperty("event_date_start", ""));
                                            eventDateEnd = String(CONTEXT.GetOptProperty("event_date_end", ""));
                                           
                                            courseArray = tools.read_object(CONTEXT.GetOptProperty("course_id_name", "[]"));
                                            if (ArrayCount(courseArray) > 0)
                                                           courseArray = ArrayExtract(courseArray, "id");
                                            else
                                                           courseArray = [0];
                                            courseDateStart = String(CONTEXT.GetOptProperty("course_date_start", ""));
                                            courseDateEnd = String(CONTEXT.GetOptProperty("course_date_end", ""));
                                           
                                             assessmentArray = tools.read_object(CONTEXT.GetOptProperty("assessment_id_name", "[]"));
                                            if (ArrayCount(assessmentArray) > 0)
                                                           assessmentArray = ArrayExtract(assessmentArray, "id");
                                            else
                                                           assessmentArray = [0];
                                            assessmentDateStart = String(CONTEXT.GetOptProperty("assessment_date_start", ""));
                                            assessmentDateEnd = String(CONTEXT.GetOptProperty("assessment_date_end", ""));
                                           
                                            collaboratorExport = tools_web.is_true(CONTEXT.GetOptProperty("collaborator_export", "0"));
                                            educationMethodAttempt = tools_web.is_true(CONTEXT.GetOptProperty("education_method_attempt", "0"));
                                            courseAttempt = tools_web.is_true(CONTEXT.GetOptProperty("course_attempt", "0"));
                                            assessmentAttempt = tools_web.is_true(CONTEXT.GetOptProperty("assessment_attempt", "0"));
                                            //alertLog("start sql collaborator");
                                            if (Int(collaborator_filter_mode) == 0) {
                                                           sqlStr0 = new Binary();
                                                           sqlStr0.AppendStr("IF OBJECT_ID(N'tempdb..#tt') IS NOT NULL BEGIN DROP TABLE [#tt] END;\r\n");
                                                           sqlStr0.AppendStr("SELECT [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[fullname]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[position_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[email]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[hire_date]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[dismiss_date]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[position_parent_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[org_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[mrs].[name] [macroregion]\r\n");
                                                           sqlStr0.AppendStr("         ,[rs].[name] [city]\r\n");
                                                           sqlStr0.AppendStr("  ,[c].[data].value('(collaborator/custom_elems/custom_elem[name=''CurrentState'']/value)[1]', 'varchar(max)') CurrentState\r\n");
                                                           sqlStr0.AppendStr("INTO [#tt]\r\n");
                                                           sqlStr0.AppendStr("FROM [collaborators] [cs]\r\n");
                                                           sqlStr0.AppendStr("INNER JOIN [vtbl_custom_collaborator_mircode] [vccm]\r\n");
                                                           sqlStr0.AppendStr("         ON [vccm].[collaborator_id] = [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("                       AND [vccm].[mir_code_id] IN (" + ArrayMerge(mirCodeArray, "This", ",") + ")\r\n");
                                                           sqlStr0.AppendStr("INNER JOIN [vtbl_custom_collaborator_region] [vccr]\r\n");
                                                           sqlStr0.AppendStr("         ON [vccr].[collaborator_id] = [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("                       AND [vccr].[region_id] IN (" + ArrayMerge(cityArray, "This", ",") + ")\r\n");
                                                           sqlStr0.AppendStr("INNER JOIN [positions] [ps]\r\n");
                                                           sqlStr0.AppendStr("         ON [ps].[name] = [cs].[position_name]\r\n");
                                                           sqlStr0.AppendStr("                       AND [ps].[id] IN (" + ArrayMerge(positionArray, "This", ",") + ")\r\n");
                                                           sqlStr0.AppendStr("LEFT JOIN [regions] [rs]\r\n");
                                                           sqlStr0.AppendStr("         ON [rs].[id] = [vccr].[region_id]\r\n");
                                                           sqlStr0.AppendStr("LEFT JOIN [regions] [mrs]\r\n");
                                                           sqlStr0.AppendStr("         ON [mrs].[id] = [rs].[parent_object_id]\r\n");
                                                           sqlStr0.AppendStr("LEFT JOIN [collaborator] [c]\r\n");
                                                           sqlStr0.AppendStr("         ON [c].[id] = [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("WHERE 1 = 1\r\n");
                                                           sqlStr0.AppendStr("         AND [cs].[position_parent_id] IN (" + ArrayMerge(subdivisionArray, "This", ",") + ")\r\n");
                                                           if (collaboratorHireDateStart != "")
                                                                          sqlStr0.AppendStr("AND [cs].[hire_date] >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(collaboratorHireDateStart), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
                                                           if (collaboratorHireDateEnd != "")
                                                                          sqlStr0.AppendStr("AND [cs].[hire_date] <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(collaboratorHireDateEnd), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
                                                           sqlStr0.AppendStr(";\r\n");
                                                           reportCollaboratorArray = XQuery("sql:" + alertLog(sqlStr0.GetStr()) + " select * from #tt");
                                            }
                                            else {
                                                           sqlStr0 = new Binary();
                                                           sqlStr0.AppendStr("IF OBJECT_ID(N'tempdb..#tt') IS NOT NULL BEGIN DROP TABLE [#tt] END;\r\n");
                                                           sqlStr0.AppendStr("SELECT [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[fullname]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[position_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[email]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[hire_date]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[dismiss_date]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[position_parent_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[cs].[org_name]\r\n");
                                                           sqlStr0.AppendStr("         ,[mrs].[name] [macroregion]\r\n");
                                                           sqlStr0.AppendStr("         ,[rs].[name] [city]\r\n");
                                                           sqlStr0.AppendStr("  ,[c].[data].value('(collaborator/custom_elems/custom_elem[name=''CurrentState'']/value)[1]', 'varchar(max)') CurrentState\r\n");
                                                           sqlStr0.AppendStr("INTO [#tt]\r\n");
                                                           sqlStr0.AppendStr("FROM [collaborators] [cs]\r\n");
                                                           sqlStr0.AppendStr("INNER JOIN [group_collaborators] [gcs]\r\n");
                                                           sqlStr0.AppendStr("         ON [gcs].[collaborator_id] = [cs].[id]\r\n");
                                                           sqlStr0.AppendStr("                       AND [gcs].[group_id] IN (" + ArrayMerge(groupArray, "This", ",") + ")\r\n");
                                                          
                                                           sqlStr0.AppendStr("LEFT JOIN [vtbl_custom_collaborator_mircode] [vccm]\r\n");
                                                           sqlStr0.AppendStr("         ON [vccm].[collaborator_id] = [cs].[id]\r\n");
                                                          
                                                           sqlStr0.AppendStr("LEFT JOIN [vtbl_custom_collaborator_region] [vccr]\r\n");
                                                           sqlStr0.AppendStr("         ON [vccr].[collaborator_id] = [cs].[id]\r\n");
                                                          
                                                           sqlStr0.AppendStr("LEFT JOIN [regions] [rs]\r\n");
                                                           sqlStr0.AppendStr("         ON [rs].[id] = [vccr].[region_id]\r\n");
                                                           sqlStr0.AppendStr("LEFT JOIN [regions] [mrs]\r\n");
                                                           sqlStr0.AppendStr("         ON [mrs].[id] = [rs].[parent_object_id]\r\n");
                                                           sqlStr0.AppendStr("LEFT JOIN [collaborator] [c]\r\n");
                                                           sqlStr0.AppendStr("         ON [c].[id] = [cs].[id]\r\n");
                                                           sqlStr0.AppendStr(";\r\n");
                                                           reportCollaboratorArray = XQuery(alertLog("sql:" + sqlStr0.GetStr() + " select * from #tt"));
                                            }
                                           
                                            resArray = new Object();
                                            //alertLog("start sql education method");
                                            sqlStr = new Binary();
                                            sqlStr.AppendStr(sqlStr0.GetStr());
                                            sqlStr.AppendStr("           SELECT [ems].[id] [object_id]\r\n");
                                            sqlStr.AppendStr("                          ,[ers].[person_id]\r\n");
                                            sqlStr.AppendStr("                          ,concat('''', cast([ers].[person_id] as varchar(19)), cast([ems].[id] as varchar(19)), '''') [key]\r\n");
                                            sqlStr.AppendStr("                          ,[ems].[name]\r\n");
                                            sqlStr.AppendStr("                          ,[es].[start_date]\r\n");
                                            sqlStr.AppendStr("                          ,'' [object_result]\r\n");
                                            sqlStr.AppendStr("                          ,'education_program' [object_type]\r\n");
                                            sqlStr.AppendStr("           FROM [education_methods] [ems]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [events] [es]\r\n");
                                            sqlStr.AppendStr("                          ON [ems].[id] = [es].[education_method_id]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [event_results] [ers]\r\n");
                                            sqlStr.AppendStr("                          ON [es].[id] = [ers].[event_id]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [#tt]\r\n");
                                            sqlStr.AppendStr("                          ON [#tt].[id] = [ers].[person_id]\r\n");
                                            sqlStr.AppendStr("           WHERE [es].[education_method_id] in (" + ArrayMerge(educationMethodArray, "This", ",") + ")\r\n");
                                            sqlStr.AppendStr("                          AND [ers].[is_assist] = 1\r\n");
                                            if (educationMethodDateStart != "")
                                                           sqlStr.AppendStr("AND [es].[start_date] >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(educationMethodDateStart), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
                                            if (educationMethodDateEnd != "")
                                                           sqlStr.AppendStr("AND [es].[start_date] <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(educationMethodDateEnd), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
                                            sqlStr.AppendStr("           ORDER BY [ers].[person_id] ASC, [ems].[id] ASC, [es].[start_date] DESC\r\n");
                                            edMetAr = XQuery("sql:" + sqlStr.GetStr());                                      
                                            for (elem in edMetAr) {
                                                           /*if (resArray[elem.key] == undefined) {
                                                                          resArray[elem.key] = new Object();
                                                                          resArray[elem.key].object_id = elem.object_id;
                                                                          resArray[elem.key].person_id = elem.person_id;
                                                                          resArray[elem.key].name = elem.name;
                                                                          resArray[elem.key].object_result = elem.object_result;
                                                                          resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           else {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }*/
                                                           try {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           catch(_e) {
                                                                          resArray[elem.key] = new Object();
                                                                          //resArray[elem.key].object_id = elem.object_id;
                                                                          //resArray[elem.key].person_id = elem.person_id;
                                                                          //resArray[elem.key].name = elem.name;
                                                                          //resArray[elem.key].object_result = elem.object_result;
                                                                          //resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }                                                         
                                            }
                                            //alertLog("start sql event");
                                            sqlStr = new Binary();
                                            sqlStr.AppendStr(sqlStr0.GetStr());
                                            sqlStr.AppendStr("           SELECT [es].[id] [object_id]\r\n");
                                            sqlStr.AppendStr("                          ,[ers].[person_id]\r\n");
                                            sqlStr.AppendStr("                          ,concat('''', cast([ers].[person_id] as varchar(19)), cast([es].[id] as varchar(19)), '''') [key]\r\n");
                                            sqlStr.AppendStr("                          ,[es].[name]\r\n");
                                            sqlStr.AppendStr("                          ,[es].[start_date]\r\n");
                                            sqlStr.AppendStr("                          ,'' [object_result]\r\n");
                                            sqlStr.AppendStr("                          ,'event' [object_type]\r\n");
                                            sqlStr.AppendStr("           FROM [events] [es]\r\n");
                                            sqlStr.AppendStr("           LEFT JOIN [event_results] [ers]\r\n");
                                            sqlStr.AppendStr("                          ON [ers].[event_id] = [es].[id]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [#tt] on [#tt].[id] = [ers].[person_id]\r\n");
                                            sqlStr.AppendStr("           WHERE [es].[education_method_id] IS NULL\r\n");
                                            sqlStr.AppendStr("                          AND [ers].[is_assist] = 1\r\n");
                                            sqlStr.AppendStr("                          AND [es].[id] in (" + ArrayMerge(eventArray, "This", ",") + ")\r\n");
                                            if (eventDateStart != "")
                                                           sqlStr.AppendStr("AND [es].[start_date] >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(eventDateStart), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
                                            if (eventDateEnd != "")
                                                           sqlStr.AppendStr("AND [es].[start_date] <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(eventDateEnd), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
                                            sqlStr.AppendStr("           ORDER BY [ers].[person_id], [es].[id], [es].[start_date]\r\n");
                                            evAr = XQuery("sql:" + sqlStr.GetStr());                                
                                            for (elem in evAr) {
                                                           /*if (resArray[elem.key] == undefined) {
                                                                          resArray[elem.key] = new Object();
                                                                          resArray[elem.key].object_id = elem.object_id;
                                                                          resArray[elem.key].person_id = elem.person_id;
                                                                          resArray[elem.key].name = elem.name;
                                                                          resArray[elem.key].object_result = elem.object_result;
                                                                          resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           else {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }*/
                                                           try {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           catch(_e) {
                                                                          resArray[elem.key] = new Object();
                                                                          //resArray[elem.key].object_id = elem.object_id;
                                                                          //resArray[elem.key].person_id = elem.person_id;
                                                                          //resArray[elem.key].name = elem.name;
                                                                          //resArray[elem.key].object_result = elem.object_result;
                                                                          //resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                            }
                                           
                                            //alertLog("start sql course");
                                            sqlStr = new Binary();
                                            sqlStr.AppendStr(sqlStr0.GetStr());
                                            sqlStr.AppendStr("           SELECT [cs].[id] [object_id]\r\n");
                                            sqlStr.AppendStr("                          ,[ls].[person_id]\r\n");
                                            sqlStr.AppendStr("                          ,concat('''', cast([ls].[person_id] as varchar(19)), cast([cs].[id] as varchar(19)), '''') [key]\r\n");
                                            sqlStr.AppendStr("                          ,[cs].[name]\r\n");
                                            sqlStr.AppendStr("                          ,[ls].[start_usage_date] [start_date]\r\n");
                                            sqlStr.AppendStr("                          ,'' [object_result]\r\n");
                                            sqlStr.AppendStr("                          ,'course' [object_type]\r\n");
                                            sqlStr.AppendStr("           FROM [courses] [cs]\r\n");
                                            sqlStr.AppendStr("           LEFT JOIN [learnings] [ls]\r\n");
                                            sqlStr.AppendStr("                          ON [ls].[course_id] = [cs].[id]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [#tt] on [#tt].[id] = [ls].[person_id]\r\n");
                                            sqlStr.AppendStr("           WHERE 1 = 1\r\n");
                                            sqlStr.AppendStr("                          AND [ls].[state_id] != 3\r\n");
                                            sqlStr.AppendStr("                          AND [cs].[id] in (" + ArrayMerge(courseArray, "This", ",") + ")\r\n");
                                            if (courseDateStart != "")
                                                           sqlStr.AppendStr("AND [ls].[start_usage_date] >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(courseDateStart), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
                                            if (courseDateEnd != "")
                                                           sqlStr.AppendStr("AND [ls].[start_usage_date] <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(courseDateEnd), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
                                            sqlStr.AppendStr("           ORDER BY [ls].[person_id], [cs].[id], [ls].[start_usage_date]\r\n");
                                            //alertLog(sqlStr.GetStr());
                                            coAr = XQuery("sql:" + sqlStr.GetStr());
                                            //alertLog("courseCount:" + ArrayCount(coAr));
                                            //alertLog("start object course");
                                            for (elem in coAr) {
                                                           try {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           catch(_e) {
                                                                          resArray[elem.key] = new Object();
                                                                          //resArray[elem.key].object_id = elem.object_id;
                                                                          //resArray[elem.key].person_id = elem.person_id;
                                                                          //resArray[elem.key].name = elem.name;
                                                                          //resArray[elem.key].object_result = elem.object_result;
                                                                          //resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                            }
                                            //alertLog("start sql assessment");
                                            sqlStr = new Binary();
                                            sqlStr.AppendStr(sqlStr0.GetStr());
                                            sqlStr.AppendStr("           SELECT [as].[id] [object_id]\r\n");
                                            sqlStr.AppendStr("                          ,[tls].[person_id]\r\n");
                                            sqlStr.AppendStr("                          ,concat('''', cast([tls].[person_id] as varchar(19)), cast([as].[id] as varchar(19)), '''') [key]\r\n");
                                            sqlStr.AppendStr("                          ,[as].[title] [name]\r\n");
                                            sqlStr.AppendStr("                          ,[tls].[start_usage_date] [start_date]\r\n");
                                            sqlStr.AppendStr("                          ,'' [object_result]\r\n");
                                            sqlStr.AppendStr("                          ,'test' [object_type]\r\n");
                                            sqlStr.AppendStr("           FROM [assessments] [as]\r\n");
                                            sqlStr.AppendStr("           LEFT JOIN [test_learnings] [tls]\r\n");
                                            sqlStr.AppendStr("                          ON [tls].[assessment_id] = [as].[id]\r\n");
                                            sqlStr.AppendStr("           INNER JOIN [#tt] on [#tt].[id] = [tls].[person_id]\r\n");
                                            sqlStr.AppendStr("           WHERE 1 = 1\r\n");
                                            sqlStr.AppendStr("                          AND [as].[id] in (" + ArrayMerge(assessmentArray, "This", ",") + ")\r\n");
                                            sqlStr.AppendStr("                          AND [tls].[state_id] != 3\r\n");
                                            if (assessmentDateStart != "")
                                                           sqlStr.AppendStr("AND [tls].[start_usage_date] >= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(assessmentDateStart), 0, 0, 0))), "'", "").split("+")[0] + "'\r\n");
                                            if (assessmentDateEnd != "")
                                                           sqlStr.AppendStr("AND [tls].[start_usage_date] <= '" + StrReplace(String(SqlLiteral(DateNewTime(Date(assessmentDateEnd), 23, 59, 59))), "'", "").split("+")[0] + "'\r\n");
                                            sqlStr.AppendStr("           ORDER BY [tls].[person_id], [as].[id], [tls].[start_usage_date]\r\n");
                                            asAr = XQuery("sql:" + sqlStr.GetStr());
                                            for (elem in asAr) {
                                                           /*if (resArray[elem.key] == undefined) {
                                                                          resArray[elem.key] = new Object();
                                                                          resArray[elem.key].object_id = elem.object_id;
                                                                          resArray[elem.key].person_id = elem.person_id;
                                                                          resArray[elem.key].name = elem.name;
                                                                          resArray[elem.key].object_result = elem.object_result;
                                                                          resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           else {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }*/
                                                           try {
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                                           catch(_e) {
                                                                          resArray[elem.key] = new Object();
                                                                          //resArray[elem.key].object_id = elem.object_id;
                                                                          //resArray[elem.key].person_id = elem.person_id;
                                                                          //resArray[elem.key].name = elem.name;
                                                                          //resArray[elem.key].object_result = elem.object_result;
                                                                          //resArray[elem.key].object_type = elem.object_type;
                                                                          resArray[elem.key].start_date = new Array();
                                                                          resArray[elem.key].start_date.push(elem.start_date);
                                                           }
                                            }
                                            //alertLog("start create report");
                                            RES_STR = new Binary();
                                            RES_STR.AppendStr("<html xmlns:o=\"urn:schemas-microsoft-com:office:office\" xmlns:x=\"urn:schemas-microsoft-com:office:excel\" xmlns=\"http://www.w3.org/TR/REC-html40\"><head><meta charset=\"utf-8\"></head><body>");
                                            //RES_STR.AppendStr("<style>.result_report{border-collapse: collapse;}.result_report td{border: 1px solid;border-color: #000;}.result_report th{border: 1px solid;border-color: #000;}table th{text-align: center;vertical-align: top;font-weight: bold;}.col_h{background-color: #1f45fc;color: #fff;}.event_h{background-color: #ffd801;color: #fff;}.course_h{background-color: #00ff00;color: #fff;}.ass_h{background-color: #ff2400;color: #fff;}</style><table class=\"result_report\"><thead>");
                                            RES_STR.AppendStr("<style>");
                                            RES_STR.AppendStr("     .result_report, td , th{");
                                            RES_STR.AppendStr("                    border: 1px solid #eee;");
                                            RES_STR.AppendStr("                    border-collapse: collapse;");
                                            RES_STR.AppendStr("                    font-family: Arial;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     table, thead, tbody, tr{");
                                            RES_STR.AppendStr("                    border: none;");
                                            RES_STR.AppendStr("                    border-collapse: collapse;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     table th{");
                                            RES_STR.AppendStr("                    text-align: center;");
                                            RES_STR.AppendStr("                    vertical-align: top;");
                                            RES_STR.AppendStr("                    font-weight: bold;");
                                            RES_STR.AppendStr("                    padding-top: 5px;");
                                            RES_STR.AppendStr("                    padding-bottom: 5px;");
                                            RES_STR.AppendStr("                    font-size: 16pt;");
                                            RES_STR.AppendStr("                    height: 15px;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     .col_h{");
                                            //RES_STR.AppendStr("                 background-color: #1f45fc;");
                                            RES_STR.AppendStr("                    background-color: #98ddfc;");
                                            RES_STR.AppendStr("                    color: #fff;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     .event_h{");
                                            RES_STR.AppendStr("                    background-color: #ffcc56;");
                                            RES_STR.AppendStr("                    color: #fff;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     .course_h{");
                                            //RES_STR.AppendStr("                 background-color: #00ff00;");
                                            RES_STR.AppendStr("                    background-color: #78b497;");
                                            RES_STR.AppendStr("                    color: #fff;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("     .ass_h{");
                                            RES_STR.AppendStr("                    background-color: #ea6b50;");
                                            RES_STR.AppendStr("                    color: #fff;");
                                            RES_STR.AppendStr("     }");
                                            RES_STR.AppendStr("</style><table class=\"result_report\"><thead>");
                                            if (!tools_web.is_true(CONTEXT.GetOptProperty("report_view", "0"))) {
                                                           RES_STR.AppendStr("<tr style=\"height: 100px;\">");
                                                           RES_STR.AppendStr("<th class=\"col_h\">ФИО</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Должность</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Почта</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Дата приема</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Дата увольнения</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Подразделение</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Организация</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Макрорегион</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Город</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Текущий статус</th>");
                                                          
                                                           RES_STR.AppendStr("<th class=\"course_h\">Тип</th>");
                                                           RES_STR.AppendStr("<th class=\"course_h\">Название</th>");
                                                          
                                                           RES_STR.AppendStr("<th class=\"course_h\">Фактическая дата прохождения</th>");
 
                                                           RES_STR.AppendStr("</tr>");
                                                           RES_STR.AppendStr("</thead><tbody>");
                                                           //alertLog("start report education method");
                                                           //Учебные программы
                                                           tArr = XQuery("sql: select cast(id as varchar(19)) id, name from education_methods where id in (" + ArrayMerge(educationMethodArray, "This", ",") + ")");
                                                           for (_t in tArr) {
                                                                          NAME_STR = new Binary();
                                                                          NAME_STR.AppendStr("<td>" + HtmlEncode(_t.name) + "</td>");
                                                                          for (_c in reportCollaboratorArray) {
                                                                                         COLLAB_STR = new Binary();
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.fullname) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.email) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(_c.hire_date, false)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? HtmlEncode(StrDate(_c.dismiss_date, false)) : "") + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_parent_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.org_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.macroregion) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.city) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? "Уволен" : HtmlEncode(_c.CurrentState)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>Учебная программа</td>");
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       if (courseAttempt) {
                                                                                                                      for (_el in _res.start_date) {
                                                                                                                                     RES_STR.AppendStr("<tr>");
                                                                                                                                     RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(_el, false)) + "</td>");
                                                                                                                                     RES_STR.AppendStr("</tr>");
                                                                                                                      }
                                                                                                       }
                                                                                                        else {
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }                                                                                                     
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       if (!collaboratorExport){
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td></td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }
                                                                                         }
                                                                          }
                                                           }
                                                           //alertLog("start report event");
                                                           //мероприятия
                                                           tArr = XQuery("sql: select cast(id as varchar(19)) id, name from events where id in (" + ArrayMerge(eventArray, "This", ",") + ")");
                                                           for (_t in tArr) {
                                                                          NAME_STR = new Binary();
                                                                          NAME_STR.AppendStr("<td>" + HtmlEncode(_t.name) + "</td>");
                                                                          for (_c in reportCollaboratorArray) {
                                                                                         COLLAB_STR = new Binary();
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.fullname) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.email) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(_c.hire_date, false)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? HtmlEncode(StrDate(_c.dismiss_date, false)) : "") + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_parent_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.org_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.macroregion) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.city) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? "Уволен" : HtmlEncode(_c.CurrentState)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>Мероприятие</td>");
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       if (courseAttempt) {
                                                                                                                      for (_el in _res.start_date) {
                                                                                                                                     RES_STR.AppendStr("<tr>");
                                                                                                                                     RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(_el, false)) + "</td>");
                                                                                                                                     RES_STR.AppendStr("</tr>");
                                                                                                                      }
                                                                                                       }
                                                                                                       else {
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }                                                                                                     
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       if (!collaboratorExport){
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td></td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }
                                                                                         }
                                                                          }
                                                           }
                                                           //alertLog("start report course");            
                                                           //Курсы
                                                           tArr = XQuery("sql: select cast(id as varchar(19)) id, name from courses where id in (" + ArrayMerge(courseArray, "This", ",") + ")");
                                                           for (_t in tArr) {NAME_STR = new Binary();
                                                                          //alertLog("course: " + _t.name);
                                                                          NAME_STR.AppendStr("<td>" + HtmlEncode(_t.name) + "</td>");
                                                                          for (_c in reportCollaboratorArray) {
                                                                                         //alertLog("collab: " + _c.fullname);
                                                                                         COLLAB_STR = new Binary();
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.fullname) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.email) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(_c.hire_date, false)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? HtmlEncode(StrDate(_c.dismiss_date, false)) : "") + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_parent_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.org_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.macroregion) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.city) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? "Уволен" : HtmlEncode(_c.CurrentState)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>Курс</td>");
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       if (courseAttempt) {
                                                                                                                      for (_el in _res.start_date) {
                                                                                                                                     RES_STR.AppendStr("<tr>");
                                                                                                                                     RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(_el, false)) + "</td>");
                                                                                                                                     RES_STR.AppendStr("</tr>");
                                                                                                                      }
                                                                                                       }
                                                                                                       else {
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }                                                                                                     
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       if (!collaboratorExport){
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td></td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }
                                                                                         }
                                                                                        
                                                                          }
                                                           }
                                                           //alertLog("start report assessment");                  
                                                           //Тесты
                                                           tArr = XQuery("sql: select cast(id as varchar(19)) id, title name from assessments where id in (" + ArrayMerge(assessmentArray, "This", ",") + ")");
                                                           for (_t in tArr) {
                                                                          NAME_STR.AppendStr("<td>" + HtmlEncode(_t.name) + "</td>");
                                                                          for (_c in reportCollaboratorArray) {
                                                                                         COLLAB_STR = new Binary();
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.fullname) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.email) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(_c.hire_date, false)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? HtmlEncode(StrDate(_c.dismiss_date, false)) : "") + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_parent_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.org_name) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.macroregion) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.city) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? "Уволен" : HtmlEncode(_c.CurrentState)) + "</td>");
                                                                                         COLLAB_STR.AppendStr("<td>Тест</td>");
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       if (courseAttempt) {
                                                                                                                      for (_el in _res.start_date) {
                                                                                                                                     RES_STR.AppendStr("<tr>");
                                                                                                                                     RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                                     RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(_el, false)) + "</td>");
                                                                                                                                     RES_STR.AppendStr("</tr>");
                                                                                                                      }
                                                                                                       }
                                                                                                       else {
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                        }                                                                                                     
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       if (!collaboratorExport){
                                                                                                                      RES_STR.AppendStr("<tr>");
                                                                                                                      RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                                                                                      RES_STR.AppendStr(NAME_STR.GetStr());
                                                                                                                      RES_STR.AppendStr("<td></td>");
                                                                                                                      RES_STR.AppendStr("</tr>");
                                                                                                       }
                                                                                         }
                                                                          }
                                                           }
                                                          
                                            }
                                            else {
                                                           edMetAr = XQuery("sql: select cast(id as varchar(19)) id, name from education_methods where id in (" + ArrayMerge(educationMethodArray, "This", ",") + ")");
                                                           evAr = XQuery("sql: select cast(id as varchar(19)) id, name from events where id in (" + ArrayMerge(eventArray, "This", ",") + ")");
                                                           coAr = XQuery("sql: select cast(id as varchar(19)) id, name from courses where id in (" + ArrayMerge(courseArray, "This", ",") + ")");
                                                           asAr = XQuery("sql: select cast(id as varchar(19)) id, title name from assessments where id in (" + ArrayMerge(assessmentArray, "This", ",") + ")");
                                                          
                                                           RES_STR.AppendStr("<tr style=\"height: 100px;\">");
                                                           RES_STR.AppendStr("<th class=\"col_h\">ФИО</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Должность</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Почта</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Дата приема</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Дата увольнения</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Подразделение</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Организация</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Макрорегион</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Город</th>");
                                                           RES_STR.AppendStr("<th class=\"col_h\">Текущий статус</th>");
                                                           for (_e in edMetAr) {
                                                                          RES_STR.AppendStr("<th class=\"event_h\">" + HtmlEncode(_e.name) + "</th>");
                                                           }
                                                           for (_e in evAr) {
                                                                          RES_STR.AppendStr("<th class=\"event_h\">" + HtmlEncode(_e.name) + "</th>");
                                                           }
                                                           for (_e in coAr) {
                                                                          RES_STR.AppendStr("<th class=\"course_h\">" + HtmlEncode(_e.name) + "</th>");
                                                           }
                                                           for (_e in asAr) {
                                                                          RES_STR.AppendStr("<th class=\"ass_h\">" + HtmlEncode(_e.name) + "</th>");
                                                           }
                                                           RES_STR.AppendStr("</tr>");
                                                           RES_STR.AppendStr("</thead><tbody>");
                                                           for (_c in reportCollaboratorArray) {
                                                                          COLLAB_STR = new Binary();
                                                                          COLLAB_STR.AppendStr("<tr>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.fullname) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_name) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.email) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(_c.hire_date, false)) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? HtmlEncode(StrDate(_c.dismiss_date, false)) : "") + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.position_parent_name) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.org_name) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.macroregion) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + HtmlEncode(_c.city) + "</td>");
                                                                          COLLAB_STR.AppendStr("<td>" + (String(_c.dismiss_date) != "" ? "Уволен" : HtmlEncode(_c.CurrentState)) + "</td>");
                                                                          hasActivity = false;
                                                                          for (_t in edMetAr) {
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       hasActivity = true;
                                                                                                       if (educationMethodAttempt) {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(ArrayMerge(_res.start_date, "StrDate(This, false)", ";")) + "</td>");
                                                                                                       }
                                                                                                       else {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                        }
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       COLLAB_STR.AppendStr("<td></td>");
                                                                                         }
                                                                          }
                                                                          for (_t in evAr) {
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       hasActivity = true;
                                                                                                       COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       COLLAB_STR.AppendStr("<td></td>");
                                                                                         }
                                                                          }
                                                                          for (_t in coAr) {
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       hasActivity = true;
                                                                                                       if (courseAttempt) {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(ArrayMerge(_res.start_date, "StrDate(This, false)", ";")) + "</td>");
                                                                                                       }
                                                                                                       else {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                       }
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       COLLAB_STR.AppendStr("<td></td>");
                                                                                         }
                                                                          }
                                                                          for (_t in asAr) {
                                                                                         try {
                                                                                                       _res = resArray["'" + String(_c.id) + String(_t.id) + "'"];
                                                                                                       hasActivity = true;
                                                                                                       if (assessmentAttempt) {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(ArrayMerge(_res.start_date, "StrDate(This, false)", ";")) + "</td>");
                                                                                                       }
                                                                                                       else {
                                                                                                                      COLLAB_STR.AppendStr("<td>" + HtmlEncode(StrDate(ArrayOptFirstElem(_res.start_date), false)) + "</td>");
                                                                                                       }
                                                                                         }
                                                                                         catch(_e) {
                                                                                                       COLLAB_STR.AppendStr("<td></td>");
                                                                                         }
                                                                          }
                                                                          COLLAB_STR.AppendStr("</tr>");
                                                                          if (hasActivity || !collaboratorExport)
                                                                                         RES_STR.AppendStr(COLLAB_STR.GetStr());
                                                           }
 
                                            }
                                            RES_STR.AppendStr("</tbody></table></body></html>");
                                            //alertLog("start push report"); 
                                            tools_web.set_user_data("excel_html_" + curUserID, ({
                                                                          "html" : RES_STR.GetStr()
                                                           }), 3600);
                                            //alertLog("end create report");              
                                            RESULT.ResultAction = "HIDE=WaitWindow;CONFIRM=Отчет готов. Выгрузить?;OPENWINDOW=assessment_excel_export.html";
                                            break;
                              }
               }
} catch (_ex) {
               ERROR = 1;
               MESSAGE = ExtractUserError(_ex);
               RESULT.ResultAction = "HIDE=WaitWindow;ALERT={messageText};";
}
