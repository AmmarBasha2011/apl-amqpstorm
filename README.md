Last updated: 2026-12-04

# مكتبة amqpstorm للغة APL

مكتبة amqpstorm للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `amqpstorm`.

## التثبيت

```
عمار مكتبة تحميل amqpstorm
```

أو من داخل مشروعك:

```apl
استورد amqpstorm
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `amqpstorm`، فلازم تكون متسطبة:

```
pip install AMQPStorm
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 161، الثوابت: 74).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `امقبستورم_أساس_أساس_تشانيل` | `amqpstorm.base.BaseChannel` | دالة |
| `امقبستورم_أساس_أساس_تشانيل_أضف_كونسومير_تاج` | `amqpstorm.base.BaseChannel.add_consumer_tag` | دالة |
| `امقبستورم_أساس_أساس_تشانيل_احذف_كونسومير_تاج` | `amqpstorm.base.BaseChannel.remove_consumer_tag` | دالة |
| `امقبستورم_أساس_أساس_ميساج` | `amqpstorm.base.BaseMessage` | دالة |
| `امقبستورم_أساس_أساس_ميساج_إلى_صف` | `amqpstorm.base.BaseMessage.to_tuple` | دالة |
| `امقبستورم_أساس_أساس_ميساج_إلى_قاموس` | `amqpstorm.base.BaseMessage.to_dict` | دالة |
| `امقبستورم_أساس_ستاتيفول` | `amqpstorm.base.Stateful` | دالة |
| `امقبستورم_أساس_ستاتيفول_ضبط_حالة` | `amqpstorm.base.Stateful.set_state` | دالة |
| `امقبستورم_أساس_هاندلير` | `amqpstorm.base.Handler` | دالة |
| `امقبستورم_استثناء_AMQP_تشانيل_خطأ` | `amqpstorm.exception.AMQPChannelError` | دالة |
| `امقبستورم_استثناء_AMQP_خطأ` | `amqpstorm.exception.AMQPError` | دالة |
| `امقبستورم_استثناء_AMQP_كونيكتيون_خطأ` | `amqpstorm.exception.AMQPConnectionError` | دالة |
| `امقبستورم_استثناء_AMQP_ميساج_خطأ` | `amqpstorm.exception.AMQPMessageError` | دالة |
| `امقبستورم_استثناء_AMQP_ينفاليد_ارجومينت` | `amqpstorm.exception.AMQPInvalidArgument` | دالة |
| `امقبستورم_باسيك_باسيك` | `amqpstorm.basic.Basic` | دالة |
| `امقبستورم_باسيك_باسيك_استهلك` | `amqpstorm.basic.Basic.consume` | دالة |
| `امقبستورم_باسيك_باسيك_اك` | `amqpstorm.basic.Basic.ack` | دالة |
| `امقبستورم_باسيك_باسيك_بوبليش` | `amqpstorm.basic.Basic.publish` | دالة |
| `امقبستورم_باسيك_باسيك_جلب` | `amqpstorm.basic.Basic.get` | دالة |
| `امقبستورم_باسيك_باسيك_ريجيكت` | `amqpstorm.basic.Basic.reject` | دالة |
| `امقبستورم_باسيك_باسيك_ريكوفير` | `amqpstorm.basic.Basic.recover` | دالة |
| `امقبستورم_باسيك_باسيك_قوس` | `amqpstorm.basic.Basic.qos` | دالة |
| `امقبستورم_باسيك_باسيك_كانسيل` | `amqpstorm.basic.Basic.cancel` | دالة |
| `امقبستورم_باسيك_باسيك_ناك` | `amqpstorm.basic.Basic.nack` | دالة |
| `امقبستورم_تشانيل_0_تشانيل_0` | `amqpstorm.channel0.Channel0` | دالة |
| `امقبستورم_تشانيل_0_تشانيل_0_سيند_أغلق_كونيكتيون` | `amqpstorm.channel0.Channel0.send_close_connection` | دالة |
| `امقبستورم_تشانيل_0_تشانيل_0_سيند_هيرتبيت` | `amqpstorm.channel0.Channel0.send_heartbeat` | دالة |
| `امقبستورم_تشانيل_0_تشانيل_0_عند_فرام` | `amqpstorm.channel0.Channel0.on_frame` | دالة |
| `امقبستورم_تشانيل_تشانيل` | `amqpstorm.channel.Channel` | دالة |
| `امقبستورم_تشانيل_تشانيل_أغلق` | `amqpstorm.channel.Channel.close` | دالة |
| `امقبستورم_تشانيل_تشانيل_إيقاف_كونسومينج` | `amqpstorm.channel.Channel.stop_consuming` | دالة |
| `امقبستورم_تشانيل_تشانيل_افتح` | `amqpstorm.channel.Channel.open` | دالة |
| `امقبستورم_تشانيل_تشانيل_اكتب_فرام` | `amqpstorm.channel.Channel.write_frame` | دالة |
| `امقبستورم_تشانيل_تشانيل_اكتب_فراميس` | `amqpstorm.channel.Channel.write_frames` | دالة |
| `امقبستورم_تشانيل_تشانيل_بدء_كونسومينج` | `amqpstorm.channel.Channel.start_consuming` | دالة |
| `امقبستورم_تشانيل_تشانيل_بروسيس_بيانات_يفينتس` | `amqpstorm.channel.Channel.process_data_events` | دالة |
| `امقبستورم_تشانيل_تشانيل_بويلد_ينباوند_ميساجيس` | `amqpstorm.channel.Channel.build_inbound_messages` | دالة |
| `امقبستورم_تشانيل_تشانيل_تشيك_فور_يرورس` | `amqpstorm.channel.Channel.check_for_errors` | دالة |
| `امقبستورم_تشانيل_تشانيل_تشيك_فور_يكسيبتيونس` | `amqpstorm.channel.Channel.check_for_exceptions` | دالة |
| `امقبستورم_تشانيل_تشانيل_ربك_ريكويست` | `amqpstorm.channel.Channel.rpc_request` | دالة |
| `امقبستورم_تشانيل_تشانيل_عند_فرام` | `amqpstorm.channel.Channel.on_frame` | دالة |
| `امقبستورم_تشانيل_تشانيل_كونفيرم_ديليفيريس` | `amqpstorm.channel.Channel.confirm_deliveries` | دالة |
| `امقبستورم_تكس_تكس` | `amqpstorm.tx.Tx` | دالة |
| `امقبستورم_تكس_تكس_رولباك` | `amqpstorm.tx.Tx.rollback` | دالة |
| `امقبستورم_تكس_تكس_سيليكت` | `amqpstorm.tx.Tx.select` | دالة |
| `امقبستورم_تكس_تكس_كوميت` | `amqpstorm.tx.Tx.commit` | دالة |
| `امقبستورم_ربك_ربك` | `amqpstorm.rpc.Rpc` | دالة |
| `امقبستورم_ربك_ربك_احذف` | `amqpstorm.rpc.Rpc.remove` | دالة |
| `امقبستورم_ربك_ربك_احذف_ريسبونس` | `amqpstorm.rpc.Rpc.remove_response` | دالة |
| `امقبستورم_ربك_ربك_احذف_ريكويست` | `amqpstorm.rpc.Rpc.remove_request` | دالة |
| `امقبستورم_ربك_ربك_جلب_ريكويست` | `amqpstorm.rpc.Rpc.get_request` | دالة |
| `امقبستورم_ربك_ربك_ريجيستير_ريكويست` | `amqpstorm.rpc.Rpc.register_request` | دالة |
| `امقبستورم_ربك_ربك_عند_فرام` | `amqpstorm.rpc.Rpc.on_frame` | دالة |
| `امقبستورم_كومباتيبيليتي_باتش_وري` | `amqpstorm.compatibility.patch_uri` | دالة |
| `امقبستورم_كومباتيبيليتي_تري_وتف_8_ديكود` | `amqpstorm.compatibility.try_utf8_decode` | دالة |
| `امقبستورم_كومباتيبيليتي_جلب_افتراضي_سل_فيرسيون` | `amqpstorm.compatibility.get_default_ssl_version` | دالة |
| `امقبستورم_كومباتيبيليتي_دومي_استثناء` | `amqpstorm.compatibility.DummyException` | دالة |
| `امقبستورم_كومباتيبيليتي_هل_نص` | `amqpstorm.compatibility.is_string` | دالة |
| `امقبستورم_كومباتيبيليتي_هل_ينتيجير` | `amqpstorm.compatibility.is_integer` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون` | `amqpstorm.connection.Connection` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_أغلق` | `amqpstorm.connection.Connection.close` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_افتح` | `amqpstorm.connection.Connection.open` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_اكتب_فرام` | `amqpstorm.connection.Connection.write_frame` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_اكتب_فراميس` | `amqpstorm.connection.Connection.write_frames` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_تشانيل` | `amqpstorm.connection.Connection.channel` | دالة |
| `امقبستورم_كونيكتيون_كونيكتيون_تشيك_فور_يرورس` | `amqpstorm.connection.Connection.check_for_errors` | دالة |
| `امقبستورم_كويوي_كويوي` | `amqpstorm.queue.Queue` | دالة |
| `امقبستورم_كويوي_كويوي_احذف` | `amqpstorm.queue.Queue.delete` | دالة |
| `امقبستورم_كويوي_كويوي_بورج` | `amqpstorm.queue.Queue.purge` | دالة |
| `امقبستورم_كويوي_كويوي_بيند` | `amqpstorm.queue.Queue.bind` | دالة |
| `امقبستورم_كويوي_كويوي_ديكلار` | `amqpstorm.queue.Queue.declare` | دالة |
| `امقبستورم_كويوي_كويوي_ونبيند` | `amqpstorm.queue.Queue.unbind` | دالة |
| `امقبستورم_ماناجيمينت_أساس_ماناجيمينت_هاندلير` | `amqpstorm.management.base.ManagementHandler` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي` | `amqpstorm.management.api.ManagementApi` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_اليفينيس_تيست` | `amqpstorm.management.api.ManagementApi.aliveness_test` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_توب` | `amqpstorm.management.api.ManagementApi.top` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_كلوستير_اسم` | `amqpstorm.management.api.ManagementApi.cluster_name` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_نود` | `amqpstorm.management.api.ManagementApi.node` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_نوديس` | `amqpstorm.management.api.ManagementApi.nodes` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_وفيرفيو` | `amqpstorm.management.api.ManagementApi.overview` | دالة |
| `امقبستورم_ماناجيمينت_ابي_ماناجيمينت_ابي_وهومي` | `amqpstorm.management.api.ManagementApi.whoami` | دالة |
| `امقبستورم_ماناجيمينت_استثناء_ابي_خطأ` | `amqpstorm.management.exception.ApiError` | دالة |
| `امقبستورم_ماناجيمينت_استثناء_ابي_كونيكتيون_خطأ` | `amqpstorm.management.exception.ApiConnectionError` | دالة |
| `امقبستورم_ماناجيمينت_باسيك_باسيك` | `amqpstorm.management.basic.Basic` | دالة |
| `امقبستورم_ماناجيمينت_باسيك_باسيك_بوبليش` | `amqpstorm.management.basic.Basic.publish` | دالة |
| `امقبستورم_ماناجيمينت_باسيك_باسيك_جلب` | `amqpstorm.management.basic.Basic.get` | دالة |
| `امقبستورم_ماناجيمينت_تشانيل_تشانيل` | `amqpstorm.management.channel.Channel` | دالة |
| `امقبستورم_ماناجيمينت_تشانيل_تشانيل_جلب` | `amqpstorm.management.channel.Channel.get` | دالة |
| `امقبستورم_ماناجيمينت_تشانيل_تشانيل_قائمة` | `amqpstorm.management.channel.Channel.list` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست` | `amqpstorm.management.virtual_host.VirtualHost` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست_إنشاء` | `amqpstorm.management.virtual_host.VirtualHost.create` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست_احذف` | `amqpstorm.management.virtual_host.VirtualHost.delete` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست_جلب` | `amqpstorm.management.virtual_host.VirtualHost.get` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست_جلب_بيرميسيونس` | `amqpstorm.management.virtual_host.VirtualHost.get_permissions` | دالة |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_فيرتوال_هوست_قائمة` | `amqpstorm.management.virtual_host.VirtualHost.list` | دالة |
| `امقبستورم_ماناجيمينت_كونيكتيون_كونيكتيون` | `amqpstorm.management.connection.Connection` | دالة |
| `امقبستورم_ماناجيمينت_كونيكتيون_كونيكتيون_أغلق` | `amqpstorm.management.connection.Connection.close` | دالة |
| `امقبستورم_ماناجيمينت_كونيكتيون_كونيكتيون_جلب` | `amqpstorm.management.connection.Connection.get` | دالة |
| `امقبستورم_ماناجيمينت_كونيكتيون_كونيكتيون_قائمة` | `amqpstorm.management.connection.Connection.list` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي` | `amqpstorm.management.queue.Queue` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_احذف` | `amqpstorm.management.queue.Queue.delete` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_بورج` | `amqpstorm.management.queue.Queue.purge` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_بيند` | `amqpstorm.management.queue.Queue.bind` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_بيندينجس` | `amqpstorm.management.queue.Queue.bindings` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_جلب` | `amqpstorm.management.queue.Queue.get` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_ديكلار` | `amqpstorm.management.queue.Queue.declare` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_قائمة` | `amqpstorm.management.queue.Queue.list` | دالة |
| `امقبستورم_ماناجيمينت_كويوي_كويوي_ونبيند` | `amqpstorm.management.queue.Queue.unbind` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت` | `amqpstorm.management.http_client.HTTPClient` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت_احذف` | `amqpstorm.management.http_client.HTTPClient.delete` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت_بوت` | `amqpstorm.management.http_client.HTTPClient.put` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت_بوست` | `amqpstorm.management.http_client.HTTPClient.post` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت_جلب` | `amqpstorm.management.http_client.HTTPClient.get` | دالة |
| `امقبستورم_ماناجيمينت_هتب_كلينت_HTTP_كلينت_قائمة` | `amqpstorm.management.http_client.HTTPClient.list` | دالة |
| `امقبستورم_ماناجيمينت_هيلثتشيكس_هيلث_تشيكس` | `amqpstorm.management.healthchecks.HealthChecks` | دالة |
| `امقبستورم_ماناجيمينت_هيلثتشيكس_هيلث_تشيكس_جلب` | `amqpstorm.management.healthchecks.HealthChecks.get` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير` | `amqpstorm.management.user.User` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_إنشاء` | `amqpstorm.management.user.User.create` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_احذف` | `amqpstorm.management.user.User.delete` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_احذف_بيرميسيون` | `amqpstorm.management.user.User.delete_permission` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_جلب` | `amqpstorm.management.user.User.get` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_جلب_بيرميسيون` | `amqpstorm.management.user.User.get_permission` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_جلب_بيرميسيونس` | `amqpstorm.management.user.User.get_permissions` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_ضبط_بيرميسيون` | `amqpstorm.management.user.User.set_permission` | دالة |
| `امقبستورم_ماناجيمينت_وسير_وسير_قائمة` | `amqpstorm.management.user.User.list` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج` | `amqpstorm.management.exchange.Exchange` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_احذف` | `amqpstorm.management.exchange.Exchange.delete` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_بيند` | `amqpstorm.management.exchange.Exchange.bind` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_بيندينجس` | `amqpstorm.management.exchange.Exchange.bindings` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_جلب` | `amqpstorm.management.exchange.Exchange.get` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_ديكلار` | `amqpstorm.management.exchange.Exchange.declare` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_قائمة` | `amqpstorm.management.exchange.Exchange.list` | دالة |
| `امقبستورم_ماناجيمينت_يكستشانج_يكستشانج_ونبيند` | `amqpstorm.management.exchange.Exchange.unbind` | دالة |
| `امقبستورم_ميساج_ميساج` | `amqpstorm.message.Message` | دالة |
| `امقبستورم_ميساج_ميساج_إنشاء` | `amqpstorm.message.Message.create` | دالة |
| `امقبستورم_ميساج_ميساج_اك` | `amqpstorm.message.Message.ack` | دالة |
| `امقبستورم_ميساج_ميساج_بوبليش` | `amqpstorm.message.Message.publish` | دالة |
| `امقبستورم_ميساج_ميساج_جسون` | `amqpstorm.message.Message.json` | دالة |
| `امقبستورم_ميساج_ميساج_ريجيكت` | `amqpstorm.message.Message.reject` | دالة |
| `امقبستورم_ميساج_ميساج_ناك` | `amqpstorm.message.Message.nack` | دالة |
| `امقبستورم_هيرتبيت_هيرتبيت` | `amqpstorm.heartbeat.Heartbeat` | دالة |
| `امقبستورم_هيرتبيت_هيرتبيت_إيقاف` | `amqpstorm.heartbeat.Heartbeat.stop` | دالة |
| `امقبستورم_هيرتبيت_هيرتبيت_بدء` | `amqpstorm.heartbeat.Heartbeat.start` | دالة |
| `امقبستورم_هيرتبيت_هيرتبيت_ريجيستير_اقرأ` | `amqpstorm.heartbeat.Heartbeat.register_read` | دالة |
| `امقبستورم_هيرتبيت_هيرتبيت_ريجيستير_اكتب` | `amqpstorm.heartbeat.Heartbeat.register_write` | دالة |
| `امقبستورم_وري_كونيكتيون_وري_كونيكتيون` | `amqpstorm.uri_connection.UriConnection` | دالة |
| `امقبستورم_يكستشانج_يكستشانج` | `amqpstorm.exchange.Exchange` | دالة |
| `امقبستورم_يكستشانج_يكستشانج_احذف` | `amqpstorm.exchange.Exchange.delete` | دالة |
| `امقبستورم_يكستشانج_يكستشانج_بيند` | `amqpstorm.exchange.Exchange.bind` | دالة |
| `امقبستورم_يكستشانج_يكستشانج_ديكلار` | `amqpstorm.exchange.Exchange.declare` | دالة |
| `امقبستورم_يكستشانج_يكستشانج_ونبيند` | `amqpstorm.exchange.Exchange.unbind` | دالة |
| `امقبستورم_يو_IO` | `amqpstorm.io.IO` | دالة |
| `امقبستورم_يو_IO_أغلق` | `amqpstorm.io.IO.close` | دالة |
| `امقبستورم_يو_IO_افتح` | `amqpstorm.io.IO.open` | دالة |
| `امقبستورم_يو_IO_اكتب_إلى_سوكيت` | `amqpstorm.io.IO.write_to_socket` | دالة |
| `امقبستورم_يو_IO_بدء_ينباوند` | `amqpstorm.io.IO.start_inbound` | دالة |
| `امقبستورم_يو_أساس_بولير` | `amqpstorm.io.BasePoller` | دالة |
| `امقبستورم_يو_أساس_بولير_أغلق` | `amqpstorm.io.BasePoller.close` | دالة |
| `امقبستورم_يو_بولير` | `amqpstorm.io.Poller` | دالة |
| `امقبستورم_يو_بولير_أغلق` | `amqpstorm.io.Poller.close` | دالة |
| `امقبستورم_يو_سيليكت_بولير` | `amqpstorm.io.SelectPoller` | دالة |
| `امقبستورم_أساس_AUTH_ميتشانيسم` | `amqpstorm.base.AUTH_MECHANISM` | ثابت |
| `امقبستورم_أساس_IDLE_WAIT` | `amqpstorm.base.IDLE_WAIT` | ثابت |
| `امقبستورم_أساس_MAX_FRAME_SIZE` | `amqpstorm.base.MAX_FRAME_SIZE` | ثابت |
| `امقبستورم_أساس_MAX_تشانيلس` | `amqpstorm.base.MAX_CHANNELS` | ثابت |
| `امقبستورم_أساس_TYPE_تشيكينج` | `amqpstorm.base.TYPE_CHECKING` | ثابت |
| `امقبستورم_أساس_ستاتيفول_OPEN` | `amqpstorm.base.Stateful.OPEN` | ثابت |
| `امقبستورم_أساس_ستاتيفول_كلوسيد` | `amqpstorm.base.Stateful.CLOSED` | ثابت |
| `امقبستورم_أساس_ستاتيفول_كلوسينج` | `amqpstorm.base.Stateful.CLOSING` | ثابت |
| `امقبستورم_أساس_ستاتيفول_وبينينج` | `amqpstorm.base.Stateful.OPENING` | ثابت |
| `امقبستورم_باسيك_MAX_FRAME_SIZE` | `amqpstorm.basic.MAX_FRAME_SIZE` | ثابت |
| `امقبستورم_باسيك_TYPE_تشيكينج` | `amqpstorm.basic.TYPE_CHECKING` | ثابت |
| `امقبستورم_تشانيل_0_MAX_FRAME_SIZE` | `amqpstorm.channel0.MAX_FRAME_SIZE` | ثابت |
| `امقبستورم_تشانيل_0_MAX_تشانيلس` | `amqpstorm.channel0.MAX_CHANNELS` | ثابت |
| `امقبستورم_تشانيل_0_TYPE_تشيكينج` | `amqpstorm.channel0.TYPE_CHECKING` | ثابت |
| `امقبستورم_تشانيل_IDLE_WAIT` | `amqpstorm.channel.IDLE_WAIT` | ثابت |
| `امقبستورم_تشانيل_TYPE_تشيكينج` | `amqpstorm.channel.TYPE_CHECKING` | ثابت |
| `امقبستورم_تكس_TYPE_تشيكينج` | `amqpstorm.tx.TYPE_CHECKING` | ثابت |
| `امقبستورم_ربك_IDLE_WAIT` | `amqpstorm.rpc.IDLE_WAIT` | ثابت |
| `امقبستورم_ربك_TYPE_تشيكينج` | `amqpstorm.rpc.TYPE_CHECKING` | ثابت |
| `امقبستورم_كومباتيبيليتي_SSL_سوبورتيد` | `amqpstorm.compatibility.SSL_SUPPORTED` | ثابت |
| `امقبستورم_كومباتيبيليتي_افتراضي_SSL_فيرسيون` | `amqpstorm.compatibility.DEFAULT_SSL_VERSION` | ثابت |
| `امقبستورم_كونيكتيون_IDLE_WAIT` | `amqpstorm.connection.IDLE_WAIT` | ثابت |
| `امقبستورم_كونيكتيون_TYPE_تشيكينج` | `amqpstorm.connection.TYPE_CHECKING` | ثابت |
| `امقبستورم_كونيكتيون_افتراضي_سوكيت_مهلة` | `amqpstorm.connection.DEFAULT_SOCKET_TIMEOUT` | ثابت |
| `امقبستورم_كونيكتيون_افتراضي_فيرتوال_HOST` | `amqpstorm.connection.DEFAULT_VIRTUAL_HOST` | ثابت |
| `امقبستورم_كونيكتيون_افتراضي_هيرتبيت_مهلة` | `amqpstorm.connection.DEFAULT_HEARTBEAT_TIMEOUT` | ثابت |
| `امقبستورم_ماناجيمينت_أساس_TYPE_تشيكينج` | `amqpstorm.management.base.TYPE_CHECKING` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_NODE` | `amqpstorm.management.api.API_NODE` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_NODES` | `amqpstorm.management.api.API_NODES` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_TOP` | `amqpstorm.management.api.API_TOP` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_اليفينيس_TEST` | `amqpstorm.management.api.API_ALIVENESS_TEST` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_كلوستير_NAME` | `amqpstorm.management.api.API_CLUSTER_NAME` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_وفيرفيو` | `amqpstorm.management.api.API_OVERVIEW` | ثابت |
| `امقبستورم_ماناجيمينت_ابي_API_وهومي` | `amqpstorm.management.api.API_WHOAMI` | ثابت |
| `امقبستورم_ماناجيمينت_باسيك_API_BASIC_GET_ميساج` | `amqpstorm.management.basic.API_BASIC_GET_MESSAGE` | ثابت |
| `امقبستورم_ماناجيمينت_باسيك_API_BASIC_بوبليش` | `amqpstorm.management.basic.API_BASIC_PUBLISH` | ثابت |
| `امقبستورم_ماناجيمينت_تشانيل_API_تشانيل` | `amqpstorm.management.channel.API_CHANNEL` | ثابت |
| `امقبستورم_ماناجيمينت_تشانيل_API_تشانيلس` | `amqpstorm.management.channel.API_CHANNELS` | ثابت |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_API_فيرتوال_HOST` | `amqpstorm.management.virtual_host.API_VIRTUAL_HOST` | ثابت |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_API_فيرتوال_HOSTS` | `amqpstorm.management.virtual_host.API_VIRTUAL_HOSTS` | ثابت |
| `امقبستورم_ماناجيمينت_فيرتوال_هوست_API_فيرتوال_HOSTS_بيرميسيون` | `amqpstorm.management.virtual_host.API_VIRTUAL_HOSTS_PERMISSION` | ثابت |
| `امقبستورم_ماناجيمينت_كونيكتيون_API_كونيكتيون` | `amqpstorm.management.connection.API_CONNECTION` | ثابت |
| `امقبستورم_ماناجيمينت_كونيكتيون_API_كونيكتيونس` | `amqpstorm.management.connection.API_CONNECTIONS` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_QUEUE` | `amqpstorm.management.queue.API_QUEUE` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_QUEUE_BIND` | `amqpstorm.management.queue.API_QUEUE_BIND` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_QUEUE_PURGE` | `amqpstorm.management.queue.API_QUEUE_PURGE` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_QUEUE_بيندينجس` | `amqpstorm.management.queue.API_QUEUE_BINDINGS` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_QUEUE_ونبيند` | `amqpstorm.management.queue.API_QUEUE_UNBIND` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_كويويس` | `amqpstorm.management.queue.API_QUEUES` | ثابت |
| `امقبستورم_ماناجيمينت_كويوي_API_كويويس_فيرتوال_HOST` | `amqpstorm.management.queue.API_QUEUES_VIRTUAL_HOST` | ثابت |
| `امقبستورم_ماناجيمينت_هيلثتشيكس_هيلثتشيكس` | `amqpstorm.management.healthchecks.HEALTHCHECKS` | ثابت |
| `امقبستورم_ماناجيمينت_هيلثتشيكس_هيلثتشيكس_NODE` | `amqpstorm.management.healthchecks.HEALTHCHECKS_NODE` | ثابت |
| `امقبستورم_ماناجيمينت_وسير_API_USER` | `amqpstorm.management.user.API_USER` | ثابت |
| `امقبستورم_ماناجيمينت_وسير_API_USERS` | `amqpstorm.management.user.API_USERS` | ثابت |
| `امقبستورم_ماناجيمينت_وسير_API_USERS_BULK_احذف` | `amqpstorm.management.user.API_USERS_BULK_DELETE` | ثابت |
| `امقبستورم_ماناجيمينت_وسير_API_USER_بيرميسيونس` | `amqpstorm.management.user.API_USER_PERMISSIONS` | ثابت |
| `امقبستورم_ماناجيمينت_وسير_API_USER_فيرتوال_HOST_بيرميسيونس` | `amqpstorm.management.user.API_USER_VIRTUAL_HOST_PERMISSIONS` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانج` | `amqpstorm.management.exchange.API_EXCHANGE` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانج_BIND` | `amqpstorm.management.exchange.API_EXCHANGE_BIND` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانج_بيندينجس` | `amqpstorm.management.exchange.API_EXCHANGE_BINDINGS` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانج_ونبيند` | `amqpstorm.management.exchange.API_EXCHANGE_UNBIND` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانجيس` | `amqpstorm.management.exchange.API_EXCHANGES` | ثابت |
| `امقبستورم_ماناجيمينت_يكستشانج_API_يكستشانجيس_فيرتوال_HOST` | `amqpstorm.management.exchange.API_EXCHANGES_VIRTUAL_HOST` | ثابت |
| `امقبستورم_ميساج_TYPE_تشيكينج` | `amqpstorm.message.TYPE_CHECKING` | ثابت |
| `امقبستورم_وري_كونيكتيون_افتراضي_سوكيت_مهلة` | `amqpstorm.uri_connection.DEFAULT_SOCKET_TIMEOUT` | ثابت |
| `امقبستورم_وري_كونيكتيون_افتراضي_فيرتوال_HOST` | `amqpstorm.uri_connection.DEFAULT_VIRTUAL_HOST` | ثابت |
| `امقبستورم_وري_كونيكتيون_افتراضي_هيرتبيت_مهلة` | `amqpstorm.uri_connection.DEFAULT_HEARTBEAT_TIMEOUT` | ثابت |
| `امقبستورم_يو_EINTR` | `amqpstorm.io.EINTR` | ثابت |
| `امقبستورم_يو_EMPTY_بوفير` | `amqpstorm.io.EMPTY_BUFFER` | ثابت |
| `امقبستورم_يو_MAX_FRAME_SIZE` | `amqpstorm.io.MAX_FRAME_SIZE` | ثابت |
| `امقبستورم_يو_POLL_مهلة` | `amqpstorm.io.POLL_TIMEOUT` | ثابت |
| `امقبستورم_يو_POLL_مهلة_MS` | `amqpstorm.io.POLL_TIMEOUT_MS` | ثابت |
| `امقبستورم_يو_يجين` | `amqpstorm.io.EAGAIN` | ثابت |
| `امقبستورم_يو_يواولدبلوك` | `amqpstorm.io.EWOULDBLOCK` | ثابت |
