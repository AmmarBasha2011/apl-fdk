Last updated: 2026-12-16

# مكتبة fdk للغة APL

مكتبة fdk للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `fdk`.

## التثبيت

```
عمار مكتبة تحميل fdk
```

أو من داخل مشروعك:

```apl
استورد fdk
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `fdk`، فلازم تكون متسطبة:

```
pip install fdk
```

## الكلمات اللي بتضيفها

**216 عنصراً عربياً** (الدوال: 165، الثوابت: 51).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فدك_اسينك_هتب_اب_اسينك_HTTP_سيرفير` | `fdk.async_http.app.AsyncHTTPServer` | دالة |
| `فدك_اسينك_هتب_اب_اسينك_HTTP_سيرفير_شغّل` | `fdk.async_http.app.AsyncHTTPServer.run` | دالة |
| `فدك_اسينك_هتب_اب_اسينك_HTTP_سيرفير_هاندل_ريكويست` | `fdk.async_http.app.AsyncHTTPServer.handle_request` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول` | `fdk.async_http.protocol.HttpProtocol` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_أغلق` | `fdk.async_http.protocol.HttpProtocol.close` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_أغلق_يف_يدل` | `fdk.async_http.protocol.HttpProtocol.close_if_idle` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_اكتب_خطأ` | `fdk.async_http.protocol.HttpProtocol.write_error` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_اكتب_ريسبونس` | `fdk.async_http.protocol.HttpProtocol.write_response` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_باوس_وريتينج` | `fdk.async_http.protocol.HttpProtocol.pause_writing` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_بودي_ألحق` | `fdk.async_http.protocol.HttpProtocol.body_append` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_بوش_بيانات` | `fdk.async_http.protocol.HttpProtocol.push_data` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_بيانات_ريسيفيد` | `fdk.async_http.protocol.HttpProtocol.data_received` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_بيل_اوت` | `fdk.async_http.protocol.HttpProtocol.bail_out` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_تدفق_ريسبونس` | `fdk.async_http.protocol.HttpProtocol.stream_response` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_درين` | `fdk.async_http.protocol.HttpProtocol.drain` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_ريسبونس_مهلة_رد_نداء` | `fdk.async_http.protocol.HttpProtocol.response_timeout_callback` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_ريسوم_وريتينج` | `fdk.async_http.protocol.HttpProtocol.resume_writing` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_ريكويست_مهلة_رد_نداء` | `fdk.async_http.protocol.HttpProtocol.request_timeout_callback` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_سجل_ريسبونس` | `fdk.async_http.protocol.HttpProtocol.log_response` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_عند_بودي` | `fdk.async_http.protocol.HttpProtocol.on_body` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_عند_ميساج_كومبليت` | `fdk.async_http.protocol.HttpProtocol.on_message_complete` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_عند_هيدير` | `fdk.async_http.protocol.HttpProtocol.on_header` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_عند_هيديرس_كومبليت` | `fdk.async_http.protocol.HttpProtocol.on_headers_complete` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_عند_ورل` | `fdk.async_http.protocol.HttpProtocol.on_url` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_كلينوب` | `fdk.async_http.protocol.HttpProtocol.cleanup` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_كونيكتيون_لوست` | `fdk.async_http.protocol.HttpProtocol.connection_lost` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_كونيكتيون_ماد` | `fdk.async_http.protocol.HttpProtocol.connection_made` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_كيب_اليف_مهلة_رد_نداء` | `fdk.async_http.protocol.HttpProtocol.keep_alive_timeout_callback` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_كيب_اليف_وقت_يسار` | `fdk.async_http.protocol.HttpProtocol.keep_alive_time_left` | دالة |
| `فدك_اسينك_هتب_بروتوكول_هتب_بروتوكول_يكسيكوت_ريكويست_هاندلير` | `fdk.async_http.protocol.HttpProtocol.execute_request_handler` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_خطأ_هاندلير` | `fdk.async_http.error_handler.ErrorHandler` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_خطأ_هاندلير_أضف` | `fdk.async_http.error_handler.ErrorHandler.add` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_خطأ_هاندلير_افتراضي` | `fdk.async_http.error_handler.ErrorHandler.default` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_خطأ_هاندلير_ريسبونس` | `fdk.async_http.error_handler.ErrorHandler.response` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_خطأ_هاندلير_لوكوب` | `fdk.async_http.error_handler.ErrorHandler.lookup` | دالة |
| `فدك_اسينك_هتب_راوتير_راوت` | `fdk.async_http.router.Route` | دالة |
| `فدك_اسينك_هتب_راوتير_راوتير` | `fdk.async_http.router.Router` | دالة |
| `فدك_اسينك_هتب_راوتير_راوتير_أضف` | `fdk.async_http.router.Router.add` | دالة |
| `فدك_اسينك_هتب_راوتير_راوتير_جلب` | `fdk.async_http.router.Router.get` | دالة |
| `فدك_اسينك_هتب_ريسبونس_HTTP_ريسبونس` | `fdk.async_http.response.HTTPResponse` | دالة |
| `فدك_اسينك_هتب_ريسبونس_HTTP_ريسبونس_اوتبوت` | `fdk.async_http.response.HTTPResponse.output` | دالة |
| `فدك_اسينك_هتب_ريسبونس_أساس_HTTP_ريسبونس` | `fdk.async_http.response.BaseHTTPResponse` | دالة |
| `فدك_اسينك_هتب_ريسبونس_تدفق` | `fdk.async_http.response.stream` | دالة |
| `فدك_اسينك_هتب_ريسبونس_جسون` | `fdk.async_http.response.json` | دالة |
| `فدك_اسينك_هتب_ريسبونس_راو` | `fdk.async_http.response.raw` | دالة |
| `فدك_اسينك_هتب_ريسبونس_ريديريكت` | `fdk.async_http.response.redirect` | دالة |
| `فدك_اسينك_هتب_ريسبونس_ستريمينج_HTTP_ريسبونس` | `fdk.async_http.response.StreamingHTTPResponse` | دالة |
| `فدك_اسينك_هتب_ريسبونس_ستريمينج_HTTP_ريسبونس_اكتب` | `fdk.async_http.response.StreamingHTTPResponse.write` | دالة |
| `فدك_اسينك_هتب_ريسبونس_ستريمينج_HTTP_ريسبونس_تدفق` | `fdk.async_http.response.StreamingHTTPResponse.stream` | دالة |
| `فدك_اسينك_هتب_ريسبونس_ستريمينج_HTTP_ريسبونس_جلب_هيديرس` | `fdk.async_http.response.StreamingHTTPResponse.get_headers` | دالة |
| `فدك_اسينك_هتب_ريسبونس_كاس_ينسينسيتيف_قاموس` | `fdk.async_http.response.CaseInsensitiveDict` | دالة |
| `فدك_اسينك_هتب_ريسبونس_كاس_ينسينسيتيف_قاموس_اسحب` | `fdk.async_http.response.CaseInsensitiveDict.pop` | دالة |
| `فدك_اسينك_هتب_ريسبونس_كاس_ينسينسيتيف_قاموس_جلب` | `fdk.async_http.response.CaseInsensitiveDict.get` | دالة |
| `فدك_اسينك_هتب_ريسبونس_كاس_ينسينسيتيف_قاموس_حدّث` | `fdk.async_http.response.CaseInsensitiveDict.update` | دالة |
| `فدك_اسينك_هتب_ريسبونس_كاس_ينسينسيتيف_قاموس_ضبط_افتراضي` | `fdk.async_http.response.CaseInsensitiveDict.setdefault` | دالة |
| `فدك_اسينك_هتب_ريسبونس_نص` | `fdk.async_http.response.text` | دالة |
| `فدك_اسينك_هتب_ريسبونس_هتمل` | `fdk.async_http.response.html` | دالة |
| `فدك_اسينك_هتب_ريكويست_تدفق_بوفير` | `fdk.async_http.request.StreamBuffer` | دالة |
| `فدك_اسينك_هتب_ريكويست_تدفق_بوفير_اقرأ` | `fdk.async_http.request.StreamBuffer.read` | دالة |
| `فدك_اسينك_هتب_ريكويست_تدفق_بوفير_بوت` | `fdk.async_http.request.StreamBuffer.put` | دالة |
| `فدك_اسينك_هتب_ريكويست_تدفق_بوفير_هل_فول` | `fdk.async_http.request.StreamBuffer.is_full` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست` | `fdk.async_http.request.Request` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_باراميتيرس` | `fdk.async_http.request.RequestParameters` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_باراميتيرس_جلب` | `fdk.async_http.request.RequestParameters.get` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_باراميتيرس_جيتليست` | `fdk.async_http.request.RequestParameters.getlist` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_بودي_بوش` | `fdk.async_http.request.Request.body_push` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_بودي_فينيش` | `fdk.async_http.request.Request.body_finish` | دالة |
| `فدك_اسينك_هتب_ريكويست_ريكويست_بودي_ينيت` | `fdk.async_http.request.Request.body_init` | دالة |
| `فدك_اسينك_هتب_سيرفير_تريجير_يفينتس` | `fdk.async_http.server.trigger_events` | دالة |
| `فدك_اسينك_هتب_سيرفير_حدّث_كورينت_وقت` | `fdk.async_http.server.update_current_time` | دالة |
| `فدك_اسينك_هتب_سيرفير_سيجنال` | `fdk.async_http.server.Signal` | دالة |
| `فدك_اسينك_هتب_سيرفير_سيرف` | `fdk.async_http.server.serve` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_URL_بويلد_خطأ` | `fdk.async_http.exceptions.URLBuildError` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_أضف_ستاتوس_كود` | `fdk.async_http.exceptions.add_status_code` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ابورت` | `fdk.async_http.exceptions.abort` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_احذف_ينتيتي_هيديرس` | `fdk.async_http.exceptions.remove_entity_headers` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_اسينك_HTTP_استثناء` | `fdk.async_http.exceptions.AsyncHTTPException` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_بي_ملف_خطأ` | `fdk.async_http.exceptions.PyFileError` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_بيلود_تو_لارج` | `fdk.async_http.exceptions.PayloadTooLarge` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ريكويست_مهلة` | `fdk.async_http.exceptions.RequestTimeout` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_سيرفير_خطأ` | `fdk.async_http.exceptions.ServerError` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_سيرفيك_ونافيلابل` | `fdk.async_http.exceptions.ServiceUnavailable` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_فوربيدين` | `fdk.async_http.exceptions.Forbidden` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_كونتينت_مدى_خطأ` | `fdk.async_http.exceptions.ContentRangeError` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ملف_نوت_فاوند` | `fdk.async_http.exceptions.FileNotFound` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ميثود_نوت_سوبورتيد` | `fdk.async_http.exceptions.MethodNotSupported` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_نوت_فاوند` | `fdk.async_http.exceptions.NotFound` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_هل_هوب_حسب_هوب_هيدير` | `fdk.async_http.exceptions.is_hop_by_hop_header` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_هل_ينتيتي_هيدير` | `fdk.async_http.exceptions.is_entity_header` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_هيدير_نوت_فاوند` | `fdk.async_http.exceptions.HeaderNotFound` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_وناوثوريزيد` | `fdk.async_http.exceptions.Unauthorized` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_يملك_ميساج_بودي` | `fdk.async_http.exceptions.has_message_body` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ينفاليد_مدى_نوع` | `fdk.async_http.exceptions.InvalidRangeType` | دالة |
| `فدك_اسينك_هتب_يكسيبتيونس_ينفاليد_وساج` | `fdk.async_http.exceptions.InvalidUsage` | دالة |
| `فدك_بدء` | `fdk.start` | دالة |
| `فدك_رونير_هاندل_ريكويست` | `fdk.runner.handle_request` | دالة |
| `فدك_رونير_ويث_موعد_نهائي` | `fdk.runner.with_deadline` | دالة |
| `فدك_ريسبونس_ريسبونس` | `fdk.response.Response` | دالة |
| `فدك_ريسبونس_ريسبونس_بودي` | `fdk.response.Response.body` | دالة |
| `فدك_ريسبونس_ريسبونس_بودي_بايتات` | `fdk.response.Response.body_bytes` | دالة |
| `فدك_ريسبونس_ريسبونس_ستاتوس` | `fdk.response.Response.status` | دالة |
| `فدك_ريسبونس_ريسبونس_كونتيكست` | `fdk.response.Response.context` | دالة |
| `فدك_سجل_جلب_ريكويست_سجل` | `fdk.log.get_request_log` | دالة |
| `فدك_سجل_جلب_لوجير` | `fdk.log.get_logger` | دالة |
| `فدك_سجل_ريكويست_فورماتير` | `fdk.log.RequestFormatter` | دالة |
| `فدك_سجل_ريكويست_فورماتير_فورمات` | `fdk.log.RequestFormatter.format` | دالة |
| `فدك_سجل_سجل` | `fdk.log.log` | دالة |
| `فدك_سجل_ضبط_ريكويست_يد` | `fdk.log.set_request_id` | دالة |
| `فدك_سكريبتس_فدك_تكب_ديبوج_مين` | `fdk.scripts.fdk_tcp_debug.main` | دالة |
| `فدك_سكريبتس_فدك_مين` | `fdk.scripts.fdk.main` | دالة |
| `فدك_فيكستوريس_بروسيس_ريسبونس` | `fdk.fixtures.process_response` | دالة |
| `فدك_فيكستوريس_سيتوب_فن_استدعاء` | `fdk.fixtures.setup_fn_call` | دالة |
| `فدك_فيكستوريس_سيتوب_فن_استدعاء_راو` | `fdk.fixtures.setup_fn_call_raw` | دالة |
| `فدك_فيكستوريس_سيتوب_هيديرس` | `fdk.fixtures.setup_headers` | دالة |
| `فدك_فيكستوريس_فاك_ريكويست` | `fdk.fixtures.fake_request` | دالة |
| `فدك_فيكستوريس_كود` | `fdk.fixtures.code` | دالة |
| `فدك_فيكستوريس_كود_هاندلير` | `fdk.fixtures.code.handler` | دالة |
| `فدك_كوستومير_كود_بيثون_35_زائد_ديليد_يمبورت` | `fdk.customer_code.Python35plusDelayedImport` | دالة |
| `فدك_كوستومير_كود_بيثون_35_زائد_ديليد_يمبورت_جلب_مودول` | `fdk.customer_code.Python35plusDelayedImport.get_module` | دالة |
| `فدك_كوستومير_كود_بيثون_37_ديليد_يمبورت` | `fdk.customer_code.Python37DelayedImport` | دالة |
| `فدك_كوستومير_كود_بيثون_37_ديليد_يمبورت_جلب_مودول` | `fdk.customer_code.Python37DelayedImport.get_module` | دالة |
| `فدك_كوستومير_كود_بيثون_37_ديليد_يمبورت_يمبورت_فروم_ساورك` | `fdk.customer_code.Python37DelayedImport.import_from_source` | دالة |
| `فدك_كوستومير_كود_بيثون_ديليد_يمبورت_ابستراكتيون` | `fdk.customer_code.PythonDelayedImportAbstraction` | دالة |
| `فدك_كوستومير_كود_بيثون_ديليد_يمبورت_ابستراكتيون_جلب_مودول` | `fdk.customer_code.PythonDelayedImportAbstraction.get_module` | دالة |
| `فدك_كوستومير_كود_جلب_ديليد_مودول_ينيت_كلاس` | `fdk.customer_code.get_delayed_module_init_class` | دالة |
| `فدك_كوستومير_كود_فونكتيون` | `fdk.customer_code.Function` | دالة |
| `فدك_كوستومير_كود_فونكتيون_هاندلير` | `fdk.customer_code.Function.handler` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست` | `fdk.context.TracingContext` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_أعلام` | `fdk.context.TracingContext.flags` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_انوتاتيونس` | `fdk.context.TracingContext.annotations` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_بارينت_سبان_يد` | `fdk.context.TracingContext.parent_span_id` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_تراك_كوليكتور_ورل` | `fdk.context.TracingContext.trace_collector_url` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_تراك_يد` | `fdk.context.TracingContext.trace_id` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_زيبكين_اترس` | `fdk.context.TracingContext.zipkin_attrs` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_سبان_يد` | `fdk.context.TracingContext.span_id` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_سيرفيك_اسم` | `fdk.context.TracingContext.service_name` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_هل_تراسينج_ينابليد` | `fdk.context.TracingContext.is_tracing_enabled` | دالة |
| `فدك_كونتيكست_تراسينج_كونتيكست_هل_سامبليد` | `fdk.context.TracingContext.is_sampled` | دالة |
| `فدك_كونتيكست_جينيرات_يد` | `fdk.context.generate_id` | دالة |
| `فدك_كونتيكست_كونتيكست_فروم_فورمات` | `fdk.context.context_from_format` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست` | `fdk.context.InvokeContext` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_HTTP_هيديرس` | `fdk.context.InvokeContext.HTTPHeaders` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_إعداد` | `fdk.context.InvokeContext.Config` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_اب_ID` | `fdk.context.InvokeContext.AppID` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_اب_اسم` | `fdk.context.InvokeContext.AppName` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_استدعاء_ID` | `fdk.context.InvokeContext.CallID` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_تراسينج_كونتيكست` | `fdk.context.InvokeContext.TracingContext` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_جلب_ريسبونس_هيديرس` | `fdk.context.InvokeContext.GetResponseHeaders` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_ريكويست_URL` | `fdk.context.InvokeContext.RequestURL` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_ضبط_ريسبونس_هيديرس` | `fdk.context.InvokeContext.SetResponseHeaders` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_فن_ID` | `fdk.context.InvokeContext.FnID` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_فن_اسم` | `fdk.context.InvokeContext.FnName` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_فورمات` | `fdk.context.InvokeContext.Format` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_موعد_نهائي` | `fdk.context.InvokeContext.Deadline` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_ميثود` | `fdk.context.InvokeContext.Method` | دالة |
| `فدك_كونتيكست_ينفوك_كونتيكست_هيديرس` | `fdk.context.InvokeContext.Headers` | دالة |
| `فدك_كونستانتس_هل_بي_37` | `fdk.constants.is_py37` | دالة |
| `فدك_هاندل` | `fdk.handle` | دالة |
| `فدك_هيديرس_بوش_هيدير` | `fdk.headers.push_header` | دالة |
| `فدك_هيديرس_ديكاب_هيديرس` | `fdk.headers.decap_headers` | دالة |
| `فدك_هيديرس_ينكاب_هيديرس` | `fdk.headers.encap_headers` | دالة |
| `فدك_يرورس_ديسباتش_استثناء` | `fdk.errors.DispatchException` | دالة |
| `فدك_يرورس_ديسباتش_استثناء_ريسبونس` | `fdk.errors.DispatchException.response` | دالة |
| `فدك_يفينت_هاندلير_سجل_فرام_هيدير` | `fdk.event_handler.log_frame_header` | دالة |
| `فدك_يفينت_هاندلير_يفينت_هاندل` | `fdk.event_handler.event_handle` | دالة |
| `فدك_اسينك_هتب_خطأ_هاندلير_تراسيباك_LINE_HTML` | `fdk.async_http.error_handler.TRACEBACK_LINE_HTML` | ثابت |
| `فدك_اسينك_هتب_خطأ_هاندلير_تراسيباك_STYLE` | `fdk.async_http.error_handler.TRACEBACK_STYLE` | ثابت |
| `فدك_اسينك_هتب_خطأ_هاندلير_تراسيباك_بوردير` | `fdk.async_http.error_handler.TRACEBACK_BORDER` | ثابت |
| `فدك_اسينك_هتب_خطأ_هاندلير_تراسيباك_غلاف_HTML` | `fdk.async_http.error_handler.TRACEBACK_WRAPPER_HTML` | ثابت |
| `فدك_اسينك_هتب_خطأ_هاندلير_تراسيباك_غلاف_INNER_HTML` | `fdk.async_http.error_handler.TRACEBACK_WRAPPER_INNER_HTML` | ثابت |
| `فدك_اسينك_هتب_خطأ_هاندلير_ينتيرنال_سيرفير_ERROR_HTML` | `fdk.async_http.error_handler.INTERNAL_SERVER_ERROR_HTML` | ثابت |
| `فدك_اسينك_هتب_راوتير_راوتير_CACHE_SIZE` | `fdk.async_http.router.ROUTER_CACHE_SIZE` | ثابت |
| `فدك_اسينك_هتب_ريكويست_افتراضي_HTTP_كونتينت_TYPE` | `fdk.async_http.request.DEFAULT_HTTP_CONTENT_TYPE` | ثابت |
| `فدك_اسينك_هتب_سيرفير_SIG_IGN` | `fdk.async_http.server.SIG_IGN` | ثابت |
| `فدك_اسينك_هتب_سيرفير_سيجتيرم` | `fdk.async_http.server.SIGTERM` | ثابت |
| `فدك_اسينك_هتب_سيرفير_سيجينت` | `fdk.async_http.server.SIGINT` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_تراسيباك_LINE_HTML` | `fdk.async_http.exceptions.TRACEBACK_LINE_HTML` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_تراسيباك_STYLE` | `fdk.async_http.exceptions.TRACEBACK_STYLE` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_تراسيباك_بوردير` | `fdk.async_http.exceptions.TRACEBACK_BORDER` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_تراسيباك_غلاف_HTML` | `fdk.async_http.exceptions.TRACEBACK_WRAPPER_HTML` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_تراسيباك_غلاف_INNER_HTML` | `fdk.async_http.exceptions.TRACEBACK_WRAPPER_INNER_HTML` | ثابت |
| `فدك_اسينك_هتب_يكسيبتيونس_ينتيرنال_سيرفير_ERROR_HTML` | `fdk.async_http.exceptions.INTERNAL_SERVER_ERROR_HTML` | ثابت |
| `فدك_فيرسيون_فيرسيون` | `fdk.version.VERSION` | ثابت |
| `فدك_كونستانتس_ASYNC_IO_READ_بوفير` | `fdk.constants.ASYNC_IO_READ_BUFFER` | ثابت |
| `فدك_كونستانتس_FN_APP_ID` | `fdk.constants.FN_APP_ID` | ثابت |
| `فدك_كونستانتس_FN_APP_NAME` | `fdk.constants.FN_APP_NAME` | ثابت |
| `فدك_كونستانتس_FN_CALL_ID` | `fdk.constants.FN_CALL_ID` | ثابت |
| `فدك_كونستانتس_FN_FDK_رونتيم` | `fdk.constants.FN_FDK_RUNTIME` | ثابت |
| `فدك_كونستانتس_FN_FDK_فيرسيون` | `fdk.constants.FN_FDK_VERSION` | ثابت |
| `فدك_كونستانتس_FN_HTTP_بريفيكس` | `fdk.constants.FN_HTTP_PREFIX` | ثابت |
| `فدك_كونستانتس_FN_HTTP_ريكويست_URL` | `fdk.constants.FN_HTTP_REQUEST_URL` | ثابت |
| `فدك_كونستانتس_FN_HTTP_ستاتوس` | `fdk.constants.FN_HTTP_STATUS` | ثابت |
| `فدك_كونستانتس_FN_HTTP_ميثود` | `fdk.constants.FN_HTTP_METHOD` | ثابت |
| `فدك_كونستانتس_FN_ID` | `fdk.constants.FN_ID` | ثابت |
| `فدك_كونستانتس_FN_NAME` | `fdk.constants.FN_NAME` | ثابت |
| `فدك_كونستانتس_FN_افتراضي_ريسبونس_CODE` | `fdk.constants.FN_DEFAULT_RESPONSE_CODE` | ثابت |
| `فدك_كونستانتس_FN_فورمات` | `fdk.constants.FN_FORMAT` | ثابت |
| `فدك_كونستانتس_FN_لوجفرام_HDR` | `fdk.constants.FN_LOGFRAME_HDR` | ثابت |
| `فدك_كونستانتس_FN_لوجفرام_NAME` | `fdk.constants.FN_LOGFRAME_NAME` | ثابت |
| `فدك_كونستانتس_FN_ليستينير` | `fdk.constants.FN_LISTENER` | ثابت |
| `فدك_كونستانتس_FN_موعد_نهائي` | `fdk.constants.FN_DEADLINE` | ثابت |
| `فدك_كونستانتس_FN_ينتينت` | `fdk.constants.FN_INTENT` | ثابت |
| `فدك_كونستانتس_OCI_TRACE_كوليكتور_URL` | `fdk.constants.OCI_TRACE_COLLECTOR_URL` | ثابت |
| `فدك_كونستانتس_OCI_تراسينج_ينابليد` | `fdk.constants.OCI_TRACING_ENABLED` | ثابت |
| `فدك_كونستانتس_X_B3_FLAGS` | `fdk.constants.X_B3_FLAGS` | ثابت |
| `فدك_كونستانتس_X_B3_بارينتسبانيد` | `fdk.constants.X_B3_PARENTSPANID` | ثابت |
| `فدك_كونستانتس_X_B3_تراسيد` | `fdk.constants.X_B3_TRACEID` | ثابت |
| `فدك_كونستانتس_X_B3_سامبليد` | `fdk.constants.X_B3_SAMPLED` | ثابت |
| `فدك_كونستانتس_X_B3_سبانيد` | `fdk.constants.X_B3_SPANID` | ثابت |
| `فدك_كونستانتس_افتراضي_موعد_نهائي` | `fdk.constants.DEFAULT_DEADLINE` | ثابت |
| `فدك_كونستانتس_رونتيم_هيدير_VALUE` | `fdk.constants.RUNTIME_HEADER_VALUE` | ثابت |
| `فدك_كونستانتس_فيرسيون_هيدير_VALUE` | `fdk.constants.VERSION_HEADER_VALUE` | ثابت |
| `فدك_كونستانتس_كونتينت_TYPE` | `fdk.constants.CONTENT_TYPE` | ثابت |
| `فدك_كونستانتس_كونتينت_طول` | `fdk.constants.CONTENT_LENGTH` | ثابت |
| `فدك_كونستانتس_هتبستريم` | `fdk.constants.HTTPSTREAM` | ثابت |
| `فدك_كونستانتس_ينتينت_HTTP_ريكويست` | `fdk.constants.INTENT_HTTP_REQUEST` | ثابت |
