// 08.12.2026, после обновления платформы:
// Блок принудительной перезагрузки библиотеки libVTBL_Adaptation писал во внутренний кеш
// tools.cache_code_librarys_obj как в массив (push). В новой версии там другая структура,
// push() нет, и выборка падала целиком ("Unknown method: push()").
// Блок обёрнут в try: если кеш устроен иначе, просто пропускаем, библиотеку загрузит
// tools.call_code_library_method. Чтобы подхватить правки библиотеки, перезапустите сервис.
try
{
    iCodeLibraryId = 7507185423962349867;
    teCodeLibrary = OpenDoc( UrlFromDocID( iCodeLibraryId ) ).TopElem;
    DropFormsCache( '*' + teCodeLibrary.exec_code.code_url + '*' );

    if( tools.cache_code_librarys_obj.HasValue )
        arrCodeLibrarys = tools.cache_code_librarys_obj.Object;
    else
        arrCodeLibrarys = new Array();

    catCodeLibrary = ArrayOptFindByKey( arrCodeLibrarys, iCodeLibraryId, 'id' );
    if( catCodeLibrary == undefined )
    {
        catCodeLibrary = new Object();
        catCodeLibrary.id = iCodeLibraryId;
        catCodeLibrary.code = teCodeLibrary.code.Value;
        catCodeLibrary.top_elem = teCodeLibrary;
        arrCodeLibrarys.push( catCodeLibrary );
    }
    else
    {
        catCodeLibrary.top_elem = teCodeLibrary;
    }
    tools.cache_code_librarys_obj = arrCodeLibrarys;
}
catch( _exCache ) {}
