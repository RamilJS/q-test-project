EnableLog('Ramil', true);
function alert(_string) {
    LogEvent('Ramil', _string);
    return _string;
}

function RootFuncTest(testID) {
               var filterString, parentCategory, categoryArray, courseArray, course, courseDoc, courseElem, role_id, returnArray;
               filterString = "";
               // 09.12.2026, после обновления платформы: test_id приходит строкой, и XQueryLiteral(строка)
               // давал условие $elem/id = 'число' (строка против числового id). Старая версия это прощала,
               // новая ничего не находит, и выборка возвращала пустой результат. Приводим к числу.
               iTestID = OptInt(testID, 0);
               filterString += "$elem/id = " + iTestID;
               courseArray = XQuery("for $elem in assessments where " + filterString + " return $elem");
               returnArray = [];
               alert("test_data: test_id=" + testID + ", найдено тестов: " + ArrayCount(courseArray));
               for (course in courseArray) {
                              courseDoc = tools.open_doc(course.id).TopElem;
                              activeLearningBase = ArrayOptFirstElem(XQuery("for $elem in active_test_learnings where $elem/assessment_id = " + course.id + " and $elem/person_id = " + curUserID + " return $elem"));
                              courseElem = {
                                            id: String(course.id),
                                            title: String(course.title),
                                            cardDescription: HtmlToPlainText(Trim(String(courseDoc.desc)) != "" ? Trim(String(courseDoc.desc)) : Trim(String(courseDoc.rubric.candidate)) ),
                                            target: String(courseDoc.custom_elems.ObtainChildByKey("f_main_goal").value),
                                            path:  "/course",
                                            courses: String(courseDoc.custom_elems.ObtainChildByKey("f_themes").value).split(";"),
                                            time: OptInt(courseDoc.duration, 0),
            attempNum : String(courseDoc.attempts_num),
            passingScore : String(courseDoc.passing_score),
                                            competency: String((courseDoc.custom_elems.ObtainChildByKey("f_competention").value != "" ? tools.open_doc(Int(courseDoc.custom_elems.ObtainChildByKey("f_competention").value)).TopElem.name : "")),
                                            state: (activeLearningBase == undefined ? "not-assigned" : (activeLearningBase.state_id == 0 || activeLearningBase.state_id ==  "0" ? "assigned" : "in-progress" ) ), // тут имею ввиду состояние курса начат он или нет
                                            dateStart: (activeLearningBase != undefined ? StrDate(activeLearningBase.start_usage_date, false) : ""),
                                            dateFinish: (activeLearningBase != undefined && activeLearningBase.max_end_date != undefined? StrDate(activeLearningBase.max_end_date, false) : ""),
                                            startCourseLink: "#",
                                            cancelCourseLink: "#",
                                            courseAttempts: "",
                                            attemptsLink: "#",
                                             reviewLink: "#",
                                            parentCategory: [],
                                            buttons: []
                              };
                              for (role_id in courseDoc.role_id) {
                                            courseElem.parentCategory.push(String(role_id));
                              }
                              if (activeLearningBase != undefined) {
                                            oLibRes = tools.call_code_library_method( "libTest", "GetStartTestLearningUrl", [ curUserID, course.id, true, "" ] );
                                            courseElem.buttons.push({
                                                           command: "continue",
                                                           url: oLibRes.redirect_url
                                            });
                                            if (activeLearningBase.is_self_enrolled) {
                                                           courseElem.buttons.push({
                                                                          command: "cancel",
                                                                          url: ("/vtbleasing/codebase/custom_code/close_seft_learning.html?active_test_learning_id=" + activeLearningBase.id)
                                                           });
                                            }
                              }
                              else {
                                            if (courseDoc.is_open){
                                                           //oLibRes = tools.call_code_library_method( "libLearning", "GetStartCourseLearningUrl", [ curUserID, course.id, true, "" ] );
                                                           courseElem.buttons.push({
                                                                          command: "start",
                                                                          url: ("/start_seft_learning.html?test_id=" + course.id)
                                                           });
                                            }
                              }
                              returnArray.push(courseElem);
               }
               return returnArray;
}
RESULT = RootFuncTest(test_id);
